  ### Part 1: What We Learned from the Reports and Console Logs

  By analyzing the newest Syzbot crash reports and serial console logs across both kernel branches (upstream and net), four critical insights emerge:
  ──────
  #### 1. The Trigger Sequence from the Execution Logs

  The crash does not occur on a single random syscall. The Syzkaller executor log reveals the exact sequence of events leading directly up to the hang:

  1. Creation of multiple virtual radios: Syzkaller sets up several mac80211_hwsim radios (wlan0, wlan1, etc.).
  2. Network namespace churn: It runs unshare(CLONE_NEWNET), moving devices between namespaces and tearing them down.
  3. Radar / Regulatory Events: It fires NL80211_CMD_RADAR_DETECT and channel configuration commands.
  4. Interface Teardown & Re-registration: It issues NL80211_CMD_NEW_INTERFACE, DEL_MPATH, and authentication commands simultaneously across multiple
  threads.

  The serial console log shows:

    mac80211_hwsim: wmediumd released netlink socket, switching to perfect channel medium
    mac80211_hwsim hwsim4 wlan0: entered promiscuous mode

  This confirms the bug is triggered when multiple virtual radios exist simultaneously and undergo concurrent regulatory updates and device teardowns.
  ──────
  #### 2. Why Johannes Berg’s Patch (f4e72e375807) Was Only a Partial Fix

  Johannes Berg recognized that reg_check_chans_work() was holding rtnl_mutex for too long and converted it to queue per-device wiphy_work items.

  However, looking at the lockdep trace in the latest post-patch reports, the deadlock simply shifted:

  • reg_check_chans_work is no longer holding rtnl_mutex.
  • But now, multiple kworker/u8 workers run cfg80211_wiphy_work(), each holding their radio's &rdev->wiphy.mtx.
  • Meanwhile, device registration or regulatory updates (reg_process_self_managed_hints) holds rtnl_mutex and attempts to acquire &rdev->wiphy.mtx on
  every radio.
  ──────
  #### 3. The Multi-Radio Iteration Conflict (for_each_rdev)

  Look closely at the holding thread from the crash report:

    locks held by syz-executor/5783:
     #1: (genl_mutex), at: genl_lock
     #2: (rtnl_mutex), at: wiphy_register
     #3: (&rdev->wiphy.mtx), at: reg_process_self_managed_hints+0x8d/0x160 net/wireless/reg.c:3195

  And in net/wireless/reg.c:

    static void reg_process_self_managed_hints(void)
    {
        struct cfg80211_registered_device *rdev;

        ASSERT_RTNL(); // <--- Already holds rtnl_mutex!

        for_each_rdev(rdev) { // <--- Loops through ALL radios in the system!
            guard(wiphy)(&rdev->wiphy); // <--- Tries to acquire wiphy.mtx on each one!

            reg_process_self_managed_hint(&rdev->wiphy);
        }
    }

  The fatal flaw: If there are 5 virtual radios, and Radio 3 is busy running its wiphy_work (holding wiphy.mtx), the thread processing regulatory hints
  for Radio 1 (holding rtnl_mutex) blocks waiting for Radio 3's wiphy.mtx.

  Because it holds rtnl_mutex, no other network operations can finish, and any worker on Radio 3 that needs RTNL cannot proceed either.
  ──────
  #### 4. The Cascade Effect to Generic Netlink (genl_lock)

  Because the registration thread (wiphy_register) or Netlink handler (nl80211_pre_doit) is blocked holding genl_mutex:

  • Every other process in userspace trying to use generic Netlink (WireGuard, Open vSwitch, TIPC, ethtool, IPv6) calls genl_lock() and is put into
  uninterruptible sleep (state:D).
  • khungtaskd sees dozens of blocked processes and panics with:
  INFO: task hung in genl_rcv_msg.
  ──────
  ### Part 2: How We Go About Fixing the Bug Now and Why

  Now that we know the exact mechanism, here is the structured game plan:

  │ Diagram exceeds terminal width (176 > 153 cols)
  │ Displayed as code block. Widen terminal to view inline.

    flowchart TD
        A["Step 1: Focus on the Cross-Lock Chokepoint<br>(reg_process_self_managed_hints & wiphy_unregister)"] --> B["Step 2: Eliminate Synchronous
  wiphy.mtx Acquisition Under RTNL"]
        B --> C["Step 3: Implement & Compile Kernel Patch in local git tree"]
        C --> D["Step 4: Verify with /root/repro in QEMU VM"]
        D --> E["Step 5: Prepare Patch Submission for netdev / wireless"]

  #### Step 1: Target the Root Conflict in net/wireless/reg.c

  In reg_process_self_managed_hints(), the code holds rtnl_mutex and iterates over all devices in for_each_rdev(rdev), grabbing guard(wiphy)(&rdev-
  >wiphy).

  • Why this is wrong: rtnl_mutex is a global lock; wiphy.mtx is a per-radio lock. Holding a global lock while sequentially grabbing every private
  radio lock creates an unavoidable deadlock opportunity with asynchronous wiphy workqueues.
  • The fix strategy:
      1. Rather than synchronously locking every rdev under RTNL, queue the self-managed regulatory hint update onto each device's wiphy_work queue
      (similar to how Johannes Berg converted reg_check_chans_work).
      2. Or, only process the specific wiphy that triggered the hint, rather than looping over all radios under the global RTNL lock.


  #### Step 2: Audit wiphy_unregister() in net/wireless/core.c

  In wiphy_unregister(), the function currently does:

    rtnl_lock();
    wiphy_lock(&rdev->wiphy);

  Ensure that if a wiphy_work or background task is running on that device, wiphy_unregister() does not block on wiphy_lock() while holding RTNL if
  that worker needs RTNL to clean up.

  #### Step 3: Implement the Code Changes

  We will apply the patch directly to the kernel source tree in /home/user_nuel21/kernel-work/linux-stable.

  #### Step 4: Verification in QEMU

  1. Compile the modified kernel binary (make bzImage).
  2. Boot into our QEMU environment with the updated kernel.
  3. Run /root/repro.
  4. Confirm that the VM runs past 150 seconds without a hung task warning or panic.

  When you're ready, we can draft the patch for net/wireless/reg.c and begin the fix!
