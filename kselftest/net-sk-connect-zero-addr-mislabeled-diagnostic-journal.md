# Bug journal: sk_connect_zero_addr mislabels connect() failure as "bind fd2"

Status: committed + patch prepared (`vm-skcz/patch/`,
`[PATCH net-next]`, no `Fixes:` per Jakub's rule). NOT sent (user
sends, staggered after the v5 flow).
Same defect class as the socket.c find (lying diagnostic), different
file and mechanism (copy-paste label, not inverted logic).

## The defect (exact)

`tools/testing/selftests/net/sk_connect_zero_addr.c`, lines 48-51:

```c
if (connect(fd2, (struct sockaddr *)&bind_addr, sizeof(bind_addr))) {
	error(1, errno, "bind fd2");
	goto out_err2;
}
```

The failing call is `connect()`, but the diagnostic says `bind fd2`
— copy-pasted from the `bind(fd2, ...)` block six lines above in the
sibling file's shared template (both `sk_connect_zero_addr.c` and
`sk_bind_sendto_listen.c` were added by one commit; the sibling's
labels are all correct, audited line by line).

Fix (one word): `"bind fd2"` → `"connect fd2"`.

## Ep 1 — Find + origin (2026-11-16)

Found auditing small C tests after the shell sweeps dried up
(`so_netns_cookie.c`: clean — every path returns nonzero via pr_err;
`sk_bind_sendto_listen.c`: clean — all four labels correct, fastopen
failure-expectation logic sound). Read the file cold, checked each
`error()` label against its guarding call. The `connect`→"bind"
mismatch is the only defect; the `goto`/`return` lines after
`error(1, ...)` are recognized dead code (glibc `error()` with
nonzero status exits) but idiomatic and harmless — deliberately NOT
touched.

Origin (shallow-safe method throughout): GitHub file history shows
exactly ONE commit ever touched the file —
1be9ac87a75a (2022-08-22, "selftests/net: Add sk_bind_sendto_listen
and sk_connect_zero_addr"), verified locally with a real parent
(c35ecb95...) and the buggy line present in its creation diff:

```text
Fixes: 1be9ac87a75a ("selftests/net: Add sk_bind_sendto_listen and sk_connect_zero_addr")
```

Lore check: no existing fix (search returns only file mirrors).

## Ep 2 — Four-way guest proof (2026-11-16)

Host sandbox blocks sockets, so demonstration runs in the QEMU guest
(lean kernel, existing initramfs). Four binaries, all built on host
with the Makefile's exact flags: stock/debug × unfixed/fixed, where
debug relocates the connect target to an unused port (one inserted
line: `bind_addr.sin6_port = htons(20099);`) to force ECONNREFUSED.
Verbatim guest output:

```text
./skcz-debug: bind fd2: Connection refused      / DEBUG_RC=1
STOCK_RC=0                                      (silent)
FIXED_RC=0                                      (silent)
./skcz-fdebug: connect fd2: Connection refused  / FDEBUG_RC=1
```

Read: pristine table silent-green on both versions; forced failure
names the wrong call before the fix and the right call after; exit
codes (0/1) were always correct — only the diagnostic lied.

Environment footnote (worth its own lesson): the FIRST guest run
failed all four binaries with EADDRNOTAVAIL because the init never
brought `lo` up — connect-to-`::` translates to loopback, which
needs an UP lo. Ironically that run ALSO demonstrated the bug (even
the stock table printed the wrong label). Fix: `ip link set lo up`
in the init; textbook matrix on the re-run. Lesson: when every
variant fails identically, suspect the environment, not the code —
and that suspicion itself must be confirmed by the green re-run, not
by reasoning alone.

Interview lens: (a) copy-paste labels are a first-class defect
source in repetitive test code — audit every diagnostic string
against its guarding call, mechanically, the way you audit every
`ret=1`. (b) Know your libc contract cold: `error(status!=0)` exits,
which is why the dead `goto`s after it are harmless — and why
recognizing them as dead (rather than "fixing" them) is the senior
move. (c) A 4-cell matrix (fixed/unfixed × pass/fail-input) proves
both halves: the fix changes what it should and nothing else.

## Ep 3 — Branch + commit + patch prep (2026-11-16)

At user request ("patch it, don't send"): branch
`skcz-connect-msg-fix` cut at b3dfbde62cf19 (clean base; the
uncommitted socket.c fix rode along untouched and stays out via
named-file staging), committed with `-s` as e757795252ea8 (verified
1 file, 1+/1-). v1 file at `vm-skcz/patch/0001-*.patch`
(`[PATCH net]`); checkpatch clean, reverse-apply verified.
Recipients: standard netdev set. USER sends.

## Next

1. (Done above.) Original suggested message, as committed:

```text
selftests: net: sk_connect_zero_addr: fix mislabeled connect diagnostic

The connect() failure branch reports "bind fd2", copy-pasted from the
bind() block above. Name the failing call.

Fixes: 1be9ac87a75a ("selftests/net: Add sk_bind_sendto_listen and sk_connect_zero_addr")
Signed-off-by: <user's own `git commit -s`>
```

## Ep 4 — net-next retarget (2026-11-20)

Per Jakub's rule: amended `e757795252ea8` → `88d9572ab8636`
dropping only the `Fixes:` line (origin `1be9ac87a75a` stays
recorded above); patch regenerated in one run with
`--subject-prefix="PATCH net-next"`. checkpatch 0/0/0,
reverse-applies. Recipients: standard netdev set (get_maintainer).
USER sends, fresh thread, staggered after v5 (v1 went Nov 20;
command above was used).

## Ep 5 — v1 mail corrupted by stray `e`; v2 repost (2026-11-23/24)

Hangbin on v1 (`<20261123054754.GI10218@Liu-laptop>`): "An 'e'
here?" — a stray ` e` context line inside the sent diff hunk.
Forensics: the COMMIT (`88d9572ab8636`) is clean (shown by direct
`git show`); the LOCAL v1 patch file carries the identical stray
line, and as it stands it does NOT apply forward (proven) while
the prep-time gates passed — so the keystroke landed in the
`.patch` file between prep and send (same pattern as the socket
`s`, which was caught pre-send; this one wasn't). Nothing
recompiles or re-proves: fix = regenerate from the clean commit.
v2 (`vm-skcz/v2-patch/`, `[PATCH net-next v2]`, changelog under
`---`, v1 lore link) verified: 0 stray lines, checkpatch 0/0/0,
applies forward from base AND reverses on its branch (reverse
must run on a tree containing the change — running it on the v6
branch fails correctly and means nothing). Reply drafted
(`reply-hangbin-v2.txt`); USER sends v2 fresh thread first, then
the reply:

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
  vm-skcz/v2-patch/*.patch
git send-email \
  --in-reply-to='20261123054754.GI10218@Liu-laptop' \
  --to=hangbin.liu@linux.dev \
  --cc=netdev@vger.kernel.org \
  --cc=linux-kselftest@vger.kernel.org \
  --cc=davem@davemloft.net \
  --cc=edumazet@kernel.org \
  --cc=kuba@kernel.org \
  --cc=pabeni@redhat.com \
  --cc=horms@kernel.org \
  --cc=shuah@kernel.org \
  --cc=linux-kernel@vger.kernel.org \
  --cc=skhan@linuxfoundation.org \
  --cc=emmaonana18@gmail.com \
  vm-skcz/reply-hangbin-v2.txt
```

Lesson (now a standing rule): generated `.patch` diff sections
are NEVER hand-edited — covers are editable, diffs are
regenerated. And re-verify the exact file at send time
(`git apply --check` forward); prep-time gates can't catch
post-prep keystrokes.
