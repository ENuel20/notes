# Bug journal: socket.c selftest prints inverted failure diagnostic

Status: committed (`9848ec40853ee` on `socket-msg-fix`) + patch
prepared (`vm-socket/patch/`, `[PATCH net-next]`, no `Fixes:` per
Jakub's rule). NOT sent (user sends, after the v5 flow settles).
Different defect class from the first two patches (lying diagnostic,
not swallowed signal).

## The defect (exact)

`tools/testing/selftests/net/socket.c`, `run_tests()` success branch
(lines 70-79). When `socket()` SUCCEEDS but the test case EXPECTED
failure (`s->expect < 0`), the code prints:

```c
msg1 = strerror_r(errno, err_string1, ERR_STRING_SZ);
fprintf(stderr, "socket(%d, %d, %d) expected "
    "success got err (%s)\n", ...);
```

Two defects in one branch, both the exact inverse of the truth:

1. The text is backwards: reality is "expected err, got success".
   Compare the sibling `fd < 0` branch, which correctly prints
   `"expected err (%s) got (%s)"`.
2. `errno` is stale: the syscall succeeded, so errno holds whatever
   a previous row left behind. The meaningful value is `-s->expect`
   (the errno the test wanted), which the sibling branch already
   uses via `strerror_r(-s->expect, ...)`.

Fix (two lines, mirroring the sibling branch):

```c
msg1 = strerror_r(-s->expect, err_string1, ERR_STRING_SZ);
fprintf(stderr, "socket(%d, %d, %d) expected "
    "err (%s) got success\n", ...);
```

## Ep 1 — Find + archaeology (2026-11-15)

Spotted on the day-one cold read; verified now. Shipped table never
triggers the branch (every row's reality matches its expectation),
which is why the lie survived 13 years — it only fires when a kernel
unexpectedly SUCCEEDS where failure was predicted.

Origin hunt (shallow-clone discipline from Ep 8 applied throughout):
local `git log -- <file>` and `blame` both dead-end at graft
boundaries (`^7704c4c5bb127`, `^47bb8dfbe1d21`). GitHub blame for the
file lists exactly 5 commits touching it; all 5 exist locally, and
direct per-commit inspection shows none of the four later ones
(2017 SPDX tag, 2021 ARRAY_SIZE removal, 2025-08 unused-returns,
2025-10 include centralization) touch the buggy lines. The fifth,
b0aa73bf081da (2013-03-19, "net: Add socket() system call self
test."), created the file (then at
`tools/testing/selftests/net-socket/socket.c`) WITH the buggy line
(`+\t\t\t\t\t\"success got err...\"` in its diff).

```text
Fixes: b0aa73bf081da ("net: Add socket() system call self test.")
```

Lore + net-next checks: no existing fix (message identical in
net-next/main; search returns only file mirrors).

## Ep 2 — Four-way guest proof (2026-11-15)

Host sandbox blocks `socket()` (stock binary fails row 1 with EPERM),
so all demonstration runs in the QEMU guest (lean kernel, existing
initramfs; binaries built on host with the Makefile's exact flags
including `-D_GNU_SOURCE`, without which `strerror_r` warns). Four
binaries: stock/debug × unfixed/fixed (debug = one injected row that
succeeds unexpectedly). Verbatim guest output:

```text
STOCK_RC=0                                                     (silent)
socket(2, 1, 6) expected success got err (Address family not supported by protocol)
DEBUG_RC=255
FIXED_RC=0                                                     (silent)
socket(2, 1, 6) expected err (Invalid argument) got success
FDEBUG_RC=255
```

Read: stock table is silent and green on both versions (no behavior
change where none is wanted); the injected row exposes the exact bug
— note the stale errno text is EAFNOSUPPORT left over from row 1's
genuine failure, proving the `errno` half of the defect live — and
the fixed binary names the real expectation (EINVAL) with the words
the right way round. Exit codes (0/255) confirm the pass/fail logic
itself was always correct; only the diagnostic lied.

Compile check: `-Wall` with project flags is warning-free for the
fixed source.

Interview lens: (a) diagnostics are code — an inverted message in a
rarely-hit branch actively misleads the next debugger; review error
paths with the same rigor as happy paths. (b) `errno` is only
meaningful immediately after a FAILED call; reading it after success
yields another call's leftovers. Sibling branches are executable
specs for message shape. (c) For Fixes archaeology in shallow
clones: enumerate every commit touching the file (GitHub blame page
lists them), verify each locally with direct `git show`, and confirm
the creator's diff contains the bug — never trust boundary-adjacent
`-S`/`-G`/blame output.

## Ep 3 — Branch + commit + patch prep (2026-11-20)

Branch `socket-msg-fix` cut at `b3dfbde62cf19`, committed with `-s`
as `9848ec40853ee`. Message is the Ep 2 draft minus the `Fixes:`
line (Jakub's net-next rule; origin `b0aa73bf081da` stays recorded
in Ep 1) and with `--` for the em-dash (ASCII convention). Patch at
`vm-socket/patch/0001-*.patch`, subject `[PATCH net-next]`
(prefix passed explicitly — Ep 14 rule), reverse-applies.

checkpatch `--strict`: 0 errors, 1 warning ("quoted string split
across lines" on the touched fprintf arm). Pre-existing file idiom
(the original line was split identically; joining would breach 80
cols), so kept as-is — reformatting around a minimal fix would add
noise. Recipients from `get_maintainer.pl`. USER sends, fresh
thread, after the v5 flow settles (not part of any series).

```sh
git send-email \
  --to=netdev@vger.kernel.org \
  --to=linux-kselftest@vger.kernel.org \
  --cc="David S. Miller <davem@davemloft.net>" \
  --cc="Eric Dumazet <edumazet@kernel.org>" \
  --cc="Jakub Kicinski <kuba@kernel.org>" \
  --cc="Paolo Abeni <pabeni@redhat.com>" \
  --cc="Simon Horman <horms@kernel.org>" \
  --cc="Shuah Khan <shuah@kernel.org>" \
  --cc=linux-kernel@vger.kernel.org \
  --cc=skhan@linuxfoundation.org \
  --cc="Omokefe Emmanuel Onanaroghene <emmaonana18@gmail.com>" \
  vm-socket/patch/*.patch
```
