# kselftest bug-hunting method (net/rdma) + find index

How the kselftest bugs in this project were actually found, verified,
and shipped — written so the next hunt starts from the playbook, not
from zero. Per-bug evidence lives in the linked journals; this file
is the reusable method plus the honest backlog (hits, misses, and
open leads).

## Find index (status at 2026-11-16)

| # | Bug | File | Class | Status |
|---|-----|------|-------|--------|
| 1 | `chk_channels()` prints fail, never sets `ret` | `net/veth.sh` | swallowed failure | v3 series built (user sends); [journal](veth_chk_channels_journal.md) |
| 2 | Three `bad setting` checks, same swallow | `net/veth.sh` | swallowed failure | same v3 series [2/2]; spotted by reviewer, verified by us |
| 3 | `run_arp_evict_nocarrier_disabled_all()` missing `ret=1` | `net/arp_ndisc_evict_nocarrier.sh` | swallowed failure (incomplete 2023 bulk fix) | v1 sent; `Reviewed-by: Hangbin Liu` received; [journal](arp_evict_ret_journal.md) |
| 4 | Inverted diagnostic + stale `errno` in success branch | `net/socket.c` | lying diagnostic | fixed + 4-way guest proof; uncommitted, separate patch; [journal](socket_msg_journal.md) |
| 6 | `connect()` failure mislabeled `"bind fd2"` | `net/sk_connect_zero_addr.c` | lying diagnostic (copy-paste label) | fixed + 4-way guest proof; uncommitted; [journal](skcz_msg_journal.md) |
| 7 | `epoll_wait` 3ms timeout unhandled → uninit fd use + misdiagnosis | `net/reuseport_addr_any.c` | unhandled timeout (new class) | fixed + synthetic harness both directions; branch+patch ready, user sends; [journal](reuseport_timeout_journal.md) |
| 8 | 4× unguarded `rings_set` error instead of skip | `drivers/net/hds.py` | error-vs-skip misclassification (new class) | fixed + 8/8 stub-harness skips; branch+patch ready, user sends; [journal](hds_skip_journal.md) |
| 9 | Missing bpftrace/configfs fail instead of skip (racy check + uncaught skip) | `drivers/net/netpoll_basic.py` | verdict race + skip outside runner (new classes) | fixed + 20/20 SKIP both paths; branch+patch ready, user sends; [journal](netpoll_skip_journal.md) |
| 10 | `cat` hammer loops stall on full pipes (purpose defeated, masked by alive-checks) | `drivers/net/stats.py` | stalled producer, no drain (new class) | DEMONSTRATED pre-fix (wchan pipe_write, ~0 CPU, 1 buffer/2s); fix designed, not applied; [journal](stats_hammer_journal.md) |
| 11 | nk_forward bss value written prefix-first vs ifindex-first layout (+ LE-forced ifindex) | `drivers/net/lib/py/env.py` | userspace↔BPF layout mismatch (new class) | fixed + byte-proof vs clang/BPF readelf; branch+patch ready, user sends; [journal](nkbss_order_journal.md) |
| 12 | `_validate_res` swallows non-first failures + misnames previous combo | `drivers/net/xdp.py` | silent pass + transposed loop order (new class) | fixed + 4-case proof; branch+patch ready, user sends; [journal](xdp_validate_journal.md) |
| 5 | `rxe_test_NETDEV_UNREGISTER.sh` silences itself | `rdma/rxe_test_NETDEV_UNREGISTER.sh` | silenced output + unused harness | OPEN, unconfirmed (see §6) |

Negative results (audited, clean — do not re-audit without new
reason): `net/ipv6_force_forwarding.sh`, `net/busy_poll_test.sh`,
`net/fin_ack_lat.sh`, orphan-`.sh`/`.py` sweep (zero orphans),
`fib_tests.sh` setup paths (all `exit 1`; one weak lead parked, §6).

## 0. Pick a bug CLASS, not a file

Every find started from a defect class with a mechanical signature,
not from "read random files hoping". Classes that paid, in order:

1. **Swallowed failures** — a check reports failure but the process
   exits 0. Signature: `fail` text without a following `ret=1` /
   nonzero `return` / `exit 1` on every path to the script's exit.
   Yield: finds #1, #2, #3.
2. **Lying diagnostics** — failure text that misstates reality, or
   values read from dead state (`errno` after success). Signature:
   compare each error branch against (a) the condition guarding it
   and (b) its sibling branches. Yield: find #4.
3. **Dead weight** — tests/helpers/branches that never execute
   (orphans, unused sources, unreachable code). Signature: membership
   checks against Makefiles + `source` graphs. Yield so far: none
   (all wired), but the check is cheap and the class is real.
4. **Harness misuse** — sourcing a helper framework and not using it,
   or defeating it (output redirection vs KTAP). Yield so far: open
   lead #5.

Why classes first: one verification rig serves every instance (the
extract-and-stub harness below proved three bugs with trivial edits),
and reviewers/upstream recognize the shape ("same problem as X").

## 1. Enumerate mechanically (the actual greps)

Run these across the target dirs first; read only what they flag:

```bash
# Fail-print sites (the raw candidate list)
grep -rn -iE 'echo.*fail' tools/testing/selftests/net/*.sh tools/testing/selftests/rdma/*.sh

# Which scripts use the ret-convention (defines the contract to audit against)
grep -rln 'exit $ret\|exit ${ret}\|exit $RET' tools/testing/selftests/net/*.sh tools/testing/selftests/rdma/*.sh

# Per-file convention census (the outlier pops out)
grep -n "ret=1" tools/testing/selftests/net/<file>.sh

# Orphan tests (exist on disk, never built/run)
cd tools/testing/selftests/net
for f in *.sh *.py; do grep -qF "$f" Makefile || echo "ORPHAN?: $f"; done
for f in *.c; do b=${f%.c}; grep -qF "$b" Makefile || echo "ORPHAN-C?: $f"; done
# (BPF sources look orphan but are built via bpf.mk pattern rules — verify before claiming)

# Output/harness smells
grep -rn "exec >" tools/testing/selftests/rdma/*.sh
grep -rn "ktap_\|TAP" tools/testing/selftests/rdma/*.sh | head
```

Cost so far: minutes per sweep. The veth find came from a cold read,
but the arp find came straight off sweep #1 (8 bare `failed` prints,
one missing `ret=1`).

## 2. The three-point read (per site — no shortcuts)

For every flagged site, read exactly three things before theorizing:

1. **The check** — the failing branch itself.
2. **Every call site** — is the failure consumed anywhere else
   (`|| ret=1`, checked `$?`, counted)? veth: 8 bare call sites.
   arp: 1 bare call site in `run_all_tests`.
3. **The exit path** — what determines the process exit code
   (`exit $ret`, `exit 1`, implicit last-command status)?

A `fail` print is only a bug if NOTHING between it and `exit`
propagates. This single rule dispositions most candidates in under a
minute: `ipv6_force_forwarding.sh` (propagates via `return $ret`),
`busy_poll_test.sh` (every path `exit 1`), `fin_ack_lat.sh`
(`set -e` + bare `do_test` call exits nonzero), `fib_tests.sh`
setup paths (`exit 1`) all pass it. The finds are the ones that
don't. Never claim from the print alone.

## 3. Rule out intent (convention beats opinion)

A missing propagation is an oversight until proven otherwise — prove
it with at least two of:

- **Sibling count.** veth: 7 of 8 helpers propagate. arp: 5 of 6
  test functions propagate. A lone outlier in a unanimous file is
  never deliberate.
- **Twin functions.** arp's v4 `_disabled_all` lacks it; the v6 twin
  three screenfuls down HAS it. No design intent survives that.
- **Upstream intent statements.** The 2023 arp fix's cover letter
  literally promises "non-zero for any failure" — the current code
  violates its own stated contract. Quote it in the commit message.
- **History — with shallow-clone discipline** (see §5). Confirm the
  origin with direct `git show` on full hashes, never `-S`/`-G`/
  `blame` near a graft boundary. veth's first `Fixes` tag was wrong
  for exactly this reason (Ep 8); the correction round-trip with a
  bot + human reviewer cost a version bump.

## 4. Dynamic proof before claiming (the extract-and-stub harness)

No find ships on reading alone. The reusable rig, used nearly
verbatim for all three shell bugs (`/tmp` copies; method journaled,
binaries disposable):

```sh
#!/bin/sh
# Usage: STUB_RC=<0|1> sh harness.sh <script-under-test>
SCRIPT=$1
setup_v4() { return 0; }        # stub what the function needs…
cleanup_v4() { return 0; }
ip() { return "$STUB_RC"; }     # …steering the outcome under test
V4_ADDR1=10.0.10.2
ret=0
eval "$(sed -n '/^FUNCNAME() {/,/^}/p' "$SCRIPT")"   # REAL bytes, not a rewrite
command -v FUNCNAME >/dev/null || { echo "HARNESS ERROR"; exit 2; }
FUNCNAME
echo "ret=$ret"
```

Rules that make it honest: extract from the file (never retype the
function); fail loudly if extraction yields nothing; always run BOTH
directions (forced-fail must propagate, forced-pass must stay clean);
run HEAD bytes first to observe the authentic failure. For C tests,
same idea with injected table rows + host compile (`socket.c` needed
the Makefile's exact flags, notably `-D_GNU_SOURCE`, or `strerror_r`
miscompiles).

When the host can't run it (this sandbox blocks netlink/root), the
same proof moves into the QEMU guest: lean defconfig kernel + audited
initramfs + verdict init (see veth journal Eps 2–5 for the full
apparatus build; reuse it, don't rebuild it). And close the loop with
mutation: corrupt one expectation (or invert one condition) and show
fixed→red / unfixed→green. A green suite that can't fail is theater;
every shipped fix here has the faulty-direction run on record.

Interview lens: the oracle must be independent of the artifact — the
harness passing proves nothing unless it demonstrably FAILS on the
unfixed bytes first. Same bytes in, different verdict out, one-line
diff between: that is the whole argument.

## 5. Lore + tree + archaeology checks before sending

1. **Breno rule (lore search for parallel work).** Web-search the
   symptom/file/function before finalizing AND repeat at send time.
   All four finds: clean (only prior art, never a duplicate fix).
2. **Tree state.** Show the bug present in `mainline/master`,
   `remotes/net/main`, `remotes/net-next/main` via direct
   `git show <ref>:<file>`; dry-run the patch against each
   (`patch --dry-run -p1`: APPLIES × N). State ref dates honestly
   (local net trees run ~5 weeks stale; sandbox can't re-fetch).
3. **Shallow-clone discipline (hard rule).** This clone is shallow:
   boundary commits have no parents, so `git show` on one diffs
   against nothing (everything looks added), and `-S`/`-G`/`blame`
   hits on them are lies of omission. Before ANY origin claim:
   `git log -1 --format=%P <hash>` must be non-empty, else treat as
   "history unknown". Workarounds that worked: direct `git show` on
   full hashes reachable via `--all`; GitHub file-history page to
   enumerate every commit touching a file, then local per-commit
   `git show` scans for the exact lines.
4. **Patch hygiene, every time.** `diff --stat` (exactly the intended
   files), `checkpatch.pl --no-tree` (0/0), `git apply --check
   --reverse` (proves forward-application), named-file staging
   only, shell scripts also pass `sh -n`/`bash -n` + `shellcheck -S
   error`.

## 6. Submission mechanics learned (netdev kselftest edition)

- One logical fix per patch; a series only for same-file/same-class
  work the reviewer asked to combine (veth v3: [1/2] + [2/2]).
  Independent files ship in independent threads (arp, socket) even
  when found the same day — don't churn reviewed threads.
- Tags: add ONLY explicitly given ones. `Tested-by` carries across
  versions iff the tested diff is identical. `Reported-by` for the
  finder. Never invent `Reviewed-by` (a `+1` mail is not a tag; bot
  feedback gets no tag). Maintainers harvest thread tags at apply
  time — no resend needed to collect a post-send tag.
- Versions: `[PATCH net vN]` prefixes, changelog under `---`, cover
  letter for series (with per-version changelog). Fresh thread vs
  in-reply-to is the sender's call per case.
- Recipients: `get_maintainer.pl` set + thread participants + prior
  authors of the touched code (e.g., the bulk-fix author for a
  follow-up completion). Shell quoting: named recipients are ONE
  word (`--cc "Name <addr>"`) — `--cc "Name" \<addr\>` splits and
  `fatal: ambiguous argument` kills the send (nothing goes out).
- Branch hygiene: cut each patch from a clean base below any
  never-send local commits; verify `git status` shows only intended
  files before staging; a ret-count-style fingerprint catches
  wrong-branch edits instantly.

## 7. Anti-patterns that cost real time here

| Trap | Cost paid |
|------|-----------|
| Trusting `-S`/`-G`/blame near a graft boundary | wrong `Fixes`, bot + human correction, v1→v2 churn |
| `cmd \| tail` in `&&` chains (masks exits; dash has no `PIPESTATUS`) | opaque defconfig/build failures |
| Assuming busybox applets work / `cp -a` into applet trees | 89KB ping-clobber, ~6 wasted guest boots |
| `setsid` for survival in this sandbox | build died in ~1 min; managed sessions are the way |
| Interactive QEMU across turns | session cancelled with the turn; verdict-init pattern instead |
| `git clone` hangs (`upload-pack` stalls) | 30+ min × 2; `git archive` (36s) won |
| 3-hour alloyes link vs daily reboots | never converges; lean defconfig kernel instead |
| Assuming `source lib.sh` needs PATH tricks | none (verified CWD fallback first) — listed as the one we did right |
| Analyzing code beyond what was actually read (caught same-session: detailed ring_reconfig claims written from memory of upstream, then re-read and verified line-by-line before anything shipped) | a scare, no shipped error — ground EVERY claim in tool output, never in familiarity; when in doubt, re-read before finalizing |

## 8. Open leads + explicit backlog (hunt state)

- **Lead #5 (KILLED 2026-11-16): `rdma/rxe_*` `exec > /dev/null`
  is template convention, not a patch-worthy bug.** Full read of all
  six scripts: FIVE share `source ktap_helpers.sh` + `exec >
  /dev/null` (only 334-line `rxe_netns_names.sh` does proper KTAP).
  Kill reasons: (1) every exit path is correct (0/1/`$KSFT_SKIP`),
  so CI catches failures — no false confidence, unlike finds #1–3;
  (2) the redirect plausibly exists to swallow `rping -v` noise
  (`rxe_rping_between_netns.sh:82` runs verbose rping unsuppressed),
  i.e. likely intentional; (3) the `source` line is LOAD-BEARING
  (provides `$KSFT_SKIP`, used by all five) — the "dead source"
  half of the lead was simply wrong. A fix (route `Error:` lines
  to stderr like the SKIP lines do) would be a verbosity judgment
  call with real NACK risk and no correctness gain. Lesson: run the
  three-point read to the END (exit codes first); silence with
  correct exit codes is style, silence that flips the verdict is a
  bug. Do not resurrect without maintainer signal.
- **Parked (weak): `fib6_nexthop` early `return 1` ignored by its
  caller** (`fib_tests.sh:620-621`, bare calls under `set +e`).
  Setup-failure-only path in a 3295-line mature suite; needs full
  framework analysis to grade. Revisit only with spare time.
- **Untouched surfaces, roughly ordered:** `drivers/net/`
  selftests (large, unaudited); `net/forwarding/` suite; C tests
  beyond `socket.c`/`so_netns_cookie` (clean)/`sk_bind_sendto_listen`
  (clean)/`sk_connect_zero_addr` (find #6); `reuseport_dualstack` (clean),
`reuseport_addr_any` (find #7), `so_rcv_listener` (clean),
`reuseaddr_conflict` (weak lead parked: sloppy messages need
rewrite, risky); `net/*.py` (a `ruff.toml` exists — but
  lint-only patches are low-value, deprioritize); `lib.sh` error
  paths (`setup_ns` returns `ksft_skip` on failure and most callers
  ignore it — a real pattern, but fixing it is a cross-file behavior
  change needing maintainer buy-in, not a quiet one-liner);
  `ioam6.sh`/`cmsg_*.sh` (skimmed, looked sound).
- **Kernel-side tracks (bigger swings):** media request UAF (needs a
  buildable kernel strategy first — see veth Ep 4 note on slimming
  the syzbot config); RXE `__rxe_cleanup` WARN (stretch, needs guest
  tracing); fresh syzbot rescan if all userspace leads dry up.
