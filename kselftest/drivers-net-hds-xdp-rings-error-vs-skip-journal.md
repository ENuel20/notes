# Bug journal: hds.py XDP tests error instead of skipping on unsupported ring-set

Status: committed + patch prepared (`vm-hds/patch/`,
`[PATCH net-next]`, no `Fixes:` per Jakub's rule). NOT sent (user
sends, staggered after the v5 flow). First drivers/net find; new
defect class for this project: error-vs-skip misclassification.

## The defect (exact)

`tools/testing/selftests/drivers/net/hds.py`: four test functions
call `netnl.rings_set()` with no `NlError` handling —
`set_xdp()`, `enabled_set_xdp()`, `ioctl_set_xdp()`,
`ioctl_enabled_set_xdp()` — while their `set_hds_*()` siblings in
the same file all catch `NlError` and raise `KsftSkipEx` on EINVAL /
EOPNOTSUPP. On a device where ring-set is unsupported (get works,
set doesn't — the exact case the siblings guard), these four tests
ERROR (uncaught exception → `not ok`, exit 1) instead of SKIPping,
failing the whole run on hardware the suite should skip.

Fix: wrap all four calls in the sibling try/except (per-site accurate
messages; EOPNOTSUPP text copied verbatim). 1 file, 32 insertions,
8 deletions. Exit-code impact: ERROR (exit 1) → SKIP (exit 0) on
affected devices; zero behavior change where set works.

## Ep 1 — Find + proof (2026-11-16)

Found reading hds.py cold during the drivers/net sweep (after ksft.py
and gro_lib.py both read clean). The asymmetry leapt out: five
guarded `rings_set` calls vs four bare ones in adjacent functions.

Proof via stub harness (`/tmp/hds_harness.py`, no hardware needed):
fake netnl object whose `rings_get` reports a mode and whose
`rings_set` raises faithful `NlError` (constructed exactly like the
real one: `NlError(FakeMsg(-errno))`, verified against
`tools/net/ynl/pyynl/lib/ynl.py:128`), calling the REAL test
functions with defer armed (mimicking `ksft_run`):

- Pre-fix: all four let NlError(95) escape → test ERROR. Bug shown.
- Post-fix: all four raise KsftSkipEx, for BOTH EOPNOTSUPP and
  EINVAL (8/8), with accurate per-site messages.

Deliberately NOT touched: the `set_hds_enable` EINVAL message says
"disabling..." while enabling (copy-paste wart in a function I
didn't otherwise modify — recorded as a micro-lead, left out for
patch focus).

Killed along the way: `set_hds_thresh_max` missing a
`'hds-thresh-max' in rings` guard that two siblings have. Kernel-side
check (`net/ethtool/rings.c:121-125`) shows thresh and thresh-max are
filled under ONE shared condition (partial fill discards the whole
reply), so thresh-without-max is impossible — the siblings' guards
are dead defense, and the missing one is harmless. Lesson repeated:
verify reachability in the producer before claiming a consumer bug.

## Ep 2 — Origin + patch prep (2026-11-16)

Origin via GitHub file history (8 commits) + local per-commit `git
show` scans: all four unguarded calls come from 29b036be1b0b
(2025-02-20, "selftests: drv-net: test XDP, HDS auto and the ioctl
path") — real parent verified, non-boundary. (Side discovery: that
commit added each function TWICE; 3661253d2253 later deleted the
duplicates, pure 29-deletion cleanup, so origin stands.)

```text
Fixes: 29b036be1b0b ("selftests: drv-net: test XDP, HDS auto and the ioctl path")
```

Branch `hds-skip-fix` cut at b3dfbde62cf19, committed with `-s` as
8ee70db7319d3. v1 file at `vm-hds/patch/0001-*.patch` (`[PATCH
net]`); checkpatch clean, reverse-apply verified. Recipients:
netdev set + Andrew Lunn. USER sends.

Interview lens: (a) error-vs-skip is a verdict-correctness issue,
not cosmetics: uncaught exceptions fail entire runs on hardware the
suite should skip, training everyone to ignore red. (b) Sibling
asymmetry is the fastest detector — when N-1 of N siblings guard an
operation, the odd ones out are guilty until proven intentional.
(c) Python test logic with stubbed I/O is fully unit-provable on an
unprivileged host — no hardware needed when the defect is in
exception routing, not device behavior.

## Ep 3 — 80-col wrap follow-up (2026-11-16)

Tianyi's veth review triggered a width audit across all patch
branches: the two new `raise KsftSkipEx("resetting HDS mode...")`
lines measured 94 columns. Wrapped via implicit string concat
(message byte-identical — re-verified with the stub harness, same
8/8 SKIP output), recompiled, amended (now 7d726c5e82965),
regenerated the v1 file, checkpatch clean, reverse-apply verified.

## Ep 4 — net-next retarget (2026-11-20)

Per Jakub's rule: amended `7d726c5e82965` → `dcfe011fd4b39`
dropping only the `Fixes:` line (origin `29b036be1b0b` stays
recorded in Ep 2); patch regenerated in one run with
`--subject-prefix="PATCH net-next"`. checkpatch 0/0/0,
reverse-applies. Recipients: standard netdev set (get_maintainer).
USER sends, fresh thread, staggered after v5 (send block in the
final report; same shape for all five drv-net singles).
