# Christian König's reply on the cgs patch — what he means, and is he right?

## What he said (verbatim)

On the patch `drm/amd/display: fix kernel-doc warnings for cgs register typedefs`
(Message-ID `20261002021750.13596-1-emmaonana18@gmail.com`), Christian König
replied (Message-ID `981f01e1-0c3b-4854-9d72-8bf22af9fc64@amd.com`):

> We should potentially just completely nuke those typedefs since they are
> actually an unnecessarily layer of indirection.

## What he means, in plain words

He is **not** saying the whole CGS register-access layer is dead. He is
saying the four *type names* are pointless middlemen. Today the code says:

```c
typedef uint32_t (*cgs_read_register_t)(struct cgs_device *cgs_device, unsigned offset);
// ... three more like this ...

struct cgs_ops {
	cgs_read_register_t read_register;
	...
};
```

Every reader must jump from the struct member, to the typedef, to the real
signature. His proposal is to write what is actually meant, directly:

```c
struct cgs_ops {
	uint32_t (*read_register)(struct cgs_device *cgs_device, unsigned offset);
	...
};
```

Same machine code, same behavior, one less name to learn, document, and keep
in sync per accessor.

## Is he right? Yes — with proof

**Proof the layer underneath is alive (so "nuke" cannot mean the layer):**

- `drivers/gpu/drm/amd/amdgpu/amdgpu_cgs.c:389-392` plugs real functions
  into the ops table:
  `.read_register = amdgpu_cgs_read_register`,
  `.write_register = amdgpu_cgs_write_register`, ...
- `amdgpu_dm` and `dc` reach them through the `CGS_CALL` macros
  (`cgs_common.h:159-171`). Removing the layer would break the driver.

**Proof each typedef is used exactly once (so the name buys nothing):**

- Searched all of `drivers/gpu/drm/amd` for the four typedef names:
  the only hits are their definitions (`cgs_common.h:90-117`) and their
  single use as struct member types (`cgs_common.h:142-145`). Zero other
  users. A type with one use site is, by definition, an unnecessary layer
  of indirection.

**Proof the deletion also deletes the warnings (better than documenting):**

- `struct cgs_ops` itself (`cgs_common.h:140-148`) has **no** `/** */`
  kernel-doc comment at all — and kernel-doc only warns about documented
  symbols. So inlining the four pointer types removes the four warnings
  with zero replacement docs needed. Your patch fixed the warnings by
  writing four comments that must be maintained forever; his way there is
  nothing left to go stale (which is exactly how the `@offset`-vs-`@space`
  drift you fixed happened in the first place).

## What this means for your patch

- Your doc fix is technically correct (verified clean), but it preserves
  something the maintainer considers clutter. "Potentially/should" from a
  senior AMD maintainer is a steer, not a rejection — the winning move is a
  v2 that deletes the four typedefs + their comments and inlines the
  pointer types into `struct cgs_ops`.
- Keep the vdo half (`wait-queue.h`) exactly as is: those typedefs
  (`vdo_waiter_callback_fn` used across `wait-queue.h/.c` callers) are a
  genuine callback API type, not single-use, so the `typedef` comment format
  remains the right fix there. The two halves were already split into
  separate branches, so the vdo patch is unaffected.
- Suggested v2 shape for cgs: one patch, `drm/amd/display: remove unused
  cgs register accessor typedefs`, touching only `cgs_common.h`, citing
  Christian's suggestion. Say the word and it gets built on
  `fix-cgs-typedef-kdoc`.

---

## Follow-up 1: "the comment was for cgs_read_register — don't users need a comment?"

You spotted that the old title `cgs_read_register()` matches the *macro*
(`#define cgs_read_register(dev, offset)`, `cgs_common.h:164`), not the
typedef — so the original author probably meant to document the macro.
Answer: still no comment needed, for four stacked reasons.

**1. It never documented the macro.** kernel-doc attaches a `/** */`
comment to the declaration *below* it — here, the typedef. That is the
mechanical cause of the original warnings (`expecting prototype for
cgs_read_register(). Prototype was for uint32_t() instead`). As-written it
documented nothing; it only errored.

**2. Moving it above the macro would not be clean either.** Macro
parameters are `(dev, offset)`, but the comment documents `@cgs_device` /
`@offset`. kernel-doc requires exact parameter names, so a relocated
comment would trade the prototype-mismatch warnings for
missing/Excess-parameter warnings. It would need rewriting, not moving.

**3. Nothing consumes such docs.** `git grep` over `Documentation/` for
`cgs_read_register`, `cgs_write_register`, and `cgs_common` returns zero
hits — no `.rst` pulls these identifiers, so no rendered page loses
content. Undocumented one-line wrapper macros are completely normal
in-kernel; `cgs_read_register(dev, offset)` reads itself.

**4. The live users need the macro, not its docs.** `cgs_read_register`
(the macro) has real callers, e.g. one each in
`drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c` and
`amdgpu_dm_dmub.c`. The removal patch does not touch the macros at all —
they keep working exactly as before. Users of the macro lose nothing.

## Follow-up 2: the v2 that was built (commit `93c42ef14ded`)

Branch `fix-cgs-typedef-kdoc` (base `551c722f4080`), one commit, one file,
`+7/-41`, not sent:

- Deleted the four `/** */` comments plus the four typedefs
  (`cgs_common.h` old lines 83-118).
- Inlined the four signatures into `struct cgs_ops` (member names
  unchanged, so `amdgpu_cgs.c:389-392` initializers still match).
- Left `cgs_get_firmware_info` (fifth typedef, undocumented, no warnings)
  and all macros untouched — strictly the scope Christian commented on.

Verification before committing: tree-wide `git grep` for the four typedef
names returns nothing outside `cgs_common.h` (exit 1); `./scripts/kernel-doc
-N` on the file shows zero register-related warnings; commit message is
`drm/amd/display: remove unused cgs register accessor typedefs` with
`Suggested-by: Christian König`, no `Assisted-by:`.

Note on the old v1 doc-fix: superseded, but its exact diff is preserved in
`doc-bugs/cgs-typedef.patch` if the history ever matters.

---

## Exact pointers: revisions, lines, old vs new code

Revisions (all local, nothing pushed or sent):

- Base: `551c722f40809618230001baccf219193e22fc5a`
  (`mainline-latest`, tag `rtc-7.3-fixes`).
- v2 removal: `93c42ef14ded3b8bf179a11958743c64654127a8`
  on branch `fix-cgs-typedef-kdoc`, parent = base above.
- Superseded v1 doc-fix: `03ddee20e491` (abandoned on the same branch
  before the reset; byte-identical diff kept in
  `doc-bugs/cgs-typedef.patch`).

Old code (base `551c722f`, `drivers/gpu/drm/amd/include/cgs_common.h`):

- Lines 83-90: `/** cgs_read_register() ... */` + `typedef uint32_t
  (*cgs_read_register_t)(...)` — and the same pattern thrice more at
  92-99 (`write`), 101-109 (`read_ind`), 111-118 (`write_ind`).
- Lines 136-138: fifth typedef `cgs_get_firmware_info` (untouched by v2,
  undocumented, no warnings — out of Christian's scope).
- Lines 140-148: `struct cgs_ops` holding the four bare type names
  (142-145), itself with no `/** */` comment.
- Lines 152-155: `struct cgs_device` with `const struct cgs_ops *ops`.
- Lines 164-171: the `cgs_read_register(dev, offset)` family of macros
  (untouched by v2; live callers e.g. in `amdgpu_dm.c`, `amdgpu_dm_dmub.c`).

New code (commit `93c42ef`, same file):

- Old lines 83-118 gone entirely (4 comments + 4 typedefs deleted).
- `struct cgs_ops` now at lines 103-112 with inlined signatures:
  `uint32_t (*read_register)(struct cgs_device *cgs_device, unsigned
  offset)` at 105, and correspondingly 106-112 for write/read_ind/
  write_ind. Member names byte-identical, so `amdgpu_cgs.c:389-392`
  (`.read_register = amdgpu_cgs_read_register`, ...) still match.
- Everything else in the file untouched: `cgs_handle_t` (81),
  `CGS_REG_*`/`CGS_WREG32_*` macros (82-97), `cgs_get_firmware_info`
  typedef (99-101), `cgs_device` (115+), `CGS_CALL` + convenience macros.

Verify-it-yourself commands:

```
git diff 551c722f4080 93c42ef14ded -- drivers/gpu/drm/amd/include/cgs_common.h
git grep -n "cgs_read_register_t" -- . ':!drivers/gpu/drm/amd/include/cgs_common.h'  # exit 1 = zero users
./scripts/kernel-doc -N drivers/gpu/drm/amd/include/cgs_common.h | grep -E "register"  # empty = warnings gone
```

