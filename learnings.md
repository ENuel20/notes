# Project Learnings

> Managed by `/learn`. Append-only — latest entry wins on conflicts.

## Patterns

### x25-softirq-correct-pattern
- **Insight:** Softirq/RX paths must use bh_lock_sock + sock_owned_by_user + sk_add_backlog, never lock_sock (see net/x25/x25_dev.c:53-61 as canonical good example).
- **Confidence:** 9/10
- **Source:** net-audit-2026-10-03
- **Files:** net/x25/x25_dev.c, net/x25/af_x25.c
- **Date:** 2026-10-03

### wireless-rtnl-outer-wiphy-inner
- **Insight:** Canonical lock order is RTNL outer -> wiphy.mtx inner; holding RTNL across for_each_rdev + per-wiphy work causes genl hung-task liveness failures.
- **Confidence:** 8/10
- **Source:** net-audit-2026-10-03
- **Files:** net/wireless/reg.c, net/wireless/core.c, net/netlink/genetlink.c
- **Date:** 2026-10-03

## Pitfalls

### x25-kill-by-neigh-sleep-in-softirq
- **Insight:** x25_kill_by_neigh (net/x25/af_x25.c:1778) calls sleeping lock_sock from softirq via x25_lapb_receive_frame -> x25_link_terminated; needs workqueue deferral, bh_lock alone insufficient without backlog target.
- **Confidence:** 9/10
- **Source:** net-audit-2026-10-03
- **Files:** net/x25/af_x25.c, net/x25/x25_dev.c, net/x25/x25_link.c
- **Date:** 2026-10-03

### x25-t20timer-no-ref
- **Insight:** x25 t20timer rearms unconditionally with no neigh refcount hold; device_down/free races timer expiry -> UAF sibling of fixed sk_timer bug 2195424c3da2.
- **Confidence:** 7/10
- **Source:** net-audit-2026-10-03
- **Files:** net/x25/x25_link.c
- **Date:** 2026-10-03

### x25-forward-dev-no-hold
- **Insight:** x25_forward / x25_route store raw net_device pointers with no dev_hold and use-after-unlock in x25_forward_data; concurrent clear/free -> UAF.
- **Confidence:** 7/10
- **Source:** net-audit-2026-10-03
- **Files:** net/x25/x25_forward.c, net/x25/x25_route.c
- **Date:** 2026-10-03

### lapb-unregister-sleeps-under-lock
- **Insight:** lapb_unregister (net/lapb/lapb_iface.c:172-207) does usleep_range + timer_delete_sync while holding write_lock_bh -> blocks readers / illegal atomic sleep.
- **Confidence:** 7/10
- **Source:** net-audit-2026-10-03
- **Files:** net/lapb/lapb_iface.c
- **Date:** 2026-10-03

### reg-todo-still-holds-rtnl
- **Insight:** Fix f4e72e375807 only fixed reg_check_chans_work; reg_todo, wiphy_register/unregister, update_all_wiphy_regulatory, pernet_exit, DFS propagate still hold RTNL across device loops.
- **Confidence:** 8/10
- **Source:** net-audit-2026-10-03
- **Files:** net/wireless/reg.c, net/wireless/core.c
- **Date:** 2026-10-03

## Preferences

### log-audit-trail-in-doc-bugs
- **Insight:** User wants every net bug hunt finding logged with process, exact commands, assumptions, and evidence in doc-bugs/ plus learnings file.
- **Confidence:** 10/10
- **Source:** manual
- **Files:** doc-bugs/NET-AUDIT-2026-10-03.md
- **Date:** 2026-10-03

## Architecture

## Tools

### subagent-parallel-net-audit
- **Insight:** Splitting net audit into 3 parallel explore agents (sleep-in-atomic, UAF/RCU, lock-order) yields ranked file:line evidence quickly without code edits.
- **Confidence:** 8/10
- **Source:** net-audit-2026-10-03
- **Files:** net/, doc-bugs/
- **Date:** 2026-10-03
