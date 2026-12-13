# Reproducing the two kernel-doc fixes

Both branches are based on `mainline/master` = `f2c53ea949c5` and are
visible from the main checkout (`/home/user_nuel21/kernel-work/linux-stable`):

- `fix-context-lock-struct` = `c5a1db74f9b1`
- `fix-v9fs-enum-kdoc` = `82d20c31f178`

(kernel-doc is invoked as `./tools/docs/kernel-doc -none -Wall <file>`.)

## 1. `fix-context-lock-struct` — kdoc tool fix

commit `c5a1db74f9b1` "docs: kdoc: parse context_lock_struct() as struct declaration"

### Repro of the bug (run on `mainline/master`)

```f
git switch mainline/master
./tools/docs/kernel-doc -none -Wall include/linux/debugfs.h
```

Expected warning:

```
Warning: include/linux/debugfs.h:245 context_lock_struct(debugfs_cancellation) { ... }; error: Cannot parse struct or union!
```

### After the fix

```
git switch fix-context-lock-struct
./tools/docs/kernel-doc -none -Wall include/linux/debugfs.h   # no output, exit 0
python3 tools/unittests/run.py                                # Ran 122 tests
```

Regression test: `TestContextLockStruct.test_context_lock_struct_declaration`
in `tools/unittests/test_kdoc_parser.py`. It fails on `mainline/master`
(exact "Cannot parse struct or union!" error) and passes with the fix.
To prove it fails without the tool hunks only:

```
git stash push -- tools/lib/python/kdoc/   # test file stays
python3 tools/unittests/run.py             # ... FAIL
git stash pop
```

### Full-tree A/B regression scan

```
find . \( -name '*.c' -o -name '*.h' \) -not -path './.git/*' \
  | xargs -P 6 -n 20 ./tools/docs/kernel-doc -none -Wall > scan.log 2>&1
grep '^Warning:' scan.log | sort > warn.txt
```

Run once on `mainline/master` (baseline) and once on the branch, then diff.
Expected result (verified): exactly **one line removed, nothing added**:

```
< Warning: ./include/linux/debugfs.h:245 context_lock_struct(debugfs_cancellation) { ... }; error: Cannot parse struct or union!
```

Warning line counts: 79,365 (baseline) -> 79,364 (fixed).

### Diff

```
git diff mainline/master...fix-context-lock-struct
```

## 2. `fix-v9fs-enum-kdoc` — fs/9p documentation fix

commit `82d20c31f178` "9p: fix kernel-doc warning for enum p9_session_flags"

### Before (on `mainline/master`)

```
./tools/docs/kernel-doc -none -Wall fs/9p/v9fs.h
```

11 warnings, including the target:

```
Warning: fs/9p/v9fs.h:31 : error: Cannot parse enum!
```

### After

```
git switch fix-v9fs-enum-kdoc
./tools/docs/kernel-doc -none -Wall fs/9p/v9fs.h
```

10 warnings remain — the same pre-existing ones (struct/function warnings in
`v9fs_session_info`, `v9fs_get_inode_from_fid`, `v9fs_get_new_inode_from_fid`),
line numbers shifted +10. The "Cannot parse enum!" error is gone and no new
warning is introduced.

RST render check — all 11 enum constants are documented, and the two access
macros render as their own entries:

```
./tools/docs/kernel-doc -rst fs/9p/v9fs.h | less
```

### Diff

```
git diff mainline/master...fix-v9fs-enum-kdoc
```

## Commit checks

Both commits pass checkpatch with 0 errors / 0 warnings:

```
./scripts/checkpatch.pl --no-tree -g c5a1db74f9b1   # on fix-context-lock-struct
./scripts/checkpatch.pl --no-tree -g 82d20c31f178   # on fix-v9fs-enum-kdoc
```
