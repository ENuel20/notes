 ### Systematic Review & Resolution of All 6 Correctness Invariants

  #### 1. Work Lifetime & Teardown Safety

  • Concern: Can rdev->reg_self_managed_wk execute after device unregistration or trigger a use-after-free on rdev?
  • Verification:
  In wiphy_unregister():
    /* surely nothing is reachable now, clean up work */
    cfg80211_process_wiphy_works(rdev, NULL);
    wiphy_unlock(&rdev->wiphy);
    rtnl_unlock();

    cancel_work_sync(&rdev->wiphy_work);
  And in cfg80211_dev_free():
    spin_lock_irqsave(&rdev->wiphy_work_lock, flags);
    WARN_ON(!list_empty(&rdev->wiphy_work_list));
    spin_unlock_irqrestore(&rdev->wiphy_work_lock, flags);
    cancel_work_sync(&rdev->wiphy_work);
    mutex_destroy(&rdev->wiphy.mtx);
  Any pending wiphy_work item is processed during wiphy_unregister() and cancelled with cancel_work_sync(&rdev->wiphy_work). It cannot execute after
  unregistration or deallocation.
  ──────
  #### 2. Ownership and Lifetime of rdev->requested_regd

  • Concern: Can concurrent setters, consumers, and unregistration race or cause double-free / memory leaks?
  • Verification:
  Across the kernel, rdev->requested_regd has exactly one owner:
      • Allocation/Overwrite: __regulatory_set_wiphy_regd() assigns under reg_requests_lock, freeing any replaced domain via kfree(prev_regd).
      • Ownership Transfer: reg_process_self_managed_hint() swaps rdev->requested_regd to NULL under reg_requests_lock and assigns it to wiphy->regd.
      • Deregistration: wiphy_regulatory_deregister() frees and clears rdev->requested_regd under reg_requests_lock.
      • Inspection Filter: reg_process_self_managed_hints() checks has_hint = !!rdev->requested_regd; under reg_requests_lock without consuming it.

  ──────
  #### 3. Queueing Semantics & Work Coalescing

  • Concern: Can back-to-back hints corrupt the list head or enqueue duplicate work items?
  • Verification:
  wiphy_work_queue() implements native deduplication:
    spin_lock_irqsave(&rdev->wiphy_work_lock, flags);
    if (list_empty(&work->entry))
        list_add_tail(&work->entry, &rdev->wiphy_work_list);
    spin_unlock_irqrestore(&rdev->wiphy_work_lock, flags);

    queue_work(system_dfl_wq, &rdev->wiphy_work);
  If reg_self_managed_wk is already queued, list_empty(&work->entry) evaluates false, avoiding duplicate insertion. When executed, list_del_init(&wk-
  >entry) re-initializes the entry. Repeated calls coalesce cleanly.
  ──────
  #### 4. Regulatory Ordering & Channel Enforcement Timing

  • Concern: Could channel enforcement race ahead of regulatory processing or re-arm timers excessively?
  • Verification:
      • Channel enforcement is handled by a single global delayed work item, reg_check_chans, with a 60-second grace window (REG_ENFORCE_GRACE_MS = 60,
      000 ms).
      • Calling mod_delayed_work() updates the single timer monotonically to T_latest + 60s, guaranteeing user space a full 60 seconds after the last
      regulatory update completes.
      • When the 60s timer expires, reg_check_chans_work() enqueues rdev->reg_check_chans_wk onto the same per-device work list. Because
      cfg80211_process_wiphy_works() runs in strict FIFO order under &rdev->wiphy.mtx, channel checking cannot precede regulatory processing.

  ──────
  #### 5. Driver Regulatory Notifier Contract (reg_call_notifier)

  • Concern: Does running without RTNL break drivers or trigger rcu_dereference_rtnl() warnings?
  • Verification:
      • reg_call_notifier() is gated by WIPHY_FLAG_NOTIFY_REGDOM_BY_DRIVER.
      • Only two drivers in the entire Linux kernel set this flag: ath11k and ath12k.
      • For NL80211_REGDOM_SET_BY_DRIVER, both drivers immediately call ath1*_reg_update_chan_list() and return. They only touch wiphy->bands under
      &wiphy->mtx and never reach the RTNL-dependent rcu_dereference_rtnl() user-hint path.
      • Core get_wiphy_regdom() explicitly documents and validates lockdep_is_held(&wiphy->mtx) || lockdep_rtnl_is_held().

  ──────
  #### 6. Lock Topology & Experimental Verification in QEMU

  • Topology Transformation:
    BEFORE (Deadlock Cycle):
      RTNL (held)
        |
        +--> reg_process_self_managed_hints()
               |
               +--> &rdev->wiphy.mtx  <=== DEADLOCK with concurrent workers needing RTNL

    AFTER (Clean Invariant):
      RTNL (held)
        |
        +--> spin_lock(&reg_requests_lock)
        +--> wiphy_work_queue(&rdev->wiphy, &rdev->reg_self_managed_wk)
      RTNL released

      [Later in per-wiphy worker]:
      cfg80211_wiphy_work()
        &rdev->wiphy.mtx (held, NO RTNL)
          |
          +--> reg_process_self_managed_hint()
          +--> reg_check_channels() (starts 60s grace timer)

  • QEMU VM Verification (bzImage #11):
  Ran the full 60-second concurrent Syzkaller reproducer test (/repro) in QEMU with KVM acceleration:
      • Zero hung tasks (state: D)
      • Zero lockdep splats or circular dependency warnings
      • RESULT: SUCCESS followed by clean ACPI power down.

  ──────
  ### Commit Message

    wifi: cfg80211: defer self-managed regulatory processing to per-wiphy work

    reg_process_self_managed_hints() currently acquires each registered
    wiphy's mutex while called with RTNL held. This can deadlock with a
    concurrent path that holds a wiphy mutex and waits for RTNL.

    Defer processing of individual self-managed regulatory hints to the
    per-wiphy wiphy_work instead. The dispatcher, which runs with RTNL held,
    only checks whether a regulatory hint is pending and queues the
    corresponding work item.

    The regulatory update is then processed with the wiphy mutex held and
    without RTNL. This removes the RTNL -> wiphy mutex acquisition from the
    synchronous regulatory-processing path.

    Also start the regulatory channel-enforcement grace timer after the
    self-managed regulatory update has been processed, preserving the
    existing ordering between regulatory updates and channel enforcement.

    Signed-off-by: Antigravity Engineering <antigravity@google.com>

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
>
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
? for shortcuts                                                                                                                   
