# Case Study: How Syzbot Deadlock Bugs are Investigated and Fixed

## 1. Case Study Overview

- **Syzbot Bug:** [INFO: task hung in genl_rcv_msg](https://syzkaller.appspot.com/bug?extid=85d0bec020d805014a3a)
- **Fix Commit:** [`22f8aa35964e8f2ab026578f45befc9605fd1b28`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=22f8aa35964e8f2ab026578f45befc9605fd1b28)
- **Subsystem:** TIPC (`net/tipc/netlink_compat.c`)
- **Author:** Helen Koike <koike@igalia.com>

---

## 2. Step-by-Step Breakdown: How the Developer Solved It

### Step A: Identify the "Holding" Task vs the "Waiting" Tasks
In syzbot hung task reports, multiple tasks will show as blocked in `state:D`. 

#### How to Pinpoint the Culprit (The Forensic Method):
1. **Check the Process States (`state:D` vs Active Execution):**
   - Victims (`syz-executor345:5999`, `5996`, `6006`, `6008`) are all sleeping in `state:D` inside `__schedule` -> `__mutex_lock`. They are waiting in line for `genl_mutex` / `cb_lock`.
2. **Check the Lockdep Dump ("Showing all locks held in the system"):**
   - Notice that **PID 5997** holds `cb_lock` and `genl_mutex`.
   - PID 5997 does **not** have a `state:D` hung task stack because it was not sleeping—it was actively executing on the CPU for the entire duration!
3. **Check the NMI Backtrace:**
   - The watchdog sent an NMI interrupt to CPU 1 and captured PID 5997 right in the middle of executing:
   ```text
   CPU: 1 Comm: syz-executor345 (PID 5997)
   Call Trace:
     __tipc_nl_compat_dumpit+0x4bf/0xbf0 net/tipc/netlink_compat.c:224
     tipc_nl_compat_dumpit+0x4fc/0x740 net/tipc/netlink_compat.c:318
     tipc_nl_compat_recv+0xdaa/0x14c0 net/tipc/netlink_compat.c:1321
     genl_rcv_msg+0xb14/0xec0
   ```
   PID 5997 acquired `genl_mutex` in `genl_rcv_msg()`, entered `__tipc_nl_compat_dumpit()`, and spun in an infinite loop without releasing the lock.

---

### Step B: Inspect the Code for Infinite Loops or Missing Unlocks
Looking at the offending function `__tipc_nl_compat_dumpit`:
```c
// BEFORE THE FIX:
static int __tipc_nl_compat_dumpit(struct tipc_nl_compat_cmd_dump *cmd, ...)
{
    ...
    while (len) {
        ...
        len = (*cmd->dumpit)(buf, &cb);
        nlmsg_for_each_msg(nlmsg, nlmsg_hdr(buf), len, rem) {
            ...
        }
    }
}
```
* **The Root Cause:** When `cmd->dumpit` encountered an error, it returned a **negative error code** (e.g. `-EINVAL` / `-EMSGSIZE`).
* In C, `while (len)` checks if `len != 0`. Because negative numbers are non-zero (`-EINVAL != 0`), the loop condition evaluated to **true forever**!
* The thread looped infinitely inside kernel space holding `genl_mutex`, starving all other netlink tasks until `khungtaskd` panicked.

---

### Step C: The Fix
The developer added an explicit error check to break out and propagate negative return values:

```diff
--- a/net/tipc/netlink_compat.c
+++ b/net/tipc/netlink_compat.c
@@ -221,6 +221,10 @@ static int __tipc_nl_compat_dumpit(struct tipc_nl_compat_cmd_dump *cmd,
 		int rem;
 
 		len = (*cmd->dumpit)(buf, &cb);
+		if (len < 0) {
+			err = len;
+			goto err_out;
+		}
 
 		nlmsg_for_each_msg(nlmsg, nlmsg_hdr(buf), len, rem) {
 			err = nlmsg_parse_deprecated(nlmsg, GENL_HDRLEN,
```

---

## 3. Applying this Methodology to Our Bug (`bd2d5eb2727b2ec84c0650bebbbec0f4c91664fc`)

### Step 1: Examine the Lock Chain from our Repro
From our trace:
* `repro:5611` holds `cb_lock` and `rtnl_mutex` via `nl80211_pre_doit()`.
* `kworker:9` holds `rtnl_mutex` and `&rdev->wiphy.mtx` in `reg_check_chans_work`.
* `kworker:5625` (netns cleanup) is waiting on `rtnl_mutex` in `wiphy_unregister()`.
* `kworker:36` and `kworker:44` (`cfg80211_wiphy_work`) are holding `&rdev->wiphy.mtx` and waiting in `tasklet_sync_callback.cb_lock` / softirq.

### Next Steps to Solve Our Bug:
1. Identify the ABBA deadlock / circular dependency between:
   - `rtnl_mutex`
   - `rdev->wiphy.mtx`
   - `netns / wiphy_unregister`
   - `tasklet / event tracing`
2. Trace the exact call path in `net/wireless/` (`cfg80211` / `mac80211_hwsim`) where lock inversion or unreleased lock occurs during namespace exit.
3. Formulate the patch, compile inside the kernel tree, and re-test with `./repro`.

---

### Notice that:

  1. Lockdep lists PID 5997 as one of the active owners holding genl_mutex and cb_lock.
  2. Unlike the other tasks (5999, 5996, 6006, 6008), PID 5997 does NOT have a hung task trace in state:D. Why? Because PID 5997 was never
  sleeping/blocked—it was actively executing code in user/kernel CPU context for the entire 143+ seconds without yielding!
  ──────
  ### Clue 3: The NMI Backtrace (Catching the CPU in the Act)

  When khungtaskd detects that the system has hung for >143 seconds, it sends a hardware Non-Maskable Interrupt (NMI) to every other CPU core to freeze
  them and snapshot their current instruction pointer (RIP):

    Sending NMI from CPU 0 to CPUs 1:
    NMI backtrace for cpu 1
    CPU: 1 UID: 0 PID: 5997 Comm: syz-executor345
    RIP: 0010:__nla_validate_parse+0x10/0x3090 lib/nlattr.c:609
    Call Trace:
     <TASK>
     __nla_parse+0x40/0x60 lib/nlattr.c:732
     tipc_nl_publ_dump+0x290/0xde0 net/tipc/socket.c:3791
     __tipc_nl_compat_dumpit+0x4bf/0xbf0 net/tipc/netlink_compat.c:224
     tipc_nl_compat_dumpit+0x4fc/0x740 net/tipc/netlink_compat.c:318
     tipc_nl_compat_recv+0xdaa/0x14c0 net/tipc/netlink_compat.c:1321
     genl_rcv_msg+0xb14/0xec0 net/netlink/genetlink.c:1210

  1. CPU 1 was caught mid-flight running PID 5997 at line 224 of netlink_compat.c.
  2. It entered genl_rcv_msg(), acquired genl_mutex, entered __tipc_nl_compat_dumpit(), and never exited.
  3. Because it was consuming 100% CPU in an infinite loop inside __tipc_nl_compat_dumpit(), it never gave up the lock, causing all subsequent Netlink
  requests (PIDs 5999, 5996, 6006, 6008) to back up in state:D forever.
  ──────
  ### Summary Checklist for Deadlock Triage

   Question                        │ Where to look in the log
  ─────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   Who is waiting?                 │ Look for tasks with state:D stuck in __mutex_lock / schedule().
   What lock are they waiting for? │ Look at the lock passed to mutex_lock (e.g. genl_mutex or rtnl_mutex).
   Who is holding the lock?        │ Check Showing all locks held in the system:.
   What is the holder doing?       │ Look at the NMI backtrace for the other CPU core to see what function the holder is running at the moment the
