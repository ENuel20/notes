# syzbot `2ad5f42c` — `INFO: task hung in genl_rcv_msg` — plain-English analysis

`linux-stable ce1e0223` vs syzbot `8d3ae592` (Linux 7.2).
No fix applied here — conflict-finding only.

## TL;DR in one paragraph

The hung task in `genl_rcv_msg` is the victim, not the bug. One thread doing Wi-Fi device
registration holds the global network lock (`rtnl_mutex`), then wants a per-radio lock
(`wiphy.mtx`), while holding the generic-netlink lock (`genl_mutex`) the whole time.
A background Wi-Fi worker does the opposite: it already holds that per-radio lock and
wants the global network lock. They wait on each other forever (classic AB-BA deadlock).
Because the first thread never releases `genl_mutex`, the next netlink message blocks in
`genl_rcv_msg` for 143+ seconds and `khungtaskd` fires.

## What the locks are (plain English)

* `genl_mutex` (`net/netlink/genetlink.c:27,33-60`): only one generic-netlink message
  handler runs at a time for non-parallel families. `genl_rcv_msg:1208` calls
  `genl_op_lock()` -> `genl_lock()`.
* `rtnl_mutex`: the big global lock for network devices, routes, wireless config.
  You must hold it to add/remove devices, change channels, close interfaces.
* `wiphy.mtx` (`&rdev->wiphy.mtx`): the private lock for one wireless radio (`wiphy`).
  Background work for that radio (`cfg80211_wiphy_work`) holds it while running jobs.
* `cb_lock` (`net/netlink/genetlink.c:28,1217`): read/write semaphore protecting
  netlink callback processing. Both syzbot threads hold it for read (`down_read` in
  `genl_rcv`), so that part is normal and shareable.

Rule the code tries to follow: always take `rtnl` first, then `wiphy.mtx` — never the reverse.
The bug is a path that breaks that rule.

## Symptom: why `genl_rcv_msg` hangs

Stack of hung `syz-executor328:5631`:

```text
context_switch -> __schedule -> rt_mutex_schedule -> rt_mutex_slowlock_block
-> __mutex_lock_common/mutex_lock_nested
-> genl_lock (genetlink.c:35) -> genl_op_lock (genetlink.c:60)
-> genl_rcv_msg (genetlink.c:1208)
-> netlink_rcv_skb / genl_rcv (genetlink.c:1218) / netlink_unicast / netlink_sendmsg
```

Locks it already holds:

```text
cb_lock (genl_rcv:1217) + genl_mutex (genl_rcv_msg:1208)
```

It is waiting for `genl_mutex` held by sibling `syz-executor328/5629`:

```text
5629 holds: cb_lock + genl_mutex + rtnl_mutex (wiphy_register) + wiphy.mtx (reg_process_self_managed_hints)
5631 wants: genl_mutex
```

So `5631` cannot progress until `5629` finishes, and `5629` never finishes because
it is deadlocked on `rtnl <-> wiphy` (below).

## Leg A: `rtnl -> wiphy` under `genl` (registration / netlink config path)

This is the path `5629` was in. All under `genl_mutex` from `genl_rcv_msg`.

1. `net/wireless/core.c:1182-1183` `wiphy_register()`:

   ```c
   rtnl_lock();
   wiphy_lock(&rdev->wiphy);
   device_add(...);
   ```

   Unlock at `1212/1259`. In between at `1215` it calls regulatory registration.

2. `net/wireless/reg.c:4119-4142` `wiphy_regulatory_register()` -> `4142: reg_process_self_managed_hints()`.

3. `net/wireless/reg.c:3222-3232` `reg_process_self_managed_hints()`:

   ```c
   ASSERT_RTNL();              // must already hold rtnl
   for_each_rdev(rdev) {
       guard(wiphy)(&rdev->wiphy);  // then take each radio lock
       reg_process_self_managed_hint(...); // 3191-3192 asserts RTNL + wiphy
   }
   reg_check_channels();
   ```

   Same `rtnl-outer, wiphy-inner` order appears in:
   * `net/wireless/reg.c:3239-3243` `reg_todo(): rtnl_lock(); ...hints(); rtnl_unlock();`
   * `net/wireless/nl80211.c:19493/19565` `nl80211_pre_doit(): rtnl_lock(); wiphy_lock();`
   * `net/wireless/core.c:1329-1330` `wiphy_unregister(): rtnl_lock(); wiphy_lock();`
   * `net/mac80211/main.c:1639-1640,1714-1731` `ieee80211_register_hw/unregister_hw`.

Syzbot line numbers `wiphy_register:1154` and `reg_process_self_managed_hints:3195`
are the same functions, just shifted by version vs current tree `1182` / `3229`.

In words: “to add a new radio, lock the whole network, then lock the radio(s) to
update spectrum rules.”

## Leg B: `wiphy -> rtnl` background path (channel-check / wiphy work)

1. `net/wireless/core.c:541-550` `cfg80211_wiphy_work()`:

   ```c
   guard(wiphy)(&rdev->wiphy);  // hold this radio's lock
   wk->func(&rdev->wiphy, wk);  // run queued job
   ```

   The CPU-1 NMI backtrace shows this worker alive holding `wiphy.mtx`
   (`cfg80211_wiphy_work` -> `cfg80211_inform_single_bss_data` with
   `rdev->wiphy.mtx + bss_lock`).

2. `net/wireless/reg.c:2475-2494` `reg_leave_invalid_chans_wk()`:

   ```c
   lockdep_assert_held(&wiphy->mtx);  // runs with radio lock held
   // check each interface, leave invalid channels
   ```

   It is queued by `2497-2508 reg_check_chans_work() -> wiphy_work_queue()`,
   which is armed by `2511 reg_check_channels()` from `3234` after a regdomain change.

3. Syzbot `kworker/0:3` holds `rtnl` at `reg_check_chans_work:2469(syz)`.
   That is the pre-`f4e72e375807` code:

   ```c
   // old:
   rtnl_lock();
   for_each_rdev(rdev)
       reg_leave_invalid_chans(&rdev->wiphy); // scoped_guard(wiphy) + cfg80211_leave (needs RTNL)
   rtnl_unlock();
   ```

   Current tree splits it to avoid nesting:
   * `2458 reg_leave_invalid_nan_wk(): rtnl_lock(); scoped_guard(wiphy)` — `rtnl->wiphy`, plus
   * `2475 reg_leave_invalid_chans_wk()` with `2490-2493` NAN deferral comment:
     “tearing down NAN needs RTNL, handle separately via `schedule_work`.”
     That split was the `Sep-04-2026 f4e72e375807` fix for *different* syzbots
     (`adeb8550`, `10122430`) about long `rtnl` hold time, not this deadlock.

In words: “background job already holding one radio’s lock needs the global network
lock to shut down / move interfaces after a country/DFS rule change.”

No single function in the current tree spells `guard(wiphy); rtnl_lock();` on
adjacent lines — the inversion is transitive/cross-function (wiphy-work handler
-> leave/disconnect/driver/`dev_close` path that requires `RTNL`), which is why it
only triggers under concurrency (registration of a *new* `rdev` while enforcement
iterates *old* `rdev`s).

## The deadlock cycle

```text
Thread R (5629, genl handler, new radio):
  holds genl_mutex + rtnl_mutex
  wants wiphy.mtx of old radio B (in reg_process_self_managed_hints loop)

Worker W (wiphy_work / reg enforcement, old radio B):
  holds wiphy.mtx of B
  wants rtnl_mutex (to leave/close interfaces)

=> R waits for W, W waits for R. Neither releases.
=> genl_mutex stays held by R.
=> Thread G (5631, next genl message) waits for genl_mutex in genl_rcv_msg -> hung-task report.
```

## What the suspected files actually do

* `net/wireless/core.c` (cfg80211 core): owns `wiphy` lifetime.
  `wiphy_register()` hooks the radio into the net stack (`rtnl_lock` + `device_add`),
  `cfg80211_wiphy_work()` is the per-radio background queue running with `wiphy.mtx` held.
* `net/wireless/reg.c` (regulatory engine): country/DFS rules.
  `wiphy_regulatory_register()`, `reg_todo()`, `reg_process_self_managed_hints()`
  apply rules under `rtnl->wiphy`; `reg_check_chans_work()` / `reg_leave_invalid_chans_wk()`
  / `reg_leave_invalid_nan_wk()` enforce them in background and are where the
  opposite order creeps in.

## Findings / caveats logged for follow-up

* Version skew: syzbot `8d3ae592 (Aug-22-2026)` predates current `ce1e0223 (Oct-01-2026)`
  which already contains `f4e72e375807`. Line numbers above give both (`syz/tree`).
* Lock dump shows `rtnl_mutex (ffffffff8f5ac938)` “held” by 6 threads — impossible for a
  mutex; treat as snapshot/lockdep artifact under `PREEMPT_RT`, not 6 owners. Trust the
  ordered pair `5629: rtnl->wiphy` + NMI `wiphy_work: wiphy.mtx held`, not the count.
* Reproducer `repro.syz (13913949580000)` is generic (`tracefs` + `repeat:true, procs:5,
  wifi:true`) — triggers by concurrency, not a specific `nl80211` command.
* This report is *not* the `f4e72e` long-hold bug. That fix reduced `rtnl` hold time
  (RCU + `wiphy_work` + separate NAN work) but did not establish a global
  `rtnl->wiphy` ordering proof; the `wiphy->rtnl` edge via wiphy-work remains suspect.
* Next step if fixing (not done here): audit every `wiphy_work` callback and every
  `NEED_WIPHY without NEED_RTNL` `nl80211` doit for transitive `rtnl_lock`/`ASSERT_RTNL`
  (`cfg80211_leave`, `cfg80211_close_dependents`/`dev_close`, `regulatory_propagate_dfs_state`,
  driver `rdev_*` ops), and either defer `rtnl` work like NAN does or take `rtnl` first.
