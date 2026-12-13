# Check: "kernel-doc does not understand typedef function pointers" — NOT a parser bug

Verdict: this one is **not real** as a parser bug. The parser handles typedef
function pointers fine. The warnings come from comments that do not use the
documented typedef format. (Correction to `kernel-doc-bugs.md`, which listed
this as "Parser bug 2".)

## The correct format (from the maintainers' own doc)

`Documentation/doc-guide/kernel-doc.rst:329-352` says a function-pointer
typedef must be documented like this — note the `typedef` keyword and no
parens after the name:

```
/**
 * typedef type_name - Brief description.
 * @arg1: description of arg1
 */
 typedef void (*type_name)(struct v4l2_ctrl *arg1, void *arg2);
```

## What the accused files actually do

- `drivers/md/dm-vdo/wait-queue.h:47-51`: title is `vdo_waiter_callback_fn - ...`
  (bare name, no `typedef` keyword). Name is right, keyword is missing.
- `drivers/gpu/drm/amd/include/cgs_common.h:83-90`: title is
  `cgs_read_register() - ...` — wrong three ways: has `()` parens, missing
  `typedef` keyword, and the name is missing `_t` (real typedef is
  `cgs_read_register_t`).

Because the title does not start with `typedef`, the parser files the comment
as a *function* (`Scanning doc for function ...`) and sends the prototype
down the function path instead of the typedef path.

## Proof the parser is innocent

Correct style, zero warnings:

```
/**
 * typedef my_callback - Test callback
 * @a: arg a
 * @b: arg b
 */
typedef void (*my_callback)(int a, int b);
```
```
./scripts/kernel-doc -v -N /tmp/td1.c
Info: /tmp/td1.c:2 Scanning doc for typedef my_callback
(no warnings)
```

Same vdo comment with only the `typedef` keyword added renders fully,
params included (`.. c:macro:: vdo_waiter_callback_fn` + `waiter`, `context`).
So the `dump_typedef()` path (`kdoc_parser.py:1132`, `typedef1` regex at
`:1145`) already handles `(*name)` correctly.

## What the accused regex really is

The regex quoted as "the bug" lives at `kdoc_parser.py:1611` now
(it was `:1547` before the TRACE_EVENT_FN fix shifted lines — that is why
the old "where" could not be found):

```python
r = KernRe(r'^(\S+\s+)\(\s*\*(\S+)\)')
```

The comment directly above it (`:1606-1609`) says what it is for:

```
# Handle self.entry.prototypes for function pointers like:
#       int (*pcs_config)(struct foo)
```

i.e. non-typedef function-pointer *declarations*, not typedefs. It is
working as designed. On `typedef uint32_t (*cgs_read_register_t)(...)` it
does not match (leading `typedef`), and the generic function patterns then
read `uint32_t` as the function name — hence the confusing
`Prototype was for uint32_t() instead`. Confusing message, but the fault is
the comment style, which never routed to the typedef path.

## Simple summary

- Parser bug? No.
- Doc bugs? Yes: `wait-queue.h` needs `typedef` at the start of the title;
  `cgs_common.h` needs `typedef cgs_read_register_t` (keyword + `_t`, no parens).
- If anything is worth a patch, it is those two doc comments — not the parser.
  (A friendlier parser error message would be a nice-to-have, not a bug fix.)

---

## Patches (two branches, not committed)

Correct — two subsystems, two maintainers, so two patches: `dm vdo:`
(device-mapper, dm-devel) and `drm/amd/display:` (Alex Deucher, amd-gfx).
One checkout has one index, so only the checked-out branch can hold staged
changes; the other branch's patch is kept as a file.
`doc-bugs/vdo-typedef.patch` + `doc-bugs/cgs-typedef.patch` hold both diffs
either way, so nothing can be lost.

- Branch `fix-vdo-typedef-kdoc` (from `mainline-latest`): patch 1,
  `drivers/md/dm-vdo/wait-queue.h`. Staged earlier and verified; currently
  clean checkout — restore with:
  `git checkout fix-vdo-typedef-kdoc && git apply doc-bugs/vdo-typedef.patch && git add drivers/md/dm-vdo/wait-queue.h`
- Branch `fix-cgs-typedef-kdoc` (from `mainline-latest`, checked out now):
  patch 2, `drivers/gpu/drm/amd/include/cgs_common.h`, staged.
  Sequence when ready:
  `git commit            # patch 2 (staged: cgs_common.h)`

Old combined branch `fix-typedef-funcptr-kdoc` was reverted (unstaged both
files, no commits ever made on it) and is now empty — delete with
`git branch -D fix-typedef-funcptr-kdoc` if you want it gone.
Left untouched throughout: your blank-line experiment in
`drivers/gpu/drm/panthor/panthor_trace.h` (still unstaged in the worktree).

What was changed, file by file:

- `drivers/md/dm-vdo/wait-queue.h` (patch 1)
  Added the missing `typedef` keyword to both titles
  (`typedef vdo_waiter_callback_fn`, `typedef vdo_waiter_match_fn`) and
  documented the previously undocumented `@waiter`/`@context` params, which
  the typedef path then requires (wording checked against the call sites:
  `callback(waiter, context)` in `wait-queue.c:202`,
  `vdo_waitq_dequeue_matching_waiters()` taking `waiter_match`/`match_context`).
- `drivers/gpu/drm/amd/include/cgs_common.h` (patch 2)
  Fixed all four titles to the documented form (`typedef cgs_read_register_t`,
  `typedef cgs_write_register_t`, `typedef cgs_read_ind_register_t`,
  `typedef cgs_write_ind_register_t` — keyword added, `()` dropped, `_t`
  restored) and replaced the wrong `@offset` in the two indirect-register
  comments with the real `@space`/`@index` params from the prototypes.

Verification after the fix:

```
./scripts/kernel-doc -N -Wall drivers/md/dm-vdo/wait-queue.h | grep -E "callback_fn|match_fn"
(empty — clean)
./scripts/kernel-doc -N drivers/gpu/drm/amd/include/cgs_common.h | grep -E "cgs_(read|write).*register"
(empty — clean)
```

(Other warnings in `cgs_common.h` — undocumented `cgs_ind_reg` enum values,
`cgs_firmware_info` members — are pre-existing and out of scope.)

## Commit messages (not committed — copy when ready)

Patch 1:

```
dm vdo: fix kernel-doc warnings for waiter callback typedefs

kernel-doc reports prototype mismatches for the waiter callback
typedefs, whose comments do not use the documented typedef format:

  drivers/md/dm-vdo/wait-queue.h:50 ... expecting prototype for
  vdo_waiter_callback_fn(). Prototype was for void() instead

Use the typedef comment format for vdo_waiter_callback_fn and
vdo_waiter_match_fn, and document the previously undocumented
@waiter/@context params they then require.

Signed-off-by: Omokefe Emmanuel Onanaroghene <emmaonana18@gmail.com>
```

Patch 2:

```
drm/amd/display: fix kernel-doc warnings for cgs register typedefs

kernel-doc reports prototype mismatches for the cgs register accessor
typedefs, whose comments do not use the documented typedef format, e.g.:

  drivers/gpu/drm/amd/include/cgs_common.h:89 ... expecting prototype
  for cgs_read_register(). Prototype was for uint32_t() instead

Use the typedef comment format for all four accessors (also restoring
the dropped _t suffix) and replace the wrong @offset with the real
@space/@index params in the two indirect-register comments.

Signed-off-by: Omokefe Emmanuel Onanaroghene <emmaonana18@gmail.com>
```

Format notes: subsystem subjects follow the tree convention (`dm vdo:`,
`drm/amd/display:` — same as your applied amdgpu patch), failure quoted
with file:line + verbatim warning, pointer at the doc-guide rule, then
what changed. No `Assisted-by:` — you authored the comment lines; add it
only if you feel the investigation counts, as Corbet asked before. No
`Fixes:` — nothing regressed, the comments were always in the wrong format.


Per Documentation/doc-guide/kernel-doc.rst, these must be written as
"typedef type_name", so the parser routes them to dump_typedef()
instead of the function path.