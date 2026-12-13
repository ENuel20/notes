# kernel-doc bugs — simple list + how they were found + mainline check

Tree tested: `8d3ae59288f1 Linux 7.2` (branch `genl_rcv_msg_old_commit`).
Mainline tested: `mainline/master` at `551c722f4080`.
Tool: `scripts/kernel-doc -> tools/docs/kernel-doc`, parser in `tools/lib/python/kdoc/`.
Rule: only real bugs. No spelling-in-prose, no formatting/whitespace.

## The bugs, in simple words

### Parser bug 1: kernel-doc does not understand TRACE_EVENT_FN
- Where: `tools/lib/python/kdoc/kdoc_parser.py`, function `tracepoint_munge` (~line 1484) and `process_proto_function` (~line 1556).
- What happens: any doc for a `TRACE_EVENT_FN(...)` tracepoint fails.
- Example: `drivers/gpu/drm/panthor/panthor_trace.h:28`
  Doc says `gpu_power_status` with `@dev, @shader_bitmap, @tiler_bitmap, @l2_bitmap`. That doc is correct.
  But kernel-doc prints:
  `Unrecognized tracepoint format: TRACE_EVENT_FN(gpu_power_status, TP_PROTO(...`
  `expecting prototype for gpu_power_status(). Prototype was for TRACE_EVENT_FN() instead`
  plus garbage params like `__assign_str(dev_name`.
- Why it is a real bug: `TRACE_EVENT_FN` is a real kernel API (see `include/linux/tracepoint.h:687`). The parser only knows `TRACE_EVENT|DEFINE_EVENT|DEFINE_SINGLE_EVENT`, so it treats the macro name as a function name. Good docs produce errors and no output.
- Fix: add `TRACE_EVENT_FN`, `TRACE_EVENT_FN_COND`, `TRACE_EVENT_CONDITION` to the same handling as `TRACE_EVENT`.

### Parser bug 2: kernel-doc does not understand typedef function pointers
- Where: `tools/lib/python/kdoc/kdoc_parser.py:1547`, regex `^(\S+\s+)\(\s*\*(\S+)\)`.
- What happens: `typedef void (*name)(...)` is read as `void()`.
- Examples:
  `drivers/gpu/drm/amd/include/cgs_common.h:90` — `typedef uint32_t (*cgs_read_register_t)(...)` gives `Prototype was for uint32_t() instead`.
  `drivers/md/dm-vdo/wait-queue.h:51` — `typedef void (*vdo_waiter_callback_fn)(...)` gives `Prototype was for void() instead`.
  `drivers/md/dm-vdo/wait-queue.h:57` — `typedef bool (*vdo_waiter_match_fn)(...)` gives `Prototype was for bool() instead`.
- Why it is a real bug: the regex expects `int (*f)` but not leading `typedef`. Minimal reproducer with 4 lines (`typedef void (*my_callback)(int a,int b);`) gives the same error, so it is parser logic, not driver complexity.
- Fix: strip leading `typedef` before that regex, then use `(*name)` as the symbol name.

### Parser bug 3: kernel-doc does not understand DOMAIN_NS(name) wrapper
- Where: missing entry in `tools/lib/python/kdoc/xforms_lists.py` `function_xforms`.
- What happens: wrapper macro name is used as function name.
- Example: `drivers/iommu/generic_pt/iommu_pt.h:113,216,315`
  `#define DOMAIN_NS(op) CONCATENATE(...)`
  `phys_addr_t DOMAIN_NS(iova_to_phys)(struct iommu_domain *domain, ...)`
  Doc `iova_to_phys()` is correct, but kernel-doc prints `Prototype was for DOMAIN_NS() instead`.
- Why it is a real bug: doc is right, parser is wrong. `function_xforms` is the designated place to strip such macros, and `DOMAIN_NS` is not there.
- Fix: add an xform to strip `DOMAIN_NS()` wrapper (or generic `WRAP(name)` handling).

### Doc bug 1: wrong function name in doc header — kprobes
- Where: `arch/mips/kernel/kprobes.c:188-202`
- Simple story: doc title says `evaluate_branch_instrucion` (missing `t`), real function is `evaluate_branch_instruction`.
- kernel-doc says: `expecting prototype for evaluate_branch_instrucion(). Prototype was for evaluate_branch_instruction() instead`, plus `parameter 'p'/'regs'/'kcb' not described`.
- Why real: docs attach to nothing, real function gets no docs. Fix: rename doc title.

### Doc bug 2: wrong function name in doc header — longrun
- Where: `drivers/cpufreq/longrun.c:119-126`
- Simple story: doc title says `longrun_verify_poliy` (missing `c`), real function is `longrun_verify_policy`.
- kernel-doc says: `expecting prototype for longrun_verify_poliy(). Prototype was for longrun_verify_policy() instead`.
- Why real: same as above — broken link. Fix: rename doc title.

### Doc bug 3: placeholder name documents wrong macro — UBI
- Where: `drivers/mtd/ubi/debug.h:83-87`
- Simple story: doc title says `MASK_XXX`, next line is `#define MASK_POWER_CUT_EC (1 << 0)`.
- kernel-doc says: `expecting prototype for MASK_XXX(). Prototype was for MASK_POWER_CUT_EC() instead`.
- Why real: `MASK_XXX` never existed as a symbol; it was a placeholder left behind. Fix: document `MASK_POWER_CUT_EC` or turn into a `DOC:` block.

### Doc bug 4: params/members no longer match code — OMAP
- Where: `arch/arm/mach-omap2/clkt2xxx_dpllcore.c:179-190` and `arch/arm/mach-omap1/clock.h:42-50`
- Simple story: docs were not updated after code changed.
  (a) docs say `@clk: struct clk *`, code is `void omap2xxx_clkt_dpllcore_init(struct clk_hw *hw)` using `to_clk_hw_omap(hw)`. kernel-doc says `parameter 'hw' not described` + `Excess parameter 'clk'`.
  (b) docs say `@allow_idle`, but `struct clkops { enable; disable; }` has no such member. kernel-doc says `Excess struct member 'allow_idle'`.
- Why real: reader gets wrong type/member. Fix: `@clk` -> `@hw`, drop `@allow_idle`.

Note on `cgs_common.h:83`: it has both layers — doc says `cgs_read_register()` but typedef is `cgs_read_register_t`, AND parser bug 2 would still mis-parse even after rename. Fix doc name + parser.

## How the bugs were found (commands + reasons)

1. Baseline — prove tool works:
  `./scripts/kernel-doc --help | head`
  `python3 tools/unittests/test_kdoc_parser.py` -> `Ran 73 tests`, exit 0.
  Reason: later failures are data/parser bugs, not broken setup.

2. Targeted scans — warnings only:
  `./scripts/kernel-doc -v -N -Wall <file>`
  `-N` = warnings only, `-v` = show what was scanned, `-Wall` = include missing Return.
  Files scanned: `arch/mips/kernel/kprobes.c`, `drivers/cpufreq/longrun.c`, `drivers/gpu/drm/amd/include/cgs_common.h`, `drivers/iommu/generic_pt/iommu_pt.h`, `drivers/md/dm-vdo/wait-queue.h`, `drivers/mtd/ubi/debug.h`, `drivers/gpu/drm/panthor/panthor_trace.h`, `arch/arm/mach-omap2/clkt2xxx_dpllcore.c`, `arch/arm/mach-omap1/clock.h`.
  Reason: `expecting prototype ... instead` = doc name != code name. `not described/Excess` = API drift. `Unrecognized tracepoint` = parser gave up.

3. Prioritize — check it is not one-off:
  `grep -c "expecting prototype" doc-bugs/summary.log` (353 in sample corpus) + `sed -n` source reads.
  Reason: same classes repeat (e.g. `arch/powerpc/include/asm/atomic.h`, `drivers/clk/tegra/clk.h`), so inspect source to separate stale docs vs parser mis-parse.

4. Isolate parser vs doc — minimal reproducers in /tmp:
  4-line `typedef void (*my_callback)...` -> `Prototype was for void() instead`.
  6-line `DOMAIN_NS(iova_to_phys)...` -> `Prototype was for DOMAIN_NS() instead`.
  8-line `TRACE_EVENT_FN(gpu_power_status...)` -> `Unrecognized tracepoint format`.
  Reason: if tiny file reproduces, it is parser logic.

5. Root-cause in code:
  `grep -n "TRACE_EVENT" tools/lib/python/kdoc/kdoc_parser.py` -> only 3 macros, no `TRACE_EVENT_FN`.
  `sed -n '1484,1560p' tools/lib/python/kdoc/kdoc_parser.py` -> `tracepoint_munge`.
  `grep -n DOMAIN_NS tools/lib/python/kdoc/xforms_lists.py` -> empty.
  `sed -n '680,695p' include/linux/tracepoint.h` -> proves `TRACE_EVENT_FN` is real API.
  Reason: link symptom to exact lines.

## Mainline master confirmation (same bugs present)

Method: did not switch branches. Used `git show mainline/master:<file>` to prove identical buggy lines, extracted those 9 files to `/tmp/mainline-check/` and ran current `./scripts/kernel-doc -v -N -Wall` on them. Also checked mainline parser still lacks the fix.

Parser still broken on mainline:
- `git show mainline/master:tools/lib/python/kdoc/kdoc_parser.py | grep -n "TRACE_EVENT|DEFINE_EVENT"` -> line 1604 only `TRACE_EVENT|DEFINE_EVENT|DEFINE_SINGLE_EVENT`, zero hits for `TRACE_EVENT_FN`.
- `git show mainline/master:tools/lib/python/kdoc/xforms_lists.py | grep -n DOMAIN_NS` -> empty (still missing).
- `git show mainline/master:...kdoc_parser.py | grep -n '^(\S+\s+)'` -> line 1595 same old regex.
- Diff `HEAD..mainline/master -- tools/lib/python/kdoc/kdoc_parser.py` shows only suggestion-hint + newline-strip changes, no fix for P1/P2/P3.

Doc lines still identical on mainline (`git show mainline/master:<file> | grep -n <pattern>`):
- `arch/mips/kernel/kprobes.c:189` still `evaluate_branch_instrucion -`
- `drivers/cpufreq/longrun.c:120` still `longrun_verify_poliy`
- `drivers/mtd/ubi/debug.h:84` still `MASK_XXX:`
- `arch/arm/mach-omap2/clkt2xxx_dpllcore.c:190` still `(struct clk_hw *hw)` with doc `@clk`
- `arch/arm/mach-omap1/clock.h:46` still `@allow_idle`
- `drivers/gpu/drm/amd/include/cgs_common.h:84,90` still `cgs_read_register()` vs `cgs_read_register_t`
- `drivers/md/dm-vdo/wait-queue.h:51` still `typedef void (*vdo_waiter_callback_fn)`
- `drivers/gpu/drm/panthor/panthor_trace.h:28` still `TRACE_EVENT_FN(gpu_power_status,`
- `drivers/iommu/generic_pt/iommu_pt.h:113,216` still `DOMAIN_NS`

Warnings re-run on `/tmp/mainline-check/` copies (same as current tree):
- kprobes: `expecting prototype for evaluate_branch_instrucion(). Prototype was for evaluate_branch_instruction() instead` + 3x `parameter not described` (5 errors)
- longrun: `expecting prototype for longrun_verify_poliy(). Prototype was for longrun_verify_policy() instead`
- ubi: `expecting prototype for MASK_XXX(). Prototype was for MASK_POWER_CUT_EC() instead`
- omap dpllcore: `parameter 'hw' not described` + `Excess parameter 'clk'`
- omap1 clock.h: `Excess struct member 'allow_idle'`
- cgs: `Prototype was for uint32_t() instead` / `void() instead`
- vdo: `Prototype was for void() instead` / `bool() instead`
- panthor: `Unrecognized tracepoint format: TRACE_EVENT_FN(...)` + `Prototype was for TRACE_EVENT_FN() instead`
- iommu: `Prototype was for DOMAIN_NS() instead` (both `iova_to_phys` and `read_and_clear_dirty`)

Conclusion: all 3 parser bugs + 4 doc bugs reproduce verbatim on `mainline/master`. No fix upstream yet.
