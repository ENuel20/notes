# Syzbot Bug Reproduction & Analysis: `INFO: task hung in genl_rcv_msg (5)`

## 1. Bug Overview & Reference Links
- **Syzbot Bug Dashboard**: [https://syzkaller.appspot.com/bug?extid=2ad5f42cd6ca88f0107c](https://syzkaller.appspot.com/bug?extid=2ad5f42cd6ca88f0107c)
- **Google Groups Thread**: [https://groups.google.com/g/syzkaller-bugs/c/XyD0CwcLBKE/m/0MREZAP0AAAJ](https://groups.google.com/g/syzkaller-bugs/c/XyD0CwcLBKE/m/0MREZAP0AAAJ)
- **Kernel Lore Thread**: [https://lore.kernel.org/all/6a88eb8b.ae6ddae5.3da009.0049.GAE@google.com/T/](https://lore.kernel.org/all/6a88eb8b.ae6ddae5.3da009.0049.GAE@google.com/T/)
- **Upstream Fix Commit**: [`f4e72e375807` (*wifi: cfg80211: reduce RTNL holding in regulatory enforcement*)](file:///home/user_nuel21/kernel-work/linux-stable/net/wireless/reg.c#L2446-L2515)
- **Reproducer Source**: [`/home/user_nuel21/kernel-work/repro-genl-hung/repro.c`](file:///home/user_nuel21/kernel-work/repro-genl-hung/repro.c)

---

## 2. All Commands Executed During Reproduction

### A. Environment Check & Diagnostics
```bash
# Verify workspace layout and files
ls -la /home/user_nuel21/kernel-work/
ls -la /home/user_nuel21/kernel-work/repro-genl-hung
cd /home/user_nuel21/kernel-work/linux-stable
git status
git log -n 3
```

### B. Compiling the C Reproducer
```bash
cd /home/user_nuel21/kernel-work/repro-genl-hung
gcc -pthread repro.c -o repro -Wall
```

### C. System Resource & Memory Optimization
To prevent WSL2 virtual memory spikes during `objtool` and linking of `vmlinux.o`:
```bash
# Created and executed memory cleanup script:
/home/user_nuel21/kernel-work/clean_system_memory.sh

# Tuned .config to replace bloated inline KASAN with outline KASAN, frame pointers, and remove uncompressed DWARF tables:
./scripts/config -d CONFIG_KASAN_INLINE \
                 -e CONFIG_KASAN_OUTLINE \
                 -e CONFIG_UNWINDER_FRAME_POINTER \
                 -d CONFIG_UNWINDER_ORC \
                 -d CONFIG_DEBUG_INFO_DWARF4 \
                 -d CONFIG_DEBUG_INFO_DWARF5 \
                 -e CONFIG_DEBUG_INFO_NONE \
                 -d CONFIG_KCOV
make LD=ld.lld olddefconfig
```

### D. Kernel Compilation
```bash
cd /home/user_nuel21/kernel-work/linux-stable
make LD=ld.lld -j6 bzImage
```

### E. Booting in `virtme-ng` and Executing Reproducer
```bash
# Clean previous virtme cached modules:
rm -rf /home/user_nuel21/kernel-work/linux-stable/.virtme_mods

# Launch virtme-ng VM with the built kernel and execute reproducer:
vng --verbose --run arch/x86/boot/bzImage \
    --skip-modules \
    --cpus 2 \
    --memory 2G \
    --append "panic_on_warn=0 acpi=noirq pci=noacpi" \
    --rwdir /home/user_nuel21/kernel-work \
    --exec "/home/user_nuel21/kernel-work/repro-genl-hung/repro"
```

---

## 3. Bug Root Cause & Lock Contention Interpretation

### The Syzbot Call Stack & Lock Graph
The syzbot report flagged:
```text
INFO: task syz-executor328:5631 blocked for more than 143 seconds.
      Not tainted syzkaller #0
task:syz-executor328 state:D stack:24144 pid:5631 tgid:5631 ppid:5627
Call Trace:
 <TASK>
 __schedule+0x16dc/0x5500 kernel/sched/core.c:7234
 rt_mutex_slowlock+0x2d4/0x780 kernel/locking/rtmutex.c:1827
 mutex_lock_nested+0x168/0x1d0 kernel/locking/rtmutex_api.c:578
 genl_lock net/netlink/genetlink.c:35 [inline]
 genl_op_lock net/netlink/genetlink.c:60 [inline]
 genl_rcv_msg+0x10b/0x7a0 net/netlink/genetlink.c:1208
 netlink_rcv_skb+0x226/0x4a0 net/netlink/af_netlink.c:2556
 genl_rcv+0x28/0x40 net/netlink/genetlink.c:1218
 ...
```

### Held Locks Across System at Time of Hung Task:
1. **`syz-executor328/5629`** acquired:
   - `cb_lock`
   - `genl_mutex` (via `genl_lock` in `genl_rcv_msg`)
   - `rtnl_mutex` (via `wiphy_register`)
   - Attempting to acquire: `rdev->wiphy.mtx` (via `reg_process_self_managed_hints`)
2. **`kworker/0:3/5642` (`reg_check_chans_work`)**:
   - Acquired: `rtnl_mutex` (inside `reg_check_chans_work`)
   - In `reg_leave_invalid_chans()`: iterates all `rdev`s and attempts to acquire each `scoped_guard(wiphy, wiphy)` (`rdev->wiphy.mtx`).
3. **`kworker/u8:9` (`cfg80211_wiphy_work`)**:
   - Acquired: `rdev->wiphy.mtx`
   - Processing single BSS data and lock acquisitions.
4. **`syz-executor328/5631`**:
   - Enters `genl_rcv_msg()` and tries to acquire `genl_mutex` (which is held by `5629` waiting on `rtnl`/`wiphy.mtx`).

### Why the Task Hung:
In unpatched kernels, `reg_check_chans_work()` held the global **`rtnl_lock()`** across the entire regulatory enforcement iteration over all wireless devices (`for_each_rdev(rdev)`). This blocked `wiphy_register()` and other callers from releasing or acquiring RTNL while concurrently contending on `rdev->wiphy.mtx` and `genl_mutex`. Consequently, all generic netlink requests (`genl_rcv_msg`) queued behind `genl_mutex` and hung in `D` state for >143 seconds.

---

## 4. The Fix Applied Upstream

In upstream commit **`f4e72e375807`** (*"wifi: cfg80211: reduce RTNL holding in regulatory enforcement"* by Johannes Berg):
1. **Removed `rtnl_lock()` from `reg_check_chans_work()`**:
   - Switched device list traversal to RCU (`list_for_each_entry_rcu(rdev, &cfg80211_rdev_list, list)`).
   - Queues per-wiphy works (`wiphy_work_queue(&rdev->wiphy, &rdev->reg_check_chans_wk)`), avoiding global RTNL serialization.
2. **Isolated NAN Teardown**:
   - Only NAN interfaces require RTNL (to close dependent `NAN_DATA` interfaces), which are handled separately via `reg_leave_nan_wk`.
   - All other interfaces use `cfg80211_leave_locked(rdev, wdev, -1)` under `wiphy->mtx` without holding `rtnl_mutex`.
