# Net Subsystem Broad Audit — 2026-10-03

> Request: "look for bug in the networking subsystem" -> scoped to "Audit net/ broadly".
> Tree: `/home/user_nuel21/kernel-work/linux-stable`, branch `check-mainline-latest`, HEAD `ce1e0223d8ad`.
> Log purpose (per user): record every finding + process + commands + assumptions.

## 1. Process / steps taken

1. Checked workspace layout: `read net/`, `git status --short --branch`, `git log --oneline -15`, `git diff --stat`.
2. Listed net subdirs; checked `git log --oneline -30 -- net/`, `git branch -vv`, `ls syz-tmp/`, `syzbot.config`.
3. Found prior context in `doc-bugs/`:
   - `GENL-RCV-MSG-HUNG-BUG.md` (fixed by `f4e72e375807`)
   - `SYZBOT-X25-GUIDE.md` (open bug `syzbot+9faa82ae2e94c5c7d2ef`, `x25_kill_by_neigh` sleep-in-softirq)
   - `REPRODUCE.md` (kdoc fixes, unrelated).
4. Read buggy code directly: `net/x25/af_x25.c:1767-1790`, `net/x25/x25_dev.c:1-194`, `net/x25/x25_link.c:240-339`.
5. Asked user scope via question tool; answer: "Audit net/ broadly".
6. Launched 3 parallel explore subagents (research-only, no edits):
   - A: sleep-in-atomic (`lock_sock`/`mutex`/`rtnl_lock` from softirq)
   - B: UAF/RCU/list (`sock_hold`, `dev_hold`, `goto again`, timer refs)
   - C: lock-order deadlocks (`genl_mutex` vs `rtnl` vs `wiphy.mtx`, RTNL across loops)
7. Consolidated ranked findings below + wrote `.superstack/learnings.md`.

## 2. Exact commands used

```bash
git status --short --branch; git log --oneline -15; git diff --stat HEAD | head -n 100
git log --oneline -30 -- net/
git branch -vv | head -n 20
ls syz-tmp/; cat syzbot.config | head -n 30
ls -la syz-tmp/; ls -lh *.log *.mbx | head -n 20; ls -R doc-bugs/ | head -n 50
date -u +%Y-%m-%dT%H:%M:%SZ; git rev-parse --short HEAD
git log --oneline -5 -- net/x25/ net/wireless/ net/netlink/ | head -n 20
mkdir -p .superstack
# reads (via Read tool, not bash):
# doc-bugs/GENL-RCV-MSG-HUNG-BUG.md, SYZBOT-X25-GUIDE.md, REPRODUCE.md
# net/x25/af_x25.c:1750+, net/x25/x25_dev.c, net/x25/x25_link.c:240-339
```

Subagent prompts are quoted verbatim in §1 step 6; all were `subagent_type=explore`, research-only.

## 3. Assumptions / caveats

- No build/boot/repro run in this pass; all findings are static + call-chain reasoning, not dynamically confirmed.
- `net/ax25`, `net/rose`, `net/caif` absent in this tree (removed upstream); only `net/lapb`, `net/atm`, `net/nfc`, `net/x25`, `drivers/net/wan/lapbether.c` audited for legacy paths.
- Correctness baseline: `net/x25/x25_dev.c:53-61` (`bh_lock_sock` + `sock_owned_by_user` + `sk_add_backlog`) is the canonical softirq-safe pattern; `f4e72e375807` is taken as correct fix for `reg_check_chans_work` only.
- Lock-order analysis assumes documented order RTNL outer -> `wiphy.mtx` inner; liveness (hold-time), not ordering inversion, is the genl-hang mechanism.
- Confidence scores are reviewer judgment, not syzbot reproduction.
- Related stable history referenced: `5499e0602d2f` (x25_kill_by_neigh UAF), `2195424c3da2` (x25 timer UAF), `61cb282fe97b`, `72f9dd522f8d`, `a3fdd924d88c` as sibling patterns.

## 4. Findings (ranked, evidence-backed)

### P0 — CONFIRMED OPEN: `x25_kill_by_neigh` sleeping lock in softirq
- **File:** `net/x25/af_x25.c:1767-1790`, esp. `:1778 lock_sock(s)`.
- **Chains:**
  - `x25_lapb_receive_frame (net/x25/x25_dev.c:94, .func via dev_add_pack @1804)` -> `case X25_IFACE_DISCONNECT (:137-138)` -> `x25_link_terminated (net/x25/x25_link.c:250)` -> `x25_kill_by_neigh`
  - `x25_receive_data (:26)` lci==0 -> `x25_link_control (net/x25/x25_link.c:64)` RESTART paths -> `x25_kill_by_neigh`
- **Why bug:** `lock_sock` may sleep (mutex); called in `net_rx_action`/NAPI softirq with `local_bh, rcu_read_lock, sk_lock-AF_X25` held (syzbot `9faa82ae2e94c5c7d2ef`). Companion lockdeps `628a7c9a2093bde0446b`, `15cbd86f569e8b084383` prove deadlock.
- **Fix direction:** workqueue deferral (keep `x25_clear_forward_by_dev`, queue socket walk); must handle `nb->dev` lifetime (`x25_link_device_down` removes + `dev_put` without cancel), `cancel_work_sync`, module-unload order. `bh_lock_sock` alone insufficient (no skb to backlog). See `SYZBOT-X25-GUIDE.md §1`, syzbot AI patch `ci.syzbot.org/patches/fc964267-4350-4640-ae94-3bf9e148bd3a`.
- **Status:** open, prio:low, still crashing linux-next 2026-09-28.

### P1 — `x25 t20timer` UAF (sibling of 2195424c3da2)
- **Files:** `net/x25/x25_link.c:42-59` (`start/stop`), `:250-258` (`terminated`), `:310-327` (`device_down`), `:405-421` (`link_free`), `struct x25_neigh {refcnt}` freed via `x25_neigh_put()->kfree` in `__x25_remove_neigh:299-305`.
- **Evidence:** `x25_t20timer_expiry` rearms unconditionally with no `ref`; `device_down`/`link_free` use `write_lock_bh` + `list_for_each_safe` + `__x25_remove_neigh` with only non-sync `timer_delete` in terminated path, never `del_timer_sync` on remove. Timer can outlive `nb` on another CPU.
- **Check:** verify with `CONFIG_DEBUG_OBJECTS_TIMERS`; fix needs `x25_neigh_hold` for timer + `del_timer_sync` + ref in remove path.

### P1 — `x25_forward` / `x25_route` dev UAF + use-after-unlock
- **Files:** `net/x25/x25_forward.c:17-68,89-125`, `net/x25/x25_route.c:26-57`, `x25_route_ioctl:181-185`.
- **Evidence:** `struct x25_forward {dev1,dev2}`, `struct x25_route {dev}` store raw `net_device*` with no `dev_hold`; `x25_add_route:49 rt->dev=dev` then caller `dev_put`; `x25_forward_call:62-67` pins `rt->dev`/`from->dev` without ref; `x25_forward_data:97-109` does `read_lock; peer=...; read_unlock; x25_get_neigh(peer)` — concurrent `x25_clear_forward_by_dev:143` / `..._by_lci:127` (`write_lock; list_del; kfree`) or `unregister` frees between unlock and use. `peer==NULL` -> `x25_get_neigh(NULL)` fragile.
- **Fix:** `dev_hold` on insert, hold across lookup (or RCU + `dev_hold` under lock).

### P1 — `reg_todo` + `wiphy_register/unregister` still hold RTNL across loops (residual genl-hang surface)
- **Files:**
  - `net/wireless/reg.c:3237 reg_todo` (`rtnl_lock:3239` across `process_pending_hints/beacon_hints/self_managed_hints`; inner `for_each_rdev` + `guard(wiphy)` + band loops, `O(beacons*rdev)`).
  - `net/wireless/core.c:1315 wiphy_unregister` (`rtnl+wiphy` across `debugfs_remove`, `list_del_rcu+synchronize_rcu:1342`, `device_del`, `process_wiphy_works`).
  - `net/wireless/core.c:1182 wiphy_register` (`rtnl+wiphy` across `device_add`, `list_add_rcu`, debugfs, `nl80211_notify`, `regulatory_register`).
  - Also: `core.c:1890 pernet_exit`, `reg.c:2552 update_all_wiphy_regulatory`, `reg.c:4281 propagate_dfs_state`, `chan.c:1242 any_wiphy_oper_chan`, `sme.c:705 disconnect_work`, `reg.c:474/991/1059/3514 regdb_*`.
- **Evidence:** only `reg_check_chans_work (:2497)` converted to `rcu + per-wiphy work` by `f4e72e375807`; siblings retain global-RTNL + `for_each_rdev` + `wiphy.mtx` shape. `nl80211_fam.parallel_ops=true` shields `nl80211` from `genl_mutex`, but `ctrl`/non-parallel families still stall in `genl_rcv_msg:1198` (`genl_op_lock:1208`).
- **Fix:** per-wiphy workqueue split like `f4e72e375807`; avoid `synchronize_rcu`/firmware alloc under RTNL.

### P2 — `lapb_unregister` sleeps under `write_lock_bh`
- **File:** `net/lapb/lapb_iface.c:172-207`.
- **Evidence:** `write_lock_bh(&lapb_list_lock); ... while(refcount>2) usleep_range(1,10); spin_lock_bh; ...; timer_delete_sync(...); __lapb_remove_cb; write_unlock_bh`. `usleep` + `_sync` under rwlock_bh blocks all `read_lock` readers, illegal atomic sleep / DoS.
- **Fix:** drop list lock around wait/sync with re-lookup (as `smc` sleep-in-lock fix `a3fdd924d88c` did).

### P2 — `x25_disconnect` wrong-lock + unguarded `neighbour->extended`
- **Files:** `net/x25/x25_subr.c:339-366` (`if(neighbour){read_lock_bh(&x25_list_lock); put; NULL}`), derefs at `:56,95,310` (`x25->neighbour->extended` with no NULL/hold check).
- **Evidence:** `x25_list_lock` protects list membership, not per-sk `neighbour` lifetime (callers hold `lock_sock`/`bh_lock_sock`); concurrent `disconnect` nulling races `frames_acked/validate_nr/decode`.
- **Fix:** assert `lock_sock` held, add NULL + `x25_neigh_hold` guards.

### P2 — `x25_link_device_up` duplicate-neigh leak / imbalance
- **Files:** `net/x25/x25_link.c:263-290` vs `:206-246`, `:221-228`.
- **Evidence:** unconditional `kmalloc+dev_hold+list_add` on every `NETDEV_REGISTER/POST_TYPE_CHANGE` with no existence check; `NETDEV_DOWN` does `terminated+route_down` but not `device_down` -> `dev_hold` leaked till `UNREGISTER`, stale `state/queue/extended` raced by `transmit_link:212`/`send_frame:173` without `neigh_list_lock`.
- **Fix:** existence check like `__lapb_devtostruct`, or refcount + teardown on DOWN.

### CLEARED (checked, correct)
- `net/x25/x25_dev.c:53-61` canonical `bh_lock_sock` + backlog.
- `net/x25/af_x25.c:413`, `x25_timer.c:94,168` (`bh_lock_sock`), `x25_alloc_socket@:507`/`forward.c:58` (`GFP_ATOMIC`).
- `drivers/net/wan/lapbether.c:111/488` RX defers via `rx_queue+napi_schedule`; `rtnl_lock@:524` only in `__exit`.
- `net/lapb/lapb_timer.c:129,154,173,191` + `lapb_iface.c:392-400` use `spin_lock_bh` only; sole user callbacks are `GFP_ATOMIC`+NAPI (safe unless future callbacks sleep).
- `net/nfc/*` (rx/tx/timeout all `schedule_work`), `net/atm/*` (`br2684.c:312`, `pppoatm.c:304` use `bh_lock_sock` correctly).

## 5. What was NOT done / next steps

- [ ] No dynamic repro (needs `X25/LAPB/LAPBETHER/DEBUG_ATOMIC_SLEEP/PROVE_LOCKING=y` rebuild + QEMU/syzkaller per `SYZBOT-X25-GUIDE.md §3`; current `.config` has them off).
- [ ] No patch written (research-only per scope).
- [ ] Suggested order: P0 workqueue fix for `x25_kill_by_neigh` first (closes 3 syzbot bugs at once), then P1 timer/forward refs, then wireless RTNL hold-time split, then lapb sleep-under-lock.
- [ ] Before sending any patch: `git stash`/branch clean (29 unrelated modified files noted in guide), `scripts/checkpatch.pl --strict`, `Reported-by: syzbot+...`, `Cc: stable`.
