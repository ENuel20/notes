# Bug journal: reuseport_addr_any ignores epoll_wait timeout

Status: committed + patch prepared (`vm-rp/patch/`,
`[PATCH net-next]`, no `Fixes:` per Jakub's rule). APPLIED to
net-next Nov 20 as `9a3d44e379b60` (Willem, with Hangbin's
Reviewed-by). New defect class for this project: unhandled
timeout → uninitialized use + misdiagnosis
(plus flake potential on loaded machines).

## The defect (exact)

`tools/testing/selftests/net/reuseport_addr_any.c`,
`receive_once()`:

```c
i = epoll_wait(epfd, &ev, 1, 3);
if (i < 0)
	error(1, errno, "epoll_wait failed");
/* i == 0 (timeout) falls through: ev untouched below */
...
i = recv(ev.data.fd, buf, sizeof(buf), 0);   /* garbage fd on timeout */
```

On timeout, `ev.data.fd` is uninitialized stack garbage. Observed
consequences: `recv()` on it fails with a misleading "failed to
recv" (demonstrated: ENOTSOCK, 3/3 runs), and depending on the
garbage value it could block forever (valid blocking fd) or return a
bogus fd that misattributes the packet. The sibling test
(`reuseport_dualstack.c`) blocks indefinitely (`-1`); this file chose
a 3ms timeout but never handled it firing.

Fix (two lines, preserves the no-hang intent — no `-1` switch):

```c
if (i == 0)
	error(1, 0, "epoll_wait timed out waiting for packet");
```

errnum 0 because `epoll_wait` sets no errno on timeout (matches the
file's own `error(1, 0, ...)` idiom). Happy path (`i == 1`) is
byte-identical behavior.

## Ep 1 — Find + origin (2026-11-16)

Found auditing small C tests after the shell sweeps dried up
(`so_netns_cookie`, `sk_bind_sendto_listen`, `reuseport_dualstack`,
`so_rcv_listener` all read clean; `reuseaddr_conflict` messages
parked as weak/risky). The `3` (not `-1`) + missing `== 0` check
stood out against the dualstack twin.

Origin: GitHub file history lists exactly 5 commits touching the
file; per-commit local `git show` scans show ONLY 6254e5c6a8d7
(2018-12-12, "selftests: net: test that listening sockets match on
address properly") contains the `epoll_wait(epfd, &ev, 1, 3)` line,
added with only the `i < 0` check beside it. Verified non-artifact
(real parent 0ee58dad). The timeout-without-handler is original.

```text
Fixes: 6254e5c6a8d7 ("selftests: net: test that listening sockets match on address properly")
```

Lore check: no known flake reports, no existing fix.

## Ep 2 — Synthetic harness proof, both directions (2026-11-16)

Same extract-real-bytes method, adapted to C: `sed` the true
`receive_once()` into an include file, drive it from a small main
with an epfd + bound-but-silent UDP socket (works on host — no
netns/root needed), `alarm(10)` guard against hangs:

- Pre-fix, nothing sent (timeout forced): `failed to recv: Socket
  operation on non-socket`, exit 1, 3/3 runs. Bug demonstrated.
- Post-fix, nothing sent: `epoll_wait timed out waiting for
  packet`, exit 1, 3/3 runs. Deterministic and truthful.
- Post-fix, real packet delivered first: fd returned, exit 0.
  Happy path intact.

Full-file `-Wall` build with project flags: clean.

Footnote (unresolved env quirk, explicitly NOT implicating the fix):
running the whole test binary in the QEMU guest fails at an EARLIER
unrelated step (`connect` → ENETUNREACH to 127.0.0.1 in a fresh
netns despite `ip link set lo up`) — before any touched code runs,
and identically for fixed/unfixed binaries. Parked, not chased:
the unit-level proof above is complete for a 2-line diagnostic fix,
and the quirk smells environmental (lean defconfig netns route
setup), not test-logic.

## Ep 3 — Branch + commit + patch prep (2026-11-16)

Branch `rp-timeout-fix` cut at b3dfbde62cf19 (clean base; uncommitted
socket.c fix rode along untouched, excluded by named-file staging),
committed with `-s` as 88b80a9a930a2 (verified 1 file, 2
insertions). v1 file at `vm-rp/patch/0001-*.patch` (`[PATCH net]`);
checkpatch clean, reverse-apply verified. USER sends (standard
netdev recipients).

Interview lens: (a) every timeout API has THREE outcomes (event /
error / timeout) — handling two is the classic bug; audit timeout
callsites by counting handled outcomes. (b) Uninitialized stack use
after a missed branch is undefined behavior with a congenial face:
it usually "works" (fails loudly-ish) right up until it hangs or
lies — which is exactly why the fix matters despite rarity.
(c) Preserve the original intent when fixing (here: bounded wait, so
handle the timeout, don't switch to infinite) — and say so in the
message, pre-empting the reviewer's first question.

## Ep 4 — net-next retarget (2026-11-20)

Per Jakub's rule: amended `88b80a9a930a2` → `463731ec6ec58`
dropping only the `Fixes:` line (origin `6254e5c6a8d7` stays
recorded in Ep 1); patch regenerated in one run with
`--subject-prefix="PATCH net-next"`. checkpatch 0/0/0,
reverse-applies. Recipients: standard netdev set (get_maintainer).
USER sends, fresh thread, staggered after v5:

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
  vm-rp/patch/*.patch
```

## Ep 6 — APPLIED to net-next (2026-11-20, discovered 2026-12-01)

Found via local `net-next/main` log while rebasing veth, not via
mail: `9a3d44e379b60` "selftests: net: reuseport_addr_any: report
epoll_wait timeouts honestly", author the user, Nov 20, applied
by Willem with Hangbin's `Reviewed-by` + lore `Link:`. Tree
verified byte-identical to our commit `463731ec6ec58`. Second
landed patch after arp. (Also explains the mystery `k` keystroke
found in the working-tree copy: pure debris, stashed as
`stray-k-in-rp-file-2026-12-01` — safe to drop.)
