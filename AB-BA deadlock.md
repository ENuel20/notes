# Conflict Analysis & Potential Solutions: rtnl_mutex vs wiphy.mtx Deadlock

## 1. The Core Conflict Summary

The wireless subsystem (`cfg80211` / `mac80211`) suffers from a classic **AB-BA lock inversion deadlock** between two major mutexes:

1. **`rtnl_mutex`**: The global Routing Netlink lock protecting network device lifecycle and netns operations.
2. **`&rdev->wiphy.mtx`**: The per-device lock protecting individual Wi-Fi PHY configuration and regulatory states.

---

## 2. Lock Acquisition Inversion Paths

### Path A: Device Registration / Netlink Configuration (`rtnl_mutex` $\rightarrow$ `wiphy.mtx`)
- **Location:** `net/wireless/core.c` and `net/wireless/reg.c`
- **Execution Flow:**
  1. `wiphy_register()` or Netlink message processing enters while holding **`rtnl_mutex`**.
  2. It calls `wiphy_regulatory_register()` $\rightarrow$ `reg_process_self_managed_hints()`.
  3. `reg_process_self_managed_hints()` iterates over registered devices and executes:
     ```c
     guard(wiphy)(&rdev->wiphy); // Acquires &rdev->wiphy.mtx
     ```
- **Acquired Order:** `rtnl_mutex` $\rightarrow$ `wiphy.mtx`

---

### Path B: Asynchronous Wireless Workqueue (`wiphy.mtx` $\rightarrow$ `rtnl_mutex`)
- **Location:** `net/wireless/core.c:cfg80211_wiphy_work()`
- **Execution Flow:**
  1. Background worker thread executes `cfg80211_wiphy_work()`.
  2. It immediately acquires the wiphy mutex:
     ```c
     guard(wiphy)(&rdev->wiphy); // Acquires &rdev->wiphy.mtx
     ```
  3. While holding `wiphy.mtx`, it dispatches registered work functions (such as `reg_leave_invalid_chans_wk`, channel changes, DFS CAC done, or interface state cleanups).
  4. These callbacks (or helper works spawned by them like `reg_leave_nan_wk`) require RTNL lock and call:
     ```c
     rtnl_lock(); // Attempts to acquire rtnl_mutex
     ```
- **Acquired Order:** `wiphy.mtx` $\rightarrow$ `rtnl_mutex`

---

## 3. The Deadlock Circle

```
   [Thread 1: Device Registration / Netlink]          [Thread 2: cfg80211_wiphy_work]
   Holds: rtnl_mutex                                  Holds: &rdev->wiphy.mtx
   Wants: &rdev->wiphy.mtx         <──────────>       Wants: rtnl_mutex
           │                                                  │
           └────────────────── DEADLOCK ──────────────────────┘
```

---

## 4. Potential Solutions / Design Options

### Option 1: Enforce Strict Global Lock Ordering (`rtnl_mutex` $\rightarrow$ `wiphy.mtx`)
- **Concept:** Mandate that if any code path needs **both** `rtnl_mutex` and `wiphy.mtx`, `rtnl_mutex` must ALWAYS be acquired first before acquiring `wiphy.mtx`.
- **Implementation Strategy:**
  - If `cfg80211_wiphy_work()` might execute callbacks that require `rtnl_lock()`, acquire `rtnl_lock()` **before** `guard(wiphy)(&rdev->wiphy)`.
  - Alternatively, identify work items that require RTNL and wrap their dispatch in `rtnl_lock()` outside the `wiphy.mtx` critical section.
- **Pros:** Completely eliminates ABBA inversion by enforcing strict hierarchy.
- **Cons:** Increases RTNL contention if wiphy worker runs frequently.

---

### Option 2: Split / Defer RTNL-Requiring Actions Out of `wiphy.mtx`
- **Concept:** Never call `rtnl_lock()` while holding `wiphy.mtx`.
- **Implementation Strategy:**
  - Inside `cfg80211_wiphy_work()`, perform regulatory and internal state validation under `wiphy.mtx`.
  - Collect interfaces or actions needing network changes into a local list.
  - Release `wiphy.mtx` (`wiphy_unlock()`), then acquire `rtnl_lock()` and execute the network interface tear-downs / notifications.
- **Pros:** Keeps `wiphy.mtx` critical section small, preserves fine-grained locking without holding RTNL unnecessarily.
- **Cons:** Must ensure list/interface objects remain valid between releasing `wiphy.mtx` and acquiring `rtnl_lock()`.

---

### Option 3: Separate Workqueues for RTNL vs Non-RTNL Wiphy Tasks
- **Concept:** Distinguish between tasks that are purely internal to the radio vs tasks that touch the network stack (`net_device` / RTNL).
- **Implementation Strategy:**
  - Standard `wiphy_work` items run under `wiphy.mtx`.
  - Tasks that require RTNL are scheduled on a separate RTNL-oriented workqueue (like `reg_leave_nan_wk` already attempts to do) and **never** invoked under `guard(wiphy)`.
- **Pros:** Clear separation of concerns and prevents cross-subsystem lock poisoning.
- **Cons:** Requires auditing all existing `wiphy_work` callbacks.
