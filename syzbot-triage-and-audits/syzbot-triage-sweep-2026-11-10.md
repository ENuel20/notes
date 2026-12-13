# Syzbot triage sweep — 2026-11-10

Goal: pick Patch 1 (deterministic: C reproducer, unclaimed, beginner-tractable)
and a Patch 2 stretch (interest-aligned: networking / Wi-Fi / RDMA) for the
internship (2 solid patches by Dec 1; 3 kernel-doc patches already done).

## Method

Read the live syzbot subsystem tables and applied these filters, in order:

1. **Bug class**: `WARNING` / `UBSAN` / `KMSAN` preferred. `KASAN UAF` only if
   small and contained. Reject hangs, RCU stalls, deadlocks, lockups for the
   Dec 1 window (cross-subsystem, timing-dependent, slow to verify).
2. **Reproducer**: C repro required for Patch 1 (`syz`-only needs a syzkaller
   runtime; none needs hand-written repro — high variance).
3. **Contention**: reject anything with `PATCH` in Discussions, active human
   threads, or recent patch-testing with a patch attached. AI "moderation"
   patches older than ~3 months with nothing landed count as stale, not
   claimed — but still a yellow flag.
4. **Freshness**: `last crash` within weeks means the repro likely still works
   on current HEAD. Stale (>100d) means probable bit-rot.
5. **Fit vs solidity**: subsystem fit (net/wireless/rdma) is wanted, but a
   solid, defensible patch beats a perfectly-placed weak one.

How to re-run this sweep: open `https://syzkaller.appspot.com/upstream/s/<sub>`
for `bridge`, `wireless`, `rdma`, `net`; for each candidate open
`/bug?extid=<id>`, check Status line (repro type + date), `last` crash,
Discussions table (PATCH? human replies?), and AI Patch Versions. Then check
the lore thread for human claims.

## Sweep results

### bridge (5 open) — exhausted, nothing available

| Bug | Repro | Last | Discussions | Verdict |
|---|---|---|---|---|
| GPF in `br_del_frame` | syz, C | 48d | PATCH [67d] | taken |
| KASAN UAF Read in `skb_clone` | none | 73d | PATCH [69d] | taken + no repro |
| RCU stall in `br_handle_frame` | syz, C | 13d | — | wrong class (stall) |
| task hung in `br_ioctl_stub` | syz | 11d | — | wrong class (hang) |
| WARNING in `nf_ct_bridge_post` | syz, C | 7d | PATCH [10h] | taken (was our #1) |

The `nf_ct_bridge_post` WARNING (prior shortlist top pick) has a patch posted
~10h before the sweep plus AI patch versions in moderation. Correctly
abandoned per user call.

### wireless (24 open) — all C-repro WARNINGs claimed

Every `WARNING` + C-repro row has PATCH: `rfkill_dev_uevent`,
`ieee80211_queue_skb`, `carl9170_tx_process_status`,
`mac80211_hwsim_sta_rc_update`. Remainder are hangs/stalls (reject per
filter 1) except:

| Bug | Repro | Last | Discussions | Verdict |
|---|---|---|---|---|
| WARNING in `cfg80211_cac_event` | none | 5d | — | no repro; fallback only |
| WARNING in `mac80211_hwsim_write_tsf` | none | 68d | — | no repro + stale |
| GPF in `mac80211_hwsim_tx_frame_no_nl` | none | 19h | — | no repro, 1 crash |

### rdma (10 open) — one stretch candidate, no deterministic pick

| Bug | Repro | Last | Discussions | Verdict |
|---|---|---|---|---|
| memleak in `radix_tree_insert` | syz, C | 4d | PATCH [11h] | taken |
| WARNING in `rdma_resolve_addr` | C | 9d | PATCH [6d] | taken |
| **WARNING in `__rxe_cleanup`** | none | 14h | 1 thread, 1 reply | **Patch 2 stretch** |
| deadlock in `rds_trans_get_preferred` | syz, C | 8h | 💬 2 | wrong class |
| KASAN UAF in `debug_mutex_unlock` | none | 11d | PATCH [29d] | taken |
| WARNING in `rdma_restrack_clean` | none | 51d | — | no repro; fallback |
| hangs (`rdma_dev_exit_net`, `add_one_compat_dev`) | — | — | — | wrong class |
| WARNING in `rxe_pool_cleanup` | syz, C | 4h | PATCH [14d] | taken (would've been ideal) |
| NULL deref in `mmiocpy` (nvme/rdma) | none | 55d | — | no repro |

`__rxe_cleanup` details: workqueue → `rds_conn_shutdown` →
`rds_ib_conn_path_shutdown` → `rdma_destroy_qp` → `rxe_destroy_qp` →
WARNING at `drivers/infiniband/sw/rxe/rxe_pool.c` (`WARN_ON(xa_err(xa_ret))`
after `xa_erase` — double-cleanup/refcount shape in QP teardown).
prio:high, crashed 14h before sweep. Only human reply is Zhu Yanjun
(RXE contributor) analyzing it as an RDS-side unreleased QP reference —
analysis, not a claimed fix. Risk: zero reproducers (syzbot minimisation
failed twice), so reproduction is hand-written RXE+RDS teardown loops.
Fits the RXE lab track exactly.

### net (95 open) — one deterministic pick

Filtered to memory-safety/WARNING classes with C repro and no PATCH:

- **`WARNING in stack_depot_save_flags` — picked as Patch 1.**
  C repro, crashed 2d before sweep, exactly one discussion (the report
  itself, 0 human replies), no patch versions. Trigger path is networking:
  `bpf_test_run` → `bpf_clone_redirect` → `skb_ensure_writable` →
  `pskb_expand_head` → KASAN `stack_depot_save_flags` → pool exhaustion
  WARN. See `stackdepot_bug_journal.md` for the full story.
- `kernel BUG in rxrpc_destroy_all_connections`: C repro, but main thread
  has 6 human replies (contended-adjacent, active maintainer niche) — rejected.
- `KMSAN uninit-value in eth_type_trans` (prior Alt 2): C repro, but stale
  AI patches in moderation + KMSAN toolchain burden + last crash 146d —
  demoted to fallback.
- `UBSAN llc_conn_state_process` (prior Alt 1): Kees Cook posted a series —
  taken.
- Everything else C-repro in these classes has PATCH; CLEAN rows lack repros.

## Tradeoffs worth remembering

- **Speed matters now.** Easy syzbot fruit is claimed within days (often
  AI-assisted). Triage-to-repro must be same-day once a target is picked.
- **`last crash` beats `reported` date.** A 2020 bug crashing last week is
  fresher than a 2026 bug that never re-crashed. Always sort by `last`.
- **AI activity cuts both ways.** "AI Patch Versions in moderation" with no
  landing after months = effectively unclaimed, but signals the bug looks
  easy (race risk). "repro-c 💥" (failed) on a no-repro bug = genuinely hard
  to trigger (e.g. `__rxe_cleanup`).
- **No-PATCH ≠ unclaimed.** Human discussion threads (rxrpc: 6 replies) mean
  someone is thinking about it. Always open the lore thread.
- **Class discipline.** Hangs/stalls/deadlocks are tempting (many have C
  repros) but they violate the 21-day verifiability constraint. Saying no to
  them is the strategy working, not cowardice.

## Interview lens

- Triage is a *filter pipeline*: class → repro → contention → freshness →
  fit. State your filters before your pick; interviewers grade the filters.
- Syzbot page anatomy: Status line (repro type/date) → bisection → AI jobs
  → Discussions (PATCH marker is the claim flag) → crash table →
  artifacts (C repro link form: `/text?tag=ReproC&x=<hash>`).
- "Last patch testing requests" with an **empty Patch column** = repro
  retests, not fix attempts. A populated Patch column = someone's fix under
  test. (We verified this on the stack_depot page: 3 rows, all empty.)
