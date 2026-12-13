# Linux Kernel Learning & Investigation Notes

Personal study guides, bug-hunting journals, and AI-assisted technical notes from Linux kernel mentorship and upstream contributions (September – December 2026).

## Directory Structure

- [`mentorship-and-workflow/`](./mentorship-and-workflow/) — LKMP mentorship summary and upstream kernel debugging/workflow guides
- [`setup-and-tooling/`](./setup-and-tooling/) — Syzkaller on WSL2, QEMU + GDB debugging, WSL2 build memory OOM fixes, Git, and VS Code setup
- [`kernel-doc/`](./kernel-doc/) — Python `kernel-doc` parser internals, macro fixes, and warning audits
- [`kselftest/`](./kselftest/) — Networking & `drivers/net` selftest bug-hunting methodology, sweep logs, and per-bug journals
- [`syzbot-triage-and-audits/`](./syzbot-triage-and-audits/) — Syzbot triage sweeps, beginner task evaluations, and broad `net/` audits
- [`bug-investigations/`](./bug-investigations/) — Deep-dive root-cause analyses, reproductions, and fix journals for specific kernel bugs
- [`other-projects/`](./other-projects/) — Notes from non-kernel projects previously committed to this repo

---

## Index

### `mentorship-and-workflow/`
- [LKMP Mentorship Final Report](./mentorship-and-workflow/lkmp-mentorship-final-report.md)
- [LKMP Graduation Requirements Notes](./mentorship-and-workflow/lkmp-graduation-requirements-notes.md)
- [Upstream Kernel Workflow and Bug Tracing Guide](./mentorship-and-workflow/upstream-kernel-workflow-and-bug-tracing-guide.md)

### `setup-and-tooling/`
- [Syzkaller on WSL2 + QEMU Setup Journey](./setup-and-tooling/syzkaller-wsl2-qemu-setup-journey.md)
- [Syzbot Automated Patch Testing (`#syz test`) Guide](./setup-and-tooling/syzbot-automated-patch-testing-guide.md)
- [QEMU + GDB Kernel Debugging Walkthrough](./setup-and-tooling/qemu-gdb-kernel-debugging-walkthrough.md)
- [WSL2 KASAN + objtool OOM Root Cause and Cleanup](./setup-and-tooling/wsl2-kasan-objtool-oom-root-cause-and-cleanup.md)
- [Linux-Stable Git Remotes and Branches Walkthrough (PDF)](./setup-and-tooling/linux-stable-git-remotes-and-branches-walkthrough.pdf)
- [Linux Kernel VS Code IDE Setup Guide (PDF)](./setup-and-tooling/linux-kernel-vscode-ide-setup-guide.pdf)

### `kernel-doc/`
- [How the Python `kernel-doc` Parser Works](./kernel-doc/kernel-doc-python-parser-architecture-guide.md)
- [Walkthrough of `CMatch` Nested Commas & `TRACE_EVENT_FN` Patches](./kernel-doc/kernel-doc-cmatch-nested-commas-and-trace-event-patches.md)
- [`kernel-doc` Parser Bugs Catalog](./kernel-doc/kernel-doc-parser-bugs-catalog.md)
- [`DOMAIN_NS()` Macro Fix in `kernel-doc`](./kernel-doc/kernel-doc-domain-ns-macro-fix.md)
- [`TRACE_EVENT_FN()` Macro Fix in `kernel-doc`](./kernel-doc/kernel-doc-trace-event-fn-macro-fix.md)
- [`struct_group_tagged()` v3 Rebase Journal](./kernel-doc/struct-group-tagged-v3-rebase-journal.md)
- [`struct_group_tagged()` Patch Notes (PDF)](./kernel-doc/kernel-doc-struct-group-tagged-patch-notes.pdf)
- [Typedef Function-Pointer Warning Check](./kernel-doc/kernel-doc-typedef-function-pointer-warning-check.md)
- [`9p` `enum p9_session_flags` Kernel-Doc Fix Check](./kernel-doc/9p-v9fs-session-flags-enum-kernel-doc-fix-check.md)
- [`amdgpu` CGS Register Typedef Removal Analysis](./kernel-doc/amdgpu-cgs-register-typedef-removal-analysis.md)
- [Reproducing `fix-context-lock-struct` and `fix-v9fs-enum-kdoc`](./kernel-doc/reproducing-context-lock-struct-and-v9fs-kdoc-fixes.md)

### `kselftest/`
- [Networking & RDMA `kselftest` Bug-Hunting Method + Find Index](./kselftest/net-rdma-kselftest-bug-hunting-method.md)
- [`drivers/net` Python Selftests Exhaustive Sweep Log](./kselftest/drivers-net-python-selftests-sweep-log.md)
- [`arp_ndisc_evict_nocarrier.sh` Swallowed Test Failure Journal](./kselftest/arp-ndisc-evict-nocarrier-swallowed-failure-journal.md)
- [`drivers/net/hds.py` XDP Ring-Set Error vs Skip Journal](./kselftest/drivers-net-hds-xdp-rings-error-vs-skip-journal.md)
- [`drivers/net/netpoll_basic.py` Missing Prerequisite Skip Journal](./kselftest/drivers-net-netpoll-basic-missing-prereq-skip-journal.md)
- [`drivers/net/lib/py/env.py` `nk_forward` `.bss` Layout Mismatch Journal](./kselftest/drivers-net-env-nk-forward-bss-layout-mismatch-journal.md)
- [`net/reuseport_addr_any.c` `epoll_wait` Timeout Journal](./kselftest/net-reuseport-addr-any-epoll-timeout-journal.md)
- [`net/sk_connect_zero_addr.c` Mislabeled `connect()` Diagnostic Journal](./kselftest/net-sk-connect-zero-addr-mislabeled-diagnostic-journal.md)
- [`net/socket.c` Inverted Failure Diagnostic Journal](./kselftest/net-socket-selftest-inverted-diagnostic-journal.md)
- [`drivers/net/stats.py` Procfs Hammer Full-Pipe Stall Journal](./kselftest/drivers-net-stats-procfs-pipe-stall-journal.md)
- [`net/veth.sh` `chk_channels()` Swallowed Failures Journal](./kselftest/net-veth-chk-channels-swallowed-failures-journal.md)
- [`drivers/net/xdp.py` `_validate_res()` Swallowed Failure Journal](./kselftest/drivers-net-xdp-validate-res-swallowed-failure-journal.md)

### `syzbot-triage-and-audits/`
- [Syzbot Networking Beginner Task Candidates & Analysis](./syzbot-triage-and-audits/syzbot-networking-beginner-task-candidates.md)
- [Syzbot Triage Sweep — 2026-11-10](./syzbot-triage-and-audits/syzbot-triage-sweep-2026-11-10.md)
- [Syzbot Triage Sweep — 2026-11-11](./syzbot-triage-and-audits/syzbot-triage-sweep-2026-11-11.md)
- [Broad `net/` Subsystem Audit — 2026-10-03](./syzbot-triage-and-audits/net-subsystem-broad-audit-2026-10-03.md)
- [Network Audit Patterns & Pitfalls Log](./syzbot-triage-and-audits/net-audit-learnings-log.md)

### `bug-investigations/`

#### `cfg80211-regulatory-deadlock/` (`INFO: task hung in genl_rcv_msg` — `rtnl_mutex` vs `wiphy.mtx`)
- [Plain-English Analysis of `genl_rcv_msg` Hang](./bug-investigations/cfg80211-regulatory-deadlock/genl-rcv-msg-hang-plain-english-analysis.md)
- [Reproduction & Commands Executed](./bug-investigations/cfg80211-regulatory-deadlock/genl-rcv-msg-hang-reproduction-and-commands.md)
- [Reproduction Call Traces & Lockdep Dependency Graphs](./bug-investigations/cfg80211-regulatory-deadlock/genl-rcv-msg-hang-reproduction-calltraces.md)
- [New Crash Report Evaluation (`wiphy_register` ABBA Deadlock)](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-wiphy-register-deadlock-crash-evaluation.md)
- [Upstream vs `net` Crash Log Insights](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-upstream-vs-net-crash-log-insights.md)
- [Syzbot Crash Reports Forensic Annotation & Comparison](./bug-investigations/cfg80211-regulatory-deadlock/syzbot-crash-reports-forensic-annotation-and-comparison.md)
- [Reference Case Study: TIPC `genl_rcv_msg` Deadlock Investigation](./bug-investigations/cfg80211-regulatory-deadlock/tipc-genl-rcv-msg-deadlock-reference-case-study.md)
- [ASD-STE100 Technical Investigation Report](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-deadlock-ste100-investigation-report.md)
- [Proving the `rtnl_mutex` → `wiphy.mtx` Locking Rule](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-rtnl-wiphy-locking-rule-proof.md)
- [Lock Conflict Analysis & Potential Solutions](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-rtnl-wiphy-lock-conflict-and-solutions.md)
- [Deep-Dive: Solution Architectures](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-deadlock-solution-architectures-deep-dive.md)
- [Async `wiphy_work` Fix: Design & QEMU Verification](./bug-investigations/cfg80211-regulatory-deadlock/async-wiphy-work-fix-design-and-qemu-verification.md)
- [Async `wiphy_work` Fix: Process & Findings](./bug-investigations/cfg80211-regulatory-deadlock/async-wiphy-work-fix-process-and-findings.md)
- [Async `wiphy_work` Concurrency & Regulatory Ordering Audit](./bug-investigations/cfg80211-regulatory-deadlock/async-wiphy-work-concurrency-and-ordering-audit.md)
- [Async `wiphy_work` Six Correctness Invariants Review](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-async-wiphy-work-six-correctness-invariants-review.md)
- [Regulatory Hint Lifetime & Workqueue Code Breakdown](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-regulatory-hint-lifetime-and-workqueue-code-breakdown.md)
- [Driver Regulatory Notifier Contract Audit Summary](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-driver-regulatory-notifier-contract-audit-summary.md)
- [Syzbot `#syz test` Run Analysis & Patch Refinement](./bug-investigations/cfg80211-regulatory-deadlock/syzbot-test-run-analysis-and-patch-refinement.md)
- [Upstream Fix Process, Trade-offs & Commit `f4e72e375807` Evaluation](./bug-investigations/cfg80211-regulatory-deadlock/upstream-cfg80211-deadlock-fix-process-and-tradeoffs.md)
- [`cfg80211` Deadlock Fix Architectural Walkthrough](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-deadlock-fix-architectural-walkthrough.md)
- [Complete Guide & Evolution of the `cfg80211` Regulatory Deadlock Fix](./bug-investigations/cfg80211-regulatory-deadlock/cfg80211-regulatory-deadlock-fix-complete-guide.md)

#### Other Subsystem Bug Investigations
- [`media`: KASAN UAF Read in `media_request_release` Journal](./bug-investigations/media-request-release-kasan-uaf-journal.md)
- [`rdma/rxe`: `WARNING in __rxe_cleanup` Bug Outline](./bug-investigations/rdma-rxe-cleanup-warning-bug-outline.md)
- [`rdma/rxe`: Bug Hunt Execution Journal (2026-11-12)](./bug-investigations/rdma-rxe-bug-hunt-journal-2026-11-12.md)
- [`lib/stackdepot`: `WARNING in stack_depot_save_flags` Journal](./bug-investigations/stackdepot-save-flags-warning-journal.md)
- [`net/x25`: `BUG: sleeping function called from invalid context in x25_kill_by_neigh` Guide](./bug-investigations/x25-kill-by-neigh-sleeping-in-atomic-guide.md)

### `other-projects/`
- [RmemFab Limitations — Full Audit (2026-11-01, refreshed 2026-11-02)](./other-projects/rmemfab-limitations-audit.md)
