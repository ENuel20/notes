# Bug journal: xdp.py _validate_res swallows mid-run adjustment failures

Status: committed + patch prepared (`vm-xdp/patch/`,
`[PATCH net-next]`, no `Fixes:` per Jakub's rule). NOT sent (user
sends, staggered after the v5 flow). Same family as finds #1–3
(failure swallowed → exit 0), new mechanism (missing raise +
transposed loop-order assumption).

## The defect (exact)

`tools/testing/selftests/drivers/net/xdp.py`, `_validate_res()`:
when a head/tail adjustment run fails on any combo EXCEPT the very
first, the function prints "Failed run: ..." and RETURNS NORMALLY —
no raise. All four adjustment tests (`..._tail_grow/shrink_data`,
`..._head_grow/shrnk_data`) call it as their only verdict step, so a
mid-run failure prints yet the test passes. Additionally, the "last
successful run" computation assumes packet-size-outer/offset-inner
iteration order while both driver loops nest offset-OUTER/pkt-INNER,
so it names the wrong combo (demonstrated: reported (512, 1) where
the true previous combo was (2048, 1)).

Fix: compute the previous combo in the drivers' actual nesting
order, keep the informational print, and raise `KsftFailEx` with
the failed combo + reason on every failure. This also aligns the
code with the function's own docstring ("Raises KsftFailEx: If the
test fails to pass any combination").

## Ep 1 — Find + proof (2026-11-16)

Found reading xdp.py cold (816 lines) during the drivers/net sweep:
`_validate_res` ends without a raise on the general path while its
docstring promises one — the same "print-but-don't-propagate" shape
as the shell swallows, in Python form. The transposed nesting
surfaced while tracing what `offset_lst[tmp_idx - 1]` means under
the drivers' real loop order.

Proof (host, no hardware — pure function, real bytes imported):
synthetic fail-dicts through the real `_validate_res`:

- Pre-fix, mid-run fail → prints, returns normally (SWALLOWED),
  names wrong previous combo.
- Post-fix matrix, all OK: mid-run fail raises naming true
  previous (1,2048); same-offset fail raises naming (1,512);
  first-combo fail raises as before; `"pass"` status returns
  silently. `py_compile` clean.

Origin: single commit adds `def _validate_res` —
0b65cfcef9c5 (2025-07-19, "selftests: drv-net: Test
tail-adjustment support"), verified with a real parent and the
swallow present in the added text (raise only on the first combo).

```text
Fixes: 0b65cfcef9c5 ("selftests: drv-net: Test tail-adjustment support")
```

Lore check: no existing fix (verified via tree-state; the function
is byte-identical in net-next).

## Ep 2 — Patch prep (2026-11-16)

Branch `xdp-validate-fix` cut at b3dfbde62cf19 (clean base;
uncommitted socket.c fix rode along untouched, excluded by
named-file staging), committed with `-s` as 0910df26fb0e6 (verified
1 file, 11+/7-). v1 file at `vm-xdp/patch/0001-*.patch`
(`[PATCH net]`); checkpatch clean, reverse-apply verified. USER
sends (standard netdev recipients).

Interview lens: (a) when a validator returns a status dict AND the
caller ignores the status, the validator must raise — print-only
failure handling is the Python twin of the shell `echo fail`
without `ret=1`. (b) Docstrings are executable specs for intent:
"Raises X if Y" next to code that doesn't is itself the bug
report. (c) Loop-nest order is a silent contract between driver
and reporter — when they disagree, reports lie; verify by tracing
one concrete failing combo through both.

## Ep 3 — net-next retarget (2026-11-20)

Per Jakub's rule: amended `0910df26fb0e6` → `9678e8fdd9705`
dropping only the `Fixes:` line (origin `0b65cfcef9c5` stays
recorded in Ep 1); patch regenerated in one run with
`--subject-prefix="PATCH net-next"`. checkpatch 0/0/0,
reverse-applies. Recipients: standard netdev set (get_maintainer).
USER sends, fresh thread, staggered after v5 (send block in the
final report; same shape for all five drv-net singles).
