# Bug journal: netpoll_basic fails instead of skipping on missing prerequisites

Status: committed + patch prepared (`vm-netpoll/patch/`,
`[PATCH net-next]`, no `Fixes:` per Jakub's rule). NOT sent (user
sends, staggered after the v5 flow). New defect classes for this
project: racy verdict + uncaught skip outside the runner.

## The defects (exact)

`tools/testing/selftests/drivers/net/netpoll_basic.py`, two related
prerequisite-handling bugs (one patch: same file, same theme —
missing prerequisites must SKIP, never ERROR):

**1. Missing bpftrace binary: racy check, effectively always FAIL.**
`bpftrace_start()` spawns the worker thread, then immediately checks
`is_alive()` to decide SKIP-vs-proceed. The main thread virtually
always wins that race (microseconds vs the worker's millisecond
startup-then-crash), so the SKIP path is dead: with no bpftrace
installed, the worker dies unnoticed and the run later fails with
"bpftrace failed to run!?" instead of skipping. Demonstrated 20/20
FAIL pre-fix with a faithful stub (worker raises FileNotFoundError,
as a missing binary would).
Fix: synchronous `shutil.which("bpftrace")` gate raising KsftSkipEx
before the thread starts (existing `is_alive` check kept as a
backstop). Post-fix: 20/20 deterministic SKIP with `PATH` emptied.

**2. Missing netconsole configfs: uncaught KsftSkipEx → traceback +
exit 1.** `test_check_dependencies()` runs in `main()` BEFORE
`ksft_run()`, so its SKIP exception has no handler: the process dies
with a traceback and exit code 1 (FAIL) on kernels without
CONFIG_NETCONSOLE_DYNAMIC. Demonstrated on host (no configfs dir):
traceback + exit 1 pre-fix. Fix: catch in `main()`, print a TAP
skip-all plan (`1..0 # SKIP <reason>`) and exit 4 (kselftest skip
code; verified post-fix verbatim).

## Ep 1 — Find + origin (2026-11-16)

Found reading netpoll_basic.py cold during the drivers/net sweep
(after ksft.py, gro_lib.py, macsec.py, napi_threaded.py all read
clean — the `is_alive()`-immediately-after-`start()` pattern stood
out as a race on sight; the uncaught skip surfaced while tracing
where `main()` could exit nonzero).

Origin: the file has exactly ONE commit in its history —
b3019343e4bd (2025-07-14, "selftests: net: add netpoll basic
functionality test"), verified with a real parent (non-boundary).
Both defects date to creation.

```text
Fixes: b3019343e4bd ("selftests: net: add netpoll basic functionality test")
```

Lore check: no existing fix (file barely discussed; no parallel work
found). Tree-state: bug present in working tree (Nov 9 base); the
file is byte-identical in net-next (single-commit file, untouched
since 2025 — verified via the 1-commit history, not just the
shallow clone).

## Ep 2 — Patch prep (2026-11-16)

Branch `netpoll-skip-fix` cut at b3dfbde62cf19 (clean base;
uncommitted socket.c fix rode along untouched, excluded by
named-file staging), committed with `-s` as a4010ef73863f (1 file,
12+/1-). v1 file at `vm-netpoll/patch/0001-*.patch`
(`[PATCH net]`); checkpatch clean, reverse-apply verified. USER
sends (standard netdev recipients + file author Breno Leitao
<leitao@debian.org> as a natural Cc — author of the file).

Interview lens: (a) never decide SKIP-vs-FAIL by racing the main
thread against worker startup — gate prerequisites synchronously
before spawning work. (b) Exceptions are verdicts only inside the
runner: a `KsftSkipEx` raised before `ksft_run()` starts is an
uncaught traceback + exit 1, i.e. the opposite of a skip — trace
every raise to its handler. (c) Threading + test verdicts: worker
exceptions die in `threading` tracebacks and NEVER reach the
runner; any signal the verdict needs must cross via shared state
(here: `MAPS` contents) or be checked before spawning.

## Ep 3 — net-next retarget (2026-11-20)

Per Jakub's rule: amended `a4010ef73863f` → `59ad3de162a1a`
dropping only the `Fixes:` line (origin `b3019343e4bd` stays
recorded in Ep 1); patch regenerated in one run with
`--subject-prefix="PATCH net-next"`. checkpatch 0/0/0,
reverse-applies. Recipients: standard netdev set (get_maintainer).
USER sends, fresh thread, staggered after v5 (send block in the
final report; same shape for all five drv-net singles).
