# struct_group_tagged v3 rebase journal

## Context
- v2 (`01ed9aca2df72`, Sep 2026) fixes the `struct_group_tagged()` parsing
  regression from `2f07ddbd5793`. Two hunks: named-struct xform in
  `tools/lib/python/kdoc/xforms_lists.py`, `endswith()` fallback in the
  excess-member check in `tools/lib/python/kdoc/kdoc_parser.py`, plus a
  regression test in `tools/unittests/test_kdoc_parser.py`.
- TAKANO Mitsuhiro independently tested v2 at fuzz 2 on mainline
  `d0f871bfb831` (2026-11-20, v7.4-rc3-417): 4 headers go warning-free,
  unit suite 122 -> 123 with no new failures. Asked for a rebase-only v3.
- v3 must carry his `Tested-by` only if: same added/removed lines as v2
  AND nothing touched `tools/lib/python/kdoc/`, `tools/unittests/` or the
  four headers since `d0f871bfb831`.

## What I did
1. Verified base choice. `mainline/master` = `b6a9fa34ce418` (Linux 7.4-rc4,
   2026-11-22) contains `d0f871bfb831`, and the range is clean:
   `git log --oneline d0f871bfb831..mainline/master -- tools/lib/python/kdoc/
   tools/unittests/ <4 headers>` -> empty. So v3 is based on 7.4-rc4 and
   the Tested-by condition holds.
2. Created branch `fix-struct-group-tagged-v3-rebase` from `mainline/master`
   in a scratch worktree (`/tmp/kdoc-v3`), leaving the veth work tree alone.
   (Note: stale branch `fix-struct-group-tagged-v3` still points at the v2
   commit; deliberately not moved.)
3. `git cherry-pick 01ed9aca2df72`: 3-way merge auto-resolved the two
   one-line code hunks; only `test_kdoc_parser.py` conflicted (v2's new
   class vs `TestContextLockStruct` from `2d72a4c09867` at the same spot).
   Resolution: keep both classes, ours appended after the context-lock one.
4. Caught a blank-line slip: first resolution had 39 insertions vs v2's 41
   (dropped the trailing blank the v2 hunk adds). Fixed, amended.
5. Verified identical added/removed lines:
   `git show <v2,HEAD> | grep -E '^[+-][^+-]' | sort` + diff -> IDENTICAL.
6. Amended commit to add `Tested-by: TAKANO Mitsuhiro <takano32@gmail.com>`.
   Did NOT add Randy's v2 Tested-by/Acked-by: only second-hand confirmation
   via Takano's mail, no primary source seen. User to add at send time.
7. Verified on the v3 tree: `cd tools && python3 unittests/run.py` ->
   `Ran 123 tests / OK (expected failures=4)`; new
   `test_nested_struct_group_tagged_members` OK; `scripts/kernel-doc -Wall
   -none` -> 0 lines on all four headers.
8. Generated `kdoc-sgt-v3/0001-*.patch` via one
   `git format-patch -1 --subject-prefix="PATCH v3" --base=auto` run.
   `git apply --check` forward clean; checkpatch --strict shows 1 error /
   1 warning, byte-identical to v2 (the Corbet-requested `Assisted-by: LLM`
   trailer) -> no new findings, trailer kept.
9. `send-check.sh` is net-next-scoped (requires "PATCH net-next" subject),
   so it cannot pass for this docs patch; ran its constituent gates
   manually instead (subject prefix, singleton numbering, placeholders,
   checkpatch, apply tripwire).

## Key demo results (from /tmp/kdoc-demo @ d0f871bfb831, since removed)
- Baseline: page_pool 4 lines (fast, slow excess), others 2 each.
- Xform hunk alone: 22/8/10/8 lines = 24 excess field-tag warnings, each
  suggesting the dotted name. Xform alone is unshippable.
- Both hunks: 0 everywhere, but Members section renders only fast/slow;
  the 11 field descriptions are orphaned (exact-match render lookup).

## Tradeoffs / decisions
- Pure rebase for v3 per Takano's explicit scope; rendering + scope
  follow-ups deferred to a later patch (design: localized provenance +
  description migration; Takano volunteered the doc-side `@fast.order`
  rewrite, coordinate before implementing).
- Restoring the pre-regression xform (`struct \1 \2; \3+`) would fix
  everything in one line but reverses Mauro's deliberate rework and the
  acked v2 direction -> rejected for v3, needs maintainer buy-in if ever.
- Randy tags left for the user (no primary source). Changelog goes in via
  `git send-email --annotate` at send time so the .patch file is never
  hand-edited.

## Exact send (user runs; agent never sends)
- Recipients: v2's set + takano32@gmail.com (get_maintainer confirms docs).
- `git send-email --to=linux-doc@vger.kernel.org
  --to=linux-kernel@vger.kernel.org --to=netdev@vger.kernel.org
  --to=intel-wired-lan@lists.osuosl.org --cc=corbet@lwn.net
  --cc=skhan@linuxfoundation.org --cc=rdunlap@infradead.org
  --cc=mchehab@kernel.org --cc=aleksander.lobakin@intel.com
  --cc=aleksandr.loktionov@intel.com --cc=tudor.ambarus@linaro.org
  --cc=bvanassche@acm.org --cc=takano32@gmail.com --annotate
  kdoc-sgt-v3/0001-docs-kdoc-fix-struct_group_tagged-parsing-regression.patch`
- Annotate-insert after `---`:
  `Changes in v3: rebase onto 7.4-rc4; identical lines to v2; carry Takano Tested-by.`
- Reply draft to Takano: `reply-to-takano.txt` (v2 thread).

## Interview lens
- Rebase !== merge: cherry-pick replays semantic changes; 3-way merge can
  auto-resolve offset-only conflicts that `git apply` rejects (apply is
  context-matching without history).
- Verification discipline: "same lines" claim was checked mechanically
  (sorted added/removed-line diff), not by eyeballing; blank-line slip
  caught by insertion-count mismatch (39 vs 41).
- Two lookups, one bug: v2 fixed the warning-check lookup but not the
  render lookup -- a fix is only complete when every consumer of the
  changed invariant is updated. Generalizes to any dual-read path
  (validation vs display, cache vs store).
- Scope control: the narrowest fix that restores the invariant
  (provenance-localized fallback) beats both the global hack and the
  full revert of a deliberate design decision.

## v3 sent (2026-11-29)
- First send attempt failed: Gmail 5.7.8 BadCredentials (account password
  change revokes App Passwords). Fixed with a fresh App Password in
  `sendemail.smtpPass`, resent OK.
- lore: https://lore.kernel.org/all/20261129114700.12614-1-emmaonana18@gmail.com/
  (verified live: 3 hunks, Tested-by present, recipients correct).
- Short thank-you reply to Takano drafted in `reply-to-takano.txt`.
