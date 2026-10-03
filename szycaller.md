# Working a syzbot bug from scratch — `BUG: sleeping function called from invalid context in x25_kill_by_neigh`

Bug: https://syzkaller.appspot.com/bug?extid=9faa82ae2e94c5c7d2ef
Reported: 2026-09-14 (C repro available). Status: **open**, `prio:low`,
still crashing on linux-next as of 2026-09-28 → **unfixed**.

---

## 1. What the bug actually is (read this first)

The kernel warns when a function that *may sleep* is called from a context
where sleeping is illegal (atomic / softirq / RCU read-side).

```
BUG: sleeping function called from invalid context at net/core/sock.c:3832
RCU nest depth: 2, expected: 0
locks held: local_bh, rcu_read_lock, sk_lock-AF_X25
...
lock_sock_nested               net/core/sock.c:3832
x25_kill_by_neigh              net/x25/af_x25.c:1778   <- the culprit
x25_lapb_receive_frame         net/x25/x25_dev.c:138
netif_receive_skb_core         net/core/dev.c:6289
lapbeth_napi_poll              drivers/net/wan/lapbether.c:100
net_rx_action / run_ktimerd    (softirq)
```

`lock_sock()` has `might_sleep()` semantics (it is a mutex-like lock). Calling
it from NAPI/softirq context is illegal.

### The call chain, end to end

1. `lapbether` auto-creates a pseudo netdev `lapb0` (type `ARPHRD_X25`) for
   every ethernet device it sees (`lapbeth_new_device()` requires
   `ARPHRD_ETHER`), so `lapb0` exists in any normal VM.
2. An X.25 socket is bound + connected over `lapb0`. LAPB tries to establish
   the link; with no peer the T1 timer expires / a DISC arrives / the iface
   goes down → `lapbeth_disconnected()`
   (`drivers/net/wan/lapbether.c:281`) builds a 1-byte
   `X25_IFACE_DISCONNECT` skb with `x25_type_trans()` (`ETH_P_X25`) and
   queues it to `lapbeth->rx_queue`, then `napi_schedule()`.
3. `lapbeth_napi_poll()` (`lapbether.c:89`) dequeues it and calls
   `netif_receive_skb()` → softirq context (`net_rx_action`, or `ktimers/N`
   on PREEMPT_RT as in the report).
4. `x25_lapb_receive_frame()` (`net/x25/x25_dev.c`, registered as packet
   handler for `ETH_P_X25`) sees `X25_IFACE_DISCONNECT` →
   `x25_link_terminated(nb)` (`net/x25/x25_link.c:250`).
5. `x25_link_terminated()` → `x25_kill_by_neigh(nb)` (`x25_link.c:257`).
6. `x25_kill_by_neigh()` (`net/x25/af_x25.c:1767`) walks `x25_list`, drops
   `x25_list_lock`, then calls **`lock_sock(s)` at `af_x25.c:1778`** → 💥

Note `x25_kill_by_neigh()` is called from **both** contexts:
* softirq: `x25_link_terminated()` ← `x25_lapb_receive_frame()`
* process context: `x25_device_event()` on `NETDEV_DOWN` / `NETDEV_CHANGE`
  (`net/x25/af_x25.c:206`)

### Why this is not just a "warning"

The companion lockdep reports prove a real deadlock, not a cosmetic issue:

* https://syzkaller.appspot.com/bug?extid=628a7c9a2093bde0446b
  — *inconsistent lock state in x25_kill_by_neigh*
* https://syzkaller.appspot.com/bug?extid=15cbd86f569e8b084383
  — *inconsistent lock state in valid_state (7)*

```
{SOFTIRQ-ON-W} -> {IN-SOFTIRQ-W} usage
CPU0: lock(sk_lock-AF_X25);   <IRQ> lock(sk_lock-AF_X25);  *** DEADLOCK ***
```

`lock_sock()` from process context (e.g. `x25_bind()`) marks the socket
"owned" and returns with **softirqs enabled**. If NAPI then interrupts that
CPU and calls `lock_sock()` on the same socket, it spins in `__lock_sock()`
waiting for `owned` to clear *from inside softirq* → deadlock. (The primary
report catches the same call one step earlier: `lock_sock()` simply may not
sleep in softirq.) So the fix must not call `lock_sock()` from softirq at
all. One patch can plausibly close all three bugs.

### Fix directions (and the pitfalls)

| Approach | Notes |
|---|---|
| **Defer to a workqueue** (likely correct) | Keep the `x25_clear_forward_by_dev()` part, queue the socket walk on a per-neigh `work_struct`. Must handle: `x25_link_device_down()` (`x25_link.c:310`) removes the neigh from the list and `dev_put()`s → a queued work holding only a `x25_neigh` ref still has a dangling `nb->dev`; also `x25_link_device_down()` does not wait for the work → need `cancel_work_sync()` + ref rules; also module-unload ordering (`destroy_workqueue()` before `sock_unregister()`), and init-error unwinding. |
| Swap `lock_sock` → `bh_lock_sock` | `bh_lock_sock()` alone is not enough: you must then check `sock_owned_by_user()` and defer when the user owns the socket, and `x25_kill_by_neigh()` has nowhere to defer to (there is no skb to backlog) — so this collapses into the workqueue fix anyway. |
| Make the softirq path not call it | Push the defer point up into `lapbeth_disconnected()`/`x25_lapb_receive_frame()`. Same lifetime questions. |

`x25_disconnect()` itself (`net/x25/x25_subr.c:339`) does **not** sleep — only
`lock_sock()` does.

Two in-tree precedents worth copying from:

* `x25_destroy_socket_from_timer()` uses `bh_lock_sock()`
  (`net/x25/af_x25.c:413`).
* The softirq receive path already does the canonical
  `bh_lock_sock(sk)` + `if (!sock_owned_by_user(sk)) ... else sk_add_backlog()`
  dance (`net/x25/x25_dev.c:53-61`). `x25_kill_by_neigh()` is the odd one
  out: it uses the sleeping `lock_sock()` and has no backlog mechanism (there
  is no skb to backlog — it is a "disconnect this socket" request), which is
  why deferring to a workqueue is the natural fix.

### Before you write anything

1. **Search lore + syzbot for existing work.** This bug already has an
   *AI patch* in syzbot's moderation stage (2026-09-23):
   https://ci.syzbot.org/patches/fc964267-4350-4640-ae94-3bf9e148bd3a
   (workqueue deferral approach, discussion linked from the bug page).
   If a fix is already posted, review/test it rather than duplicating it —
   a careful human review + tested v2 is a perfectly good contribution.
2. **Recent history in this exact function:**
   `5499e0602d2f net/x25: fix use-after-free in x25_kill_by_neigh()`
   (July 2026, added the `sock_hold()` / `goto again` logic you see today)
   and `2195424c3da2 net/x25: fix use-after-free of the socket by its timers`.
   Your change must not undo those fixes.
3. `Cause bisection: failed` just means syzbot could not find the
   introducing commit (the `goto again` refactor is the obvious suspect but
   syzbot's bisect did not converge) — you do not need a `Fixes:` tag unless
   you can point at a real bad commit.

---

## 2. Syzbot 101 — the things nobody tells you

* **The dashboard is read-only for you.** You communicate by **email**: reply
  to the syzbot report thread
  (`[syzbot] [x25?] BUG: sleeping function ...`,
  https://groups.google.com/g/syzkaller-bugs). Commands syzbot understands
  in a reply:
  * `#syz fix: <exact commit title>` — tells syzbot which commit closes it
    (title must match your commit subject **verbatim**).
  * `#syz test: git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git <commit>`
    — asks syzbot to apply your patch on that tree and run the repro.
  * If you paste the patch inline, syzbot applies and tests it automatically.
* **Where to send kernel patches:** `netdev@vger.kernel.org`, Cc
  `linux-x25@vger.kernel.org`, Cc the maintainer
  `Martin Schiller <ms@dev.tdt.de>` (X.25 STACK, `MAINTAINERS:29522`),
  Cc `syzbot+9faa82ae2e94c5c7d2ef@syzkaller.appspotmail.com`.
  Do **not** send fixes to the syzkaller mailing list.
* **Always include** in the commit message:
  `Reported-by: syzbot+9faa82ae2e94c5c7d2ef@syzkaller.appspotmail.com`
  and a `Closes:`/link to the dashboard bug. This bug also hits
  Android/LTS/stable trees (page lists 5.4/5.15/6.1/6.6/6.12) → add
  `Cc: stable@vger.kernel.org` if your fix applies there.
* **Repro types:**
  * *syz repro* — syzkaller pseudoprogram, needs `syz-execprog`/`syz-repro`.
  * *C repro* — plain C program, needs only root in a VM. **Prefer this.**
  * Struck-through repros = no longer reproduce on HEAD; treat as a hint.
* **Status meanings:** `reported` → `patch` (you posted a fix) →
  `fixed` (upstream commit landed) / `invalid` / `dup`.
* **Labels:** `prio:low` = syzbot ranks it low priority (nobody is assigned;
  it is yours to claim). Nobody "assigns" a bug to you — just start working
  and reply on the thread when you have something.
* **Assets on the bug page:** `.config`, crash log, report, syz+C repros, and
  downloadable `bzImage` / `vmlinux` / disk image for every crash — you can
  boot syzbot's own kernel without building anything.

---

## 3. Setup — what you already have vs. what is missing

### Already on this machine (verified)

| Thing | Where |
|---|---|
| syzkaller built (`syz-manager`, `syz-repro`, `syz-prog2c`, ...) | `~/kernel-work/syzkaller/bin/` |
| manager configs | `~/kernel-work/syzkaller/my.cfg`, `my-net.cfg` |
| Debian trixie disk image + ssh key | `~/kernel-work/syzkaller-image/trixie.img`, `trixie.id_rsa` |
| kernel tree (mainline master, `v7.3-rc4-381`) with a KASAN build | `~/kernel-work/linux-stable` (`bzImage`, `vmlinux` already built) |
| toolchain | gcc 13.3, clang 18, go 1.25, GNU make 4.3 |
| virtualization | `/dev/kvm`, `qemu-system-x86_64` |
| artifacts for this bug | `~/kernel-work/x25-bug/` (`repro.c`, `repro.syz`, `syzbot.config`) |

### What is missing (this is the whole problem)

Your current `linux-stable/.config` has **everything this bug needs turned
off**:

```
# CONFIG_X25 is not set
# CONFIG_LAPB is not set
# CONFIG_LAPBETHER is not set        (driver that creates lapb0)
# CONFIG_DEBUG_ATOMIC_SLEEP is not set   <- produces the exact warning above
# CONFIG_PROVE_LOCKING is not set        <- produces the lockdep reports
```

No kernel you build today can hit this bug.

### Step 0 — clean git state (do this first)

The tree has **29 modified files unrelated to x25** (netlink/genetlink/
ethtool/nl80211 docs work) plus a pile of stray `*.log` files. Put them on a
separate branch or stash them, otherwise they leak into your patch:

```sh
cd ~/kernel-work/linux-stable
git status                     # look before you leap
git stash push -u -m "wip-unrelated"   # or: git switch -c wip/netlink-docs
git switch -c syz/x25-kill-by-neigh-sleep
```

### Step 1 — enable the required config

Fastest (recommended): flip just the needed symbols on your existing config,
which keeps your working gcc-13/KASAN build mostly intact.

```sh
cd ~/kernel-work/linux-stable
./scripts/config \
    -e X25 -e LAPB -e LAPBETHER \
    -e DEBUG_ATOMIC_SLEEP \
    -e PROVE_LOCKING
make olddefconfig          # resolves the LOCKDEP/DEBUG_LOCK_ALLOC selects
grep -E "CONFIG_(X25|LAPB|LAPBETHER|DEBUG_ATOMIC_SLEEP|PROVE_LOCKING)=" .config
```

Expect all five to read `=y`. If anything shows `is not set`, re-run
`./scripts/config` and `make olddefconfig`.

Alternative: use syzbot's **exact** config for maximum fidelity with the
report — already downloaded to `~/kernel-work/x25-bug/syzbot.config`:

```sh
cp ~/kernel-work/x25-bug/syzbot.config .config
make olddefconfig
```

Caveats: it enables 4130 options (vs your 1701) so it is a near-total
rebuild, it was built by syzbot with **clang 22** (you have clang 18 /
gcc 13 — you may hit toolchain option errors; then prefer the minimal
route above).

### Step 2 — build

```sh
cd ~/kernel-work/linux-stable
make -j"$(nproc)" bzImage
ls -la arch/x86/boot/bzImage
```

Enabling `PROVE_LOCKING`/`DEBUG_ATOMIC_SLEEP` changes headers included
everywhere → expect a large rebuild (tens of minutes on this box: 6 threads,
7 GB RAM). Worth redirecting output:

```sh
make -j"$(nproc)" bzImage > /tmp/opencode/build.log 2>&1 &
```

### Step 3 — boot a VM with that kernel

Your syzkaller image is ready-made for this. Easiest path — let syzkaller
manage the VMs (`my-net.cfg` already points at
`linux-stable/arch/x86/boot/bzImage`):

```sh
cd ~/kernel-work/syzkaller
./bin/syz-manager -config my-net.cfg      # then use the web UI on 127.0.0.1:56741
```

Manual QEMU (for running the C repro yourself, without syzkaller — note
`-kernel` boots your build directly, the disk only supplies userland):

```sh
qemu-system-x86_64 -enable-kvm -cpu host -smp 2 -m 2048 -nographic \
  -kernel ~/kernel-work/linux-stable/arch/x86/boot/bzImage \
  -drive file=~/kernel-work/syzkaller-image/trixie.img,format=raw,if=virtio \
  -append "root=/dev/vda console=ttyS0 net.ifnames=0" \
  -netdev user,id=n0,hostfwd=tcp::10022-:22 -device virtio-net-pci,netdev=n0
```

If the root device differs (`/dev/sda` vs `/dev/vda`), change the `-append`
accordingly. Then copy + run the repro:

```sh
scp -i ~/kernel-work/syzkaller-image/trixie.id_rsa -P 10022 -o StrictHostKeyChecking=no \
    ~/kernel-work/x25-bug/repro.c root@127.0.0.1:
ssh -i ~/kernel-work/syzkaller-image/trixie.id_rsa -p 10022 -o StrictHostKeyChecking=no \
    root@127.0.0.1 'gcc repro.c -o repro && timeout 120 ./repro; dmesg | tail -50'
```

(The C repro loops forever — always wrap it in `timeout`.)

**Pass/fail:** you should see
`BUG: sleeping function called from invalid context at net/core/sock.c:...`
and/or `inconsistent {SOFTIRQ-ON-W} -> {IN-SOFTIRQ-W} usage` with
`x25_kill_by_neigh` in the trace. No warning → your config is still missing
a symbol (check `CONFIG_X25`, `CONFIG_LAPBETHER`, `CONFIG_DEBUG_ATOMIC_SLEEP`)
or `lapb0` was not created (check `ip link` / `cat /proc/net/dev`).

### Step 4 (optional, zero-build) — see syzbot's own crash

Every crash row on the bug page ships assets. Quick look without compiling
your own kernel:

```sh
cd /tmp/opencode
curl -sLO https://storage.googleapis.com/syzbot-assets/ff1f279b8f9e/bzImage-50d05c7c.xz
curl -sLO https://storage.googleapis.com/syzbot-assets/7171282977df/disk-50d05c7c.raw.xz
xz -dk bzImage-50d05c7c.xz disk-50d05c7c.raw.xz
qemu-system-x86_64 -enable-kvm -cpu host -smp 2 -m 2048 -nographic \
  -kernel bzImage-50d05c7c -drive file=disk-50d05c7c.raw,format=raw,if=virtio \
  -append "root=/dev/vda console=ttyS0 net.ifnames=0"
# no ssh key is published for syzbot images: log in on the serial console
# (root, empty password) and run repro.c there.
```

### Step 5 — reproduce with syzkaller itself (optional)

`syz-repro` takes your **manager config + a syzkaller execution log** (the
log that contains the syz program), and re-runs it in fresh VMs:

```sh
cd ~/kernel-work/x25-bug
# the "[log]" link next to the syz repro on the bug page:
curl -sL "https://syzkaller.appspot.com/text?tag=ReproLog&x=12abb749580000" -o repro.log

cd ~/kernel-work/syzkaller
./bin/syz-repro -config=my-net.cfg ~/kernel-work/x25-bug/repro.log
#   -> repro.txt (syz program) and repro.c, if it reproduces
```

`my-net.cfg` already points its `kernel` at
`linux-stable/arch/x86/boot/bzImage`, so this exercises the kernel you just
built. Useful to confirm flakiness (this repro is timing-sensitive: LAPB T1
timeouts with no peer). For day-to-day iteration the C repro is simpler.

---

## 4. The loop you will run, repeatedly

```sh
cd ~/kernel-work/linux-stable
# ... edit net/x25/af_x25.c (or whichever file) ...
make -j"$(nproc)" bzImage
# boot the VM, run repro.c, check dmesg  ->  warning gone?
```

Patch workflow once it is verified:

```sh
git add net/x25/af_x25.c include/net/x25.h     # whatever you touched
git commit -s                                   # -s adds Signed-off-by (required)
#   subject: net/x25: fix sleeping function called from invalid context in x25_kill_by_neigh
#   body: root cause, the deadlock, the lifetime rules, how you tested
#   Reported-by: syzbot+9faa82ae2e94c5c7d2ef@syzkaller.appspotmail.com
#   Cc: stable@vger.kernel.org        (bug hits 5.4/5.15/6.1/6.6/6.12 too)

scripts/checkpatch.pl --strict -g HEAD          # fix every warning you reasonably can

git send-email -1 \
  --to=netdev@vger.kernel.org \
  --cc=linux-x25@vger.kernel.org \
  --cc="Martin Schiller <ms@dev.tdt.de>" \
  --cc="syzbot+9faa82ae2e94c5c7d2ef@syzkaller.appspotmail.com"
```

Then reply on the syzbot email thread with `#syz test: <tree> <commit>` so
syzbot applies your patch and runs the repro. Only claim `#syz fix:` after
syzbot confirms (or once the commit is merged upstream). Remember: `#syz`
commands are parsed from **email replies to the report**, not from the web UI.

### Checklist before you send

- [ ] reproduces on unpatched kernel (dmesg output saved)
- [ ] does **not** reproduce with the patch (same repro, same config)
- [ ] no new lockdep/KASAN/UBSAN warnings in the patched dmesg
- [ ] the neighbour/device teardown paths still behave
      (`ip link del lapb0` / `eth0` down / module unload if built as `=m`)
- [ ] `checkpatch.pl --strict` clean (no whitespace errors, ≤79 cols, tabs)
- [ ] commit message: root cause, why deferred, lifetime rules, testing
- [ ] `Reported-by:` syzbot tag present; `Cc: stable@vger.kernel.org`
- [ ] patch based on current upstream master, no unrelated changes
