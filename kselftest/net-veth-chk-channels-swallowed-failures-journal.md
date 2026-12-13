# Bug journal: veth.sh chk_channels swallows failures (net kselftest)

Status: fix implemented, harness-verified, full guest suite GREEN
(`VETH_EXIT=0`, 53 oks, zero fails/skips on lean kernel). Fault-injection
validation boot in flight at time of writing. NOT yet committed or
submitted. Lore search (Breno rule) at pick time: only the Oct 2026
carrier-after-channel series (yana06070) touches this file — no parallel
fix for this bug. Re-check lore at send time.

## The defect (exact)

`tools/testing/selftests/net/veth.sh`, `chk_channels()` (HEAD lines
113-134). The mismatch branch printed `fail ...` but never set `ret=1`:

```sh
chk_channels() {
	local msg="$1"
	local target=$2
	local rx=$3
	local tx=$4
	local dev=veth$target
	local cur_rx=`ip netns exec $BASE$target ethtool -l $dev |\
		grep RX: | tail -n 1 | awk '{print $2}' `
		local cur_tx=`ip netns exec $BASE$target ethtool -l $dev |\
		grep TX: | tail -n 1 | awk '{print $2}'`
	local cur_combined=`ip netns exec $BASE$target ethtool -l $dev |\
		grep Combined: | tail -n 1 | awk '{print $2}'`

	printf "%-60s" "$msg"
	if [ "$cur_rx" = "$rx" -a "$cur_tx" = "$tx" -a "$cur_combined" = "n/a" ]; then
		echo " ok "
	else
		echo " fail rx:$rx:$cur_rx tx:$tx:$cur_tx combined:n/a:$cur_combined"
	fi
}
```

The script ends with `exit $ret` (line 545). All 8 call sites
(390, 452, 458, 464, 467, 494, 523, 536) invoke the function bare —
no `|| ret=1`, return value unchecked, and the function's own exit
status is 0 anyway (last command is the `echo`). So a channel-count
mismatch was reported on stdout yet the test exited 0: false
confidence, the worst test failure mode.

Every sibling propagates failures through `ret`: `__chk_flag` (:70),
`chk_xdp_feature` (:100, :109), `chk_gro` (:226, :236),
`chk_channels_carrier` call sites (`|| ret=1`, :335-337), the xdp_tx
block (:437, :440). `chk_channels` was the lone outlier.

Fix (one line, same convention): `ret=1` in the else branch.

All 8 call sites expect the check to pass — including the "bad
setting" ones, which assert values are UNCHANGED after a rejected
`ethtool -L` call — so a mismatch is a genuine failure at every site
and no call site relies on tolerance. `return 1` instead would require
touching all 8 call sites for zero benefit; the `ret` global is the
file's established convention.

## Ep 0 — Find + mock-harness proof (2026-11-13)

Found during a cold read of `veth.sh` (dissecting it as kselftest
exercise 1, right after `socket.c`). Corroborated the convention by
listing every `ret=1` in the file:

```bash
grep -n "ret=1" tools/testing/selftests/net/veth.sh
# :70 :100 :109 :226 :236 :335 :336 :337 :437 :440 — none in chk_channels
git log --oneline -6 -- tools/testing/selftests/net/veth.sh
# top: c1f04ea0aa0f8 (carrier-after-channel) — area is live
```

Lore check for parallel fixes (web search for veth.sh chk_channels/ret
fixes): only the Oct 2026 yana06070 carrier series. No duplicate.

Read `bundled:durable-test-collateral` before the first edit, per
project convention. Failing demonstration FIRST, against HEAD bytes:
`/tmp/veth_chk_harness.sh` extracts the REAL function from a given
file (`sed -n '/^chk_channels() {/,/^}/p'`) and stubs `ip` with canned
`ethtool -l` output, so the harness tests shipped bytes, not a rewrite:

```bash
git show HEAD:tools/testing/selftests/net/veth.sh > /tmp/veth-head.sh
STUB_RX=9 STUB_TX=9 sh /tmp/veth_chk_harness.sh /tmp/veth-head.sh 1 1
# harness case ... fail rx:1:9 tx:1:9 combined:n/a:n/a
# ret=0   <-- BUG: failure swallowed
```

Then the one-line fix, then the same harness against the working tree:

```bash
STUB_RX=9 STUB_TX=9 sh /tmp/veth_chk_harness.sh tools/testing/selftests/net/veth.sh 1 1
# fail ... / ret=1   <-- fix propagates
STUB_RX=1 STUB_TX=1 sh /tmp/veth_chk_harness.sh tools/testing/selftests/net/veth.sh 1 1
# ok / ret=0         <-- no false failure
sh -n tools/testing/selftests/net/veth.sh && echo SH_SYNTAX_OK
shellcheck -S error tools/testing/selftests/net/veth.sh  # clean
```

No maintained in-tree test added: kselftest ships no tests-for-tests
harness, so durable coverage would be disproportionate (disclosed per
skill). The mock harness lived in `/tmp` and has since been wiped by
reboots; its method stands as recorded here.

Interview lens: exit status is the test's REAL contract — output text
is advisory. A check that prints "fail" but exits 0 is worse than no
check. Convention-over-cleverness: copy the file's `ret` pattern
instead of inventing `return 1` handling at 8 call sites. When the
full system can't run somewhere, extract-and-stub the real bytes.

## Ep 1 — Inventory + targeted selftest build (2026-11-13)

User said "test first": full `veth.sh` in the QEMU guest before any
commit talk. Environment: WSL2 host, QEMU 8.2.2, TCG only (no
`/dev/kvm`), no sudo, proxy-only sandbox (`ip link add` on the host
fails with "Cannot open netlink socket: Operation not permitted" —
sandbox seccomp, so host-side testing is impossible and QEMU is the
only path).

Inventory results:

```bash
qemu-system-x86_64 --version | head -n 1   # 8.2.2 (Debian)
ls tools/testing/selftests/net/lib/xdp_dummy.bpf.o  # PRESENT (4 Nov)
ls tools/testing/selftests/net/udpgso_bench_rx      # MISSING
# toolchain: gcc 13.3, make 4.3, clang, python3, ethtool, ip — all present
# .config (syzbot): VETH=y NET_NS=y BPF_SYSCALL=y XDP_SOCKETS=y
#                   9P_FS=y VIRTIO_PCI=y DEBUG_INFO=y
```

Full `make -C tools/testing/selftests TARGETS=net` fails on
`epoll_busy_poll.c:20: fatal error: sys/capability.h` (no libcap-dev,
no sudo to install). `veth.sh` needs only two helpers + the BPF object
(already built), so build exactly those:

```bash
make -C tools/testing/selftests/net udpgso_bench_rx udpgso_bench_tx
# both link clean (udpgso_bench_rx 40600B, _tx 55208B)
```

Interview lens: scope the build to the dependency closure of what you
run. An unrelated missing host header must not block a guest test.

## Ep 2 — Interactive disk-boot attempt, killed by turn end (2026-11-13)

First plan: boot the 1GB Debian disk under TCG, share the tests via
9p, drive it over the serial console. Staged a writable disk copy plus
a 9p share preserving the script's relative layout (`./udpgso_bench_*`,
`lib/xdp_dummy.bpf.o`):

```bash
mkdir -p vm-veth/share/net/lib && cp disk-8d3ae592.raw vm-veth/qemu-disk.raw
cp tools/testing/selftests/net/veth.sh tools/testing/selftests/net/udpgso_bench_rx \
   tools/testing/selftests/net/udpgso_bench_tx vm-veth/share/net/
cp tools/testing/selftests/net/lib/xdp_dummy.bpf.o vm-veth/share/net/lib/
qemu-system-x86_64 -m 2G -smp 2 -cpu max -kernel arch/x86/boot/bzImage \
  -drive file=vm-veth/qemu-disk.raw,format=raw \
  -virtfs local,path=vm-veth/share,mount_tag=hostshare,security_model=passthrough,id=hostshare \
  -append "root=/dev/sda1 console=ttyS0 nokaslr earlyprintk=serial,ttyS0,115200 panic=1 rw" \
  -net nic,model=virtio-net-pci -net user -display none -serial stdio -monitor none
# (launched with tty=true for interaction, 300s foreground yield)
```

Observed: kernel 7.4.0-rc2 boots, `sda: sda1`, `9p: Installing v9fs`,
root mounted and pivoted (`VFS: Pivoted into new rootfs`). Two
warnings noted for later: `virtio-pci 0000:00:03.0/04.0: can't derive
routing for PCI INT A ... no GSI` (ACPI `_PRT` AE_AML_LOOP_TIMEOUT
under TCG kills legacy INTx; MSI-X might still carry virtio-net and
the 9p transport — never resolved, path abandoned first).

Meanwhile, `Fixes:`-tag archaeology started and immediately bit:
`git log -S 'chk_channels'` matches the *substring* inside
`chk_channels_carrier`, so it listed only c1f04ea0aa0f8 and
c017800af5c71. Needs `-G '^chk_channels\(\)'` or blame later.

The turn ended before the login prompt arrived; the runtime cancelled
the QEMU session with it. Lesson: interactive guests die with the
turn. All subsequent runs use the verdict-init pattern (fully
automatic: boot → run → poweroff → terminal delivery), pioneered in
this project's vm-stackdepot/vm-media work.

Interview lens: design for the execution environment's lifetime rules
first. An interactive session you can't hold across turns is not a
plan; a self-driving initramfs that exits by itself is.

## Ep 3 — Verdict-init image + boots 1–5, one env defect each (2026-11-13)

Unpacked the existing busybox initrd (`../rootfs.cpio.gz`, originally
the Wi-Fi deadlock reproducer image) and rebuilt its userspace:

```bash
mkdir -p vm-veth/initramfs && cd vm-veth/initramfs
gzip -dc /home/user_nuel21/kernel-work/linux-stable/../rootfs.cpio.gz | cpio -idm
# base: 89KB busybox + applets, /init verdict script, /repro, empty dev/
```

Staged host tools + their `ldd` closure (libs to
`lib/x86_64-linux-gnu/`, loader to `lib64/`), then repaired 10
dangling symlinks by materializing targets (`cp -aL`):

```bash
for b in /bin/bash /usr/sbin/ip /usr/sbin/ethtool /usr/bin/nstat /bin/ping /usr/bin/nproc; do cp -a $b bin/; done
mkdir -p net/lib var/run/netns   # + test files under net/
# ldd each binary, copy every /.../*.so path, materialize dangling links
```

`bin/ip` et al looked right. Wrote `/init` (mount proc/sys/dev,
`cd /net`, `bash ./veth.sh`, print `VETH_EXIT`, dmesg crash scan,
`poweroff -f`), packed with `find . -print0 | cpio --format=newc -o0
| gzip -9`, deleted the 1GB disk copy, and booted with output to
`vm-veth/guest.log` plus a verdict grep. Five boots, five defects —
all environment, none kernel, none the patch:

**Boot 1 — PID 1 died instantly.** Log tail: `/bin/sh: nokaslr:
Temporary failure in name resolution` then `Kernel panic - not
syncing: Attempted to kill init! exitcode=0x00000200`. My init never
printed. Verified the cpio was correct (init present, executable,
right bytes; `veth.sh` md5 matches source). Suspects: the stray
`nokaslr` cmdline token reaching userspace as init's argv[1], plus the
ancient minimal busybox on the PID 1 path (`readelf -d`:
NEEDED libcap/libidn2/libc; `dev/` empty in the image).
Hardening, all four at once: `#!/bin/bash` shebang,
`exec >/dev/console 2>&1` + `INIT_MARKER_START`, drop `nokaslr`,
explicit `rdinit=/init`, sysrq poweroff fallback.

**Boot 2 — mounts failed + wrong `ip`.** `mount: invalid argument:
'proc'` ×3 (minimal busybox mount can't do it; /proc+/sys+/dev never
mounted) and `ip: invalid option -- 'k'` with busybox usage text:
staged `bin/ip` was a *self-looping absolute symlink*
(`/usr/sbin/ip -> /bin/ip` copied with `cp -a`), so bash fell through
PATH to the busybox `ip` applet. `udpgso` exit code 2 both ends.
Fix: host util-linux `mount` + libs, dereferenced iproute2
(`rm bin/ip && cp -aL`), mount probes (`M_PROC=` etc.) in init.

**Boot 3 — `/run` missing.** Mounts fixed, but `mkdir /run/netns
failed: No such file or directory` ×20: modern iproute2 wants
`/run/netns`; the image only had `/var/run/netns` with no `/run`.
Fix: real `/run` + standard `/var/run` symlink in init.

**Boot 4 — same symptom, deeper cause hunt.** The packed init HAD the
`/run` fix and `bin/ip` was real, yet `mkdir /run/netns` still
failed. Suspected broken busybox `mkdir`; staged 17 host coreutils
(mkdir ln ls cat rm sleep readlink mktemp touch head tail seq uname
dmesg sysctl awk ps) + their lib closure (libsystemd, libgcrypt,
libgmp, libmpfr, libproc2, libreadline, libsigsegv, liblz4, liblzma —
all caught by `ldd`, all materialized). Added `MK_RUN=` proof to init.

**Boot 5 — two real findings.** `MK_RUN=0` (mkdir fixed), yet veth
creation failed with `Error: Unknown device type.` ×10. Attribution:
the string is in NO staged binary — it is a kernel rtnetlink extack
(`net/core/rtnetlink.c:4131`, `NL_SET_ERR_MSG`), printed by `ip`.
**The Nov 11 guest bzImage has no veth driver** (in-tree `veth.o` is
dated Nov 12, from the newer config). Not fixable in userspace.
Second finding: `veth.sh: line 6: basename: command not found` — the
minimal image lacks basename/dirname, so `BASE` was empty (numeric ns
names "1"/"2" were the tell). Staged both + full 31-tool externals
audit; repacked (8.1MB).

Interview lens: (a) `ip`'s `Error:` lines can be kernel extack over
netlink — always consider which side of the syscall a string comes
from. (b) Bash falls through PATH when exec fails with ENOENT — a
broken absolute symlink silently substitutes a *different program*,
the nastiest failure mode in this whole saga. (c) `cp -a` follows
*destination* symlinks (this foreshadows Ep 5). (d) Numeric-looking
garbage in names/paths is a symptom — ask what variable went empty.
(e) An initramfs needs: mounts, `/run`, a loader+lib closure with NO
dangling links, and every test external audited — check each
explicitly, never assume busybox provides it.

## Ep 4 — Kernel rebuild saga: reboots, the 3-hour link, and the clean-tree hunt (2026-11-13/14)

Boot 5 proved the guest kernel lacks veth, so the in-tree build
(syzbot config, `VETH=y`, shared with the media-repro track) had to
finish first. It never did — this episode is why, and what replaced it.

**Act 1 — `setsid` is not session-proof here.** Relaunched exactly as
the media journal prescribes:

```bash
echo "=== veth-motivated resume $(date) ===" >> vm-media/build.log
setsid -f make -j6 bzImage </dev/null >>vm-media/build.log 2>&1
sleep 20; ps -C make --no-headers; tail -n 4 vm-media/build.log
# alive at +20s (AR stages advancing) + completion monitor armed
```

The build died ~1 minute later: log mtime frozen at 13:00, no error,
no OOM in dmesg — hours *before* the 19:23 reboot. Corrected mental
model: `setsid` does NOT escape this sandbox's cgroup reaper when the
launching call ends, so "detached" is the fragile option here, not the
safe one. Runtime-managed sessions DO survive turn boundaries (a QEMU
run proved it by outliving its turn and delivering). New rule: long
builds go managed (foreground yield, then backgrounded with terminal
delivery), with the log monitor as backstop. Only session end and
machine reboot kill them now.

**Act 2 — the alloyes link vs the reboot schedule.** Relaunched
managed (`make -j6 bzImage >>vm-media/build.log`, 6 cores, 7GB RAM).
It advanced all the way to `LD vmlinux.o` (5GB, KASAN + DEBUG_INFO +
KCOV) — then sat over 3 hours (swapping single-threaded link, then
objtool) until reboot #3 (00:22) SIGTERMed build and monitor together.
Verdict: a 3+ hour atomic link will never fit between this box's
~daily reboots. The veth test gets its own lean kernel; the alloyes
media kernel is track 2's problem on another day. (Flag for that
track: it may need a slimmer config too — logic bugs like the media
UAF rarely need exact alloyes fidelity to reproduce.)

**Act 3 — four ways to get a clean tree, three fail.** The lean kernel
can't build in the dirty main tree, and `make O=vm-veth/build
x86_64_defconfig` refuses outright:

```
*** The source tree is not clean, please run 'make mrproper' ***
```

(`mrproper` would nuke the media track's 5GB of objects — rejected.)
Then: full `git clone` hung 30+ min (killed by reboot #4); shared
clone (`-s`, should skip the 12GB copy) ALSO hung 30+ min. Filesystem
ruled out first: 232 MB/s sequential, 2000 small files in 0s. The
hang localized with `GIT_TRACE=1` + `timeout 90`:

```
trace: built-in: git clone -s --no-checkout ... vm-veth/src
Cloning into 'vm-veth/src'...
trace: run_command: unset GIT_DIR; GIT_PROTOCOL=version=2 'git-upload-pack ...'
trace: built-in: git upload-pack /home/.../.git
[HANG — timeout fired at 90s]
```

`git-upload-pack` stalls serving the local 12GB `.git` (while
`git ls-remote .` answers instantly — the ls-refs side is fine, the
fetch side wedges). Workaround that avoids upload-pack entirely:
`git archive HEAD` reads objects directly — 36 seconds, 1.75GB tar:

```bash
git archive -o vm-veth/src.tar HEAD; tar -xf vm-veth/src.tar -C vm-veth/src
```

**Act 4 — lean kernel configured and built.** In the clean export:

```bash
make x86_64_defconfig
./scripts/config -e VETH -e XDP_SOCKETS -e BPF_SYSCALL -e NET_NS -e ETHTOOL_NETLINK
make olddefconfig
grep -E "CONFIG_VETH=|CONFIG_XDP_SOCKETS=|CONFIG_BPF_SYSCALL=|CONFIG_NET_NS=" .config
# CONFIG_BPF_SYSCALL=y CONFIG_NET_NS=y CONFIG_XDP_SOCKETS=y CONFIG_VETH=y
# (ETHTOOL_NETLINK=y verified separately; KASAN/DEBUG_INFO absent = fast)
```

(Side note: one `defconfig` invocation failed opaquely inside a
`cmd | tail` chain — the pipe masked make's real exit code. Re-ran
unmasked and it worked. Lesson: never trust `make ... | tail` in an
`&&` chain; this shell is dash, so `PIPESTATUS` doesn't even exist.)

Managed build: `BUILD_RC=0`, `Kernel: arch/x86/boot/bzImage is ready
(#1)`, 15.7MB, Nov 14 17:30. No KASAN/DEBUG_INFO also means fast TCG
boots from here on (~5s to userspace vs minutes).

Interview lens: (a) size the atomic unit against the environment's
mean time between reboots — a 3-hour link on a daily-reboot box never
converges; shrink the unit (lean config) instead of retrying. (b)
`make` resumes incrementally, so every relaunch after a reboot still
converges — keep all state in the workspace, never `/tmp`. (c) `git
clone` (upload-pack/fetch/negotiation) and `git archive` (direct
object read) are different code paths with different failure modes;
when one wedges, try the other. `GIT_TRACE=1` + `timeout` localizes a
hang in one shot. (d) `O=` builds demand a pristine source tree; know
what `mrproper` would destroy before typing it. (e) Pipes mask exit
codes — capture the producer's status explicitly.

## Ep 5 — GREEN: the `cp -a` busybox clobber (2026-11-14)

Boot 6 (lean kernel): namespaces, veth, traffic all worked — carrier
×3, aggregations, xdp_tx green (14 oks) — but every `ethtool` check
failed with empty values and ZERO errors anywhere in the log. The
trail, in order found:

1. `head: connect: Network is unreachable` ×3 from init debug pipes.
   `head` doesn't do networking — impossible on its face.
2. `grep: generic-receive-offload: Temporary failure in name
   resolution` in the test output: `grep` was doing DNS resolution.
3. Host `/bin/ping`: 89800 bytes, Jul 24 mtime. Image's `bin/busybox`:
   89800 bytes, Jul 24 mtime. Same bytes until proven otherwise.

Root cause, reconstructed: the very first staging loop ran
`cp -a /bin/ping bin/` while `bin/ping` was still a busybox-applet
symlink. `cp` follows the *destination* symlink on open-for-write
(`-a` only protects the source side), so ping's 89KB overwrote the
busybox inode itself. Every remaining applet symlink then executed
ping's bytes under a foreign argv[0]:

- `grep <feature>` → ping tried to resolve the feature name as a
  hostname → DNS fails (no network) → empty stdout → `awk` gets
  nothing → every `ethtool | grep` check fails with `found `.
  All 14 pre-existing oks are exactly the checks that never invoke
  grep (carrier uses bash string matching; xdp_tx uses `awk` only;
  bad-settings assert command failure). Perfect fit, no exceptions.
- `poweroff -f` → `ping -f` with no destination → `poweroff: usage
  error: Destination address required`. QEMU still exited every run
  only because of the sysrq fallback (`echo o >
  /proc/sysrq-trigger`) — the fallback saved all six runs.
- The init's dmesg scan `dmesg | grep -iE ...` → ping parsed `-iE`
  as interval "E" → `grep: option argument contains garbage: E`
  (line 518). The crash scan never functioned until now.
- `head` (verified real host bytes, md5 match) was a cascade
  casualty in pipeline failures, never itself the disease — and it
  appears nowhere in the test path, so it stays unexplained and
  out of scope by design.

Fix, surgical:

```bash
find bin sbin -type l -delete   # all 150 applet symlinks
rm -f bin/busybox sbin/busybox linuxrc
cp -aL $(command -v grep) bin/grep   # real GNU grep (md5-verified)
cp -aL /bin/ping bin/ping            # real ping bytes, no symlink
# audit: all 27 tools exist as real files, zero symlinks remain
```

Plus init changes: sysrq-only poweroff, `grep -i -E` split flags.
(Leftover-failure policy from here on: a deleted applet fails LOUD
with "command not found" instead of executing alien bytes.)

Boot 7: `VETH_EXIT=0`, `RESULT: SUCCESS (veth.sh exit 0)`, 53 oks,
zero fails, zero skips, zero `command not found`.

Lesson (expensive, ~6 boots): `cp` into a busybox tree must `rm` the
destination first (`--remove-destination`); `-a` does not protect you.
When two binaries share exact size+mtime, they ARE the same bytes —
the 89KB coincidence was the tell, dismissed once at real cost.
Failure-mode design: prefer LOUD failures (missing command) over
SILENT substitution (wrong program) in every staging step.

Interview lens: (a) multicall binaries dispatch on argv[0] — corrupt
the inode and every applet name becomes a lie; fingerprints
(size/mtime/md5/behavior) beat assumptions. (b) `cp` symlink semantics
are asymmetric: `-d/-P` govern the source side; the destination side
needs `--remove-destination` or a prior `rm`. (c) When ONE root cause
must explain N symptoms, check EVERY symptom against it (14/14 oks +
all fails + poweroff + dmesg-scan lines all fit grep=ping). The one
that doesn't fit (`head`) gets explicitly scoped out, not hand-waved.
(d) Defense in depth pays rent: the sysrq fallback (added for a
different worry) saved six runs.

## Ep 6 — Fault-injection proof: the green run is not vacuous (2026-11-14)

A green suite proves nothing if the suite cannot fail. Mutation
check: two full copies of the test with one `chk_channels` expectation
corrupted (`1 1` → `9 9`), generated by `sed` from the fixed tree and
from `git show HEAD:` respectively, so the pair differs by exactly the
one fix line (`ret=1` count 11 vs 10; corrupted line :391 vs :390):

```bash
cd vm-veth/initramfs/net
sed 's/chk_channels "default channels" $DST 1 1/chk_channels "default channels" $DST 9 9/' \
  veth.sh > veth-fixed-faulty.sh
git -C /home/user_nuel21/kernel-work/linux-stable show HEAD:tools/testing/selftests/net/veth.sh \
  | sed 's/chk_channels "default channels" $DST 1 1/chk_channels "default channels" $DST 9 9/' \
  > veth-unfixed-faulty.sh
```

One guest boot runs all three sequentially (unique mktemp-based netns
names, no interference), logging the faulty runs to files and printing
only their exit codes + the corrupted line:

- real suite → want exit 0 (no regression),
- fixed+faulty → want exit 1 (fix propagates in situ),
- unfixed+faulty → want exit 0 (the swallow, demonstrated in situ —
  the mock-harness result reproduced inside the guest).

Verdict lines: `VETH_EXIT`, `FAULTY_FIXED_EXIT`, `FAULTY_UNFIXED_EXIT`.
Result (validation boot, lean kernel, 2026-11-14):

```text
default channels                                             ok
VETH_EXIT=0
RESULT: SUCCESS (veth.sh exit 0)
FAULTY_FIXED_EXIT=1
default channels                                             fail rx:9:1 tx:9:1 combined:n/a:n/a
FAULTY_UNFIXED_EXIT=0
default channels                                             fail rx:9:1 tx:9:1 combined:n/a:n/a
```

Read: real suite green; fixed script fails loudly on the corrupted
expectation (exit 1 WITH the fail line); unfixed script prints the
identical fail line yet exits 0. The swallow is demonstrated in situ,
the fix propagates in situ, and the green run is proven non-vacuous.
Ep done — matrix rows 7–8 filled.

Interview lens: mutation testing — deliberately break the input and
confirm the test notices. A test suite that passes with a corrupted
expectation is theater. The 2×2 matrix (fixed/unfixed ×
healthy/faulty) is the complete argument: it separates "patch works"
from "suite can detect" from "no false positives".

## Verification matrix (complete argument for the patch)

| # | Check | Result |
|---|-------|--------|
| 1 | Mock harness, HEAD bytes, mismatch → `fail` printed, `ret=0` | BUG REPRODUCED |
| 2 | Mock harness, fixed bytes, mismatch → `fail` printed, `ret=1` | FIX PROPAGATES |
| 3 | Mock harness, fixed bytes, match → `ok`, `ret=0` | NO FALSE POSITIVE |
| 4 | `sh -n` + `shellcheck -S error` on the fixed script | CLEAN |
| 5 | All 8 call sites reviewed: each expects pass (bad-setting ones assert values unchanged) | FIX CORRECT EVERYWHERE |
| 6 | Guest, fixed script, healthy kernel → `VETH_EXIT=0`, 53 oks, 0 fail/skip | NO REGRESSION |
| 7 | Guest, fixed script + corrupted expectation → `FAULTY_FIXED_EXIT=1` with `fail` line | FIX PROPAGATES IN SITU |
| 8 | Guest, unfixed script + corrupted expectation → `FAULTY_UNFIXED_EXIT=0` with same `fail` line | SWALLOW DEMONSTRATED IN SITU |
| 9 | Lore (re-)checks at pick time and 2026-11-14: no parallel fix | CLEAN (user repeats at send) |
| 10 | Commit with correct `Fixes:` tag (`-G '^chk_channels\(\)'` archaeology) | TODO |

## Ep 7 — Submission prep (2026-11-14). USER SENDS (no agent send-email).

`Fixes:` archaeology, done right: `git log -G '^chk_channels\(\)'`
fires ONLY on c017800af5c71, whose diff ADDS the whole helper block
(`+chk_channels() {` plus body, no `-` counterpart):

```text
+chk_channels() {
+	local msg="$1"
+	local target=$2
...
```

Caveat recorded: this is a shallow clone and c017800af5c71 sits on
the graft boundary (no parents in-clone), so pre-boundary history is
unavailable locally — but a pre-existing function would have shown a
`-` line or context, and `chk_xdp_feature`/`__chk_flag` arrive in the
same added block, consistent with one introducing commit:

```text
Fixes: c017800af5c71 ("selftests: net: veth: test peer ndo-xmit after GRO toggle while down")
```

Commit message (draft; user commits with `git commit -s`, identity
from their own git config):

```text
selftests: net: veth: propagate channel-check failures to exit status

chk_channels() reports mismatches with a "fail" line but never sets
ret, so the script exits 0 even when channel counts are wrong. Every
other check helper in the file (__chk_flag, chk_xdp_feature, chk_gro)
sets ret=1 on failure, and all chk_channels() call sites expect the
check to pass. Set ret=1 on mismatch.

Verified in a QEMU guest (lean x86_64 defconfig kernel): full suite
passes (53 oks, exit 0); with one chk_channels expectation deliberately
corrupted, the fixed script exits 1 while the unfixed script prints the
same fail line yet exits 0.

Fixes: c017800af5c71 ("selftests: net: veth: test peer ndo-xmit after GRO toggle while down")
Signed-off-by: <user's own `git commit -s`>
```

Hygiene verified: `git diff --stat` = 1 file, 1 insertion; `git
status` under `tools/testing/selftests/net/` shows only `M veth.sh`
(built helper binaries are git-ignored); checkpatch clean (0 errors,
0 warnings, "ready for submission"). Recipients from
`get_maintainer.pl --no-rolestats`: netdev@ (To), Shuah + DaveM +
Eric + Jakub + Paolo + Simon + linux-kselftest@ + linux-kernel@
(Cc). Subject prefix `[PATCH net]` (test-correctness fix via net
tree). Base note: local HEAD contains the NEVER-send stackdepot
commit — keep the veth work as a SEPARATE commit on top and
`format-patch -1`, so only this patch goes out. (Superseded: fix now
lives on `veth-chk-channels-fix`, cut below the stackdepot commit.)

Already-fixed check (2026-11-15, at user request): NOT fixed anywhere
visible. `chk_channels` lacks `ret=1` in mainline/master (Nov 9),
davem-net, check-mainline-latest, remotes/net/main (Oct 9) and
remotes/net-next/main (Oct 8); fresh lore search shows only the Oct
2026 yana06070 carrier series, no fix for this bug. Caveat: net trees
are ~5 weeks stale locally and the sandbox can't re-fetch, so the
user's send-time lore re-check still stands. The one-line patch
dry-run applies cleanly to both net/main and net-next/main
(`patch --dry-run -p1`: APPLIES ×2). Kept `[PATCH net]` targeting:
test-correctness fix to an existing test, based on Nov 9 mainline.

Branch + commit (agent, 2026-11-15, at user request "put it in a
separate branch"): `veth-chk-channels-fix` cut at b3dfbde62cf19
(parent of the NEVER-send stackdepot commit, so the branch is clean),
fix carried over, staged by name, committed with `-s` as d7a4a1346d444
(verified: 1 file, 1 insertion, tracked tree otherwise clean). The old
branch `bug-212991-calc-sq-size` is untouched. At user request, the
"Verified in a QEMU guest..." paragraph was then amended OUT of the
message (tree untouched): final commit 7422c28718276, same one-line
diff. Full verification evidence stays here in the journal, not in
the commit message.

Sending commands (USER runs these, agent does not send):

```bash
# v1 SENT by user 2026-11-15 22:21 +0100, Message-ID
# <20261115212117.48496-1-emmaonana18@gmail.com>, subject [PATCH]
# (no net prefix), full headers archived below for the v2 send.
# v2 send (USER runs; [PATCH net v2] file at vm-veth/v2-patch/):
git send-email \
  --to kuba@kernel.org --to tianyi@cloudflare.com \
  --to netdev@vger.kernel.org --to linux-kselftest@vger.kernel.org \
  --to linux-kernel@vger.kernel.org --to bpf@vger.kernel.org \
  --cc davem@davemloft.net --cc edumazet@kernel.org \
  --cc pabeni@redhat.com --cc horms@kernel.org \
  --cc shuah@kernel.org --cc ast@kernel.org \
  --cc daniel@iogearbox.net --cc hawk@kernel.org \
  --cc john.fastabend@gmail.com --cc sdf@fomichev.me \
  --cc skhan@linuxfoundation.org \
  --cc "Omokefe Emmanuel Onanaroghene <emmaonana18@gmail.com>" \
  vm-veth/v2-patch/*.patch
```

v1 header record (To: kuba, tianyi, netdev, linux-kselftest,
linux-kernel, bpf; Cc: davem, edumazet, pabeni, horms, shuah, ast,
daniel, hawk, john.fastabend, sdf, skhan, self). Note v1 also drew a
sashiko-bot reply (wrong Fixes tag — resolved in Ep 8) delivered with
a `bpf@` To (bot quirk, not our addressing).

## Ep 8 — Bot review: Fixes tag was wrong, and why (2026-11-15)

After the user sent v1, sashiko-bot replied: `Fixes: c017800af5c71`
is wrong; the ret-less `chk_channels()` came from 1ec2230fc721
("selftests: net: veth: add tests for set_channel"). Verified
independently instead of trusting the bot:

1. `1ec2230fc721` is real (`cat-file -t` = commit), dated 2021-07-20.
   Its diff ADDS the complete `chk_channels()` — def, all 8 call
   sites, and the else branch WITHOUT `ret=1`. That is the bug's
   origin, five years before my tag.
2. `c017800af5c71` sits in `.git/shallow` (graft boundary, no
   parents in-clone). `git show` on a boundary commit diffs against
   nothing, so the whole file appears as `+` lines — my "it ADDED
   `+chk_channels() {`" evidence was a shallow-clone artifact, and so
   was the `-G` single-hit result. Real upstream history (which the
   bot sees) has c017800 merely adding `chk_xdp_feature()` above the
   pre-existing function.
3. Later in-clone commits (c1f04ea0aa0f8, a70575ae9e812) only ADD
   `ret=1` lines elsewhere (carrier call sites, xdp_tx block); none
   touched `chk_channels`' else branch. So no commit between 2021 and
   now is a better Fixes target.

Amended message-only on `veth-chk-channels-fix` (tree untouched):
`Fixes: 1ec2230fc721 (...)`, new hash 10392e8662786. Diff re-verified
as exactly `+\t\tret=1` (note: an over-strict `grep -c "^+ret=1"`
returned 0 because the line is tab-indented — match `ret=1` with
context instead). User sends v2 themselves with
`--subject-prefix="PATCH net v2"` plus a one-line changelog under
`---` ("v2: correct Fixes tag").

Human confirmation arrived post-v2: Tianyi Gao (author of c017800,
the wrong tag) replied on v1's thread agreeing the tag must be
1ec2230fc721 and noting the bug is present since v5.15 — consistent
with the July 2021 date. Since v2 went out as a fresh thread, the
user keeps the discussion together by replying on Tianyi's message
(In-Reply-To its Message-ID), acknowledging the correction and
pointing at the already-posted v2. Draft kept short: thanks +
corrected tag + one-line cause (shallow-clone boundary artifact in my
archaeology). Final reply (user-trimmed twice): thanks + v2 lore link only; pasted
Fixes block dropped as redundant with the link, shallow-clone
explanation dropped per user taste (kept in this journal instead).
v2 archived at
https://lore.kernel.org/all/20261115214702.50817-1-emmaonana18@gmail.com/ v2 file prepared by agent at
`vm-veth/v2-patch/0001-*.patch` ( changelog inserted under `---`),
validated: checkpatch clean, `git apply --check --reverse` passes.

Lesson (the expensive one in this episode): in a shallow clone,
`git show <boundary-commit>` and `-S`/`-G` results are LIES OF
OMISSION — always check `.git/shallow` membership and confirm the
parent exists (`git log -1 --format=%P`) before concluding "this
commit introduced X". A `+` line with no `-` counterpart proves
nothing when history is truncated. The bot earned its keep here; my
Ep 7 caveat ("shallow boundary, unavailable locally") named the risk
but I shipped the tag anyway instead of resolving it — resolve, don't
caveat, when the claim is checkable another way (here: the 2021 commit
was reachable via `--all` the whole time).

Interview lens: `Fixes:` must point at the commit that introduced the
DEFECT (the ret-less else), not the function name, not the newest
commit that merely displays it. Shallow clones silently corrupt all
origin questions — treat boundary commits as "history unknown", never
as roots.

## Ep 9 — Human review: three more swallows in the same file (2026-11-16)

Tianyi Gao replied on the v2 thread: three more checks have the same
defect (plus `Tested-by: Tianyi Gao`). Verified in-tree, all three
confirmed (lines 476, 485, 493 — each `echo "fail - set operation
successful ?!?"` with no `ret=1`):

- `bad setting: XDP with RX nr less than TX` (:473-476)
- `bad setting: reducing RX nr below peer TX with XDP set` (:483-485)
- `bad setting: increasing peer TX nr above RX with XDP set` (:491-493)

Demonstration (`/tmp/veth_badsetting_harness.sh`, same extract-real-
bytes method): stub `ip`/`ethtool` to always succeed (simulates a
kernel wrongly accepting the invalid op), CPUS=4 to enter both
guarded blocks, stub out `chk_channels` to isolate the three checks,
eval lines 469-495 of the real file:

```text
bad setting: XDP with RX nr less than TX                    fail - set operation successful ?!?
bad setting: reducing RX nr below peer TX with XDP set      fail - set operation successful ?!?
bad setting: increasing peer TX nr above RX with XDP set    fail - set operation successful ?!?
ret=0
```

Three fails, exit 0. Tianyi is right.

Fix shape (APPLIED 2026-11-16 at user direction "fix all 3"): each
site is now `cmd && { echo "fail ..."; ret=1; } || echo " ok "`.
The braced group exits 0 (`ret=1` assignment), so the `||` chain
keeps its meaning. Origin hunt done RIGHT this time (Ep 8 lesson):
local `-G` hits all pointed at boundary commit c017800 (pure-+
artifact, proven: 436 insertions, 0 real deletions), so origins were
resolved via the GitHub file-history page (16 commits, all present
locally) + direct per-commit `git show` scans: ALL THREE sites were
added by 1ec2230fc721 (2021, "add tests for set_channel") — the SAME
commit as chk_channels. Verified non-artifact (real parent
9d3684c2, 182+/1- diff, all 3 fail lines present). So [2/2] carries
the identical `Fixes: 1ec2230fc721`: all four swallows share one
2021 origin, and every later commit only ever ADDED properly-wired
checks. Harness: forced-fail → 3 fails + ret=1; healthy stubs → 3
oks + ret=0; `sh -n` + shellcheck clean.

Working-tree note: the 3 fixes were first edited while on the wrong
branch (`arp-evict-ret-fix`), caught by a ret-count mismatch (13 vs
expected 14), moved via stash→checkout→pop onto
`veth-chk-channels-fix` (count now 14 = 10 + 1 + 3). Uncommitted
socket.c fix rides along untouched (separate future patch, per user).

Vehicle: 2-patch v3 series [1/2]=chk_channels fix (content unchanged
from tested v2) + [2/2]=bad-settings fix (new). Guest validation with
`-smp 4` (covers the CPUS>2-gated third check for the first time):
`VETH_EXIT=0`/SUCCESS, 56 oks (53 + the 3 newly-gated checks, all
passing), faulty pair re-confirmed (1 and 0). Only `fail` lines in
the log: one ACPI MMCONFIG notice plus the two expected corrupted-
expectation lines.

Series built 2026-11-16 on `veth-chk-channels-fix`: e2f34ad17007d
[1/2] (+`Tested-by: Tianyi Gao`, carried: identical diff to tested
v2) and c135e7347d0e4 [2/2] (+`Reported-by: Tianyi Gao`, who spotted
the three). Reply to Tianyi's review drafted at
`vm-veth/reply-tianyi-v3.txt` (thanks + v3 lore link + note); send
order: v3 series first, then the reply with the cover URL pasted in.

SUPERSEDED per user 2026-11-16: v3 goes out threaded UNDER Tianyi's
review (`--in-reply-to` his Message-ID), To: Tianyi Gao + Hangbin Liu
(lists + rest on Cc). The separate thanks-reply is therefore dropped
— the threaded cover plus `Reported-by` already credit him, and a
second mail would double-post. (If the user later wants the
standalone reply anyway, the file still exists.) NO `Reviewed-by` anywhere on veth (Hangbin's mail was a
`+1`, not a tag; his `Reviewed-by` belongs to the arp patch) — never
invent tags. Cover letter with v2→v3 + v1→v2 changelog. Files at
`vm-veth/v3-patch/` (0000/0001/0002); checkpatch clean on both;
reverse-apply verified. Uncommitted socket.c fix rides along in the
working tree, staged by name exclusion (separate future patch per
user). USER sends.

Interview lens: `A && B || C` chains need B to be infallible or C
fires spuriously — `{ echo; ret=1; }` is safe (assignment exits 0),
but any fallible command inside B would need restructuring. Reviewer
found the pattern by reading; the harness turns "same problem" from
assertion into observation.

## Ep 10 — v3 review: style rework + v4 (2026-11-16)

Tianyi reviewed v3 [2/2]: (1) the `&& { ...; } ||` lines run 85
columns, over the 80-col limit; (2) the file's own idiom is
if/else, not brace chains. Both fair — the agent had invented
syntax instead of matching the file (logged as a rookie mistake;
new standing rule in the method doc: match file/subsystem
conventions before inventing any). Reworked all three sites to
if/else (fail branch first, reading naturally for negative tests;
command lines byte-identical). Re-verified: harness forced-fail →
3 fails + ret=1, healthy → 3 oks + ret=0, `sh -n` + shellcheck
clean, direct 80-col audit (tabs→8) clean on every added line.

Same audit pass caught two more overlong lines I had written
elsewhere (both now wrapped): `socket.c`'s `strerror_r` line (91
cols — checkpatch stayed silent on it, another reason to measure,
not trust tools) and two 94-col `raise` lines in the hds patch
plus one 82-col line in the nkbss patch (both amended on their
branches — recorded here since found during this audit).

checkpatch on the v4 [2/2] then flagged `Reported-by:` without a
`Link:` — added Tianyi's review URL (verified live on lore first).
Final v4: `e2f34ad17007d` [1/2] + `32dc588b78b2a` [2/2], cover with
v3→v4 changelog, files at `vm-veth/v4-patch/`, checkpatch 0/0 on
both, reverse-apply verified. USER sends (threaded per their
earlier call — confirm threading choice at send time since v3 went
under Tianyi's review and this supersedes it).

## Submission checklist

1. Read the Ep 6 verdict (three exit codes) from the validation boot.
   DONE (0 / 1 / 0, all as predicted).
2. `git diff` review of the one-line change. DONE (1 file, 1 line).
3. `Fixes:` tag. DONE (c017800af5c71, verified as introducing commit).
4. Commit message. DONE (draft above; user commits with `-s`).
5. `get_maintainer.pl` recipients. DONE (listed above).
6. Lore re-check immediately before sending (Breno rule). USER: repeat
   the veth.sh/chk_channels search right before `send-email`.
7. Hostile self-review before send: re-read the final diff once
   against the request (one line, no strays).
8. USER sends (agent never sends email). Then watch lore for review.

## Environment notes (for the next guest-test campaign)

- Reboots hit ~1–2×/day (13th 19:23, 14th 00:22, 14th ~15:35 observed).
  Everything durable lives in the workspace; `/tmp` is scratch that
  WILL vanish. `make` resumes incrementally — every `continue`
  converges.
- Managed tool sessions survive turns (turn end ≠ session end);
  `setsid` does NOT escape the sandbox reaper — never use it for
  survival here. Only session end and reboot kill managed work.
- Reusable assets after this campaign: `vm-veth/initramfs/` (audited
  27-tool tree + verdict init), `vm-veth/src/` (clean export; lean
  bzImage builds in ~20 min), the verdict-init boot one-liner. Next
  net-selftest guest run starts from here, not from zero.
- Shell is dash: no `PIPESTATUS`; `time (...)` invalid; `cmd | tail`
  in `&&` chains masks failures. Verify with explicit steps.

## Ep 11 — Sashiko-bot review of v2: High (moot) + Medium (REAL) (2026-11-17)

Bot mail `<179486580141.3136.15559598598860423821@kernel.org>`,
In-Reply-To v2, arrived 21:50 UTC 2026-11-16 — AFTER v3 was already
sent (08:41). Two findings; both verified against the real code
(tree = v4 state; line numbers below are v4 unless noted).

### High: "fix is incomplete" — CONFIRMED as already covered

The bot quotes the three inline bad-setting blocks (XDP-with-RX<TX,
reducing RX below peer TX, increasing peer TX above RX) and shows
the veth.c rules they test (`veth_xdp_set` ENOSPC,
`veth_set_channels` EINVAL ×2 — matches the Ep 9 analysis). Its
three quoted blocks are byte-identical in printf-string and command
to the three hunks v3 [2/2] fixed and v4 [2/2] restyled (tree lines
474-481, 488-494, 500-506, now if/else with `ret=1`). Verdict:
already accounted for; the High was moot on arrival since v3
(built at Tianyi's identical request, Ep 9) predates the bot mail.
No code action; the v4 cover's "changes" section plus a reply can
cite it.

### Medium: nproc-vs-possible false failure — CONFIRMED REAL, live in v4

The claim, step by step, each link checked:

1. `readonly CPUS=\`nproc\`` (veth.sh:19). ✓
2. Line 467: `ethtool -L veth$DST tx $((CPUS + 1))`, stderr
   discarded, exit status IGNORED; line 468 expects channels
   UNCHANGED (`$CUR_RX $CUR_TX`). So the test asserts
   "CPUS+1 is an invalid tx count". ✓
3. `veth_get_num_queues()` (drivers/net/veth.c:1990-1998):
   `queues = num_possible_cpus()`, capped at 4096; wired as
   both `.get_num_tx_queues` and `.get_num_rx_queues`. ✓
4. `veth_get_channels()` (veth.c:253-260):
   `max_tx = dev->num_tx_queues`. ✓
5. `veth_set_channels()` (veth.c:1318-1338) has NO upper-bound
   check of its own — the code says so explicitly at line 1327:
   "sanity check. Upper bounds are already enforced by the
   caller". Only zero-check + the two XDP rules. ✓
6. `ethnl_set_channels()` (net/ethtool/channels.c:137-152)
   rejects iff `tx_count > max_tx`. ✓
7. No XDP is attached at line 467 (first attach attempt is line
   475), so the upper bound is the ONLY possible rejection.
   Whenever `nproc < num_possible_cpus()`, tx=CPUS+1 SUCCEEDS,
   `chk_channels` takes the else branch, and v2+ sets ret=1:
   the script FAILS on a correct kernel. Pre-v2 this printed a
   fail line but exited 0. The v2 commit message's "all
   chk_channels() call sites expect the check to pass" does not
   hold for this site on such hosts. Bot is right on every link.

Divergence scenarios (all real): `taskset`/`cpuset` confinement
(nproc follows affinity, possible follows firmware), QEMU
`-smp N,maxcpus=M`, hotplug-slot firmware. Cheapest repro needs
no QEMU: `taskset -c 0 ./veth.sh` on a multi-CPU box (nproc=1,
tx 2 attempted as "invalid", succeeds since max≥2 → fail+ret=1;
all CPUS guards false so line 468 is the ONLY failure — clean).

Blast-radius audit of the OTHER nproc uses in the same test —
all safe, because each asserts VALIDITY under a guard that
implies `possible ≥ value` (possible ⊇ online always):
tx 2 under CPUS>1 (451-454), rx3/tx3 under CPUS>2 (457-461),
rx1/tx2 + rx 2 under CPUS>1 (472-485), SRC tx 3 under CPUS>2
(501, rejected by the XDP peer rule regardless). The second
"setting invalid channels nr" (507, expects 2 2) is XDP-ruled,
not nproc-sensitive. Line 467 is the ONLY site asserting
invalidity of an nproc-derived value: fix surface is one line.

Observed but not pursued: line 486-487's XDP attach exit status
is unchecked; if the attach fails, later bad-setting checks fail
loudly post-v3 (correct direction — broken setup reads as
failure, not pass). Out of scope for this series.

### Recommendation (no code changed yet — user decides)

- The Medium is a genuine pre-existing test-assumption bug that
  the series' honesty EXPOSES (fail line → hard failure on
  confined hosts). A human reviewer can NACK v4 on it.
- Cleanest fix (bot's suggestion, agreed): derive the
  out-of-range tx from the kernel's reported max (parse
  `ethtool -l` "Pre-set maximums" TX, use max+1) instead of
  nproc. `chk_channels` already parses `ethtool -l`, so the
  parsing idiom exists in-file. Alternative (skip when
  nproc<possible via /sys/devices/system/cpu/possible) keeps
  less coverage; not recommended.
- Series shape options: (a) rebuild unsent v4 as 3 patches
  ([1/2],[2/2] unchanged + [3/3] robustness with its own
  Fixes — the line-467 test also comes from 1ec2230fc721, verify
  with `git show` when implementing); after the series every
  reported failure is real. (b) Send v4 as 2 patches, reply to
  the bot, follow up separately — leaves a known false-failure
  window. Recommend (a).
- Reply mechanics the bot demands: reply to each Medium+
  issue (High → "fixed in v3 [2/2], restyled in v4 [2/2]";
  Medium → per the chosen option), and include a `pw-bot: cr`
  line at the end if respinning (one per series). USER sends
  any reply; agent prepares text only on request.
- Interview lens: (a) a test that asserts "X is invalid" must
  derive X from the SAME authority the kernel enforces
  (here: max_tx), never from a correlated-but-distinct source
  (nproc) — correlation (nproc≤possible) holds until affinity
  breaks it. (b) Making failures honest can REGRESS environments
  where the old swallow masked a false positive: audit what the
  newly-propagated failure MEANS on every host shape before
  sending. (c) Bot reviews arriving after a superseding revision
  still get verified link-by-link — this one was 1 moot + 1 real.

## Ep 12 — [3/3]: max-derived invalid tx, guest-proven (2026-11-17)

User: "go fix it" (option (a) from Ep 11: rebuild unsent v4 as 3
patches). No code from the bot was trusted; everything below was
proven in a QEMU guest on the real kernel, then against the real
patch bytes in a mock harness.

### Fix (3+/1-, file idiom)

`chk_channels()` parses current channels as
`` `ethtool -l | grep TX: | tail -n 1 | awk '{print $2}'` `` — last
match = "Current hardware settings". The fix is the symmetric
first match = "Pre-set maximums", top-level UPPER name per file
convention, same backslash-tab continuation style:

```sh
MAX_TX=`ip netns exec $NS_DST ethtool -l veth$DST |\
	grep TX: | head -n 1 | awk '{print $2}'`
ip netns exec $NS_DST ethtool -L veth$DST tx $((MAX_TX + 1)) 2>/dev/null
chk_channels "setting invalid channels nr" $DST $CUR_RX $CUR_TX
```

`Fixes: 1ec2230fc721` — verified by direct `git show`: that commit
added `CPUS=\`nproc\``, the `tx $((CPUS + 1))` line, and BOTH
"setting invalid channels nr" checks. All three series patches
share one origin. No `Reported-by` for the bot (no established
tag convention for Sashiko; the cover credits it in prose).

### Guest proof (one boot, failing-first + fix)

Sandbox blocks all netlink (`ip` itself fails), so host veth was
impossible; the guest campaign reuses the Ep 3-6 assets
(`vm-veth/src/.../bzImage`, audited initramfs tree). New files:
`vm-veth/init.veth33` (mounts + smoke + runs payload + sysrq
poweroff), `vm-veth/veth33-proof.sh` (netns topology mirroring the
suite: veth peer in ns, real `ethtool -l` capture, OLD logic under
`taskset -c 0`, reset, NEW logic). Host `taskset` (libc-only)
staged into a SCRATCH COPY (`/tmp/veth33root`, tree untouched),
packed to `vm-veth/rootfs-veth33.cpio.gz`. Boot: `-smp 4`
(nproc=4, possible=0-3; taskset → nproc=1 < possible=4).

Boot 1 failed instructively: `write_file` creates 0644, and cpio
preserves modes, so `/init` was not executable → "No working init
found" panic × 72 reboot loop (`panic=1`, no `-no-reboot`).
Evidence kept at `vm-veth/guest33.log`. Lessons, now recipe:
`chmod +x` every fresh file before packing, and ALWAYS `-no-reboot`
so a panic exits QEMU instead of looping. Boot 2
(`vm-veth/guest33b.log`, `QEMU_RC=0`) is the proof:

Real `ethtool -l` bytes (veth, smp4 guest) — max section FIRST,
numeric TX max = 4 = num_possible_cpus, exactly as designed for:

```text
Channel parameters for v1:
Pre-set maximums:
RX:             4
TX:             4
Other:          n/a
Combined:       n/a
Current hardware settings:
RX:             1
TX:             1
Other:          n/a
Combined:       n/a
```

- OLD logic, confined (nproc=1): `ethtool -L tx 2` → RC=0
  (SUCCEEDS), cur 1/2 vs expected 1/1 → `OLD_VERDICT=
  FALSE-FAILURE`. Medium reproduced on a correct kernel.
- NEW logic: `MAX_TX=4` (via `head -n 1`), `ethtool -L tx 5` →
  RC=1 (REJECTED), cur stays 1/1 → `NEW_VERDICT=PASS`.

### Mock proof (real patch bytes)

`/tmp/veth33_harness.sh` (Ep-0 method): stubs `ip`, feeds the
CAPTURED guest bytes, kernel stub accepts tx≤4 / rejects above,
evals the REAL edited lines 467-470 + REAL `chk_channels`
extracted by line number. First run caught a HARNESS bug
(scenario C set CUR_RX=3 but the stub only swapped the TX line —
`fail rx:3:1 tx:3:3` with TX itself correct); fixed the stub to
track both, re-ran: A (old, confined) → fail+ret=1; B (new,
confined) → MAX_TX=4, ok+ret=0; C (new, normal 3/3 state) →
ok+ret=0.

`bash -n` + `sh -n` + `shellcheck -S error` clean; touched lines
all ≤80 cols.

### Series rebuild + gates

Committed on `veth-chk-channels-fix` with `-s` as `c5e34aded255b`
(first cut `63092c50135ff`, then message amended per user's concise
rewrite: same content, rewrapped to ≤75 cols — the user's draft had
one 76-col line — plus "call" noun and no backticks; code untouched).
socket.c still rides uncommitted, staged by name. `vm-veth/
v4-patch/` regenerated as 0/3 (old 2-patch files deleted): new
cover (blurb + [3/3] paragraph crediting Sashiko + v3→v4
changelog), checkpatch `--strict` 0/0/0 on all three, each patch
reverse-applies. USER sends; v4 threaded under Tianyi's LATEST
review (the v3 [2/2] style one — user correction, supersedes the
earlier plan to thread under his v2 review):

```sh
git send-email \
  --in-reply-to='CAG4wq-d_30-B4wQZu48ZQXAORM4QxRqPfmYsmoHS0hiYp1EtTA@mail.gmail.com' \
  --to=tianyi@cloudflare.com \
  --to=hangbin.liu@linux.dev \
  --cc=kuba@kernel.org \
  --cc=netdev@vger.kernel.org \
  --cc=linux-kselftest@vger.kernel.org \
  --cc=linux-kernel@vger.kernel.org \
  --cc=bpf@vger.kernel.org \
  --cc=davem@davemloft.net \
  --cc=edumazet@kernel.org \
  --cc=pabeni@redhat.com \
  --cc=horms@kernel.org \
  --cc=shuah@kernel.org \
  --cc=ast@kernel.org \
  --cc=daniel@iogearbox.net \
  --cc=hawk@kernel.org \
  --cc=john.fastabend@gmail.com \
  --cc=sdf@fomichev.me \
  --cc=skhan@linuxfoundation.org \
  --cc="Omokefe Emmanuel Onanaroghene <emmaonana18@gmail.com>" \
  vm-veth/v4-patch/*.patch
```

Still owed at send time: (1) lore re-check (Breno rule);
(2) a REPLY to the sashiko Medium message (High → fixed in
v3[2/2]/v4[2/2]; Medium → fixed by v4[3/3]) with a `pw-bot: cr`
line — draft on user request, user sends.

Durable-test note: the kselftest script IS the repo's maintained
test — there is no second test file to add. The durable
collateral is the fixed check itself plus the guest payload
(`init.veth33`, `veth33-proof.sh`), image, and logs
(`guest33.log` failure, `guest33b.log` proof) in `vm-veth/`,
re-runnable for any future respin.

Interview lens: (a) symmetric parsing (`head` vs `tail` on the
same sectioned output) is only valid after PROVING section order
from real bytes — assumed order is a bug. (b) Repro confinement
(`taskset`) beats exotic hardware: nproc<possible is one command
away. (c) cpio preserves file modes — fresh files are 0644 until
chmodded; a non-executable /init panics the guest. (d) Always
`-no-reboot` on proof runs: a panic should exit QEMU, not loop
72 times. (e) When a harness fails, attribute first (stub bug vs
patch bug) — scenario C's RX mismatch was the stub's, proved by
TX being correct in the same line.

## Ep 13 — v4 reply prep: Tianyi style review + Sashiko (2026-11-17)

Two replies drafted (files, user sends): `vm-veth/reply-tianyi-
v4.txt` answers the v3 [2/2] style review (85 cols + `&&`-chain
idiom → both fixed in v4 [2/2]; notes the new [3/3] and why),
`vm-veth/reply-sashiko-v4.txt` answers both bot issues (High →
legitimate, fixed in v3 [2/2], restyled in v4 [2/2]; Medium →
trimmed per user to a bare acknowledgment + [3/3] pointer, no
verification narrative — the proof stays in Ep 11/12) and ends
with the required `pw-bot: cr` line. Both use
interleaved quoting with a Subject header + blank line per the
lore reply instructions. Sashiko-credit decision: prose only
(cover + both replies), NO formal tag on [3/3] — the bot requests
none and no Sashiko tag convention exists to copy; amend on user
word only. Send order: v4 series first, then the two replies
(paste the v4 cover URL into each if desired). Commands (Tianyi
reply keeps both To's per user, unlike lore's To+Cc suggestion):

```sh
git send-email \
  --in-reply-to='CAG4wq-d_30-B4wQZu48ZQXAORM4QxRqPfmYsmoHS0hiYp1EtTA@mail.gmail.com' \
  --to=tianyi@cloudflare.com \
  --to=hangbin.liu@linux.dev \
  --cc=ast@kernel.org --cc=bpf@vger.kernel.org \
  --cc=daniel@iogearbox.net --cc=davem@davemloft.net \
  --cc=edumazet@kernel.org --cc=emmaonana18@gmail.com \
  --cc=hawk@kernel.org \
  --cc=horms@kernel.org --cc=john.fastabend@gmail.com \
  --cc=kuba@kernel.org --cc=linux-kernel@vger.kernel.org \
  --cc=linux-kselftest@vger.kernel.org --cc=netdev@vger.kernel.org \
  --cc=pabeni@redhat.com --cc=sdf@fomichev.me \
  --cc=shuah@kernel.org --cc=skhan@linuxfoundation.org \
  vm-veth/reply-tianyi-v4.txt
git send-email \
  --in-reply-to='179486580141.3136.15559598598860423821@kernel.org' \
  --to=netdev-bot+sashiko@kernel.org \
  --cc=kuba@kernel.org --cc=tianyi@cloudflare.com \
  --cc=netdev@vger.kernel.org --cc=linux-kselftest@vger.kernel.org \
  --cc=linux-kernel@vger.kernel.org --cc=bpf@vger.kernel.org \
  --cc=davem@davemloft.net --cc=edumazet@kernel.org \
  --cc=pabeni@redhat.com --cc=horms@kernel.org \
  --cc=shuah@kernel.org --cc=ast@kernel.org \
  --cc=daniel@iogearbox.net --cc=hawk@kernel.org \
  --cc=john.fastabend@gmail.com --cc=sdf@fomichev.me \
  --cc=skhan@linuxfoundation.org --cc=emmaonana18@gmail.com \
  vm-veth/reply-sashiko-v4.txt
```

Update: user redirected v4 itself under Tianyi's v3 [2/2] review,
so the standalone Tianyi reply now double-posts (same logic as the
dropped v3 thanks-reply, Ep 9) — recommended dropped, file kept on
disk in case. Sashiko reply unaffected (different message, bot
explicitly requires it).

## Ep 14 — Tianyi's v4-send review: prefix loss (my bug) + reorder + fresh thread (2026-11-19)

Tianyi reviewed the v4 posting itself
(`<20261119012940.32838-1-tianyi@cloudflare.com>`): (1) `[3/3]`
went out as bare `[PATCH]`, splitting patchwork series 1215530;
(2) the invalid-tx fix must lead so no intermediate commit can
false-fail; (3) a respin starts a new thread with links to prior
postings (maintainer-netdev rule). All three correct.

Point 1 is an agent packaging bug, owned plainly: after the Ep 12
message amend I regenerated ONLY `0003` via `format-patch -1`
without `--subject-prefix`, silently replacing a correctly
prefixed file with a bare-`[PATCH]` one — and handed it off
without re-grepping Subjects. New packaging rule: regenerate the
WHOLE series in one `format-patch` run, then `grep ^Subject:` all
files before every handoff. No verification step existed that
could have caught it (checkpatch doesn't check prefixes), which
is why the grep is now mandatory.

v5 built on a NEW branch `veth-chk-channels-fix-v5` (v4-sent
commits preserved untouched on `veth-chk-channels-fix`):
cherry-pick in fix-first order onto
`b3dfbde62cf19`, no conflicts. New stack `f5a6ad01da556`
([1/3] invalid-tx) + `610c43c1c1818` ([2/3] chk_channels,
Tested-by intact, hunk identical) + `1c9f056f4dff2` ([3/3]
bad-settings, Reported-by intact). Proof of content preservation:
total `git diff` base..tip is byte-identical (`cmp`) between v4
and v5 tips; each intermediate commit passes `bash -n`. Ordering
semantics: after new [1/3] the invalid value is already max+1
while propagation is still off, so no commit in the series can
report a false failure on a correct kernel.

`vm-veth/v5-patch/` generated in ONE run with
`--subject-prefix="PATCH net v5"`; all four Subjects grepped
correct. Cover: same blurb ([3/3]→[1/3] wording), v4→v5
changelog answering all three points, previous-posting lore links
(v2 `20261115214702.50817-1`, v3 `20261116084107.6675-1`, v4
`20261119003003.40482-1` — v2/v4 IDs confirmed from mail headers,
v3 cover ID inferred by send-email numbering from confirmed -3).
checkpatch `--strict` 0/0/0 ×3, all reverse-apply. USER sends as a
FRESH thread (no `--in-reply-to`), then the short reply
(`vm-veth/reply-tianyi-v5.txt`, own all three + thanks). Both keep
two To's; Tianyi's two new Cc addresses
(`kernel-team@cloudflare.com`, `tianyi.gao@linux.dev`) mirrored
into v5's Cc set. Commands:

```sh
git send-email \
  --to=tianyi@cloudflare.com \
  --to=hangbin.liu@linux.dev \
  --cc=kuba@kernel.org \
  --cc=netdev@vger.kernel.org \
  --cc=linux-kselftest@vger.kernel.org \
  --cc=linux-kernel@vger.kernel.org \
  --cc=bpf@vger.kernel.org \
  --cc=davem@davemloft.net \
  --cc=edumazet@kernel.org \
  --cc=pabeni@redhat.com \
  --cc=horms@kernel.org \
  --cc=shuah@kernel.org \
  --cc=ast@kernel.org \
  --cc=daniel@iogearbox.net \
  --cc=hawk@kernel.org \
  --cc=john.fastabend@gmail.com \
  --cc=sdf@fomichev.me \
  --cc=skhan@linuxfoundation.org \
  --cc=kernel-team@cloudflare.com \
  --cc=tianyi.gao@linux.dev \
  --cc="Omokefe Emmanuel Onanaroghene <emmaonana18@gmail.com>" \
  vm-veth/v5-patch/*.patch
git send-email \
  --in-reply-to='20261119012940.32838-1-tianyi@cloudflare.com' \
  --to=tianyi@cloudflare.com \
  --to=hangbin.liu@linux.dev \
  --cc=ast@kernel.org --cc=bpf@vger.kernel.org \
  --cc=daniel@iogearbox.net --cc=davem@davemloft.net \
  --cc=edumazet@kernel.org --cc=emmaonana18@gmail.com \
  --cc=hawk@kernel.org --cc=horms@kernel.org \
  --cc=john.fastabend@gmail.com \
  --cc=kernel-team@cloudflare.com --cc=kuba@kernel.org \
  --cc=linux-kernel@vger.kernel.org \
  --cc=linux-kselftest@vger.kernel.org --cc=netdev@vger.kernel.org \
  --cc=pabeni@redhat.com --cc=sdf@fomichev.me \
  --cc=shuah@kernel.org --cc=skhan@linuxfoundation.org \
  --cc=tianyi.gao@linux.dev \
  vm-veth/reply-tianyi-v5.txt
```

Open: the thread overview shows a NEW sashiko review of v3 [1/2]
dated Nov 19 00:40, not yet pasted here — likely re-flagging the
Medium against v3 (moot under v5's fix-first order), but confirm
from the actual mail if the user forwards it.

Interview lens: (a) a series must be correct at EVERY prefix, not
just the tip — order robustness fixes before the behavior change
that exposes them (same principle as bisectability). (b) Tooling
flags don't transfer across invocations: a regen that omits the
flag that shaped the original silently unformats the output —
regenerate atomically and re-verify the property (Subject grep).
(c) A respin is a new thread with links back; threading versions
under reviews breaks patchwork series tracking.

## Ep 16 — v5 posted; reply to Tianyi's send review (2026-11-21)

v5 went out (user-sent): v5 cover at
https://lore.kernel.org/all/20261121182217.4609-1-emmaonana18@gmail.com/
Reply to Tianyi's three send-review points rewritten post-send
(`vm-veth/reply-tianyi-v5.txt`, previous pre-send draft superseded):
thanks + v5 link + one-line summary (fix-first, prefix intact, new
thread, net-next retarget). USER sends; two To's kept.

## Ep 17 — v6 squash: Hangbin asks, Tianyi blesses + Reviewed-by (2026-11-23/24)

Hangbin on v5 [3/3] (`<20261123052207.GG10218@Liu-laptop>`):
"same issue in the same test, why bother with two patches?"
Tianyi same thread (`<20261123140946.13992-2-tianyi@cloudflare.com>`):
"if you squash, feel free to keep my tag" + a real `Reviewed-by:`.
Decision: squash (the v3 split was historical accident — our find
vs his report — not logic). New branch `veth-chk-channels-fix-v6`
(sent v5 preserved): cherry-pick [1/3], then `cherry-pick -n` both
propagation commits and commit once. New stack `94135a91310dd`
([1/2] invalid-tx, unchanged) + `ea8da840ad7dc` ([2/2] combined,
both bodies verbatim + Reported/Link/Tested/Reviewed-by). Total
diff byte-identical to v5 tip (`cmp`). Tag note: Tested-by survives
the squash on the giver's explicit waiver (resolves the
identical-diff rule); Reviewed-by taken from his mail verbatim.
`vm-veth/v6-patch/` in one run (`[PATCH net-next v6 0-2/2]`),
moo-format cover (v6 entry + v5 link + full history), checkpatch
0/0/0 ×2, both reverse-apply. Replies drafted
(`reply-hangbin-v6.txt`, `reply-tianyi-v6.txt`, two To's each).
USER sends v6 fresh thread first, then both replies. 24h rule
already satisfied (v5 posted Nov 21).

## Ep 18 — Tianyi reviews+tests [1/2]: tags added (2026-11-24)

Tianyi on v5 [1/3] (`<20261123140928.13688-2-tianyi@cloudflare.com>`):
ran veth.sh on arm64/2-CPU under `taskset -c 0` — old code prints
`fail rx:1:1 tx:1:2`, patched passes — plus `Reviewed-by` and
`Tested-by` (an independent repro of Ep 12's Medium proof on
another arch). Added both to v6 [1/2] (temp-branch rebuild:
`6751e3b0e2f1f` + cherry-picked `39c8d587a58bd`; first attempt
died on a multi-`-e` sed insert, retried with `\n` in one
expression). 0001 regenerated with explicit prefix, tags grepped
in-file, checkpatch 0/0/0, reverse-applies, tree still
byte-identical to v5 tip. User's aside on [2/2]'s `Reported-by`:
strictly Tianyi reported 3 of the 4 combined checks (chk_channels
was ours) — kept as-is, since the `Link:` trailer scopes the
report precisely and reporters aren't expected to have found
every hunk of a squashed patch.

## Ep 19 — v6 sent with broken [1/2] subject; v7 recovery (2026-11-24)

v6 went out with `0001` subject `[PATCH net-next v6]`, missing
`1/2`. Root cause, owned: after the tag rebuild I regenerated
ONLY `0001` via `format-patch -1` — and single-patch
format-patch omits `x/y` numbering even with `--start-number`.
Same regen trap as v4's prefix loss (Ep 14), second occurrence:
the rule as written ("regen whole series + grep Subjects") was
correct but I violated it and then misread my own grep output
(checked tags, not numbering). Hardened rule: series members are
ONLY ever produced by a whole-series `format-patch -N` run —
single-file regen is banned outright, no exceptions — and the
Subject grep must explicitly confirm `0/N`, `1/N`... on every
file before handoff.
Recovery: `vm-veth/v7-patch/` rebuilt in one `-2` run (subjects
`0/2`, `1/2`, `2/2` all confirmed), tags intact, checkpatch
0/0/0, reverse-applies; cover = v6 blurb verbatim + `v7:` entry
(prompt repost to repair threading, no content change). Patchwork
will have split v6's [1/2] into its own series (same as v4's
orphan [3/3]); v7 supersedes. One item owed by the user: the v6
cover lore URL for the `v6:` changelog line (placeholder in the
cover until pasted).

Follow-up: user (rightly) no longer trusts hand verification, so
packaging verification is now a script, not a promise:
`send-check.sh <dir>...` gates subjects (prefix + x/y per file),
placeholders, checkpatch errors, and an apply-either-direction
corruption tripwire. Proven both directions: green on v7 + skcz
v2, red on reconstructed v6-style numbering loss AND the actual
corrupt skcz v1 file. Run it on every send handoff, including
re-runs after any user-side file touch.

## Ep 20 — Willem: rebase onto net-next, retain tags; v8 (2026-12-01)

Willem on v7 (`<willemb.18c9c8b6e72e4@google.com>`, Nov 29):
series no longer applies (recent veth.sh changes upstream);
rebase + resend keeping Reviewed/Tested-by, plus `pw-bot: cr`.
Local `net-next/main` (Nov 29) already had the two conflicting
commits — both Tianyi's NAPI-queue tests (`5335fdbafea26`,
`59bbe682d4b15`), which insert helpers above `chk_channels()`
and a test block mid-file. Both set `ret=1` correctly (checked);
no new swallows, no scope creep. New branch
`veth-chk-channels-fix-v8` from `net-next/main`, cherry-picks
applied clean (offsets absorbed, zero conflicts): `cf88e3139b842`
+ `46c7bf52cae84`. Content proven identical to v6 tip (diff of
diffs modulo `@@`/`index` lines — first attempt tripped on dash
having no process substitution, redone with temp files).
`bash -n`, `sh -n`, shellcheck, 80-col all clean; prior guest +
harness proofs transfer byte-for-byte. `vm-veth/v8-patch/`
(`[PATCH net-next v8 0-2/2]`), moo cover + v7 link, send-check.sh
ALL GREEN. Reply drafted (`reply-willem-v8.txt`, two To's).
USER sends v8 fresh thread first, then the reply. Still unseen:
Hangbin's Nov 25 reply on the v7 cover — paste if it needs action.

Pre-send audit (passed, 2026-12-01): series diff = exactly the 5
intended hunks; per-commit split correct ([1/2] 3+/1-, [2/2]
20+/7-); all tags explicit with exact addresses, zero Fixes;
file diffs byte-match their commits; subjects 0/2+1/2+2/2;
cover holds 7 lore links; no stray lines, no >80-col adds,
sh/bash -n + shellcheck clean, checkpatch 0/0/0, send-check.sh
green. (One harness stumble mid-audit: compared indented `git
show` message against file diff — redone apples-to-apples.)

## Ep 21 — Hangbin Reviewed-by for the series, added to v8 (2026-12-01)

Hangbin on the v7 cover (`<20261125004133.GA19338@Liu-laptop>`,
Nov 25): series-wide `Reviewed-by: Hangbin Liu
<liuhangbin@kylinos.cn>` (exact address as given — note it differs
from his From). Added to both v8 commits via temp-branch rebuild
(new tips `5d3949ec01720` + `6c1fdd501560b`); series regenerated
in one `-2` run (cover preserved + changelog bullet added);
send-check.sh ALL GREEN. Message-only change — tree untouched.

## Ep 15 — Jakub: toss + retarget everything to net-next, no Fixes (2026-11-19)

Jakub replied on the v4 thread
(`<20261119131214.0b38c1ae@kernel.org>`, Nov 19 21:12 UTC):
endorse Tianyi's points 1-3, plus (4) target ALL selftest fixes
at net-next, remove Fixes tags ("none of this is worth applying
to the current release"); tossing all submissions from patchwork;
24h wait before reposting anything (→ earliest Nov 20 21:12 UTC).

Rework DONE same day, still v5 (user: no version bump — v5 was
never sent, so the corrected posting keeps the number):
`filter-branch --msg-filter 'sed "/^Fixes: /d"'` dropped the tag
from all three v5-branch commits (new tips `e5963040d1e11` /
`65c298e67a686` / `1e6c1152adbde`; tree byte-identical to the v4
tip via `cmp`; socket.c stashed for the rewrite, popped after).
Series regenerated in ONE run with `--subject-prefix="PATCH
net-next v5"`, all four Subjects grepped, cover changelog extended
(retarget line first) with lore links kept; v1 link
(`20261115212117.48496-1`, user-supplied, timestamp-consistent
with v2) added after. Tested-by /
Reported-by intact; checkpatch 0/0/0 ×3; all reverse-apply.
Same retarget still owed for every other pending selftest patch
(socket, skcz, rp-timeout, hds, netpoll, nkbss, xdp, stats).
Resend-rule compliance (maintainer-netdev, read from tree):
fresh thread, changelog links previous postings, all feedback
addressed (Tianyi 1-3 + Jakub 4), 24h wait is the user's send
gate (earliest Nov 20 21:12 UTC).

Note: his "toss" does not touch the already-applied arp commit
(see arp journal Ep 5) — patchwork state vs git history.

Why Fixes must go (rationale, for defense): the tag is factually
accurate (our archaeology stands) but operationally means "stable
team / AUTOSEL, consider backporting this." A selftest-only change
fixes no user-visible behavior on any released kernel, so every
Fixes-tagged selftest patch is pure stable-tree churn (review +
CI + release overhead on every stable branch, zero user benefit).
Hence: net-next only (never urgent → never `net`), no Fixes
(stable will never want it). The origin archaeology stays in the
journals — still correct, still useful for review defense.
