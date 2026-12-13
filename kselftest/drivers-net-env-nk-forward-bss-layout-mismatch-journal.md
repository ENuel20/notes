# Bug journal: env.py writes nk_forward bss map fields swapped (+ LE-forced)

Status: fix implemented + byte-level proof vs real BPF layout +
branch, commit, patch file, retargeted `[PATCH net-next]` with
no `Fixes:` per Jakub's rule. USER sends, staggered after the v5
flow. New defect class: test ↔ BPF contract mismatch
(userspace/BPF struct layout disagreement).

## The defect (exact)

`tools/testing/selftests/drivers/net/lib/py/env.py`,
`NetDrvContEnv.attach_bpf()` builds the `nk_forward` `.bss` map
value as PREFIX + IFINDEX:

```python
ifindex_bytes = self.nk_host_ifindex.to_bytes(4, byteorder='little')
value = ipv6_bytes + ifindex_bytes          # 16 + 4 = 20 bytes
```

but `hw/nk_forward.bpf.c` declares `netkit_ifindex` (__u32) FIRST
and `ipv6_prefix` ([16]) second. Ground truth from the real
toolchain (`clang -O2 --target=bpf` + readelf): ifindex @0 (size 4),
prefix @4 (size 16), `.bss` 20 bytes. So the update lands both
fields in the wrong slots: BPF reads the ifindex as `0x20010db8`-ish
garbage (first prefix bytes) and matches the prefix against garbage
— redirect can never work. Secondarily, the ifindex is forced
little-endian while BPF reads a CPU-order `__u32` (wrong on BE;
the sibling `nk_primary_rx_redirect` update at line 639 correctly
uses `sys.byteorder`).

Fix (2 lines): native-order ifindex bytes + `ifindex + prefix` order.

## Ep 1 — Find + proof (2026-11-16)

Found reading env.py during the drivers/net sweep: the concatenation
order disagreed with the C declaration order on sight, and the
`'little'` disagreed with line 639's `sys.byteorder` two screens
down. Verified instead of assumed:

1. Compiled the real `nk_forward.bpf.c` globals question with the
   real toolchain (`clang --target=bpf`, no headers needed for a
   layout probe): ifindex@0, prefix@4, section 20 bytes. (Side
   lesson: host GCC padded the same struct to 32 bytes — toolchain
   ABIs differ, so layout claims must come from the BPF target,
   which this does.)
2. Executed the REAL construction lines (sed-extracted, dedented)
   with distinctive inputs (ifindex 0x01020304, prefix
   2001:db8:2::) and captured the emitted bytes:
   - pre-fix: `[0:4]=20010db8` (prefix!), `[4:20]=0002...04030201`
     → both slots WRONG.
   - post-fix: `[0:4]=04030201`, `[4:20]=20010db8...` → both CORRECT.
3. Honesty note: on this LE host, LE-forced and native encodings
   coincide, so the harness proves ORDER decisively while the
   endianness half rests on code-reading + the line-639 precedent +
   BPF CPU-order semantics. Stated plainly; the order fix alone
   justifies the patch.

Sweep of the only other bss-update site (line 641, redirect prog):
single-field native-order update against a single-global BSS —
correct, untouched.

Origin: GitHub file history + local per-commit inspection. Two
commits with the same subject ("Add env for container based
tests") both contain the lines: 6be87fbb2776 (2026-01-15, Daniel
Borkmann) and 3f74d5bb807e (2026-03-05, David Wei) — parallel
posting, both ancestors. `Fixes:` takes the earliest introduction:

```text
Fixes: 6be87fbb2776 ("selftests/net: Add env for container based tests")
```

Why nobody noticed: these ContEnv/PSP paths need PSP-capable HW
(GCP/Pensando-class), almost certainly absent from CI — the bug is
latent where it can't run. (Same reason to be extra careful with
the proof, which uses no hardware.)

## Ep 2 — Patch prep (2026-11-16)

Branch `nk-bss-order-fix` cut at b3dfbde62cf19 (clean base;
uncommitted socket.c fix rode along untouched, excluded by
named-file staging), committed with `-s` as bd0a58103d769 (verified
1 file, 2+/2-). v1 file at `vm-nkbss/patch/0001-*.patch`
(`[PATCH net]`); checkpatch clean, reverse-apply verified. USER
sends (standard netdev recipients).

Interview lens: (a) userspace↔BPF contracts are byte layouts —
verify field order AND width AND endianness against the COMPILED
object, never against intuition; sibling call sites (line 639)
are the local spec. (b) When two commits both "contain" the bug,
pick the earliest introduction for `Fixes` and record the merge
archaeology instead of guessing. (c) Latent-on-all-CI bugs (needs
rare HW) are still worth fixing with airtight static+layout proof;
state the no-hardware caveat plainly rather than faking a test run.

## Ep 3 — 80-col wrap follow-up (2026-11-16)

Same Tianyi-triggered audit: the new `ifindex_bytes = ...to_bytes(
4, byteorder=sys.byteorder)` line measured 82 columns. Wrapped the
call across two lines, recompiled, re-ran the byte harness
(VERDICT: CORRECT, identical bytes), amended (now bde4b322d9f2f),
regenerated the v1 file, checkpatch clean, reverse-apply verified.

## Ep 4 — net-next retarget (2026-11-20)

Per Jakub's rule: amended `bde4b322d9f2f` → `f39ee8d0e9477`
dropping only the `Fixes:` line (origin `6be87fbb2776` stays
recorded in Ep 1); patch regenerated in one run with
`--subject-prefix="PATCH net-next"`. checkpatch 0/0/0,
reverse-applies. Recipients: core netdev set only
(get_maintainer also suggests unrelated RCU/locking people for
lib/py/env.py — not used). USER sends, fresh thread, staggered
after v5 (send block in the final report; same shape for all five
drv-net singles).
