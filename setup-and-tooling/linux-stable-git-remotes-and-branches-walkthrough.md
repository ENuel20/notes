# Linux-Stable Git Walkthrough — Version, Branches, Latest

## 1. What I found at the start

You were in `/home/user_nuel21/kernel-work/linux-stable`, HEAD detached at `mainline/master` (`f5bbbfec59b4`, ~3 commits after `v7.2-rc7`). `git describe` said `v7.2-rc7-12-gf5bbbfec59b4-dirty`. `Makefile` showed `VERSION=7`, `PATCHLEVEL=2`, `SUBLEVEL=0`, `EXTRAVERSION=-rc7`. Worktree was dirty: 3 modified tracked files (`tools/lib/python/kdoc/kdoc_parser.py`, `tools/lib/python/kdoc/xforms_lists.py`, `tools/unittests/test_kdoc_parser.py`) plus untracked `*.log` and `v*` files.

## 2. Branches and parent branch

Local branches: `master`, `linux-7.1.y`, `Documentation`, `docs`, `test-kernel-doc-regression`. Remotes: `origin = stable/linux.git`, `mainline = torvalds/linux.git`. `origin/HEAD -> origin/master`, so the parent branch is `master`. Remote branches include `origin/master`, `mainline/master`, and many `linux-x.y` stable branches (`2.6.11.y ... 7.1.y`, `rolling-lts/stable`). Local `master` was at `075b74841bd0` (Linux `7.2-rc6`), `linux-7.1.y` was at `7.1.5` and 742 behind its remote.

## 3. Finding the true latest (`fetch`)

Local tags and branch pointers were stale, so I fetched both remotes with tags before deciding. This moved `origin/master` from `7.2-rc6` to `df2908090cda` (Linux `7.3-rc2`) and `mainline/master` from `f5bbbfec59b4` to `08df884136f1` (post-`7.3-rc2`, toward `rc3`). Latest tags became `v7.3-rc2`, `v7.2.4`, `v7.1.13`. That is why `fetch` comes before `checkout`: otherwise you chase an old "latest".

## 4. Move to parent branch `master` (first attempt blocked)

You chose `master -> 7.3-rc2` and Keep-and-checkout for the dirty files. `git checkout master` succeeded (carried the 3 dirty files along), but `git merge --ff-only origin/master` aborted: your local edits to `kdoc_parser.py` and `xforms_lists.py` would be overwritten by the 17695 upstream commits between `7.2-rc6` and `7.3-rc2`. Git protects you here. The fix is snapshot first, then fast-forward.

## 5. Snapshot, then fast-forward to `7.3-rc2`

Snapshot = patch file + stash (two independent restores). Then with a clean tree the fast-forward succeeds and `master` lands on `df2908090cda` (`v7.3-rc2`, Makefile `7.3.0-rc2`). Patch: `/tmp/kdoc-changes-2026-09-10-2345.patch`. Stash: `stash@{0}` `'kdoc-wip-before-7.3-rc2'`.

## 6. Latest toward `7.3-rc3`

You asked for `7.3-rc3`. After re-fetch, tag `v7.3-rc3` still did not exist (only `v7.3-rc1`/`rc2`). `mainline/master` tip `08df884136f1` is the newest toward `rc3`: `v7.3-rc2-352-g08df884136f1`, containing `thermal-7.3-rc3`, `pm-7.3-rc3`, `hwmon-for-v7.3-rc3`, `net-7.3-rc3`, `cifs-fixes-7.3-rc3`. I checked out `mainline/master` (detached HEAD). `Makefile` still says `7.3.0-rc2` until Linus tags `rc3`.

## 7. Commands used and why

### A. Where am I / what version?

```bash
git status
git branch --show-current
git describe --tags --always --dirty
git log --oneline -5
head -5 Makefile | grep -E 'VERSION|PATCHLEVEL|SUBLEVEL|EXTRAVERSION'
# Why: status shows detached vs branch + dirty files; describe gives nearest tag; log shows actual
# commits; Makefile confirms kernel version.
```

### B. What branches exist / what is parent?

```bash
git branch -a | head -n 100
git branch -vv
git remote -v
git symbolic-ref refs/remotes/origin/HEAD
git ls-remote --symref origin HEAD
# Why: -a lists local+remote branches; -vv shows tracking + behind/ahead; remote -v shows stable
# vs torvalds URLs; origin/HEAD points to parent (master).
```

### C. What is really latest?

```bash
git fetch origin --tags --prune
git fetch mainline --tags --prune
git tag --sort=-v:refname | head -n 10
git log --oneline origin/master -3
git log --oneline mainline/master -3
# Why: refresh stale pointers + tags first; then compare tips and tags. origin/master = stable
# latest, mainline/master = Linus latest.
```

### D. Go to parent branch

```bash
git checkout master
git merge --ff-only origin/master
# Why: checkout gets you onto parent; merge --ff-only moves it to remote tip without creating a
# merge commit. Fails safely if dirty files would be overwritten.
```

### E. Snapshot dirty work

```bash
git diff -- tools/lib/python/kdoc/kdoc_parser.py tools/lib/python/kdoc/xforms_lists.py \
  tools/unittests/test_kdoc_parser.py > /tmp/kdoc-changes-$(date +%F-%H%M).patch
git stash push -m 'kdoc-wip-before-7.3-rc2' -- tools/lib/python/kdoc/kdoc_parser.py \
  tools/lib/python/kdoc/xforms_lists.py tools/unittests/test_kdoc_parser.py
git stash list
# Why: diff > file = portable snapshot you can keep/copy; stash = restorable snapshot inside git.
# Doing both gives two ways back. Scoping to the 3 files avoids stashing junk.
```

### F. Retry fast-forward + verify

```bash
git merge --ff-only origin/master
git branch --show-current; git log --oneline -3; git describe --tags --always
head -5 Makefile | grep -E 'VERSION|PATCHLEVEL|SUBLEVEL|EXTRAVERSION'
# Why: with tree clean the ff succeeds; describe/log/Makefile prove you are on 7.3-rc2.
```

### G. Get newest toward `7.3-rc3`

```bash
git fetch origin --tags --prune; git fetch mainline --tags --prune
git tag --sort=-v:refname | grep -E 'v7.3'
git checkout mainline/master
git describe --tags --always
# Why: re-fetch to check if v7.3-rc3 tag appeared; it had not, so checkout mainline/master tip
# (detached) = 352 commits past v7.3-rc2 with rc3 fixes.
```

## 8. Restore your snapshot later

```bash
git stash pop
# or:
# git apply /tmp/kdoc-changes-2026-09-10-2345.patch
# Why: pop restores + drops the stash; apply keeps the patch file as backup. Expect possible
# conflicts on 7.3-rc2/rc3 because upstream touched the same kdoc files.
```

## 9. Current state

HEAD detached at `mainline/master` `08df884136f1` (`v7.3-rc2-352-g08df884136f1`). `master` branch sits at `df2908090cda` (`v7.3-rc2`). Worktree clean except pre-existing untracked logs. Your kdoc changes are safe in `stash@{0}` and `/tmp/kdoc-changes-2026-09-10-2345.patch`. When tag `v7.3-rc3` appears, run: `git fetch mainline --tags --prune`, then checkout the tag.
