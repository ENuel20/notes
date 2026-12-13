# LKMP Mentorship — Final Report

**Mentee:** Omokefe Emmanuel Onanaroghene <emmaonana18@gmail.com>
**Track:** Bug fixing (syzbot triage, kselftest, documentation, drivers)
**Period:** September – December 2026

**Result: 8 patches accepted upstream (minimum bar: 5).** All 8 are substantive
fixes in documentation, drivers, and kselftest — no spelling or formatting
patches are claimed.

---

## 1. Accepted patches (8)

Evidence command (run in `linux-stable` with `drm` and `net-next` remotes):

```bash
git log --pretty=format:'%H %ad %s' --date=short --author="emmaonana18@gmail.com" drm/drm-next net-next/main
```

### 1a. Documentation / kernel-doc / drivers — 3 patches

| # | Commit | Date | Subject | Applied by / review |
|---|--------|------|---------|---------------------|
| 1 | `5119c2114595` | 2026-09-15 | drm/amd/display: fix kernel-doc warnings for amdgpu_display_manager | Applied by Alex Deucher |
| 2 | `2d72a4c09867` | 2026-09-26 | docs: kdoc: parse context_lock_struct() as struct declaration | Reviewed-by Aleksandr Loktionov, Tested-by Randy Dunlap, applied by Jonathan Corbet |
| 3 | `d81650e6ca407` | 2026-10-19 | drm/amd/display: remove unused cgs register accessor typedefs | Reviewed-by Christian König, Tested-by Arnaud Bonnet, applied by Alex Deucher ([lore](https://lore.kernel.org/all/981f01e1-0c3b-4854-9d72-8bf22af9fc64@amd.com/)) |

What they do:

1. Fixed kernel-doc warnings in the AMD display manager so `scripts/kernel-doc -Wall` is clean on the file (documentation fix).
2. Taught the kernel-doc parser to recognise `context_lock_struct()` wrappers as struct declarations, fixing missing/wrong documentation output (tool fix in `tools/lib/python/kdoc/` plus a regression test).
3. Removed dead `typedef`s for CGS register accessors in amdgpu display code (driver cleanup; confirmed unused by full-tree search, reviewed by the AMD maintainer).

### 1b. kselftest — 5 patches (all in net-next `main`)

| # | Commit | Date | Subject | Applied by / review |
|---|--------|------|---------|---------------------|
| 4 | `3873583557dc8` | 2026-11-15 | selftests: net: arp_ndisc_evict_nocarrier: propagate the last test failure | Reviewed-by Hangbin Liu, applied by Jakub Kicinski |
| 5 | `9a3d44e379b60` | 2026-11-20 | selftests: net: reuseport_addr_any: report epoll_wait timeouts honestly | Reviewed-by Hangbin Liu, applied by Willem de Bruijn |
| 6 | `020b1fd8f186b` | 2026-11-24 | selftests: net: sk_connect_zero_addr: fix mislabeled connect diagnostic | Applied by Paolo Abeni |
| 7 | `8c7c33b40c103` | 2026-12-01 | selftests: net: veth: derive invalid-tx test value from kernel max | Reviewed-by Tianyi Gao + Hangbin Liu, Tested-by Tianyi Gao, applied by Willem de Bruijn |
| 8 | `912e6e578d919` | 2026-12-01 | selftests: net: veth: propagate check failures to exit status | Reported/Tested/Reviewed-by Tianyi Gao, Reviewed-by Hangbin Liu, applied by Willem de Bruijn |

What they do:

4. `run_arp_evict_nocarrier_disabled_all()` printed `failed` but never set `ret`, so the suite exited 0 on failure. The 2023 bulk fix had wired the other five test functions and missed this one (its v6 twin already had `ret=1`). One-line completion of that fix.
5. `receive_once()` ignored the `epoll_wait(..., 3ms)` timeout return, then called `recv()` on an uninitialised stack fd (observed: misleading `ENOTSOCK` "failed to recv"; could hang or misattribute). Now reports the timeout honestly; the bounded-wait intent is preserved.
6. The `connect()` failure branch reported `"bind fd2"` (copy-pasted label). One-word fix so the diagnostic names the failing call. Functional diagnostic fix, verified with a 4-binary guest matrix (stock/debug × fixed/unfixed).
7. The "invalid channels" test derived its out-of-range TX value from `nproc`, but the kernel enforces `max_tx = num_possible_cpus()` — under `taskset`/confinement the "invalid" value is valid and the test false-fails. Now derives `max+1` from the kernel's own `ethtool -l` "Pre-set maximums". Found via Sashiko-bot review of my own series; reproduced with `taskset -c 0` in a QEMU guest and independently by Tianyi Gao on arm64.
8. `chk_channels()` plus three "bad setting" checks printed `fail` yet exited 0 (8 bare call sites, `exit $ret`). One-line-per-site propagation following the file's own convention. Validated end-to-end in a QEMU guest: healthy suite 53+3 oks/exit 0, corrupted expectation → fixed exits 1 / unfixed exits 0 (mutation proof the green run is not vacuous).

Note: one further commit under my authorship (`d037e9c1b40c`, 9p kernel-doc)
appears in these trees; I am **not** claiming it — the 8 above stand on their own.

---

## 2. Submitted, awaiting review (1)

* **`docs: kdoc: fix struct_group_tagged() parsing regression` (v3)** —
  sent 2026-11-29, [lore](https://lore.kernel.org/all/20261129114700.12614-1-emmaonana18@gmail.com/).
  Fixes the `struct_group_tagged()` parsing regression from `2f07ddbd5793`
  (named-struct transform + excess-member fallback + regression test).
  Pure rebase of the reviewed v2 onto 7.4-rc4 (added/removed lines proven
  byte-identical by sorted-diff); carries `Tested-by: TAKANO Mitsuhiro`,
  who independently verified 4 headers warning-free and the unit suite
  122 → 123 with no new failures. Awaiting maintainer review.

## 3. Prepared and verified, ready to submit (6)

Each is committed locally on its own clean branch with a `[PATCH net-next]`
file generated, `checkpatch --strict` clean, and proof on record. They were
deliberately staggered behind the veth series (per the netdev 24h-respin and
one-thread-per-fix rules) and had not been mailed at report time:

| Local commit | File | Fix |
|---|---|---|
| `9848ec40853ee` | `net/socket.c` | Success-branch prints the inverted message and formats stale `errno`; now mirrors the sibling branch (`-s->expect`, "expected err … got success"). 4-way guest proof. |
| `dcfe011fd4b39` | `drivers/net/hds.py` | 4 XDP tests call `rings_set()` unguarded → ERROR instead of SKIP on unsupported hardware; wrapped in the siblings' try/except. 8/8 stub-harness skips. |
| `59ad3de162a1a` | `drivers/net/netpoll_basic.py` | Missing bpftrace decided by a dead race (20/20 FAIL) → sync `shutil.which` gate (20/20 SKIP); uncaught pre-runner skip → TAP skip-all + exit 4. |
| `77d0c22567442` | `drivers/net/stats.py` | Infinite `cat /proc/net/dev` loops with piped-but-never-read stdout stall on full pipes (proven: `wchan=pipe_write`, ~0 CPU) → opt-in `quiet` (DEVNULL) for unconsumed loops only. |
| `f39ee8d0e9477` | `drivers/net/lib/py/env.py` | `nk_forward` bss map written prefix+ifindex vs the BPF-declared ifindex+prefix layout (proven via `clang --target=bpf` + readelf: ifindex@0, prefix@4), plus LE-forced vs native order. 2-line fix, byte-level proof both directions. |
| `9678e8fdd9705` | `drivers/net/xdp.py` | `_validate_res()` prints mid-run adjustment failures but never raises (tests pass despite failures) and misnames the previous combo (transposed loop order) → raise `KsftFailEx`, per the function's own docstring. 4-case proof. |

---

## 4. Syzbot bugs investigated

### 4a. Patch written and syzbot-tested, not yet submitted

* **`INFO: task hung in genl_rcv_msg`** —
  [bug](https://syzkaller.appspot.com/bug?extid=2ad5f42cd6ca88f0107c) (181+ crashes).
  Root cause: AB-BA deadlock — `wiphy_register`/`reg_todo` hold `rtnl_mutex`
  (+ `genl_mutex`) and take each radio's `wiphy.mtx` in
  `reg_process_self_managed_hints()`, while a `wiphy_work` worker holds
  `wiphy.mtx` and wants RTNL; the stuck `genl_mutex` then hangs every later
  netlink message in `genl_rcv_msg`. Prior commit `f4e72e375807` only moved
  the collision. My patch (`wifi: cfg80211: defer self-managed regulatory
  processing to per-wiphy work`, 4 files, +39/−9) queues per-wiphy work
  instead of locking every radio under RTNL, gates channel enforcement on
  actual updates, and cancels pending work at deregistration.
  `#syz test` on upstream master: **original deadlock gone** (`genl_rcv_msg`
  never hung, zero lockdep splats); the run instead surfaced an unrelated
  bridge-packet-storm load hang. Refined after the test (restored
  `is_wiphy_all_set_reg_flag`, conditional `reg_check_channels`, deregister
  cancel, exact `Fixes:` title) and verified 60s hang-free in QEMU/KVM.
  Status: held for final review before upstream submission — a locking fix
  in `net/wireless` with cross-subsystem blast radius, so I chose not to
  rush it inside the patch-count window.

### 4b. Patch written and verified, superseded before send (do-not-send)

* **`WARNING in stack_depot_save_flags`** —
  [bug](https://syzkaller.appspot.com/bug?extid=1827030ed7bc886dd0a5).
  Full workflow completed: fetched the 145-line C reproducer, proved from
  code that generic-KASAN depot entries are permanent (`REFCOUNT_SATURATED`,
  no `STACK_DEPOT_FLAG_GET`) so a privileged BPF-JIT unique-stack flood
  exhausts the bounded pools by design, reproduced the exact WARNING at
  `lib/stackdepot.c:302` in QEMU (TCG), implemented `WARN_ONCE` →
  `pr_warn_once`, and re-verified (exhaustion reached, notice present, zero
  splats). Before sending, a lore search found Breno Leitao had posted the
  **identical one-line fix** a week earlier (already queued by akpm in
  mm-nonmm-unstable). My commit stays local-only. Lesson adopted as a
  standing rule: lore-search the exact warning string before finalising any
  pick — the syzbot page alone does not show parallel threads. (The mailed
  `#syz test` also never ran: email testing was disabled program-wide per
  [syzkaller#8122](https://github.com/google/syzkaller/issues/8122).)

### 4c. Analysed deeply, no patch produced — with reasons

* **KASAN UAF in `media_request_release`** —
  [bug](https://syzkaller.appspot.com/bug?extid=3910ee87c4ba0a51e3f9).
  Root cause nailed statically: `media_request_alloc()` stores a raw
  `req->mdev` with no reference, vivid embeds `mdev` in its device struct,
  sysfs unbind frees it, and a later `close(req_fd)` touches freed memory
  — request lifetime is tied to device lifetime in neither direction.
  Fix design completed (unregister-time revoke with a tracked request list
  favoured over drain-wait and over embedding a kref in `media_device`).
  No patch because the verification environment never converged in the
  window: the KASAN+vivid build sat in a 3+ hour single-threaded link while
  the build box rebooted ~daily, killing every build; the replan (lean
  config + syzbot-config slimdown) was still in flight when the deadline
  track (kselftest, verifiable on the already-built lean kernel) took
  priority. Design + repro + harness are journaled and resumable.
* **WARNING in `__rxe_cleanup`** (RDMA/RXE) —
  [bug](https://syzkaller.appspot.com/bug?extid=fef38133c495aeb48297).
  Fully audited the QP teardown chain (`rds_conn_shutdown` → `rdma_destroy_qp`
  → `rxe_destroy_qp` → 50s ref-wait → WARN → force-free), enumerated every
  QP ref site (all paired on inspected legs), and closed three false leads
  with convention/API evidence (destroy-verbs return 0 by subsystem
  convention incl. SIW; `execute_in_process_context` runs inline in process
  context; the `rxe_comp.c` TODO race is real only on the timeout path).
  No patch because **no reproducer exists** (syzbot minimisation failed
  twice; Zhu Yanjun's RDS-side theory is unproven analysis, not a fix) and
  the hand-written RDS-over-RXE churner was time-boxed out. Stretch goal by
  design; the audit stands as evidence either way.

### 4d. Reviewed but decided not to attempt

Triage method: filter pipeline — bug class (WARNING/UBSAN/KMSAN preferred;
hangs/stalls/deadlocks rejected for the window) → C reproducer required →
contention check (PATCH marker, human threads, lore search) → freshness
(`last crash`, not report date) → subsystem fit. Every row below was opened
on syzkaller + lore.

* **Bridge (5 open, exhausted):** `br_del_frame` GPF (PATCH-claimed);
  `skb_clone` UAF (PATCH + no repro); `br_handle_frame` RCU stall and
  `br_ioctl_stub` hang (wrong class); **`nf_ct_bridge_post` WARNING**
  ([bug](https://syzkaller.appspot.com/bug?extid=a8ba738fe2db6b4bb27f),
  former #1 pick — I had root-caused it to VLAN-tagged `skb->protocol`
  hitting the `WARN_ON_ONCE(1)` default in `nf_ct_bridge_refrag`, but a
  patch landed ~10h before triage; correctly abandoned).
* **Wireless (24 open):** all C-repro WARNINGs PATCH-claimed
  (`rfkill_dev_uevent`, `ieee80211_queue_skb`, `carl9170_tx_process_status`,
  `mac80211_hwsim_sta_rc_update`); rest hangs/stalls except three repro-less
  rows (`cfg80211_cac_event`, `hwsim_write_tsf`, `hwsim_tx_frame_no_nl`).
* **RDMA (10 open):** `radix_tree_insert` memleak (PATCH 11h old),
  `rdma_resolve_addr` (PATCH 6d), `rxe_pool_cleanup` (PATCH 14d — would have
  been ideal), `debug_mutex_unlock` UAF (PATCH), `rds_trans_get_preferred`
  deadlock + 2 hangs (wrong class), `rdma_restrack_clean` + `mmiocpy`
  (no repro).
* **Net:** `rxrpc_destroy_all_connections` (6 human replies — contended);
  `rxrpc_send_ACK` (gained a PATCH mid-sweep);
  **`llc_conn_state_process` UBSAN**
  ([bug](https://syzkaller.appspot.com/bug?extid=628f93722c08dc5aabe0),
  root-caused: 1-indexed state `0` passes the `> NBR` check, `state-1 = -1`
  indexes `int[12][5]` — Kees Cook posted a series; taken);
  **`eth_type_trans` KMSAN**
  ([bug](https://syzkaller.appspot.com/bug?extid=0901d0cc75c3d716a3a3),
  short BPF-redirected skbs reach `eth_skb_pull_mac` unchecked — stale AI
  patches + KMSAN toolchain burden + 146d-old crash; demoted to fallback).
* **Char drivers (~300 rows scanned):** `cm109_input_open` WARNING
  ([bug](https://syzkaller.appspot.com/bug?extid=ac0f9c4cc1e034160492),
  kept as backup — 2.5-year-old repro, USB-emulation env, bit-rot risk);
  `wdm_rxwork` (stale, flaky bisection); `dummy_set_selfpowered` GPF
  (already FIXED by `bdf12cde30830`, page not yet closed — taught me to
  check crash-table recency and fix-landing dates, not the open flag);
  `ndisc_alloc_skb` (reserve — syz-only repro, no `syz-execprog` locally).

---

## 5. How I analysed bugs, and what I learned (tools included)

**Analysis method.** (1) Read the exact code first — every claim grounded in
tool output, never familiarity; re-read before finalising. (2) Prove the
mechanism from code (call chains cited per line), then confirm by execution.
(3) Verify with harnesses that test shipped bytes, not rewrites
(`sed`-extracted shell functions with stubbed `ip`/`ethtool`; C table-row
injection; Python stub objects) — always failing-first on HEAD bytes, both
directions, plus mutation runs (corrupt one expectation: fixed→red,
unfixed→green) so no green run is vacuous. (4) Check parallel work twice:
syzbot Discussions *and* a lore symptom search at pick time and again at
send time (the Breno rule — learned the hard way). (5) Shallow-clone
discipline for `Fixes:` archaeology: boundary commits have no parents, so
`-S`/`-G`/`blame` near the graft lie by omission; verify origins with direct
`git show` on full hashes plus parent-existence checks (one wrong `Fixes:`
tag, caught by Sashiko-bot + Tianyi Gao, cost a version bump and became a
standing rule).

**Tools used.** QEMU (TCG — no KVM in sandbox) with hand-built initramfs
verdict-inits (boot → run → poweroff, fully unattended); KASAN + lean
`x86_64_defconfig` kernels (`git archive` beat wedged `git clone` for clean
trees); syzbot dashboard + C reproducers; `lore.kernel.org` and lore reply
etiquette; `git send-email`, `get_maintainer.pl`, `checkpatch.pl --strict`,
`shellcheck`, `py_compile`; `clang --target=bpf` + `readelf` for BPF layout
proof; `taskset` confinement for nproc-vs-possible repros; `send-check.sh`,
my own packaging gate script (subjects, numbering, placeholders, apply
tripwire) born from two self-inflicted packaging bugs.

**Self-learning summary.** I arrived able to read C and left able to run the
full upstream loop: triage → root-cause → harness-proof → guest verification
→ submission → review iteration. Reviewers taught me the most: Tianyi Gao
(three more swallows in my file, series-prefix discipline, prefix-correctness
at every commit), Hangbin Liu (squash the split, stray-byte forensics),
Jakub Kicinski (selftests → net-next, no `Fixes:` for test-only fixes —
stable churn has real cost), Sashiko-bot (a genuine false-failure my own
honesty exposed), and Breno Leitao via convergence (same fix, stronger
argument: audit what the *reporting path* costs under held locks). My
episodic journals under `doc-bug/` record every step, command, tradeoff, and
interview-lens note so each patch can be recreated and defended.

## 6. Mentorship experience

The mentorship turned kernel contribution from intimidating to mechanical-in-
a-good-way: pick a defect *class* with a greppable signature, enumerate
candidates, disposition each in under a minute against the exit path, and
prove the survivors dynamically. Early work (kernel-doc, kdoc parser, AMD
display) taught submission mechanics; the syzbot track taught triage
discipline and graceful abandonment (claimed/already-fixed/superseded bugs
are found, not failures); the kselftest hunt — 12 finds, one bug class at a
time — taught that test code deserves production rigor ("exit status is the
test's real contract"). Review feedback was consistently fast, specific, and
kind; every round made the next patch better. I am grateful to my mentors and
to every reviewer who spent time on a newcomer's series — and the six queued
kselftest fixes plus the Wi-Fi deadlock patch give me a running start on
what comes next.
