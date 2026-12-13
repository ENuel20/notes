# Hunt log: drivers/net Python selftests sweep (exhaustive)

Status: DONE (2026-11-16). Every test + framework file read to a
verdict: 5 finds banked (#8 hds skip, #9 netpoll skip, #10 stats
hammer, #11 env bss order, #12 xdp validate), remainder clean or
parked-weak with reasons. This file records the sweep itself —
files read, verdicts, negative results — so nothing gets
re-audited. Confirmed bugs graduated to per-bug journals.

## Surface map (discovered, not assumed)

`drivers/net/*.py` tests import from `lib.py`, which is the `lib/py/`
*package* (`drivers/net/lib/py/`, 961 lines), whose `__init__.py`
re-exports almost everything from the SHARED library
`net/lib/py/` (1331 lines total):

- `ksft.py` (468) — verdict framework: `ksft_run`, `ksft_exit`,
  `ksft_eq/ne/lt/gt/...`, `KsftSkipEx/FailEx/XfailEx`,
  `ksft_disruptive`, `ksft_setup`, variants.
- `utils.py` (397) — `bkg`, `cmd`, `defer`, `ip`, `ethtool`, `tc`,
  `rand_port`, `wait_*`, bpf helpers.
- `ynl.py` (94), `netns.py` (122), `nsim.py` (135), `bpf.py` (68).
- drivers-local: `env.py` (641: `NetDrvEnv`, `NetDrvEpEnv`,
  `NetDrvContEnv`), `load.py` (142: traffic generators),
  `feat.py` (43), `remote*.py` (75).

Test files to exhaust (19): gro_hw, gro_lib, gro_lro, gro_sw, hds,
macsec, napi_id (CLEAN, read earlier), napi_threaded, netpoll_basic,
ping, pppoe_gro, psp, queues (1 parked micro-lead: over-indented
line 86, no gate evidence), ring_reconfig, rss_key, shaper,
so_txtime, stats, xdp.

## Method for this surface

1. Learn `ksft.py` verdict semantics cold first (what raises vs
   returns; how `ksft_run` aggregates; what exit codes mean) —
   without it, cannot distinguish bug from idiom.
2. Read each test top to bottom; for every assertion/exception path
   ask the adapted three-point check: (a) what condition triggers
   it, (b) does the framework propagate it to the verdict,
   (c) can the trigger fire spuriously (flake) or never fire (dead).
3. Prove dynamically where feasible (Python logic often runs on host
   without root if the hardware/netlink parts are stubbed or
   avoided; full tests need real NICs — note when a find is
   analysis-only and say so plainly).
4. Same gates as before: lore check, tree-state check, shallow-safe
   archaeology, patch hygiene — before any claim ships.

## Read log (append-only)

- `drivers/net/shaper.py` (1372) — CLEAN. Full read: skip-guard
  coverage correct; exact-dict assertions deliberate strictness;
  `ksft_raises` + `cm.exception is None` guard is the best-practice
  pattern (dup_leaves, reject_reparenting); dump-order assertions
  safe (kernel iterates xarray in index order — verified in
  `net/shaper/shaper.c`, not assumed); set/del interdependence is
  by-design for full runs. Parked thin: magic `95` ×4 (correct
  values, MIPS-theoretical), one spacing nit, one stray semicolon.
- `drivers/net/xdp.py` (816) — FIND #12 (see xdp_validate
  journal): `_validate_res` swallows non-first failures +
  misnames previous combo; fixed + 4-case proof + branch/patch.
- `drivers/net/lib/py/remote*.py` (75) — CLEAN. Relative-import
  mechanics verified empirically (`lib.py.remote_netns`
  resolves); netns/ssh remotes trivially sound. (One unused
  import in remote_netns.py — cosmetic, parked silently.)

- `drivers/net/xdp.py` (816) — FIND #12: `_validate_res`
  swallows non-first failures (prints, returns normally) and
  misnames the previous combo (assumes pkt-outer order, drivers
  nest offset-outer). Proven with real function + synthetic
  dicts (pre: swallowed + wrong prev; post: 4/4 cases incl.
  first-combo and pass-path). `Fixes: 0b65cfcef9c5`. Rest
  clean (variant math, MTU/BPF lifecycle, stats assertions).

- `drivers/net/shaper.py` (1372) — CLEAN. Full read: skip-guard
  coverage is correct everywhere it matters; exact-dict assertions
  consistent; defer pairings verified (incl. exec-then-redefer and
  LIFO ordering); `ksft_raises` + `cm.exception is None` guard is
  the correct pattern (better than hds.py's bare deref); set/del
  interdependence is by-design for full runs (filtered-run leak
  parked as acceptable); magic `95` vs errno + spacing nits parked
  as cosmetic (correct values, no gate).
- `drivers/net/napi_id.py` (23) — CLEAN. Trivial bkg+`ksft_eq`
  on helper exit code; no logic to fault.
- `drivers/net/psp.py` (1209) — CLEAN. Falsification on record:
  `main()` passes explicit cases AND globs, which looked like
  double execution — disproven by running the real generator
  (decorated cases are non-callable, skipped by glob discovery;
  0 dupes both modes). Short-recv in helpers theoretical-only
  on loopback (parked); extack direct-indexing verdict-correct.

- `drivers/net/lib/py/load.py` (142) — CLEAN with one parked
  weak lead: `wait_pkts_and_stop()` swallows timeouts (verbose
  logs, no signal); only callers are ring_reconfig's
  traffic-sanity gates. Arguably should fail fast (a timeout
  there means dead traffic), but untriggerable without env
  failure and fix direction (fail vs skip) debatable. Docstring
  typo "pss" noted, not worth a patch alone.

- `drivers/net/lib/py/feat.py` (43) — CLEAN. Defer-after-success
  verified correct against kernel `ethnl_set_features`
  (all-upfront validation, single atomic update — partial
  application impossible at that layer). Missing-feature
  KeyError parked (callers in gro_lib pass read-back keys).

- `drivers/net/ring_reconfig.py` (400) — STRONG STATIC LEAD
  parked (sysfs restore gap, needs HW/netdevsim proof — see
  prior entry); rest clean including min-loop termination
  (traced all paths), silent-timeout question folded into
  load.py verdict above, `(max …)` message mislabel noted as
  cosmetic (prints current, says max — too thin alone).

- `drivers/net/lib/py/env.py` (641) — FIND #11: `attach_bpf`
  writes nk_forward bss as prefix+ifindex vs the BPF-declared
  ifindex+prefix layout (proven via real clang/BPF readelf:
  ifindex@0, prefix@4), plus LE-forced ifindex vs sibling's
  native order. Fixed (2 lines), byte-level proof both
  directions, branch+patch ready. Rest of file clean (env
  validation, netkit discovery, disassoc pairing all verified).

- `drivers/net/pppoe_gro.py` (45) — CLEAN. Thin shim; protocol
  strings compatible with gro_lib's `protocol[-1]` derivation.

- `drivers/net/rss_key.py` (343) — CLEAN. Toeplitz/GF(2) math
  verified by hand: all window bounds exact at every call site,
  rank elimination correct, layout/MSB-numbering consistent,
  empty/unknown layouts and q=0/single-entry tables all skip
  cleanly, `MIN_KEY_LEN=40` exact. Non-issues confirmed: rank
  cap-vs-spread skip difference is cost-driven; rank message
  slightly imprecise when capped (cosmetic, parked).

- `drivers/net/ping.py` (241) — CLEAN, with teeth: generic-vs-
  native skip asymmetry justified (generic XDP always available);
  `_test_v4` early return covered by `require_ipver`; 64KB echo
  safe (lowercase alphabet); socat lifecycle sound.

- `drivers/net/so_txtime.py` (207) — CLEAN (one cosmetic note).
  Verified `bkg(fail=, expect_fail=)` semantics in
  `net/lib/py/utils.py` first: fail→raise-on-nonzero,
  expect_fail→raise-on-zero-or-crash. Slow-machine neutering is
  deliberate and coherent (timing-dependent assertions off on slow
  hosts; the `timing_sensitive` flag provably matters only for
  expect-failure cases). `test_so_txtime_etf`'s variant flag is
  MISNAMED `expect_fail` while meaning expect-success (plumbed
  into `expect_success`; ETF must deliver on-time packets) —
  cosmetic only, parked, not patch-worthy alone.

- `drivers/net/netpoll_basic.py` (396) — FIND #9: missing bpftrace
  → racy `is_alive` check (20/20 FAIL demonstrated, SKIP path
  dead); missing netconsole configfs → uncaught KsftSkipEx
  (traceback + exit 1) since the check runs before `ksft_run`.
  Fixed (sync `shutil.which` gate + TAP skip-all/exit-4 catch);
  post-fix 20/20 SKIP both paths. Single-commit file
  (b3019343e4bd), both defects original.

- `drivers/net/macsec.py` (394) — CLEAN. `defer.exec()` cancels
  before running (no double-delete); `test_vlan_toggle` ping
  condition correct; SA key pairing crossed correctly.

- `drivers/net/napi_threaded.py` (143) — CLEAN. Defer-restore
  order safe (persistent config); unguarded `napi_set` consistent
  file-wide (fail-loud convention, no asymmetry — parked per §3).

- `drivers/net/queues.py` re-check — CLOSED as parked: ruff.toml
  has no `[format]` section and default `ruff check` doesn't
  include indentation rules, so the 12-space line 86 is unenforced
  style with no gate evidence; ruff isn't installed to confirm
  further. Not patch-worthy; do not resurrect without a gate.

- `net/lib/py/ksft.py` (468) — CLEAN. Verdict framework sound:
  fail-dominates-skip on exit code, `ksft_raises` fails correctly on
  all three paths, defer flush runs regardless, TAP/exit mapping
  consistent. Deliberately not pursued: empty-plan exits 0 (TAP
  convention), `frame.code_context[0]` could be None only without
  source files (unreachable here).

- `drivers/net/gro_lib.py` (483) — CLEAN. Retry loop correct
  (`fail=` only on last attempt; ret==42 short-circuits); defer-
  before-apply ordering right everywhere; variant matrix sane;
  `test_gro_capacity` unbounded loop is informational probe design
  (never asserts by intent), not a bug. `get_queues`' redundant
  private netlink socket is a harmless quirk.

- `drivers/net/hds.py` (300) — FIND #8: 4 unguarded `rings_set`
  calls error instead of skipping (siblings guard EINVAL/
  EOPNOTSUPP); stub-harness proved pre-fix escape + post-fix 8/8
  skips; `Fixes: 29b036be1b0b`. Killed alongside: thresh-max guard
  question (kernel fills both attrs atomically — impossible state).

- `drivers/net/stats.py` (321) — FIND #10: `__run_inf_loop` cat
  hammers stall on full pipes (demonstrated: wchan pipe_write,
  ~0 CPU, 1 buffer per 2s); alive-checks mask it. Fix designed
  (opt-in `quiet` → DEVNULL for unconsumed loops), not applied.
- Backlog: EMPTY — surface exhausted. Covered: ksft, utils
  (defer/tool/bkg/cmd/process), gro_lib (+hw/sw/lro shims),
  pppoe_gro, macsec, napi_id, napi_threaded, netpoll_basic
  (find #9), ping, psp, queues (parked micro-lead), so_txtime,
  stats (find #10), rss_key,
  ring_reconfig (strong static lead parked), shaper, xdp
  (find #12), hds (find #8), env.py (find #11), load.py, feat.py,
  queues.py (indent parked), remote*.py.

## Interview lens (accumulating)

- Framework-first auditing: learn the verdict/aggregation semantics
  of shared test libraries before judging any single test — most
  "bugs" a cold reader spots in test files are framework idioms.
- Import archaeology: `from lib.py import X` is a package re-export
  chain (`drivers/net/lib/py/__init__.py` → `net/lib/py/`); follow
  it before assuming where behavior lives.
