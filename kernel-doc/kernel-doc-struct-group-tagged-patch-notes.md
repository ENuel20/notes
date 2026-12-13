# `kernel-doc` `struct_group_tagged` Patch — Notes

## 1. Which warning this patch solves

From the htmldocs verbose log (`kerneldoc.log`):

```text
WARNING: ./include/net/page_pool/types.h:105 Excess struct member 'fast' description in 'page_pool_params'
WARNING: ./include/net/page_pool/types.h:105 Excess struct member 'slow' description in 'page_pool_params'
```

File: `include/net/page_pool/types.h`, `struct page_pool_params` (lines ~70-106). It documents `@fast`/`@slow` plus inner members (`@order`, `@pool_size`, `@netdev`, `@queue_idx`, `@flags`, ...), but the members are declared via `struct_group_tagged(page_pool_params_fast, fast, ...)` and `struct_group_tagged(page_pool_params_slow, slow, ...)`.

The 3-file change (`kdoc_parser.py`, `xforms_lists.py`, `test_kdoc_parser.py`) targets exactly this warning. Other warnings in the same log (`dc.h`, `jbd2.h`, `amdgpu_dm.h`, `drm_exec.h`, `host1x.h`, `blk-map.c`, ABI duplicates) are the same class of kdoc mismatch but are NOT covered by this patch.

## 2. Regression history (perl -> python)

- **Prior fix (perl era):** commit `5f8e4007c10d` `'kernel-doc: fix struct_group_tagged() parsing'` (Kees Cook / Lobakin, Apr 2024, reported by Jakub Kicinski: Excess `'fp'` in `struct libeth_fq`, lore `netdev/20240405212513.0d189968@kernel.org`). Perl rewrite: `struct_group_tagged(TAG,NAME,` -> `'struct TAG NAME; STRUCT_GROUP('` — keeps a named member so `@fp` validates, plus flattened `MEMBERS` so inner docs validate.
- **Python switch:** `fc862949a35a` `'scripts/kernel-doc: switch to use kernel-doc.py'` (Apr 2025). Python rework `f63e6163c7e4` then `2f07ddbd5793` `'better evaluate struct_group macros'` (Mar 2026) simplified all four variants to anonymous `'struct { MEMBERS };'`, dropping `NAME`. That reintroduced the bug: `@fast`/`@slow` have nothing to bind to. This patch is a regression fix, not a new feature.

### How to re-find it

```bash
git log --oneline -S "struct_group_tagged" -- tools/lib/python/kdoc/ scripts/kernel-doc scripts/kernel-doc.pl
git show 5f8e4007c10d
git show 2f07ddbd5793
git show f63e6163c7e4
```

## 3. C concepts behind the bug

`__struct_group(TAG, NAME, ATTRS, MEMBERS...)` in `include/uapi/linux/stddef.h` expands to:

```c
union { struct { MEMBERS } ATTRS; struct TAG { MEMBERS } ATTRS NAME; } ATTRS
```

Variants in `include/linux/stddef.h`: `struct_group(NAME,...)`, `struct_group_attr(NAME,ATTRS,...)`, `struct_group_tagged(TAG,NAME,...)`, `__struct_group(TAG,NAME,ATTRS,...)`. `TAG` is C-only (empty under `__cplusplus`); `ATTRS` is packing/cache noise.

For `page_pool_params` this gives an anonymous view (`pp->order` directly) plus a named view (`pp->fast.order`, same bytes, for `memcpy`/`sizeof`/cache grouping: `fast`=hotpath, `slow`=init/netlink). Valid docs must therefore list BOTH `@fast`/`@slow` AND `@order`/`@pool_size`/`@netdev`/.... `kernel-doc` never runs the C preprocessor; it regex-rewrites (`xforms`) then parses. Anonymous-only rewrite loses `NAME` -> Excess `fast`/`slow`. Named-only rewrite nests members as `fast.order` -> plain `@order` looks Excess without the parser suffix rule. Both hunks are needed.

## 4. The fix (3 files, current worktree)

`tools/lib/python/kdoc/xforms_lists.py`:

```python
  (CMatch("struct_group_tagged"), r"struct \1 { \3+ } \2;")
    # was: anonymous 'struct { MEMBERS };' -- NAME was lost
```

`tools/lib/python/kdoc/kdoc_parser.py` (excess-member check):

```python
    if param_name in parameterlist or \
        any(actual.endswith('.' + param_name) for actual in parameterlist):
    # accepts @order as shorthand for fast.order
```

`tools/unittests/test_kdoc_parser.py`:

- `TestStructGroupTagged`: mini `page_pool_params` with `fast`/`slow` groups, documents `@fast`/`@slow` + inner members, asserts `warnings == []`

### Evidence (HEAD detached at `mainline/master` `08df884136f1`)

- `kernel-doc -v include/net/page_pool/types.h`: before = Excess `fast`/`slow` (x2 each); after = 0 warnings.
- xforms-only without parser hunk = 11 Excess warnings with hints like `'did you mean fast.order'` — proves both hunks needed.
- Full suite: `python3 tools/unittests/test_kdoc_parser.py` -> Ran 74 tests, OK (expected failures=4).
- 8 other files from the log (`dc.h`, `jbd2.h`, `amdgpu_dm.h`, `drm_exec.h`, `buddy.c`, `host1x.h`, `blk-map.c`, `drm_gem_shmem_helper.c`): warning counts identical before/after — no new warnings.

## 5. What is next (patch submission)

1. Clean the diff: remove the leftover commented `CMatch` line in `xforms_lists.py`; replace tab indent with spaces; run `git diff --check`.
2. Re-run: `python3 tools/unittests/test_kdoc_parser.py` and `kernel-doc -v` on `types.h`; confirm 0 warnings.
3. Commit on a fresh branch from `mainline/master` (you are detached at `08df884136f1`; create branch, move the 3 files there). Suggested subject: `'docs: kdoc: fix struct_group_tagged() parsing regression'`. Body: state Excess `fast`/`slow` symptom, cite `5f8e4007c10d` as prior art + lore link, cite `2f07ddbd5793` with `'Fixes:'` tag.
4. `./scripts/checkpatch.pl --strict` on the commit; keep lines under limits, no tabs.
5. Send with `git send-email` to `linux-doc@vger.kernel.org`, Jonathan Corbet, Mauro Carvalho Chehab, plus netdev/page_pool folks (Jakub Kicinski, Kees Cook, Alexander Lobakin) since `types.h` is the reproducer. Use `get_maintainer.pl` to confirm.
6. After `v7.3-rc3` tag appears: `git fetch mainline --tags`, rebase the branch, re-test once more before v2.
