# Syzbot Bug Reproduction: Blocked Task / Deadlock Call Trace

- **Bug Link:** https://syzkaller.appspot.com/bug?id=bd2d5eb2727b2ec84c0650bebbbec0f4c91664fc
- **Target Kernel Commit:** `8d3ae59288f1`
- **Issue:** `INFO: task hung in genl_rcv_msg` / `rtnl_mutex` lock contention leading to blocked tasks in `state:D` (`TASK_UNINTERRUPTIBLE`).

---

## First Call Trace (`kworker/u8:1`)

```text
[  538.239009][   T42] INFO: task kworker/u8:1:14 blocked for more than 143 seconds.
[  538.239154][   T42]       Tainted: G        W           syzkaller #0
[  538.239200][   T42] "echo 0 > /proc/sys/kernel/hung_task_timeout_secs" disables this message.
[  538.239245][   T42] task:kworker/u8:1    state:D stack:21072 pid:14    tgid:14    ppid:2      task_flags:0x4208060 flags:0x00080000
[  538.239608][   T42] Workqueue: ipv6_addrconf addrconf_dad_work
[  538.240289][   T42] Call Trace:
[  538.240378][   T42]  <TASK>
[  538.240907][   T42]  __schedule+0x16dc/0x5500
[  538.257078][   T42]  ? trace_event_buffer_reserve+0x249/0x2d0
[  538.336819][   T42]  ? __pfx_trace_event_raw_event_lock+0x10/0x10
[  538.337653][   T42]  ? __pfx___schedule+0x10/0x10
[  538.339357][   T42]  rt_mutex_schedule+0x76/0xf0
[  538.361404][   T42]  rt_mutex_slowlock_block+0x55c/0x680
[  538.462548][   T42]  rt_mutex_slowlock+0x2d4/0x780
[  538.463309][   T42]  ? rt_mutex_slowlock+0x1f2/0x780
[  538.550463][   T42]  ? __pfx_rt_mutex_slowlock+0x10/0x10
[  538.551354][   T42]  ? mutex_lock_nested+0x152/0x1d0
[  538.552187][   T42]  ? _raw_spin_unlock_irqrestore+0x30/0x80
[  538.552447][   T42]  ? addrconf_dad_work+0x123/0x16e0
[  538.552555][   T42]  mutex_lock_nested+0x168/0x1d0
[  538.552754][   T42]  ? addrconf_dad_work+0x123/0x16e0
[  538.667381][   T42]  addrconf_dad_work+0x123/0x16e0
[  538.667886][   T42]  ? __pfx_addrconf_dad_work+0x10/0x10
[  538.668690][   T42]  ? __pfx_trace_event_raw_event_workqueue_execute_start+0x10/0x10
[  538.761211][   T42]  ? __pfx_addrconf_dad_work+0x10/0x10
[  538.761585][   T42]  ? process_scheduled_works+0xa20/0x14e0
[  538.762188][   T42]  ? rcu_is_watching+0x15/0xb0
[  538.762707][   T42]  ? process_scheduled_works+0xa20/0x14e0
[  538.762969][   T42]  process_scheduled_works+0xa8e/0x14e0
[  538.878150][   T42]  ? __pfx_process_scheduled_works+0x10/0x10
[  538.947622][   T42]  ? assign_work+0x3cf/0x5d0
[  538.948801][   T42]  worker_thread+0xa47/0xfb0
[  538.950759][   T42]  kthread+0x388/0x470
[  538.951167][   T42]  ? __pfx_worker_thread+0x10/0x10
[  538.951468][   T42]  ? __pfx_kthread+0x10/0x10
[  538.951830][   T42]  ret_from_fork+0x514/0xb70
[  538.952362][   T42]  ? __pfx_ret_from_fork+0x10/0x10
[  538.952702][   T42]  ? __switch_to+0xc89/0x1420
[  538.953318][   T42]  ? __pfx_kthread+0x10/0x10
[  538.953566][   T42]  ret_from_fork_asm+0x1a/0x30
[  538.957714][   T42]  </TASK>
```

---

## Subsequent Contended Traces (`repro` & `cleanup_net`)

```text
[  538.958449][   T42] INFO: task repro:5615 blocked for more than 144 seconds.
[  538.958489][   T42]       Tainted: G        W           syzkaller #0
[  538.958520][   T42] "echo 0 > /proc/sys/kernel/hung_task_timeout_secs" disables this message.
[  538.958610][   T42] task:repro           state:D stack:23472 pid:5615  tgid:5615  ppid:5610   task_flags:0x400140 flags:0x00080800
[  538.958938][   T42] Call Trace:
[  538.958976][   T42]  <TASK>
[  538.959462][   T42]  __schedule+0x16dc/0x5500
...
[  539.750870][   T42]  rtnl_getlink+0xb9a/0x1260
...
[  540.501985][   T42]  do_syscall_64+0x174/0x580
[  540.514928][   T42]  entry_SYSCALL_64_after_hwframe+0x77/0x7f
[  540.754951][   T42]  </TASK>
```

---

## Locks Held at Hang Time

```text
Showing all locks held in the system:
4 locks held by kworker/0:0/9:
 #2: ffffffff8f5ac938 (rtnl_mutex){+.+.}-{4:4}, at: reg_check_chans_work+0xac/0x1110
 #3: ffff8880265208d8 (&rdev->wiphy.mtx){+.+.}-{4:4}, at: reg_check_chans_work+0x1a1/0x1110

2 locks held by repro/5611:
 #0: ffffffff8f61dca0 (cb_lock){++++}-{4:4}, at: genl_rcv+0x19/0x40
 #1: ffffffff8f5ac938 (rtnl_mutex){+.+.}-{4:4}, at: nl80211_pre_doit+0x5e/0x890

4 locks held by kworker/u8:2/5625:
 #2: ffffffff8f59dda0 (pernet_ops_rwsem){++++}-{4:4}, at: cleanup_net+0xf5/0x810
 #3: ffffffff8f5ac938 (rtnl_mutex){+.+.}-{4:4}, at: wiphy_unregister+0x274/0xb10
```







> [  538.239009][   T42] INFO: task kworker/u8:1:14 blocked for more than 143 seconds.
  [  538.239154][   T42]       Tainted: G        W           syzkaller #0
  [  538.239200][   T42] "echo 0 > /proc/sys/kernel/hung_task_timeout_secs" disables this message.
  [  538.239245][   T42] task:kworker/u8:1    state:D stack:21072 pid:14    tgid:14    ppid:2      task_flags:0x4208060
  flags:0x00080000
  [  538.239608][   T42] Workqueue: ipv6_addrconf addrconf_dad_work
  [  538.240289][   T42] Call Trace:
  [  538.240378][   T42]  <TASK>
  [  538.240907][   T42]  __schedule+0x16dc/0x5500
  [  538.257078][   T42]  ? trace_event_buffer_reserve+0x249/0x2d0
  [  538.336819][   T42]  ? __pfx_trace_event_raw_event_lock+0x10/0x10
  [  538.337653][   T42]  ? __pfx___schedule+0x10/0x10
  [  538.339357][   T42]  rt_mutex_schedule+0x76/0xf0
  [  538.361404][   T42]  rt_mutex_slowlock_block+0x55c/0x680
  [  538.462548][   T42]  rt_mutex_slowlock+0x2d4/0x780
  [  538.463309][   T42]  ? rt_mutex_slowlock+0x1f2/0x780
  [  538.550463][   T42]  ? __pfx_rt_mutex_slowlock+0x10/0x10
  [  538.551354][   T42]  ? mutex_lock_nested+0x152/0x1d0
  [  538.552187][   T42]  ? _raw_spin_unlock_irqrestore+0x30/0x80
  [  538.552447][   T42]  ? addrconf_dad_work+0x123/0x16e0
  [  538.552555][   T42]  mutex_lock_nested+0x168/0x1d0
  [  538.552754][   T42]  ? addrconf_dad_work+0x123/0x16e0
  [  538.667381][   T42]  addrconf_dad_work+0x123/0x16e0
  [  538.667886][   T42]  ? __pfx_addrconf_dad_work+0x10/0x10
  [  538.668690][   T42]  ? __pfx_trace_event_raw_event_workqueue_execute_start+0x10/0x10
  [  538.761211][   T42]  ? __pfx_addrconf_dad_work+0x10/0x10
  [  538.761585][   T42]  ? process_scheduled_works+0xa20/0x14e0
  [  538.762188][   T42]  ? rcu_is_watching+0x15/0xb0
  [  538.762707][   T42]  ? process_scheduled_works+0xa20/0x14e0
  [  538.762969][   T42]  process_scheduled_works+0xa8e/0x14e0
  [  538.878150][   T42]  ? __pfx_process_scheduled_works+0x10/0x10
  [  538.947622][   T42]  ? assign_work+0x3cf/0x5d0
  [  538.948801][   T42]  worker_thread+0xa47/0xfb0
  [  538.950759][   T42]  kthread+0x388/0x470
  [  538.951167][   T42]  ? __pfx_worker_thread+0x10/0x10
  [  538.951468][   T42]  ? __pfx_kthread+0x10/0x10
  [  538.951830][   T42]  ret_from_fork+0x514/0xb70
  [  538.952362][   T42]  ? __pfx_ret_from_fork+0x10/0x10
  [  538.952702][   T42]  ? __switch_to+0xc89/0x1420
  [  538.953318][   T42]  ? __pfx_kthread+0x10/0x10
  [  538.953566][   T42]  ret_from_fork_asm+0x1a/0x30
  [  538.957714][   T42]  </TASK>
  [  538.958449][   T42] INFO: task repro:5615 blocked for more than 144 seconds.
  [  538.958489][   T42]       Tainted: G        W           syzkaller #0
  [  538.958520][   T42] "echo 0 > /proc/sys/kernel/hung_task_timeout_secs" disables this message.
  [  538.958610][   T42] task:repro           state:D stack:23472 pid:5615  tgid:5615  ppid:5610   task_flags:0x400140
  flags:0x00080800
  [  538.958938][   T42] Call Trace:
  [  538.958976][   T42]  <TASK>
  [  538.959462][   T42]  __schedule+0x16dc/0x5500
  [  538.960732][   T42]  ? trace_event_buffer_reserve+0x249/0x2d0
  [  538.961764][   T42]  ? __pfx_trace_event_raw_event_lock+0x10/0x10
  [  538.963160][   T42]  ? __pfx___schedule+0x10/0x10
  [  539.282253][   T42]  rt_mutex_schedule+0x76/0xf0
  [  539.282964][   T42]  rt_mutex_slowlock_block+0x55c/0x680
  [  539.383072][   T42]  rt_mutex_slowlock+0x2d4/0x780
  [  539.383726][   T42]  ? rt_mutex_slowlock+0x1f2/0x780
  [  539.484678][   T42]  ? __pfx_rt_mutex_slowlock+0x10/0x10
  [  539.486187][   T42]  ? rtnl_getlink+0xb9a/0x1260
  [  539.672564][   T42]  ? rtnl_getlink+0xb9a/0x1260
  [  539.673210][   T42]  ? rtnl_getlink+0xb9a/0x1260
  [  539.673350][   T42]  mutex_lock_nested+0x168/0x1d0
  [  539.750870][   T42]  rtnl_getlink+0xb9a/0x1260
  [  539.751264][   T42]  ? rtnl_getlink+0x865/0x1260
  [  539.751878][   T42]  ? __pfx_rtnl_getlink+0x10/0x10
  [  539.795015][   T42]  ? rb_commit+0x784/0x7e0
  [  539.858339][   T42]  ? rtnetlink_rcv_msg+0x1c9/0xc00
  [  539.858915][   T42]  ? rcu_read_unlock+0x87/0xa0
  [  539.860193][   T42]  ? __pfx_rtnl_getlink+0x10/0x10
  [  539.860284][   T42]  rtnetlink_rcv_msg+0x802/0xc00
  [  539.860746][   T42]  ? rtnetlink_rcv_msg+0x1c9/0xc00
  [  539.861084][   T42]  ? __pfx_rtnetlink_rcv_msg+0x10/0x10
  [  539.861626][   T42]  ? trace_event_buffer_commit+0x258/0x7a0
  [  539.862754][   T42]  netlink_rcv_skb+0x226/0x4a0
  [  539.863176][   T42]  ? __pfx_rtnetlink_rcv_msg+0x10/0x10
  [  539.863455][   T42]  ? __pfx_netlink_rcv_skb+0x10/0x10
  [  539.977563][   T42]  ? netlink_deliver_tap+0x2e/0x1b0
  [  540.394985][   T42]  ? netlink_deliver_tap+0x2e/0x1b0
  [  540.395513][   T42]  netlink_unicast+0x7f5/0x990
  [  540.396479][   T42]  netlink_sendmsg+0x813/0xb40
  [  540.396723][   T42]  ? __pfx_trace_event_raw_event_lock+0x10/0x10
  [  540.409744][   T42]  ? __pfx_netlink_sendmsg+0x10/0x10
  [  540.410371][   T42]  ? tomoyo_socket_sendmsg_permission+0x1e0/0x300
  [  540.411270][   T42]  ? __pfx_netlink_sendmsg+0x10/0x10
  [  540.476044][   T42]  sock_sendmsg_nosec+0x13a/0x180
  [  540.476608][   T42]  __sys_sendto+0x41e/0x5d0
  [  540.477315][   T42]  ? __pfx___sys_sendto+0x10/0x10
  [  540.487017][   T42]  ? trace_syscall_enter+0x5b/0x100
  [  540.501062][   T42]  __x64_sys_sendto+0xde/0x100
  [  540.501444][   T42]  ? entry_SYSCALL_64_after_hwframe+0x77/0x7f
  [  540.501985][   T42]  do_syscall_64+0x174/0x580
  [  540.502354][   T42]  ? entry_SYSCALL_64_after_hwframe+0x77/0x7f
  [  540.514160][   T42]  ? clear_bhb_loop+0x70/0xc0
  [  540.514928][   T42]  entry_SYSCALL_64_after_hwframe+0x77/0x7f
  [  540.617991][   T42] RIP: 0033:0x424087
  [  540.618384][   T42] RSP: 002b:00007ffc555de9c8 EFLAGS: 00000202 ORIG_RAX: 000000000000002c
  [  540.618577][   T42] RAX: ffffffffffffffda RBX: 0000000000000001 RCX: 0000000000424087
  [  540.618624][   T42] RDX: 0000000000000020 RSI: 00000000004b8bb0 RDI: 0000000000000004
  [  540.618706][   T42] RBP: 00007ffc555dea30 R08: 00007ffc555dea0c R09: 000000000000000c
  [  540.618863][   T42] R10: 0000000000000000 R11: 0000000000000202 R12: 00007ffc555deca8
  [  540.618944][   T42] R13: 00007ffc555decb8 R14: 00000000004b2ea8 R15: 0000000000000001
  [  540.754951][   T42]  </TASK>
  [  540.755545][   T42] INFO: task kworker/u8:2:5625 blocked for more than 145 seconds.
  [  540.755604][   T42]       Tainted: G        W           syzkaller #0
  [  540.755628][   T42] "echo 0 > /proc/sys/kernel/hung_task_timeout_secs" disables this message.
  [  540.755650][   T42] task:kworker/u8:2    state:D stack:18992 pid:5625  tgid:5625  ppid:2      task_flags:0x4208060
  flags:0x00080000
  [  540.755922][   T42] Workqueue: netns cleanup_net
  [  540.756035][   T42] Call Trace:
  [  540.756072][   T42]  <TASK>
  [  540.756434][   T42]  __schedule+0x16dc/0x5500
  [  540.757951][   T42]  ? trace_event_buffer_reserve+0x249/0x2d0
  [  540.759009][   T42]  ? __pfx_trace_event_raw_event_lock+0x10/0x10
  [  540.759617][   T42]  ? __pfx___schedule+0x10/0x10
  [  540.761313][   T42]  rt_mutex_schedule+0x76/0xf0
  [  540.761711][   T42]  rt_mutex_slowlock_block+0x55c/0x680
  [  540.763394][   T42]  rt_mutex_slowlock+0x2d4/0x780
  [  540.763874][   T42]  ? rt_mutex_slowlock+0x1f2/0x780
  [  540.787953][   T42]  ? __pfx_rt_mutex_slowlock+0x10/0x10
  [  540.789618][   T42]  ? wiphy_unregister+0x274/0xb10
  [  540.916961][   T42]  ? wiphy_unregister+0x274/0xb10
  [  540.917983][   T42]  ? wiphy_unregister+0x274/0xb10
  [  540.918142][   T42]  mutex_lock_nested+0x168/0x1d0
  [  540.918558][   T42]  wiphy_unregister+0x274/0xb10
  [  540.919180][   T42]  ? __pfx_wiphy_unregister+0x10/0x10
  [  540.919469][   T42]  ? kasan_quarantine_put+0xbb/0x1f0
  [  541.020888][   T42]  ? lockdep_hardirqs_on+0x7a/0x110
  [  541.021662][   T42]  ? ieee80211_unregister_hw+0x144/0x2c0
  [  541.083157][   T42]  ieee80211_unregister_hw+0x1e2/0x2c0
  [  541.096067][   T42]  mac80211_hwsim_del_radio+0x28a/0x4a0
  [  541.097233][   T42]  ? __pfx_mac80211_hwsim_del_radio+0x10/0x10
  [  541.097423][   T42]  ? __local_bh_enable_ip+0x1ae/0x2b0
  [  541.097645][   T42]  ? lockdep_hardirqs_on+0x7a/0x110
  [  541.122663][   T42]  hwsim_exit_net+0xea6/0xf70
  [  541.123017][   T42]  ? hwsim_exit_net+0xc2/0xf70
  [  541.123570][   T42]  ? __pfx_hwsim_exit_net+0x10/0x10
  [  541.186442][   T42]  ? __ip_vs_dev_cleanup_batch+0x238/0x260
  [  541.187240][   T42]  ops_undo_list+0x43d/0x8d0
  [  541.187869][   T42]  ? __pfx_ops_undo_list+0x10/0x10
  [  541.187975][   T42]  ? rt_spin_unlock+0x157/0x200
  [  541.188482][   T42]  ? idr_destroy+0x21b/0x2a0
  [  541.218289][   T42]  ? rt_spin_unlock+0x163/0x200
  [  541.218977][   T42]  cleanup_net+0x575/0x810
  [  541.219570][   T42]  ? __pfx_cleanup_net+0x10/0x10
  [  541.220092][   T42]  ? rcu_is_watching+0x15/0xb0
  [  541.300712][   T42]  ? process_scheduled_works+0xa20/0x14e0
  [  541.300918][   T42]  process_scheduled_works+0xa8e/0x14e0
  [  541.375319][   T42]  ? __pfx_process_scheduled_works+0x10/0x10
  [  541.375951][   T42]  ? assign_work+0x3cf/0x5d0
  [  541.376829][   T42]  worker_thread+0xa47/0xfb0
  [  541.510310][   T42]  ? __kthread_parkme+0x71/0x1f0
  [  541.511992][   T42]  kthread+0x388/0x470
  [  541.512237][   T42]  ? __pfx_worker_thread+0x10/0x10
  [  541.512352][   T42]  ? __pfx_kthread+0x10/0x10
  [  541.607702][   T42]  ret_from_fork+0x514/0xb70
  [  541.608081][   T42]  ? __pfx_ret_from_fork+0x10/0x10
  [  541.608414][   T42]  ? __switch_to+0xc89/0x1420
  [  541.609317][   T42]  ? __pfx_kthread+0x10/0x10
  [  541.609665][   T42]  ret_from_fork_asm+0x1a/0x30
  [  541.722723][   T42]  </TASK>
  [  541.723159][   T42]
  [  541.723159][   T42] Showing all locks held in the system:
  [  541.723282][   T42] 4 locks held by kworker/0:0/9:
  [  541.821192][   T42]  #0: ffff88801a46a538 ((wq_completion)events_power_efficient){+.+.}-{0:0}, at:
  process_scheduled_works+0xa20/0x14e0
  [  541.895259][   T42]  #1: ffffc900000bfc40 ((reg_check_chans).work){+.+.}-{0:0}, at:
  process_scheduled_works+0xa20/0x14e0
  [  541.895904][   T42]  #2: ffffffff8f5ac938 (rtnl_mutex){+.+.}-{4:4}, at: reg_check_chans_work+0xac/0x1110
  [  541.896519][   T42]  #3: ffff8880265208d8 (&rdev->wiphy.mtx){+.+.}-{4:4}, at: reg_check_chans_work+0x1a1/0x1110
  [  541.897330][   T42] 3 locks held by kworker/u8:1/14:
  [  541.897443][   T42]  #0: ffff88802c17d938 ((wq_completion)ipv6_addrconf){+.+.}-{0:0}, at:
  process_scheduled_works+0xa20/0x14e0
  [  541.898019][   T42]  #1: ffffc9000010fc40 ((work_completion)(&(&ifa->dad_work)->work)){+.+.}-{0:0}, at:
  process_scheduled_works+0xa20/0x14e0
  [  541.898248][   T42]  #2: ffffffff8f5ac938 (rtnl_mutex){+.+.}-{4:4}, at: addrconf_dad_work+0x123/0x16e0
  [  541.898666][   T42] 5 locks held by ksoftirqd/0/15:
  [  541.949648][   T42] 3 locks held by ktimers/0/16:
  [  541.949703][   T42]  #0: ffffffff8e059260 (local_bh){.+.+}-{1:3}, at: __local_bh_disable_ip+0x3c/0x420
  [  541.950161][   T42]  #1: ffffffff8e1c3040 (rcu_read_lock){....}-{1:3}, at: __local_bh_disable_ip+0x3c/0x420
  [  542.127500][   T42]  #2: ffff8880628284f8 (&base->softirq_expiry_lock){+...}-{3:3}, at:
  hrtimer_run_softirq+0x7f/0x260
  [  542.128501][   T42] 4 locks held by pr/legacy/17:
  [  542.129226][   T42] 4 locks held by rcuc/1/28:
  [  542.129360][   T42] 6 locks held by ksoftirqd/1/30:
  [  542.129497][   T42] 6 locks held by kworker/u9:0/33:
  [  542.129635][   T42] 7 locks held by kworker/u10:0/34:
  [  542.129776][   T42] 5 locks held by kworker/u9:1/36:
  [  542.129919][   T42]  #0: ffff88801a4ac138 ((wq_completion)events_unbound){+.+.}-{0:0}, at:
  process_scheduled_works+0xa20/0x14e0
  [  542.239542][   T42]  #1: ffffc9000068fc40 ((work_completion)(&rdev->wiphy_work)){+.+.}-{0:0}, at:
  process_scheduled_works+0xa20/0x14e0
  [  542.239918][   T42]  #2: ffff88810f9908d8 (&rdev->wiphy.mtx){+.+.}-{4:4}, at: cfg80211_wiphy_work+0xb4/0x420
  [  542.240912][   T42]  #3: ffffffff8e1c3040 (rcu_read_lock){....}-{1:3}, at: __local_bh_disable_ip+0x3c/0x420
  [  542.241628][   T42]  #4: ffff888135e241a8 (tasklet_sync_callback.cb_lock){+...}-{3:3}, at:
  tasklet_action_common+0xc5/0x600
  [  542.315409][   T42] 6 locks held by kworker/u9:2/37:
  [  542.315512][   T42] 1 lock held by khungtaskd/42:
  [  542.315545][   T42]  #0: ffffffff8e1c3040 (rcu_read_lock){....}-{1:3}, at: debug_show_all_locks+0x2e/0x180
  [  542.315888][   T42] 5 locks held by kworker/u10:1/44:
  [  542.315939][   T42]  #0: ffff88801a4ac138 ((wq_completion)events_unbound){+.+.}-{0:0}, at:
  process_scheduled_works+0xa20/0x14e0
  [  542.316458][   T42]  #1: ffffc9000072fc40 ((work_completion)(&rdev->wiphy_work)){+.+.}-{0:0}, at:
  process_scheduled_works+0xa20/0x14e0
  [  542.317003][   T42]  #2: ffff8880261608d8 (&rdev->wiphy.mtx){+.+.}-{4:4}, at: cfg80211_wiphy_work+0xb4/0x420
  [  542.317689][   T42]  #3: ffffffff8e1c3040 (rcu_read_lock){....}-{1:3}, at: __local_bh_disable_ip+0x3c/0x420
  [  542.398180][   T42]  #4: ffff888135e241a8 (tasklet_sync_callback.cb_lock){+...}-{3:3}, at:
  tasklet_action_common+0xc5/0x600
  [  542.398553][   T42] 2 locks held by kworker/u10:3/60:
  [  542.398671][   T42] 3 locks held by kworker/1:2/812:
  [  542.398741][   T42] 8 locks held by kworker/u10:6/989:
  [  542.398809][   T42] 2 locks held by kworker/u10:7/1002:
  [  542.398922][   T42] 3 locks held by kworker/u9:13/1934:
  [  542.399363][   T42] 6 locks held by kworker/u10:9/3342:
  [  542.399440][   T42] 2 locks held by klogd/4955:
  [  542.399519][   T42] 2 locks held by repro/5611:
  [  542.399596][   T42]  #0: ffffffff8f61dca0 (cb_lock){++++}-{4:4}, at: genl_rcv+0x19/0x40
  [  542.400302][   T42]  #1: ffffffff8f5ac938 (rtnl_mutex){+.+.}-{4:4}, at: nl80211_pre_doit+0x5e/0x890
  [  542.401124][   T42] 1 lock held by repro/5615:
  [  542.401518][   T42]  #0: ffffffff8f5ac938 (rtnl_mutex){+.+.}-{4:4}, at: rtnl_getlink+0xb9a/0x1260
  [  542.401836][   T42] 4 locks held by kworker/u8:2/5625:
  [  542.401893][   T42]  #0: ffff88801b6e8138 ((wq_completion)netns){+.+.}-{0:0}, at:
  process_scheduled_works+0xa20/0x14e0
  [  542.402414][   T42]  #1: ffffc90004727c40 (net_cleanup_work){+.+.}-{0:0}, at: process_scheduled_works+0xa20/0x14e0
  [  542.402976][   T42]  #2: ffffffff8f59dda0 (pernet_ops_rwsem){++++}-{4:4}, at: cleanup_net+0xf5/0x810
  [  542.403652][   T42]  #3: ffffffff8f5ac938 (rtnl_mutex){+.+.}-{4:4}, at: wiphy_unregister+0x274/0xb10
  [  542.405950][   T42] 6 locks held by repro/5626:
  [  542.405992][   T42]  #0: ffff888103e9c500 (sb_writers#10){.+.+}-{0:0}, at: vfs_write+0x231/0xbb0
  [  542.406451][   T42]  #1: ffffffff8e236598 (event_mutex){+.+.}-{4:4}, at: system_enable_write+0x25b/0x360
  [  542.406909][   T42]  #2: ffffffff8e225238 (tracepoints_mutex){+.+.}-{4:4}, at: tracepoint_probe_register+0x3f/0x90
  [  542.407496][   T42]  #3: ffffffff8e051bb0 (cpu_hotplug_lock){++++}-{0:0}, at: __static_call_update+0x9b/0x620
  [  542.408247][   T42]  #4: ffffffff8e28d698 (static_call_mutex){+.+.}-{4:4}, at: __static_call_update+0xa9/0x620
  [  542.409058][   T42]  #5: ffffffff8e068298 (text_mutex){+.+.}-{4:4}, at: arch_static_call_transform+0x2d/0xc0
  [  542.409253][   T42] 2 locks held by kworker/0:2/5643:
  [  542.409294][   T42] 2 locks held by rm/5646:
  [  542.409390][   T42]
  [  542.508406][   T42] =============================================
  [  542.508406][   T42]
  [  542.508610][   T42] NMI backtrace for cpu 1
  [  542.508739][   T42] CPU: 1 UID: 0 PID: 42 Comm: khungtaskd Tainted: G        W           syzkaller #0
  PREEMPT_{RT,(full)}
  [  542.508818][   T42] Tainted: [W]=WARN
  [  542.508855][   T42] Hardware name: QEMU Ubuntu 24.04 PC v2 (i440FX + PIIX, arch_caps fix, 1996), BIOS
  1.16.3-debian-1.16.3-2 04/01/2014
  [  542.508924][   T42] Call Trace:
  [  542.509232][   T42]  <TASK>
  [  542.509271][   T42]  dump_stack_lvl+0xe8/0x150
  [  542.509530][   T42]  nmi_cpu_backtrace+0x274/0x2d0
  [  542.509810][   T42]  ? __pfx_nmi_raise_cpu_backtrace+0x10/0x10
  [  542.510432][   T42]  nmi_trigger_cpumask_backtrace+0x17a/0x380
  [  542.510843][   T42]  sys_info+0x135/0x170
  [  542.511117][   T42]  watchdog+0xfd7/0x1030
  [  542.511966][   T42]  ? watchdog+0x1c7/0x1030
  [  542.512777][   T42]  kthread+0x388/0x470
  [  542.513161][   T42]  ? __pfx_watchdog+0x10/0x10
  [  542.513274][   T42]  ? __pfx_kthread+0x10/0x10
  [  542.513825][   T42]  ret_from_fork+0x514/0xb70
  [  542.514126][   T42]  ? __pfx_ret_from_fork+0x10/0x10
  [  542.514323][   T42]  ? __switch_to+0xc89/0x1420
  [  542.514866][   T42]  ? __pfx_kthread+0x10/0x10
  [  542.515550][   T42]  ret_from_fork_asm+0x1a/0x30
  [  542.517151][   T42]  </TASK>
  [  542.518607][   T42] Sending NMI from CPU 1 to CPUs 0:
  [  542.518993][    C0] NMI backtrace for cpu 0
  [  542.519038][    C0] CPU: 0 UID: 0 PID: 17 Comm: pr/legacy Tainted: G        W           syzkaller #0
  PREEMPT_{RT,(full)}
  [  542.519146][    C0] Tainted: [W]=WARN
  [  542.519203][    C0] Hardware name: QEMU Ubuntu 24.04 PC v2 (i440FX + PIIX, arch_caps fix, 1996), BIOS
  1.16.3-debian-1.16.3-2 04/01/2014
  [  542.519278][    C0] RIP: 0010:io_serial_out+0x7c/0xc0
  [  542.519563][    C0] Code: 0f 70 fc 44 89 f9 d3 e5 49 83 ee 80 4c 89 f0 48 c1 e8 03 42 80 3c 20 00 74 08 4c 89 f7
  e8 ac 93 d9 fc 41 03 2e 89 d81
  [  542.519606][    C0] RSP: 0018:ffffc9000013fa70 EFLAGS: 00000202
  [  542.519631][    C0] RAX: 000000000000002e RBX: 000000000000002e RCX: 0000000000000000
  [  542.519647][    C0] RDX: 00000000000003f8 RSI: 0000000000000000 RDI: 0000000000000000
  [  542.519662][    C0] RBP: 00000000000003f8 R08: 0000000000000000 R09: 0000000000000000
  [  542.519678][    C0] R10: dffffc0000000000 R11: ffffffff8555b8b0 R12: dffffc0000000000
  [  542.519698][    C0] R13: ffffffff99e522c0 R14: ffffffff99e52340 R15: 0000000000000000
  [  542.519716][    C0] FS:  0000000000000000(0000) GS:ffff8880cfe3a000(0000) knlGS:0000000000000000
  [  542.519737][    C0] CS:  0010 DS: 0000 ES: 0000 CR0: 0000000080050033
  [  542.519756][    C0] CR2: 00007f9fbea70c50 CR3: 000000000dfb0000 CR4: 0000000000350ef0
  [  542.519797][    C0] Call Trace:
  [  542.519944][    C0]  <TASK>
  [  542.520098][    C0]  serial8250_console_write+0x1201/0x1b40
  [  542.520938][    C0]  ? __pfx_serial8250_console_write+0x10/0x10
  [  542.521135][    C0]  ? console_flush_one_record+0xfa/0xb50
  [  542.521946][    C0]  ? console_flush_one_record+0x472/0xb50
  [  542.522306][    C0]  console_flush_one_record+0x642/0xb50
  [  542.522887][    C0]  ? console_flush_one_record+0xfa/0xb50
  [  542.523432][    C0]  ? __pfx_console_flush_one_record+0x10/0x10
  [  542.523897][    C0]  ? _raw_spin_unlock_irqrestore+0x30/0x80
  [  542.524535][    C0]  legacy_kthread_func+0x1b6/0x250
  [  542.524802][    C0]  ? __pfx_legacy_kthread_func+0x10/0x10
  [  542.525037][    C0]  ? __pfx_autoremove_wake_function+0x10/0x10
  [  542.525379][    C0]  ? __kthread_parkme+0x71/0x1f0
  [  542.525691][    C0]  ? __kthread_parkme+0x196/0x1f0
  [  542.526108][    C0]  kthread+0x388/0x470
  [  542.526415][    C0]  ? __pfx_legacy_kthread_func+0x10/0x10
  [  542.526530][    C0]  ? __pfx_kthread+0x10/0x10
  [  542.526820][    C0]  ret_from_fork+0x514/0xb70
  [  542.527206][    C0]  ? __pfx_ret_from_fork+0x10/0x10
  [  542.527590][    C0]  ? __switch_to+0xc89/0x1420
  [  542.528133][    C0]  ? __pfx_kthread+0x10/0x10
  [  542.528291][    C0]  ret_from_fork_asm+0x1a/0x30
  [  542.529426][    C0]  </TASK>
  [  542.916461][   T42] Kernel panic - not syncing: hung_task: blocked tasks
  [  542.916540][   T42] CPU: 1 UID: 0 PID: 42 Comm: khungtaskd Tainted: G        W           syzkaller #0
  PREEMPT_{RT,(full)}
  [  542.916591][   T42] Tainted: [W]=WARN
  [  542.916615][   T42] Hardware name: QEMU Ubuntu 24.04 PC v2 (i440FX + PIIX, arch_caps fix, 1996), BIOS
  1.16.3-debian-1.16.3-2 04/01/2014
  [  542.916647][   T42] Call Trace:
  [  542.916740][   T42]  <TASK>
  [  542.916838][   T42]  vpanic+0x56c/0xa60
  [  542.917176][   T42]  ? __pfx___schedule+0x10/0x10
  [  542.917645][   T42]  ? __pfx_vpanic+0x10/0x10
  [  542.918437][   T42]  panic+0xc5/0xd0
  [  542.918765][   T42]  ? __pfx_panic+0x10/0x10
  [  542.918908][   T42]  ? preempt_schedule_common+0x82/0xd0
  [  542.919117][   T42]  ? preempt_schedule_thunk+0x16/0x40
  [  542.919302][   T42]  ? nmi_trigger_cpumask_backtrace+0x314/0x380
  [  542.919758][   T42]  ? nmi_trigger_cpumask_backtrace+0x319/0x380
  [  542.920802][   T42]  watchdog+0x1030/0x1030
  [  542.921620][   T42]  ? watchdog+0x1c7/0x1030
  [  542.923182][   T42]  kthread+0x388/0x470
  [  542.923620][   T42]  ? __pfx_watchdog+0x10/0x10
  [  542.923816][   T42]  ? __pfx_kthread+0x10/0x10
  [  542.924793][   T42]  ret_from_fork+0x514/0xb70
  [  542.926092][   T42]  ? __pfx_ret_from_fork+0x10/0x10
  [  542.926262][   T42]  ? __switch_to+0xc89/0x1420
  [  542.926879][   T42]  ? __pfx_kthread+0x10/0x10
  [  542.927626][   T42]  ret_from_fork_asm+0x1a/0x30
  [  542.930093][   T42]  </TASK>
  [  542.931685][   T42] Kernel Offset: disabled
  [  544.227368][   T42] ---[ end Kernel panic - not syncing: hung_task: blocked tasks ]--- is it a bit different from
  wat is in the szybot page, but i know its essentially the ame thing, lad im done