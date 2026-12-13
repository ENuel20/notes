# Bug outline: WARNING in __rxe_cleanup (syzbot, no repro yet)

- Syzbot: `https://syzkaller.appspot.com/bug?extid=fef38133c495aeb48297`
- Report thread: lore `6adb54ac.d1cee5ca.8df35.0007.GAE@google.com`
- Status (as of 2026-11-10/11): OPEN, prio:high, subsystem `rdma`.
  Reported 2026/10/23 with **no reproducer** ("Unfortunately, I don't have
  any reproducer for this issue yet"). 3 crashes: Oct 19 (7.3 `c03c1a14`),
  Oct 26 (`6b4b543f`), Nov 9 (`7475ea8b` = 7.4-rc2 — our tree's era, so
  line numbers match closely). Last crash ~14 h before the Nov-10 check.
- Bisection: none (no cause/fix rows). AI jobs: 3 — 2× `repro-c` FAILED,
  1× security assessment. Discussions: exactly 1 thread (report + 1 human
  reply). No patches, no patch-testing. Downloadable assets exist per
  crash (disk image, vmlinux, bzImage, console log, kernel config).

## Crash anatomy (from the report + lore thread)

Context: `kworker` on `krds_cp_wq` (`rds_shutdown_worker`) — async RDS
connection teardown, NOT direct syscall context:

```text
rds_conn_shutdown (net/rds/connection.c:440)
rds_ib_conn_path_shutdown (net/rds/ib_cm.c:1113)
rdma_destroy_qp (drivers/infiniband/core/cma.c:1170)
ib_destroy_qp / ib_destroy_qp_user (core/verbs.c:2182)
rxe_destroy_qp (drivers/infiniband/sw/rxe/rxe_verbs.c:661)
__rxe_cleanup+0x311 — RIP at drivers/infiniband/sw/rxe/rxe_pool.c:212
```

The firing WARN (corrected — an earlier shorthand blamed the `xa_erase`
WARN at :191; the RIP line and Zhu's quote prove it is this one):

```c
/* rxe_pool.c:203-214, __rxe_cleanup(..., sleepable=true) */
if (!completion_done(&elem->complete)) {
    ret = wait_for_completion_timeout(&elem->complete,
            msecs_to_jiffies(50000));
    /* Shouldn't happen. There are still references ... */
    if (WARN_ON(!ret))
        err = -ETIMEDOUT;
}
```

Meaning: during QP destroy, RXE dropped its own ref (`__rxe_put` → last
`kref_put` runs `rxe_elem_release` → `complete()`), then waited 50 s for
*all other* holders to drop theirs. Someone never did → timeout → WARN →
cleanup proceeds anyway (`pool->cleanup`, `num_elem--`), i.e. RXE
force-frees a QP that is still referenced — the WARN is the symptom, the
leaked/stuck reference (and downstream use-after-free risk) is the disease.

Side observation: the first crash log shows a SOFTLOCKUP taint (`G L`).
A 50 s *sleeping* wait cannot softlock a CPU, so this is either fallout
from another path (note the non-sleepable AH branch busy-`mdelay`s at
:223-225) or an unrelated co-crash in the same VM. Open question, not a
conclusion.

## State of play

- Zhu Yanjun (RXE contributor, Oct 24, the only human reply): the stuck
  reference is on the **RDS side** — `net/rds` fails to drop all held QP
  references before `rdma_destroy_qp()` during `rds_shutdown_worker`
  teardown; "needs to be addressed on the RDS layer." Analysis only —
  unproven, no repro, no patch, no follow-up since.
- Nobody is working on it visibly. The field is open but repro-less.

## Open questions (this is where the work starts)

1. Is Zhu's RDS theory right? Which exact reference is held, by which
   object, on which path? Needs code audit of `rds_ib_conn_path_shutdown`
   vs QP lifetime (who `rdma_create_qp`/`ib_get`s without matching put on
   the teardown path, incl. error/race legs).
2. Can we build a hand-written reproducer? Ingredients: RXE over veth
   (2 netns lab), RDS sockets (`AF_RDS`) running traffic, repeated
   connect/shutdown cycles to hit `rds_shutdown_worker` teardown. No
   guarantee of hitting the 50 s race quickly — time-box this.
3. Does the bug reproduce without RDS (pure verbs: create/destroy QP races,
   destroy-during-teardown)? If yes, the repro gets far simpler and the
   defect is in RXE/core, contra Zhu.
4. What is the SOFTLOCKUP taint about? Read the full console log asset.

## Fit / risks for the Dec 1 window

- Fit: perfect topic-wise (RXE + QP lifetime + refcounting + workqueue
  teardown + RDMA/core interaction) and prio:high with fresh crashes.
- Risk: no reproducer is the whole game — everything before a repro is
  code audit. Mitigation: time-box repro attempts; the audit itself is
  deep, defensible learning either way.
- Review surface if fixed: `linux-rdma` (+ `netdev` if RDS-side), Reported-by
  tag closes the syzbot loop the same way as bug 1.

## Status

Outline only — awaiting user's direction on next step.
