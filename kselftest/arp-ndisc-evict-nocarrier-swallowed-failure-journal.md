# Bug journal: arp_ndisc_evict_nocarrier swallows one test's failure

Status: fix implemented + harness-verified. Guest run queued next.
NOT committed. No parallel fix known (see Ep 1).

## The defect (exact)

`tools/testing/selftests/net/arp_ndisc_evict_nocarrier.sh`,
`run_arp_evict_nocarrier_disabled_all()` (lines 131-145): the else
branch prints `failed` but never sets `ret=1`. Its five sibling test
functions all set `ret=1` on failure (lines 105, 125, 156, 175, 192),
the script ends `exit $ret` (:213), and all call sites are bare. The
`all.arp_evict_nocarrier=0` test can fail while the suite exits 0.

Fix (one line, same convention): `ret=1` in the else branch.

## Ep 1 — Find + lineage: a 2023 bulk fix missed one of six (2026-11-15)

Found by sweeping `net/*.sh` + `rdma/*.sh` for the proven bug class
(fail printed, never propagated): this file had 8 bare `echo
"failed"` in an `exit $ret` script, and exactly one of the six test
functions lacked `ret=1` — including an asymmetry with its own twin
(`run_ndisc_evict_nocarrier_disabled_all` HAS it), which rules out
intent.

Lineage (all verified, no shallow-trap this time — direct `git show`
on full hashes, Ep 8 lesson applied):

- f86ca07eb531 introduced the script WITH both `_disabled_all`
  functions and NO `ret` mechanism at all (whole suite always
  exited 0).
- 1856628baa170 (2023-01-01, Po-Hsu Lin, "selftests: net: return
  non-zero for failures reported in arp_ndisc_evict_nocarrier",
  via Ubuntu bug work + lore cover letter stating the intent
  "return a non-zero value for any failure reported in the test")
  added the `ret` mechanism and wired exactly FIVE functions
  (hunk headers: arp-enabled, arp-disabled, ndisc-enabled,
  ndisc-disabled, ndisc-disabled-all) — missing
  `run_arp_evict_nocarrier_disabled_all`.
- Current file (Nov 9 mainline) and net-next/main still carry the
  hole; lore search shows only the 2023 patchset + stable backports
  (6.0/6.1), no later fix.

`Fixes:` decision: 1856628baa170. The unwired line dates to f86ca07,
but the defect is defined against the propagation contract that
1856628baa established while missing this call site — the patch
naturally reads as completing that job ("5 of 6"). Exact subject for
the trailer: "selftests: net: return non-zero for failures reported
in arp_ndisc_evict_nocarrier".

Note: `git log -S/-G -- <file>` in this shallow clone once more
returned garbage (an unrelated i2c merge tag) — graft-boundary
artifact per Ep 8. Single-commit `git show` + `git show <rev>:<file>`
are the reliable tools here.

## Ep 2 — Harness proof + fix (2026-11-15)

Same extract-and-stub method as the veth fix (`/tmp/arp_harness.sh`):
real `run_arp_evict_nocarrier_disabled_all()` bytes via sed,
`setup_v4`/`cleanup_v4`/`ip` stubbed, `STUB_IP_RC` steering the
`ip neigh get` outcome:

```bash
STUB_IP_RC=1 sh /tmp/arp_harness.sh /tmp/arp-head.sh   # HEAD bytes
# run all.arp_evict_nocarrier=0 test / failed / ret=0   <-- BUG
STUB_IP_RC=1 sh harness.sh <fixed-tree-file>
# failed / ret=1                                        <-- FIX PROPAGATES
STUB_IP_RC=0 sh harness.sh <fixed-tree-file>
# ok / ret=0                                            <-- NO FALSE POSITIVE
bash -n ... && shellcheck -S error ...                  # both clean
git diff --stat  # 1 file, 1 insertion(+)
```

No in-tree test added (same rationale as veth: no tests-for-tests
harness; harness is throwaway, method journaled).

Interview lens: follow-up completions of bulk fixes are premium
patch targets — the prior art (a) proves the convention, (b) hands
you the `Fixes:` reasoning, (c) shows reviewers the exact shape of
acceptance. When a bulk fix touches N of N+1 siblings, the missing
one is guilty until proven intentional — and a twin function (v4 vs
v6 here) doing it right closes the intent question completely.

## Ep 3 — Guest runs: green + fault-injection (2026-11-15)

Reused the veth campaign apparatus (lean kernel, audited initramfs):
staged the fixed script + `lib.sh` + `lib/sh/defer.sh` (mirroring
upstream's relative layout — required, since `lib.sh` resolves
`defer.sh` via `BASH_SOURCE`), plus missing externals `xargs`/`date`/
`id` (`cleanup_ns` needs xargs + `busywait`→date; the root check needs
id). Verified bash falls back to CWD for slashless `source lib.sh`
(host test: `SOURCED_OK`), so no PATH tricks needed. Swapped in an
arp-focused init (veth init kept as `init.veth`).

Boot 1 (real suite): all 6 tests print `ok`, `ARP_EXIT=0`,
`RESULT: SUCCESS`. The newly-loud test passes on a healthy kernel —
the fix introduces no false failure.

Boot 2 (mutation): debug copy with the fixed function's condition
inverted (`-eq 0` → `-ne 0`, exactly one line via sed range) exits 1
with exactly one `failed` line (`FAULTY_ARP_EXIT=1`). End-to-end
proof in situ: fail path → `ret=1` → nonzero exit.

Complete matrix: harness HEAD swallow (failed/ret=0) → harness fixed
mismatch (ret=1) → harness fixed match (ok/ret=0) → guest healthy
green (6/6) → guest faulty red (exit 1). `bash -n` + `shellcheck -S
error` clean; diff is 1 file, 1 insertion.

Interview lens: reusing proven apparatus (initramfs + lean kernel +
verdict pattern) turned a second guest campaign from a two-day saga
into a one-hour exercise. The `source`-without-slash resolution rule
(PATH, then CWD fallback — verified, not assumed) decided the staging
layout.

## Ep 4 — Branch + commit + patch prep (2026-11-15)

At user request: branch `arp-evict-ret-fix` cut at b3dfbde62cf19
(clean base — NOT on the veth branch, so the two patches stay
independent), fix carried over, staged by name, committed with `-s`
as 570b9733db3cf (verified 1 file, 1 insertion). v1 file at
`vm-arp/patch/0001-*.patch` (`[PATCH net]`, no changelog needed for
v1); checkpatch clean, reverse-apply verified. Recipients:
get_maintainer netdev set + Po-Hsu Lin <po-hsu.lin@canonical.com>
(author of the incomplete 1856628baa bulk fix — natural reviewer).
USER sends. Quoting lesson (my error, caught before anything sent):
`--cc "Name" \<addr\>` is TWO shell words — `--cc` eats only the name
and git parses `<addr>` as a revision (`fatal: ambiguous argument`).
Named recipients must be ONE quoted word:
`--cc "Name <addr>"`. Bare addresses need no quotes.

## Next

1. (Done above.) Original suggested message, as committed
   (Fixes: 1856628baa170):

```text
selftests: net: arp_ndisc_evict_nocarrier: propagate the last test failure

run_arp_evict_nocarrier_disabled_all() reports mismatches with a
"failed" line but never sets ret, so the script exits 0 even when the
all.arp_evict_nocarrier=0 test fails. The 2023 bulk fix wired the
other five test functions and missed this one; the v6 twin
(run_ndisc_evict_nocarrier_disabled_all) already sets ret=1. Set
ret=1 on mismatch.

Fixes: 1856628baa170 ("selftests: net: return non-zero for failures reported in arp_ndisc_evict_nocarrier")
Signed-off-by: <user's own `git commit -s`>
```

## Ep 5 — APPLIED to net-next (2026-11-19)

patchwork-bot mail (`<179504701452.2637749.16212661545923401751.git-patchwork-notify@kernel.org>`,
Nov 19 00:10 UTC): applied to netdev/net-next.git (main) by Jakub
as `3873583557dc`
(https://git.kernel.org/netdev/net-next/c/3873583557dc), with
Hangbin's Reviewed-by. Note it landed in net-next even though sent
as `[PATCH net]` — consistent with Jakub's later point-4 rule
(selftest fixes belong in net-next, no Fixes tags).

"Still applied?" check (same day): NOT verifiable from the sandbox
(no network; local trees predate Nov 19; object unknown locally).
Almost certainly yes: Jakub's later "tossing all your submissions
from patchwork" mail concerns patchwork state (pending entries),
not git history — tossing is not reverting, and the arp patch had
been committed 21h earlier. A revert would arrive as its own
commit + mail. Confirm where network exists:
`git fetch <net-next> && git merge-base --is-ancestor
3873583557dc <net-next>/main` (or open the git.kernel.org link).

Interview lens: patchwork tracks email state, git tracks history —
withdrawing/superseding a submission never rewrites a commit.
"Applied" (bot mail + hash) is a durable fact; only a revert
commit can undo it.
