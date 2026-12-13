# Fix: kernel-doc does not understand DOMAIN_NS(name) wrapper

Branch: `fix-domain-ns-kdoc`, from newest `mainline/master` (`ce1e0223d8ad`).
Status: fixed, verified, staged (`git add`), **not committed**.

## The bug, simply

`drivers/iommu/generic_pt/iommu_pt.h` builds per-domain function names with
a wrapper macro:

```c
#define DOMAIN_NS(op) CONCATENATE(CONCATENATE(pt_iommu_, PTPFX), op)   // :113

phys_addr_t DOMAIN_NS(iova_to_phys)(struct iommu_domain *domain, ...)  // :216
int DOMAIN_NS(read_and_clear_dirty)(...)                               // :315
```

The docs are written correctly (`iova_to_phys()`, `read_and_clear_dirty()`),
but kernel-doc reads the wrapper as the function name:

```
expecting prototype for iova_to_phys(). Prototype was for DOMAIN_NS() instead
function parameter 'iova_to_phys' not described in 'DOMAIN_NS'
```

4 errors total on the newest mainline copy of the file (verified before
fixing; parser unchanged between our old base and `ce1e0223`).

## Explanation: why the parser gets it wrong, and what the fix does

`dump_function()` (`kdoc_parser.py`) runs the prototype through
`function_xforms` before parsing it (`prototype = self.xforms.apply("func",
prototype)`). That list is the designated place for stripping
function-name wrapper macros — it already does the same job for
`DEFINE_IDTENTRY_IRQ` (`xforms_lists.py:93`:

```python
(CMatch("DEFINE_IDTENTRY_IRQ"), r"static void \1(struct pt_regs *regs, u32 vector)"),
```

`DOMAIN_NS` simply had no entry, so `phys_addr_t
DOMAIN_NS(iova_to_phys)(...)` reached the generic function patterns, which
matched `DOMAIN_NS` as the function name and everything inside as garbage
params.

The fix adds one line right after that precedent (`xforms_lists.py:94-99`):

```python
#
# DOMAIN_NS() wraps a function name with a namespace prefix
# (see drivers/iommu/generic_pt/iommu_pt.h). Unwrap it so the
# real function name is parsed.
#
(CMatch("DOMAIN_NS"), r"\1"),
```

`CMatch("DOMAIN_NS")` matches the `DOMAIN_NS(...)` invocation with proper
paren pairing (`c_lex.py:478`), and `\1` is its first (only) argument, so
the prototype becomes `phys_addr_t iova_to_phys(...)` before parsing. A bare
identifier without parens cannot match (the delimiter is required), so
nothing else named similarly is affected.

## How it was verified

- `./scripts/kernel-doc -v -N` on the newest-mainline file: 4 errors before,
  zero after; both functions scan with correct names.
- Parsed entry check: `name = iova_to_phys`, `type = function`,
  `parameterlist = ['domain', 'iova']`, `warnings = []`.
- `python3 tools/unittests/test_kdoc_parser.py` → 74 tests, all OK, including
  the new `TestDomainNs.test_domain_ns_wrapped_function` regression test
  (same `mock_open` + `KernelDoc.parse_kdoc()` style as your applied
  `TestContextLockStruct` patch).
- Staged only: `git add tools/lib/python/kdoc/xforms_lists.py
  tools/unittests/test_kdoc_parser.py` (+28 lines total). Nothing committed.

## Commit message (staged, not committed — copy when ready)

```
docs: kdoc: strip DOMAIN_NS() wrapper in function prototypes

kernel-doc fails to parse functions whose names are wrapped in the
DOMAIN_NS() namespace macro, e.g. in
drivers/iommu/generic_pt/iommu_pt.h:217:

  ... expecting prototype for iova_to_phys(). Prototype was for
  DOMAIN_NS() instead

function_xforms is the designated place for unwrapping function-name
macros, but it has no entry for DOMAIN_NS(), so the macro name is kept
as the prototype and the real name leaks into the parameter list.

Add a transform expanding DOMAIN_NS(op) to op, following the existing
DEFINE_IDTENTRY_IRQ precedent.

Add a regression test for the wrapped iova_to_phys() declaration.

Signed-off-by: Omokefe Emmanuel Onanaroghene <emmaonana18@gmail.com>
```

Format notes: `docs: kdoc:` subject like your applied `c5a1db74` patch,
failure quoted with file:line + verbatim warning, cause stated in terms of
the file the maintainers own (`function_xforms`), then what was added and
the regression-test line. No `Assisted-by:` per your instruction. No
`Fixes:` — wrapper support never existed, so no single introducing commit.
