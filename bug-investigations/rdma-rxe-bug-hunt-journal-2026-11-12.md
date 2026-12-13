# RXE bug hunt — execution journal, 2026-11-12

Goal: find real RDMA bugs without hardware. RXE lab + tracing first, Wi-Fi after.
Context: intern needs 2 solid patches by Dec 1; values learning over patch count.

## Environment (observed, not assumed)

- Host: WSL2 `6.6.87.2-microsoft-standard-WSL2`. No `rdma_rxe` module,
  no `/dev/kvm`, no tracefs access, `sudo` blocked (`no new privileges`).
  Verdict: host can only build + statically analyze. All runtime work must
  happen in the QEMU guest (root there).
- Tree: `7.4.0-rc2-gb3dfbde62cf1-dirty`, `arch/x86/boot/bzImage` fresh (Nov 11).
  `.config` has `RDMA_RXE=y`, `RDMA_SIW=y`, `MAC80211_HWSIM=y`, `KASAN=y`,
  `TRACING/FTRACE/FUNCTION_TRACER/FUNCTION_GRAPH_TRACER=y`, `LOCKDEP=y`,
  `UBSAN=y`, `KFENCE=y`. `KCSAN` not enabled.
- Boot images: `disk-8d3ae592.raw` (1G, MBR, root = sda1, in workspace),
  `../rootfs.cpio.gz` (busybox initrd, read-only-OK), `../syzkaller-image/trixie.img`
  (outside workspace: read OK, QEMU-RW denied by sandbox).
- QEMU snapshot mode unusable: overlay wants `/var/tmp` (blocked, ignores TMPDIR).
  Fix used: `cp disk-8d3ae592.raw /tmp/qemu-disk.raw`, boot the copy RW.
  Also: start QEMU with `tty=true` or the session cannot receive input.

Exact commands used so far:

```bash
make -j$(nproc) drivers/infiniband/sw/rxe/   # green, incremental
cp disk-8d3ae592.raw /tmp/qemu-disk.raw
qemu-system-x86_64 -m 2G -smp 2 -kernel arch/x86/boot/bzImage \
  -drive file=/tmp/qemu-disk.raw,format=raw \
  -append "root=/dev/sda1 console=ttyS0 nokaslr earlyprintk=serial,ttyS0,115200 panic=1 rw" \
  -net nic,model=virtio-net-pci -net user -display none -serial stdio -monitor none
# with tty=true for interaction; TCG (no KVM) so boot takes several minutes
```

Initrd boot reached ~143s kernel time with only ACPI `_PRT` noise: kernel boots.

## Static audit: RXE QP teardown chain (all read, line numbers for this tree)

Chain for the open syzbot `__rxe_cleanup` WARN (RDS `kworker` teardown,
see `doc-bug/rxe_cleanup_bug_outline.md`):

```
rds_conn_shutdown → rds_ib_conn_path_shutdown (net/rds/ib_cm.c:1076)
  → rdma_destroy_qp (cma.c, returns void, ignores driver ret)
  → ib_destroy_qp → ib_destroy_qp_user (core/verbs.c:2155)
      - returns -EBUSY if qp->usecnt; propagates driver ret otherwise
      - on success: restrack commit + kfree(qp)
  → rxe_destroy_qp (rxe_verbs.c:650) → rxe_cleanup(qp) → __rxe_cleanup (rxe_pool.c:177)
      - xa_erase, __rxe_put (own ref), 50s wait, WARN_ON(!ret) at :212,
        then pool->cleanup = rxe_qp_cleanup (rxe_qp.c:942)
```

Findings, with verdicts:

1. `rxe_destroy_qp` swallows `rxe_cleanup` errors (`return 0` at :665 even on
   `-ETIMEDOUT`). CLOSED as a bug: every RXE destroy verb does this
   (uc :238, pd :272, srq :529, cq :1214, mr :1422) and SIW matches
   (`siw_destroy_qp`, siw_verbs.c:605, unconditional `return 0` after an
   unbounded wait). Destroy-can't-fail is the subsystem convention; CMA
   ignores the return anyway. The WARN + force-free IS the handling; the
   disease is whatever holds the stuck reference.
2. `rxe_qp_cleanup` only calls `execute_in_process_context(rxe_qp_do_cleanup)`.
   NOT async in the destroy path: that API runs inline in process context,
   so `timer_delete_sync` (rxe_qp.c:891-892), task drain, and ref puts all
   complete before core `kfree(qp)`. No kfree-then-cleanup UAF on this path.
3. The `// TODO who protects from destroy_qp??` at rxe_comp.c:813 (`mod_timer`
   of `rnr_nak_timer` in the completer): safe on the NON-timeout path because
   every scheduled/running task holds a QP pool ref (`__reserve_if_idle`
   get at rxe_task.c:41, `do_task` put at :185), so cleanup cannot pass the
   ref-wait while a task could re-arm a timer; after kref hits 0, timer
   handlers' `rxe_get` (get_unless_zero) fails and tasks can't be (re)scheduled.
   The TODO's race becomes REAL only on the timeout/force-free path — same
   root cause as finding 1's WARN. One disease, three symptoms.
4. QP ref-site enumeration (all gets pair with puts on inspected legs):
   - `rxe_recv.c:153` lookup → err2 put (:177) or pkt ownership → consume puts
     (`rxe_comp.c:553,615`; `rxe_rcv_pkt` → queue → task refs cover it).
   - `rxe_mcast.c:355` attach-get ↔ `__rxe_cleanup_mca` put (:424).
   - `rxe_mw.c:163` type-2 bind-get ↔ invalidate (:250) / free (:338) puts.
   - `rxe_req.c:105` timer-handler get ↔ :115 put; `rxe_comp.c:122` completer
     get ↔ :130 put.
   - No orphan leg found yet. The syzbot stuck ref is therefore NOT an obvious
     missing-put on these paths; next suspects: RDS-side ordering (Zhu's theory —
     audit `rds_ib_conn_path_shutdown` vs `i_fastreg_*`/send/recv quiesce) or a
     task-liveness stall (scheduled work that never completes its put).
5. `rxe_flush_qps` on NETDEV_GOING_DOWN/UNREGISTER (rxe_net.c:751) is upstream
   (`19881618ffa45`, Jul 2026), get/put-balanced, and covered by
   `tools/testing/selftests/rdma/rxe_test_NETDEV_UNREGISTER.sh`. Not a target.

## Runtime plan (in progress)

- Guest (Debian disk, KASAN kernel, root) is booting. Next: login, verify
  `rdma` tool present, build the two-netns RXE lab, run
  `rxe_test_NETDEV_UNREGISTER.sh` + `rxe_rping_between_netns.sh` if userspace
  allows, then trace (`tracefs`, function_graph on `rxe_post_send`, workqueue
  events) across a veth-down-during-traffic teardown.
- Stretch: hand-written RDS-over-RXE connect/shutdown churner aimed at the
  syzbot WARN shape (time-boxed; no repro exists upstream).

## Interview lens

- `kref` + `complete()`: last-put runs release → completion wakes waiter.
  `get_unless_zero` forbids resurrection after 0 — the whole RXE teardown
  safety argument rests on this.
- `execute_in_process_context`: runs inline in process context, defers via
  workqueue only from atomic context. Misreading it as "always async"
  invents a UAF that isn't there — read the API before the theory.
- Destroy verbs returning 0 unconditionally is convention (SIW too), not
  sloppiness: once teardown starts it must finish; errors become WARNs.
- A TODO in code (`rxe_comp.c:813`) is a hypothesis, not a bug: verify by
  tracing ref ownership across the race window before claiming anything.
