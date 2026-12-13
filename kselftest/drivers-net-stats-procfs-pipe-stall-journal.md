# Bug journal: stats.py procfs hammer loops stall on full pipes

Status: committed + patch prepared (`vm-stats/patch/`,
`[PATCH net-next]`, no `Fixes:` per Jakub's rule). NOT sent (user
sends, staggered after the v5 flow).

## The defect (exact)

`tools/testing/selftests/drivers/net/stats.py`,
`__run_inf_loop()`:

```python
def __run_inf_loop(body):
    body = body.strip()
    if body[-1] != ';':
        body += ';'

    return subprocess.Popen(f"while true; do {body} done", shell=True,
                            stdout=subprocess.PIPE, stderr=subprocess.PIPE)
```

Three call sites run infinite `cat /proc/net/dev` loops through it
(`procfs_hammer` ×2, `procfs_downup_hammer`'s stats loop) and NEVER
read the child's stdout. The pipe buffer (64KB) fills in
milliseconds then `cat` blocks on write forever: the "hammer" stalls
almost immediately, so the multi-second measurement windows run with
essentially ZERO parallel reads — the test's stated purpose
("make sure drivers can handle parallel reads") is defeated while
the test still passes.

Worse, the stall is masked: the liveness checks
(`ksft_is(one.poll(), None)`) pass because a write-blocked process
is still alive. Nothing distinguishes "hammering" from "stuck".

Demonstration (host, exact helper copy, no hardware needed):

```text
child pids: ['198']
child 198: wchan=pipe_write
shell cpu ticks after 2s wall: 2
bytes produced in 2s of 'hammering': 62339
```

Read: after 2 seconds the child sits in `pipe_write`, has consumed
~0 CPU, and produced ~one pipe buffer. An unblocked loop would show
megabytes and real CPU time.

NOT affected: the `updown` loop in `procfs_downup_hammer`, whose
output IS consumed (`communicate()` + iteration count) and whose
~1 byte/cycle can never fill the buffer. Any fix must keep that
call site on pipes.

## Ep 1 — Find (2026-11-16)

Found reading stats.py cold during the drivers/net sweep. The
pattern (`Popen(stdout=PIPE)` + infinite producer + no reader) is
visible on sight once you check every `Popen` for its drain; the
`is-alive`-while-blocked masking confirmed it as a real
effectiveness bug rather than a nit. No lore check yet (do before
any patch); origin/`Fixes` archaeology not yet done (likely the
file's creation commit — verify via the GitHub-history method, never
local `-S` near the graft boundary).

## Fix design (not yet applied — awaiting user go)

Add an opt-in quiet mode, use it only for the never-consumed loops:

```python
def __run_inf_loop(body, quiet=False):
    ...
    stdout = subprocess.DEVNULL if quiet else subprocess.PIPE
    return subprocess.Popen(..., stdout=stdout, stderr=subprocess.PIPE)
```

Call sites: `quiet=True` on the three `cat` loops; `updown` loop
unchanged (its output is consumed). stderr stays piped everywhere
(`cat` errors are near-impossible; changing that is out of scope).

Alternative considered and rejected: appending `> /dev/null` inside
the loop-body strings. Smaller diff, but hides the intent and splits
the convention across call sites; the parameter makes the contract
explicit ("output is intentionally discarded").

Verification plan (same standard as prior finds): re-run the demo
harness against fixed helper (expect: spinning, wchan != pipe_write,
CPU ticks >> 0 over 2s); full-file `py_compile`; targeted lore +
tree-state checks; then branch/commit/patch on user request.

Interview lens: (a) every pipe needs a reader — `stdout=PIPE` with
an infinite producer and no consumer is a guaranteed stall; audit
`Popen` calls by pairing each pipe with its drain. (b) Liveness
probes (`poll() is None`) cannot distinguish running from blocked —
assert PROGRESS (bytes/CPU), not aliveness, when the property under
test is activity. (c) When one call site legitimately needs the old
behavior (output consumed), parameterize with a default that
preserves it; never flip shared-helper semantics globally. (d) The
journal is the source of truth, not memory: a condensed summary
recalled "302KB" accumulations for this bug, but the journal's
recorded evidence is wchan=pipe_write + 2 ticks + 62339 bytes —
re-reading before writing the commit message caught the error.
(e) `git log --follow` on this tree prints ~92 unrelated HEAD
commits before the file's real 13-commit history (shallow/graft
noise); never trust log plumbing near the boundary — verify origin
with a direct per-commit `git show` plus a parent-existence check.

## Ep 2 — Fix + verification (2026-11-17)

Applied the Ep-1 design exactly. `__run_inf_loop()` gained
`quiet=False`; stdout becomes DEVNULL when set. All three `cat`
call sites (`procfs_hammer` ×2 at new lines 244/246,
`procfs_downup_hammer`'s stats loop at line 281) pass
`quiet=True`. The `updown` loop (line 291) is untouched. Diff:
1 file, 6 insertions, 5 deletions.

Verification, exact commands and results:

- `python3 -m py_compile
  tools/testing/selftests/drivers/net/stats.py` → clean.
- Width audit over touched lines (223-232, 243-247, 281) →
  no line over 80 cols.
- Config probe `/tmp/stats_probe.py` (helper copied verbatim, 7
  checks: DEVNULL vs PIPE selection, process alive, kill/wait on
  both paths, `quiet=False` == default) → 7/7 PASS.
- Behavioral demo `/tmp/stats_demo_fixed.py` (the journal's
  Ep-1 verification plan, fixed helper): shell consumed **25 CPU
  ticks in 2s** (pre-fix: 2), cats churning with **wchan=0**
  (running; pre-fix: `pipe_write`), verdict SPINNING. First run
  hit a `ProcessLookupError` race (a sampled `cat` exited before
  its `/proc` stat was read — itself evidence of churn); fixed
  the probe to sample wchans in a retry loop. No orphaned `cat`
  processes afterwards.
- Pre-fix vs fixed signals, side by side: wchan pipe_write → 0;
  shell ticks 2 → 25; bytes ~one pipe buffer → unbounded churn.
- Re-verified the `updown` exemption against the real code
  (Tianyi lesson — never assert from memory): line 306
  `stdout, _ = updown.communicate(timeout=5)` drains the pipe,
  line 307 counts iterations from the output. Keeping it piped
  is required, and the default `quiet=False` preserves it.
- `Fixes` archaeology: `git log -S'__run_inf_loop'`
  returned only graft-boundary garbage (a merge tag); the
  `--follow` history's real tail named the file-creation commit
  and 12 follow-ups. Direct `git show 31eae6d995870` proves
  that commit added `def __run_inf_loop(body)` (with PIPE),
  both hammer functions, and all four call sites — and
  `git cat-file -t 31eae6d995870^` returns `commit`, so it is
  not a boundary artifact. `Fixes: 31eae6d995870
  ("selftests: drv-net: test drivers sleeping in
  ndo_get_stats64")`. Origin author is Jakub Kicinski, who is
  therefore the patch's primary To.
- Branch `stats-quiet-fix` cut at `b3dfbde62cf19`; the
  uncommitted socket.c fix was stashed first (`git stash push`
  with a pathspec, popped after) so the commit contains only
  stats.py. Committed with `-s` as `deac528a8d0c2`.
- `./scripts/checkpatch.pl --strict -g HEAD` → 0 errors,
  0 warnings, 0 checks. `git format-patch` →
  `vm-stats/patch/0001-*.patch`; `git apply --check --reverse`
  passes.
- Recipients from `scripts/get_maintainer.pl` on the file.
  Lore re-check remains the user's step at send time (sandbox
  cannot re-fetch; local trees ~5 weeks stale).

Send command (user runs, from repo root) — SUPERSEDED by Ep 3
(retarget changed the patch; command shape below is current):

```sh
git send-email \
  --to kuba@kernel.org \
  --to netdev@vger.kernel.org \
  --to linux-kselftest@vger.kernel.org \
  --cc "Andrew Lunn <andrew+netdev@lunn.ch>" \
  --cc "David S. Miller <davem@davemloft.net>" \
  --cc "Eric Dumazet <edumazet@kernel.org>" \
  --cc "Paolo Abeni <pabeni@redhat.com>" \
  --cc "Shuah Khan <shuah@kernel.org>" \
  --cc linux-kernel@vger.kernel.org \
  --cc skhan@linuxfoundation.org \
  vm-stats/patch/*.patch
```

## Ep 3 — net-next retarget (2026-11-20)

Per Jakub's rule: amended `deac528a8d0c2` → `77d0c22567442`
dropping only the `Fixes:` line (origin `31eae6d995870` stays
recorded in Ep 2); patch regenerated in one run with
`--subject-prefix="PATCH net-next"`. checkpatch 0/0/0,
reverse-applies. Addressing standardized to the single-patch
shape (To: lists, kuba on Cc like the other singles) instead of
the Ep-2 To-kuba form. USER sends, fresh thread, staggered after
v5 (send block in the final report; same shape for all five
drv-net singles).
