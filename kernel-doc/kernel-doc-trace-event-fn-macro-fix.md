# Fix: kernel-doc does not understand TRACE_EVENT_FN() family

Branch: `fix-trace-event-fn-kdoc`, based on `mainline-latest` (`551c722f4080`).
Commit: `75ff12d1f1ad` (2 files, +45/-1).
Status: fix verified, committed on the branch, not sent.

## The bug, simply

Any kernel-doc comment above a `TRACE_EVENT_FN(...)` tracepoint fails,
even when the doc is correct. Example `drivers/gpu/drm/panthor/panthor_trace.h:28`:

```
Unrecognized tracepoint format:
TRACE_EVENT_FN(gpu_power_status, TP_PROTO(...
expecting prototype for gpu_power_status(). Prototype was for TRACE_EVENT_FN() instead
```

plus garbage params like `__assign_str(dev_name`. Good docs produce errors
and no RST output.

## Why TRACE_EVENT_SYSCALL is included, and what was left out

Checked `include/linux/tracepoint.h:685-700`:

- `TRACE_EVENT(name, proto, args, struct, assign, print)` — already handled
- `TRACE_EVENT_FN(name, proto, args, struct, assign, print, reg, unreg)` — missing, fixed
- `TRACE_EVENT_FN_COND(name, proto, args, cond, struct, assign, print, reg, unreg)` — missing, fixed
- `TRACE_EVENT_CONDITION(name, proto, args, cond, struct, assign, print)` — missing, fixed
- `TRACE_EVENT_SYSCALL(name, proto, args, struct, assign, print, reg, unreg)` — missing, fixed too

`TRACE_EVENT_SYSCALL` has the exact same `(name, proto, ...)` layout and the
same `TP_PROTO()` extraction works for it. Only in-tree users are
`sys_enter`/`sys_exit` in `include/trace/events/syscalls.h` (no kernel-doc),
but one extra regex prevents the identical failure if anyone documents them.
Cost is one pattern; behavior for existing macros is unchanged.

Left out on purpose: `DECLARE_EVENT_CLASS` (defines a template, not an
instance), `DEFINE_EVENT_CONDITION`, and `TRACE_EVENT_NOP` (generates empty
stubs). Different semantics, out of scope for this bug.

Root cause detail: the guard in `process_proto_function` uses substring
match `TRACE_EVENT|...`, which already matches `TRACE_EVENT_FN`, so the code
entered `tracepoint_munge()` — but munge only matched `TRACE_EVENT\(` with
the literal open-paren, which never matches `TRACE_EVENT_FN(`. Hence
"Unrecognized" + fallback to macro name as function name.

## How it was fixed (commands + process)

1. New branch at mainline tip, so the bug is known-valid upstream:
  `git checkout -b fix-trace-event-fn-kdoc mainline-latest`
  (`mainline-latest` == `mainline/master` == `551c722f4080`, verified with
  `git rev-parse` before branching.)

2. Confirmed macros exist and SYSCALL decision:
  `grep -rn "define TRACE_EVENT" include/linux/tracepoint.h include/trace/`
  `sed -n '680,700p' include/linux/tracepoint.h`
  `sed -n '1,60p' include/trace/events/syscalls.h`

3. Reproduced before fixing:
  `./scripts/kernel-doc -v -N drivers/gpu/drm/panthor/panthor_trace.h`
  -> 4 errors (`Unrecognized...`, garbage params, `Prototype was for TRACE_EVENT_FN()`).
  Minimal `/tmp/t3.c` reproducer gave the same output.

4. Edited `tools/lib/python/kdoc/kdoc_parser.py`:
   - `tracepoint_munge()`: added name extraction for `TRACE_EVENT_FN\(`, `TRACE_EVENT_FN_COND\(`, `TRACE_EVENT_CONDITION\(`, `TRACE_EVENT_SYSCALL\(` (name is always group 1, unlike `DEFINE_EVENT` where it is group 2 — untouched).
   - `process_proto_function()`: guard regex made explicit:
     `TRACE_EVENT|TRACE_EVENT_FN|TRACE_EVENT_FN_COND|TRACE_EVENT_CONDITION|TRACE_EVENT_SYSCALL|DEFINE_EVENT|DEFINE_SINGLE_EVENT`
     (behavior same as before via substring; now documents intent).

5. Added regression test `TestTraceEventFn` in `tools/unittests/test_kdoc_parser.py`
   (same style as the applied `TestContextLockStruct` patch: `mock_open` +
   `KernelDoc.parse_kdoc()`, assert 1 entry named `trace_gpu_power_status`
   with `warnings == []` and params `['dev', 'shader_bitmap']`).

6. Verified after fixing:
  `./scripts/kernel-doc -v -N drivers/gpu/drm/panthor/panthor_trace.h` -> no warnings.
  `./scripts/kernel-doc drivers/gpu/drm/panthor/panthor_trace.h` -> correct RST
  (`.. c:function:: void trace_gpu_power_status (const struct device *dev, ...)`
  with all 4 params).
  Matching-name repros for `FN_COND`, `CONDITION`, `SYSCALL` -> zero warnings.
  `python3 tools/unittests/test_kdoc_parser.py` -> `Ran 74 tests` (73 + 1 new), all OK.

7. Committed on the branch (code files only; this note stays untracked):
  `git add tools/lib/python/kdoc/kdoc_parser.py tools/unittests/test_kdoc_parser.py`
  `git commit` with the message below.

## Commit message (as committed)

```
docs: kdoc: handle TRACE_EVENT_FN() family in tracepoint parser

kernel-doc fails to parse tracepoint declarations that use the
TRACE_EVENT_FN() family, e.g. gpu_power_status in
drivers/gpu/drm/panthor/panthor_trace.h:28:

  Unrecognized tracepoint format:
  TRACE_EVENT_FN(gpu_power_status, TP_PROTO(...) ...
  expecting prototype for gpu_power_status(). Prototype was for
  TRACE_EVENT_FN() instead

include/linux/tracepoint.h defines TRACE_EVENT_FN(),
TRACE_EVENT_FN_COND(), TRACE_EVENT_CONDITION() and
TRACE_EVENT_SYSCALL() with the same (name, proto, args, ...)
layout as TRACE_EVENT(), but tracepoint_munge() only matches
TRACE_EVENT(), so the macro name is kept as the prototype and the
TP_PROTO() arguments leak into the parameter list as garbage.

Teach tracepoint_munge() to extract the tracepoint name from each
of these variants and list them explicitly at the call site, so a
correctly documented TRACE_EVENT_FN() tracepoint produces no
warnings.

Add a regression test for the gpu_power_status declaration.

Assisted-by: LLM
Signed-off-by: Omokefe Emmanuel Onanaroghene <emmaonana18@gmail.com>
```

Format notes (matches your applied `c5a1db74` context_lock_struct patch):
short `docs: kdoc:` subject, failure quoted with file:line + verbatim
warning, cause in code terms, what the fix does, regression-test line,
`Assisted-by: LLM` (Corbet requires it when AI assisted), `Signed-off-by`.
No `Fixes:` tag: this was never supported in the Python parser, so there is
no single introducing commit (unlike the struct_group_tagged regression).

---

## Amended commit (context_lock_struct style, as committed)

```
docs: kdoc: handle TRACE_EVENT_FN() family in tracepoint parser

kernel-doc fails to parse tracepoint declarations that use
TRACE_EVENT_FN(), e.g. gpu_power_status:

  drivers/gpu/drm/panthor/panthor_trace.h:28 ... Unrecognized
  tracepoint format ...
  ... expecting prototype for gpu_power_status(). Prototype was for
  TRACE_EVENT_FN() instead

tracepoint_munge() only matches TRACE_EVENT(), so the macro name is
kept as the prototype and the TP_PROTO() arguments leak into the
parameter list as garbage.

Match TRACE_EVENT_FN(), TRACE_EVENT_FN_COND(),
TRACE_EVENT_CONDITION() and TRACE_EVENT_SYSCALL() the same way as
TRACE_EVENT() and list them explicitly at the call site in
process_proto_function().

Add a regression test for the gpu_power_status declaration.

Assisted-by: LLM
Signed-off-by: Omokefe Emmanuel Onanaroghene <emmaonana18@gmail.com>
```

What changed vs the first version: problem stated first with the file:line
and the verbatim error, then what was added/changed (`tracepoint_munge()`
patterns + explicit list at the call site in `process_proto_function()`),
then the regression-test line. Written for people who know this file better
than I do, so no background on kernel-doc basics.

## Before/after: "macro name kept as prototype, TP_PROTO leaks as garbage"

Kernel lexicon used below: `prototype` = the declaration text kernel-doc
attaches the `/**` comment to; `entry.identifier` = the symbol name parsed
from the doc title (`gpu_power_status`); `entry.prototype` = the accumulated
prototype text; `TP_PROTO(...)` = the tracepoint's real parameter list;
`TP_ARGS`/`TP_STRUCT__entry`/`TP_fast_assign`/`TP_printk` = the rest of the
tracepoint definition; `dump_function()` = the routine that splits the
prototype into `parameterlist` and checks each `@param` against it.

### BEFORE (unpatched, `551c722f4080`)

`tools/lib/python/kdoc/kdoc_parser.py:1532` `tracepoint_munge()` only has:

```
r = KernRe(r'TRACE_EVENT\((.*?),')   # matches TRACE_EVENT( only
```

`TRACE_EVENT_FN(gpu_power_status, ...` never matches, because after
`TRACE_EVENT` comes `_`, not `(`. So `tracepointname` stays `None` and line
1576-1578 emits `Unrecognized tracepoint format`, returning `proto`
unchanged. Then `process_proto_function()` line ~1620 calls `dump_function()`
on the raw macro text, which parses `TRACE_EVENT_FN` as the function name
and everything comma-separated inside as parameters.

Command:

```
./scripts/kernel-doc -v -N drivers/gpu/drm/panthor/panthor_trace.h
```

Output (4 errors):

```
Info: drivers/gpu/drm/panthor/panthor_trace.h:15 Scanning doc for function gpu_power_status
Warning: drivers/gpu/drm/panthor/panthor_trace.h:38 Unrecognized tracepoint format:
TRACE_EVENT_FN(gpu_power_status, TP_PROTO(...), TP_ARGS(...), ...)
Warning: ... function parameter 'gpu_power_status' not described in 'TRACE_EVENT_FN'
Warning: ... function parameter '' not described in 'TRACE_EVENT_FN'
Warning: ... function parameter '__assign_str(dev_name' not described in 'TRACE_EVENT_FN'
Warning: ... expecting prototype for gpu_power_status(). Prototype was for TRACE_EVENT_FN() instead
```

In code terms: `entry.identifier` = `gpu_power_status` (from the doc title,
`kdoc_parser.py:1265` `doc_begin_func`), but `entry.prototype` =
`TRACE_EVENT_FN(...)`, so the identifier check fails, and `TP_PROTO(const
struct device *dev, ...)` plus `TP_ARGS(...)` contents get split on commas
into bogus `parameterlist` entries (`gpu_power_status`, empty string,
`__assign_str(dev_name`, ...). That is the "leak": tracepoint body text
showing up as function parameters.

### AFTER (patched, branch `fix-trace-event-fn-kdoc`)

`tracepoint_munge()` (`kdoc_parser.py:1532`, new lines 1545-1559) extracts
group 1 from each variant — `TRACE_EVENT_FN\((.*?),`,
`TRACE_EVENT_FN_COND\((.*?),`, `TRACE_EVENT_CONDITION\((.*?),`,
`TRACE_EVENT_SYSCALL\((.*?),` — and the existing `TP_PROTO\((.*?)\)`
extraction is reused. On success munge rewrites (line ~1580):

```
proto = "static inline void trace_gpu_power_status(const struct device *dev, u64 shader_bitmap, ...)"
self.entry.identifier = "trace_" + "gpu_power_status"
```

so `dump_function()` sees a normal C prototype. Same command now prints:

```
Info: drivers/gpu/drm/panthor/panthor_trace.h:15 Scanning doc for function gpu_power_status
Info: drivers/gpu/drm/panthor/panthor_trace.h:51 Scanning doc for function gpu_job_irq
```

zero warnings, and full output starts:

```
.. c:function:: void trace_gpu_power_status (const struct device *dev, u64 shader_bitmap, u64 tiler_bitmap, u64 l2_bitmap)
```

Parsed entry (checked via `KernelDoc.parse_kdoc()` on the reproducer):
`name = trace_gpu_power_status`, `type = function`,
`parameterlist = ['dev', 'shader_bitmap', ...]`, `warnings = []`.
`FN_COND`/`CONDITION`/`SYSCALL` repros with matching doc names also give
zero warnings; mismatched doc names still correctly warn (name check intact).

Files and lines (patched tree): `kdoc_parser.py:1532` (`tracepoint_munge`),
`:1545-1559` (new patterns), `:1572` (`TP_PROTO` extraction, reused),
`:1580-1581` (munge rewrite), `:1585` (`process_proto_function`),
`:1620` (explicit macro list at call site); macro definitions:
`include/linux/tracepoint.h:685-700`; example tracepoint:
`drivers/gpu/drm/panthor/panthor_trace.h:15-50`; regression test:
`tools/unittests/test_kdoc_parser.py` class `TestTraceEventFn`.
`python3 tools/unittests/test_kdoc_parser.py` -> 74 tests, all OK.


y