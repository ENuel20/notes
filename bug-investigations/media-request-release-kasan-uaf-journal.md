# Bug journal: KASAN UAF Read in media_request_release

- Syzbot: `https://syzkaller.appspot.com/bug?extid=3910ee87c4ba0a51e3f9`
- Report thread: lore `6a841dc9.4d75e56a.c9a88.000e.GAE@google.com`
- Class: KASAN slab-use-after-free READ, 8 bytes, at
  `drivers/media/mc/mc-request.c:74` in `media_request_release`, via
  `kref_put → media_request_put → media_request_close → close()`.
- Tree HEAD for this work: `13fea31fc629f` (= `b3dfbde62cf19` + the
  local-only stackdepot commit; 7.4-rc2 era).
- Status at pick time: C repro (2026/08/18), last crash 64d prior,
  prio:normal. No human fix; one stale drive-by test (Hillf Danton's
  unshippable spin-wait, syzbot-tested OK); one stale AI RFC. Lore
  symptom search clean (Breno rule applied). Trigger device is vivid
  (virtual) — no hardware needed.
- Handoff from `syzbot_triage_2026-11-11.md` (round-2 top pick).

## Ep 1 — Kickoff + plan (2026-11-11)

1. Fetch C reproducer; read it for device/config requirements.
2. Read `mc-request.c` + `mc-device.c` request-lifetime paths cold,
   before theorizing (trigger shape from Hillf's test: requests alive
   across device cleanup — treat as hypothesis, not fact).
3. Configure: current `.config` is KASAN+BPF; add vivid + media
   controller + request API options; build; boot QEMU; run repro.
4. Root-cause from trace + code + (if needed) ftrace of
   request get/put vs unregister ordering.
5. Fix at the lifetime root (refcounting or unregister-time drain —
   NOT a sleep loop), selftest if one fits, checkpatch, verify by
   repro, submission prep with lore re-check before send.

Interview lens for this bug: `kref` lifetime rules (who owns the last
put?), char-device FD release vs device unregister races, vivid as a
virtual test device, KASAN UAF report anatomy (alloc/free stacks are
the actual evidence — read them first).

## Ep 2 — Reproducer anatomy + cold code read (2026-11-11)

Reproducer (`repro-media-req.c`, 110 lines, syntax-checked): (1) open
vivid `/dev/mediaN`; (2) `MEDIA_IOC_REQUEST_ALLOC` → req FD;
(3) unbind vivid via sysfs (`/sys/bus/platform/drivers/vivid/unbind`);
(4) close media FD; (5) close req FD → `media_request_close →
media_request_put → kref_put → media_request_release` touches freed
`mdev` (KASAN flagged `:74`, `mdev->ops`; the `:67 dev_dbg` is compiled
out without DEBUG, which is why the first *real* touch reports).

Code facts (no theorizing yet):

- `media_request_alloc()` (`mc-request.c:289-342`): stores raw
  `req->mdev = mdev` (:305), takes NO reference on mdev/devnode/device.
  Only the request's own kref is initialized.
- `media_request_release()` (`:61-79`): touches `mdev->dev`, `mdev->ops`,
  `mdev->num_requests` — all fatal if mdev is freed.
- `media_device_unregister()` (`mc-device.c:811+`): unregisters
  entities/interfaces, nothing about open requests (no revoke, no wait,
  no detach). `media_device_cleanup()` (`:724`) destroys mutexes.
- mdev has NO list of open requests (only `num_requests` counter) —
  unregister-time detach would need new tracking.

Preliminary hypothesis (unverified): vivid embeds `mdev` in its device
struct and frees the container in remove(); the request FD outlives it.
Open questions for Ep 3+: exact freeing path (read vivid remove),
devnode refcount role, and fix shape (pin container? drain at
unregister? detach list?) — decided AFTER reproduction, from evidence.

Config note: `MEDIA_CONTROLLER` lives in `drivers/media/Kconfig`
(:170), not `mc/Kconfig`. First bulk `-e` attempt left
`VIDEO_VIVID`/`MEDIA_CONTROLLER` unset for undetermined reasons
(suspected scripts/config multi-flag quirk); re-enabled singly and
verified `=y` before building. Lesson: always grep-verify symbols after
`scripts/config`, never trust exit 0 alone.

## Ep 3 — Config pivot: use syzbot's own .config (2026-11-11)

Hand-rolled config fought back: `VIDEO_VIVID=y` set by `scripts/config`
vanished after `olddefconfig` (all direct deps satisfied — root cause
not chased). Pivoted to the crash-environment config from the bug page
(`/x/.config?x=65bfb7732ae5a736`, 10478 lines, gcc 14.2): contains
`VIDEO_VIVID=y`, `MEDIA_CONTROLLER=y`, `KASAN=y`+INLINE, `KCOV=y`,
`BPF_SYSCALL=y`, `DEBUG_INFO=y`; no RUST (good — no toolchain risk
despite rustc being present). Added `FUNCTION_TRACER` +
`FUNCTION_GRAPH_TRACER` for the tracing thread, `olddefconfig`,
verified all four key symbols, building with `make -j6 bzImage`
(near-full rebuild expected, backgrounded).

Reproducer compiled statically (`/tmp/repro-media`, 799 KB).
Next: stage `vm-media/` rootfs (same proven pattern as `vm-stackdepot/`,
new verdict init watching for the KASAN UAF splat), boot, run.

Lesson: for syzbot bugs, starting from the bot's exact `.config` beats
hand-rolling — it removes an entire class of "can't reproduce" config
skew, and any drift vs our tree is handled by `olddefconfig`.

## Ep 4 — Freeing path nailed + VM staged (2026-11-12)

Full static chain (runtime confirmation pending):

```text
close(req_fd) → media_request_close → media_request_put → kref_put
  → media_request_release: req->mdev->ops  (mc-request.c:74 — UAF read)
```

Why `mdev` is dead by then (vivid, `vivid-core.c`):

1. sysfs unbind → `vivid_remove()` → `media_device_unregister(&dev->mdev)`
   (:2165, mdev EMBEDDED in `vivid_dev`) → unregisters entities, then
   `v4l2_device_put(&dev->v4l2_dev)` (:2225).
2. Last v4l2 put → `vivid_dev_release()` → `media_device_cleanup()` (:861)
   + `kfree(dev)` (:869). The `mdev` storage is gone.
3. Nothing pins it: the request FD (anon_inode) holds no v4l2/media/device
   reference — `req->mdev` is a raw pointer set once at alloc (:305).

So the defect is precise: **request lifetime is not tied to device
lifetime in either direction** — no ref held at alloc, no
revoke/drain/wait at unregister. The fix must add one of those two
edges (which one = design decision after repro; candidates: devnode or
device ref held by the request; unregister-time request drain with real
synchronization).

VM staged: `vm-media/` (rootfs copy + static repro + verdict init
watching dmesg for `use-after-free in media_request_release`, 2-min
budget — this repro runs in seconds), repacked to
`rootfs-media.cpio.gz`. Boot command mirrors the stackdepot runs (4G,
`-cpu max`, no `quiet` for full serial audit trail).

## Ep 5 — Lifetime architecture + fix design space (2026-11-12)

Session note: overnight gap wiped `/tmp` (build log, scratch binaries)
and killed the build; workspace intact (config, objects, staged rootfs
with repro binary inside). Build relaunched (incremental resume), log
moved to `vm-media/build.log` so it survives `/tmp` wipes. Lesson:
long-run artifacts belong in the workspace, never `/tmp`.

Devnode read (`mc-devnode.c`) sharpened the picture:

- `/dev/mediaN` openers ARE protected: `media_open` does
  `get_device(&devnode->dev)` (:160), `media_release` puts it (:189).
  But the devnode is a separately-kzalloc'd object — pinning it does
  NOT pin `mdev` (embedded in driver data, freed by driver remove).
- `media_devnode_unregister` (:277) deletes the cdev, NULLs
  `devnode->media_dev`, drops a ref. Open FDs keep the devnode, not mdev.
- The request FD (anon_inode) holds NOTHING. That asymmetry is the hole.

Fix options (design decision AFTER repro, from evidence):

- (a) Request takes `get_device` on devnode or parent device — pins the
  wrong object (devnode ≠ mdev storage; device ref doesn't stop
  remove()). Insufficient alone. Ruled out as sole fix.
- (b) Unregister-time drain (wait for `num_requests == 0` with real
  sync): correct shape, but unbounded wait in a remove path if
  userspace pins FDs; needs timeout/error handling to be shippable.
  Hillf's hack was a broken instance (sleep loop AFTER mutex_destroy).
- (c) Unregister-time revoke: track open requests in an mdev list;
  unregister marks them dead + NULLs `req->mdev` under lock; release
  path skips mdev touches when detached. No waiting, no hangs; needs a
  new list + lock-ordering audit (`req->lock`, `graph_mutex`). Current
  favorite on paper — verify against the code's locking rules first.
- (d) kref on `media_device` itself: cleanest lifetime story, but mdev
  is embedded in every driver's private struct — moving the free to a
  release callback is an all-drivers API change. Too big for Dec 1;
  note as the "real" long-term fix in the commit message if (b)/(c)
  ships.

## Ep 6 — Build kept dying; detached relaunch (2026-11-12)

Symptom: the media build was SIGTERM'd twice (18:04 and ~21:01), both
times at/near the final `LD vmlinux.o` link, each correlating with a
session/turn boundary — while `/tmp` was also wiped overnight. Diagnosis:
runtime-managed background processes die with the agent session, so a
multi-hour build can never survive across user messages. Disk (150G
free) and config (`VIDEO_VIVID=y`, `KASAN=y` intact) ruled out; all
objects (incl. `vivid-core.o`, 4.9G `vmlinux.o`) persisted in-tree.

Fix: relaunched detached via sanctioned form so session end can't kill
it (workspace-persistent log, append mode):

```bash
echo "=== detached restart $(date) ===" >> vm-media/build.log
setsid -f make -j6 bzImage </dev/null >>vm-media/build.log 2>&1
```

Verified alive 20s later (`DETACHED_BUILD_ALIVE`, log advancing past
`vmlinux.o` into objtool — minutes from `bzImage`). Caveat recorded:
a detached build produces NO automatic wake on completion; completion
is checked on the next `continue` (or by the user running `tail
vm-media/build.log` themselves).

Lesson (generalize): any task longer than one user message — builds,
multi-hour QEMU runs — must be detached with `setsid -f`, with logs
under the workspace. Runtime backgrounding is only for within-turn
waits.

## Ep 7 — The box rebooted; setsid survives sessions, not reboots (2026-11-12)

An hour of "still in objtool" with no log movement turned out to be a
dead build: `uptime` showed 42 min — the machine rebooted ~21:42,
killing the detached build with everything else. Two corrections:

1. My earlier `pgrep -f 'make -j6 bzImage'` "STILL_RUNNING" was a
   false positive: the pattern matched the checking shell's own
   command line. Always use the bracket trick (`[m]ake`) or `ps -C`.
2. `setsid` detaches from the agent session, not from the machine.
   Nothing survives a reboot except files — which is exactly why
   objects, configs, logs, and staged rootfs all live in the
   workspace. Relaunch after reboot is `make` incremental resume
   (minutes at the link stage), not a rebuild.

Build relaunched detached again (verified alive via bracket-trick
pgrep + fresh log lines).
