# Technical Investigation Report: Wireless Subsystem Deadlock

## Document Identification
* Standard: ASD-STE 100 (Simplified Technical English)
* Target Files: [`net/wireless/reg.c`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/reg.c), [`net/wireless/core.c`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/core.c)
* Defect ID: Syzbot `2ad5f42cd6ca88f0107c` / `bd2d5eb2727b2ec84c0650bebbbec0f4c91664fc`
* Status: Active defect on Linux kernel `net` branch

---

## Part 1: Information from Reports and Console Logs

### 1. Test Sequence from Execution Logs
The Syzkaller test program causes a system hang with four sequential actions:
1. The program creates multiple virtual radios with the `mac80211_hwsim` driver.
2. The program creates and deletes network namespaces with the `unshare` system call.
3. The program sends regulatory configuration commands and radar detection events to the wireless subsystem.
4. The program adds, modifies, and deletes wireless network interfaces across multiple threads at the same time.

The serial console log shows these messages:
```text
mac80211_hwsim: wmediumd released netlink socket, switching to perfect channel medium
mac80211_hwsim hwsim4 wlan0: entered promiscuous mode
```

This log confirms that multiple virtual radios operate at the same time during regulatory updates and interface removal.

---

### 2. Evaluation of Upstream Commit f4e72e375807
Upstream commit `f4e72e375807` changed the function [`reg_check_channels`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/reg.c#L3234) and regulatory enforcement.
* The commit removed the requirement to hold `rtnl_mutex` during regulatory channel checks.
* The commit put enforcement work into the per-device [`cfg80211_wiphy_work`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/core.c#L541-L565) queue.

This commit did not resolve the defect.
The lock conflict moved to a different code path:
* Background worker threads execute [`cfg80211_wiphy_work`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/core.c#L541-L565).
* Each worker thread holds its own [`&rdev->wiphy.mtx`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/core.c#L550) lock.
* At the same time, regulatory functions hold the global `rtnl_mutex` lock.
* These functions then try to acquire the `wiphy.mtx` lock of each radio device.

---

### 3. Conflict in Device Iteration (for_each_rdev)
The crash report shows the locks that the test thread holds:
```text
locks held by syz-executor/5783:
 #1: (genl_mutex), at: genl_lock
 #2: (rtnl_mutex), at: wiphy_register
 #3: (&rdev->wiphy.mtx), at: reg_process_self_managed_hints+0x8d/0x160 net/wireless/reg.c:3229
```

The function [`reg_process_self_managed_hints`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/reg.c#L3222-L3235) in [`net/wireless/reg.c`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/reg.c) contains this code:
```c
static void reg_process_self_managed_hints(void)
{
	struct cfg80211_registered_device *rdev;

	ASSERT_RTNL();

	for_each_rdev(rdev) {
		guard(wiphy)(&rdev->wiphy);

		reg_process_self_managed_hint(&rdev->wiphy);
	}

	reg_check_channels();
}
```

The locking defect operates through these conditions:
1. The caller already holds `rtnl_mutex`.
2. The loop `for_each_rdev` iterates through all wireless devices in the system.
3. The function acquires the `wiphy.mtx` lock for each radio in sequence.
4. If a worker thread on another radio holds `wiphy.mtx`, the current thread stops and waits.
5. Because the current thread holds `rtnl_mutex`, other network operations cannot continue.
6. If the worker thread on that other radio also needs `rtnl_mutex`, a deadlock occurs.

---

### 4. Cascade Effect on Generic Netlink (genl_lock)
A cascade effect stops all Generic Netlink communications across the system:
1. The thread that calls [`wiphy_register`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/core.c#L878) or Netlink handlers holds `genl_mutex`.
2. This thread waits for `rtnl_mutex` or `wiphy.mtx`.
3. Other kernel subsystems call `genl_lock()` to process messages.
4. These subsystems include WireGuard, Open vSwitch, TIPC, and network routing services.
5. All calling threads enter an uninterruptible sleep state (`state:D`).
6. The kernel watchdog (`khungtaskd`) detects the blocked tasks after 140 seconds.
7. The kernel issues this message: `INFO: task hung in genl_rcv_msg`.

---

## Part 2: Procedure to Fix the Defect and Rationale

Follow this procedure to resolve the deadlock:

```mermaid
flowchart TD
    A["Step 1: Isolate the Lock Conflict<br>net/wireless/reg.c"] --> B["Step 2: Prevent Synchronous Device Locks Under RTNL"]
    B --> C["Step 3: Inspect wiphy_unregister<br>net/wireless/core.c"]
    C --> D["Step 4: Compile Kernel Binary"]
    D --> E["Step 5: Verify Fix with Test Program in QEMU"]
```

### Step 1: Change reg_process_self_managed_hints in net/wireless/reg.c
Do not acquire `wiphy.mtx` synchronously for all devices while you hold `rtnl_mutex`.
* **Reason:** The lock `rtnl_mutex` is a global lock. The lock `wiphy.mtx` is a per-device private lock. Holding a global lock while you wait for multiple private locks causes deadlocks with background workers.
* **Action:**
  1. Do not iterate through all devices with `for_each_rdev` under `rtnl_mutex`.
  2. Put the self-managed regulatory updates into each device's [`cfg80211_wiphy_work`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/core.c#L541-L565) queue.
  3. Alternatively, update only the specific [`wiphy`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/reg.c#L4142) that submitted the regulatory hint.

### Step 2: Inspect wiphy_unregister in net/wireless/core.c
Examine the lock acquisition sequence in [`wiphy_unregister`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/core.c#L1315-L1365).
* **Reason:** During device removal, [`wiphy_unregister`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/core.c#L1315) holds `rtnl_mutex` and calls `wiphy_lock()`.
* **Action:**
  1. Make sure that active [`cfg80211_wiphy_work`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/core.c#L541-L565) jobs cancel or finish cleanly before unregistration acquires conflicting locks.
  2. Make sure that [`wiphy_regulatory_deregister`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/reg.c#L4145) does not wait for locks held by unregistering devices.

### Step 3: Implement the Source Code Changes
1. Open [`net/wireless/reg.c`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/reg.c) and [`net/wireless/core.c`](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/core.c).
2. Apply the asynchronous or per-device regulatory update modifications.
3. Save the modifications to the local Git repository.

### Step 4: Compile and Verify the Kernel in QEMU
1. Compile the kernel image:
   ```bash
   make -j$(nproc) bzImage
   ```
2. Start the virtual machine in QEMU with the test drive.
3. Run the reproduction program `/root/repro`.
4. Monitor the console output for 180 seconds.
5. Confirm that the kernel does not output hung-task warnings.
