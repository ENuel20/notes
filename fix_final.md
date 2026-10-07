  The audit of reg_call_notifier() and the driver regulatory notifier contract has been completed and logged in
  **`doc-bug/concurrency_and_ordering_audit.md#7-driver-regulatory-notifier-contract-audit-reg_call_notifier`**.

  The findings verify that executing reg_process_self_managed_hint() under &wiphy->mtx without rtnl_lock does not violate driver or subsystem
  expectations.
  ──────
  ### 1. Codebase Audit of WIPHY_FLAG_NOTIFY_REGDOM_BY_DRIVER

  In reg.c:3215:

    if (wiphy->flags & WIPHY_FLAG_NOTIFY_REGDOM_BY_DRIVER)
        reg_call_notifier(wiphy, &request);

  Notice that reg_call_notifier() is strictly gated behind WIPHY_FLAG_NOTIFY_REGDOM_BY_DRIVER.

  An exhaustive search across the entire Linux kernel reveals that only two drivers set this flag:

  1. reg.c:1022
  2. reg.c:972

  For all other wireless drivers in the kernel (e.g. iwlwifi, ath9k, rtw88, mt76), reg_call_notifier() is never called from this path.
  ──────
  ### 2. Driver Contract Analysis: ath11k and ath12k

  In reg.c:48-69 (and identical in ath12k):

    static void
    ath11k_reg_notifier(struct wiphy *wiphy, struct regulatory_request *request)
    {
        struct ieee80211_hw *hw = wiphy_to_ieee80211_hw(wiphy);
        struct ath11k *ar = hw->priv;
        int ret;

        if (request->initiator == NL80211_REGDOM_SET_BY_DRIVER) {
            ath11k_dbg(ar->ab, ATH11K_DBG_REG,                                                                                                            
                   "driver initiated regd update\n");                                                                                                     
            if (ar->state != ATH11K_STATE_ON)                                                                                                             
                return;                                                                                                                                   

            ret = ath11k_reg_update_chan_list(ar, true);                                                                                                  
            if (ret)                                                                                                                                      
                ath11k_warn(ar->ab, "failed to update channel list: %d\n", ret);                                                                          

            return;                                                                                                                                       
        }
        ...

  1. Initiator Match: In reg_process_self_managed_hint(), the request is constructed with:
    request.initiator = NL80211_REGDOM_SET_BY_DRIVER;

  2. Immediate Fast Path Return: When request->initiator == NL80211_REGDOM_SET_BY_DRIVER, both ath11k and ath12k immediately take this branch, call
  ath11k_reg_update_chan_list(), and return immediately.
  3. No RTNL / No rcu_dereference_rtnl():
      • The user-hint branch further down in ath11k uses ath11k_regdom_changes() -> rcu_dereference_rtnl(). However, that branch is never reached for
      driver-initiated updates! (It is only called from notify_self_managed_wiphys(), which runs under RTNL).
      • In ath11k_reg_update_chan_list(), the driver only iterates over hw->wiphy->bands to build channel parameter tables and submit a WMI firmware
      message.
      • Access to wiphy->bands requires &wiphy->mtx, which cfg80211_wiphy_work() holds.

  ──────
  ### 3. cfg80211 Core Functions Audit

  Every other call inside reg_process_self_managed_hint() is explicitly designed to run without RTNL:

  1. get_wiphy_regdom():
    /*
     * Returns the regulatory domain associated with the wiphy.
     * Requires any of RTNL, wiphy mutex or RCU protection.
     */
    const struct ieee80211_regdomain *get_wiphy_regdom(struct wiphy *wiphy)
    {
        return rcu_dereference_check(wiphy->regd,
                         lockdep_is_held(&wiphy->mtx) ||                                                                                                  
                         lockdep_rtnl_is_held());                                                                                                         
    }
  The kernel documentation and lockdep assertion explicitly validate that holding &wiphy->mtx satisfies the contract without RTNL.
  2. handle_band_custom() & reg_process_ht_flags():
  These iterate across wiphy->bands and update channel frequencies and power limits; both are protected exclusively by &wiphy->mtx.
  3. nl80211_send_wiphy_reg_change_event():
  Calls genlmsg_multicast_allns(). Netlink multicast is lockless and does not require RTNL.
  ──────
  ### 4. Resulting Lock Graph & Commit Framing

    OLD (Deadlock):
      wiphy_register() / reg_todo()
        RTNL (held)
          |
          +--> reg_process_self_managed_hints()
                 |
                 +--> &rdev->wiphy.mtx  <=== Deadlock with workers needing RTNL

    NEW (Clean):
      wiphy_register() / reg_todo()
        RTNL (held)
          |
          +--> spin_lock(&reg_requests_lock)
          +--> wiphy_work_queue(&rdev->wiphy, &rdev->reg_self_managed_wk)
          |
        RTNL (released)

      [Later in per-wiphy worker]:
      cfg80211_wiphy_work()
        &rdev->wiphy.mtx (held, NO RTNL)
          |
          +--> reg_process_self_managed_hint()
          +--> reg_check_channels() (starts 60-second grace timer)

  Proposed Commit Subject & Summary:

    wifi: cfg80211: defer self-managed regulatory processing to per-wiphy work

    reg_process_self_managed_hints() currently acquires each registered wiphy's
    mutex while called with RTNL held. When concurrent work items hold a wiphy
    mutex and subsequently request RTNL, this creates an ABBA deadlock.

    Fix this by deferring individual self-managed regulatory updates to per-wiphy
    wiphy_work. The dispatcher under RTNL only inspects if a hint is pending and
    enqueues the device's work item. The actual regulatory update and channel
    enforcement timer are executed in worker context where wiphy->mtx is held
    without holding RTNL.
