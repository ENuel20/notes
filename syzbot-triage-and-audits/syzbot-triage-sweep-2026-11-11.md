# Syzbot triage sweep, round 2 — 2026-11-11

Scope: rescan net (94 open), wireless (24), rdma (10) + new char-driver
area: serial (26), input (33), i2c (8), usb-storage (5), media (65),
usb (157). Same filters as round 1 (Ep 1 file) + the new Breno rule:
lore-search the symptom string for parallel threads before finalizing.

## Net / wireless / RDMA rescan: still dry

No new CLEAN + C-repro in acceptable classes. Everything with a C
reproducer is PATCH-claimed or heavily discussed (unchanged from
2026-11-10). Notable deltas: `rxrpc_send_ACK` gained a PATCH 7h before
the scan (claim rate still brutal); `stack_depot_save_flags` (our bug)
still shows CLEAN — Breno's fix not yet attributed.

## Char-driver scan results

Filter output (classes WARNING/UBSAN/KMSAN/KASAN/GPF/BUG, hangs and
deadlocks excluded) left exactly two CLEAN + C-repro candidates in
~300 rows. Everything else is PATCH-claimed or repro-less.

### 1. TOP PICK: KASAN UAF Read in media_request_release (media)

- Syzbot: `https://syzkaller.appspot.com/bug?extid=3910ee87c4ba0a51e3f9`
- C reproducer (2026/08/18), first crash 105d, last 64d, prio:normal.
- Crash: UAF read at `drivers/media/mc/mc-request.c:74` in
  `media_request_release`, via `kref_put → media_request_put →
  media_request_close → close()`. Trigger device is **vivid** (virtual
  video driver — fully software-reproducible, no hardware).
- Contention: NONE human. One lore reply: Hillf Danton's Aug-20 `#syz
  test` with a workaround syzbot tested OK (no repro trigger). The patch:
  ```c
  while (atomic_read(&mdev->num_requests))
      schedule_timeout_idle(HZ/20);
  ```
  appended at the END of `media_device_cleanup()`, AFTER both
  `mutex_destroy()` calls. Unshippable, four independent reasons: (1) it
  can sleep forever in a cleanup path if any request is pinned — hangs
  driver unload with no timeout; (2) the wait runs after the mutexes are
  destroyed, so any concurrent request op touching `req_queue_mutex`
  hits use-after-destroy — backwards even as a wait; (3) it narrows the
  race instead of fixing the lifetime error, so syzbot's OK proves
  nothing about correctness; (4) bare atomic polling with no
  happens-before edge. What it DOES prove (valuable): the trigger shape
  is requests alive across device cleanup — close() on a request FD
  races vivid unregister. One AI patch RFC in moderation (Aug 18,
  stale). Real-fix hypotheses (verify by reading): tie request lifetime
  to the device via the existing devnode refcounting, or revoke/drain
  requests at unregister with proper synchronization — same class as
  the RXE teardown problem, smaller blast radius.
- Lore symptom search: clean — only the report thread, Hillf's test,
  the AI RFC, and one possibly-related Farhad Alemi report
  (`v4l2_ctrl_request_unbind` UAF, worth reading during root-cause).
- Caveats: 64d since last crash → HEAD-repro verification is step 1;
  media maintainers review carefully (good learning, higher bar).

### 2. BACKUP: WARNING in cm109_input_open/usb_submit_urb (input)

- Syzbot: `https://syzkaller.appspot.com/bug?extid=ac0f9c4cc1e034160492`
- C reproducer but from 2024/03; last crash 84d; prio:high. Zero human
  discussion (27 threads are all monthly bot reports). One stale AI
  patch (May 2026). Crash: `cm109_usb_probe → input_register_device →
  kbd_connect → input_open_device → cm109_input_open → usb_submit_urb`
  WARNING. Needs USB device emulation env (heavier than vivid).
- Risk: repro bit-rot after 2.5 years. Verify-on-HEAD decides in hours.

### Investigated and DROPPED

- **GPF in dummy_set_selfpowered (usb)**: looked ideal (CLEAN, C repro,
  software-only) but is already FIXED: `bdf12cde30830` ("prevent unbind
  via sysfs", Nogikh) merged to torvalds master 2026-10-24 via
  `usb-7.4-rc1`; no crash rows after Aug 27; Nov 9–10 retests on current
  linux-next ran clean. Bug page just hasn't closed yet (attribution
  lag). Lesson reinforced: check crash-table recency AND fix-landing
  dates, not just the open/closed flag. Bonus context found on lore: a
  human-confirmed same-crash thread (Xianying Wang, Aug 31) with Greg KH
  ("patches welcome") and Alan Stern pointing at the Nogikh patch.
- **WARNING in wdm_rxwork (usb)**: 2024-era repro, 3 stale AI patches,
  prio:low, 80d stale, flaky bisection. Too many yellow flags.
- **rxrpc_destroy_all_connections**: 6 human replies — contended.
- **KMSAN eth_type_trans**: stale AI patches + KMSAN toolchain burden.

### Reserve (syz-only repro, needs syz-execprog build)

- `ndisc_alloc_skb` paging BUG (net): no discussion, crashed 2d ago.
  Fresh but requires building/running the syzkaller runtime (no
  syz-execprog in `~/kernel-work/syzkaller/bin` yet).

## Recommendation

Start the media_request_release UAF as the deterministic patch track
(step 1: C repro on current HEAD in QEMU+vivid). Keep RXE
`__rxe_cleanup` as the interest-aligned parallel stretch. cm109 stays
second backup. Net/wifi/rdma remain dry — re-scan only if both tracks
stall.
