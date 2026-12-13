# Bug journal: WARNING in stack_depot_save_flags (2)

- Syzbot: `https://syzkaller.appspot.com/bug?extid=1827030ed7bc886dd0a5`
- Report thread: lore `6a0ca269.a70a0220.1a69d3.0014.GAE@google.com`
- Class: `WARN_ONCE("Stack depot reached limit capacity")`,
  `lib/stackdepot.c:302` (on our tree; `:212` in the 7.3 report — same site,
  line drift).
- Tree HEAD for this work: `b3dfbde62cf19` (7.4-rc2, branch
  `bug-212991-calc-sq-size`), clean tree.
- Status at pick time: C repro (2026/05/19), last crash 2d prior, 0 human
  replies, no patches. prio:low.

## Ep 1 — Setup survey (2026-11-10)

Existing assets in tree / `~/kernel-work`:

| Asset | Use |
|---|---|
| `launch-qemu.sh` | QEMU boot: `-kernel bzImage`, initrd or disk mode, GDB `:1234` |
| `../rootfs.cpio.gz` + `../rootfs/` | 3.3 MB busybox rootfs; `init` auto-runs `/repro`, greps dmesg, `poweroff -f` |
| `../syzkaller-image/trixie.img` | Debian disk image w/ ssh (disk mode) |
| `disk-8d3ae592.raw` | syzbot disk image, 1 GB |
| `.config.syzkaller` | prior KASAN config (KASAN=y, STACKDEPOT=y, FTRACE=y) |
| `~/kernel-work/syzkaller/bin` | `syz-prog2c` etc., but **no `syz-execprog`** → C repros only |
| toolchain | `gcc`, `clang-18`, `qemu-system-x86_64`, `cpio`; **no `/dev/kvm`** in this sandbox → TCG |

Gap found: `.config.syzkaller` has `# CONFIG_BPF_SYSCALL is not set` and
`# CONFIG_BPF_JIT is not set` — this reproducer needs both, plus
`FUNCTION_TRACER` for the tracing thread.

## Ep 2 — Reproducer retrieval + anatomy

C repro link form: `/text?tag=ReproC&x=<hash>`; this bug's:
`/text?tag=ReproC&x=137fa949580000`. Saved verbatim (145 lines) to
`repro-stackdepot.c` — deliberately NOT overwriting the existing `repro.c`
from prior work. Verified: `gcc -fsyntax-only` clean, static binary builds
(791 KB).

What the 145 lines do:

1. Raise `RLIMIT_MEMLOCK`/`RLIMIT_NOFILE` (many BPF progs pinned + open).
2. Loop 2500×: build a `BPF_PROG_TYPE_SCHED_CLS` program with 800
   `bpf_clone_redirect(lo)` calls, with 0–1 random NOPs before each call so
   every call site JIT-compiles to a **unique RIP**.
3. `BPF_PROG_LOAD` each program; keep FDs open (close-oldest on pressure).
4. `BPF_PROG_TEST_RUN` each once with 64 B input → each of the 800 redirects
   allocates an skb → KASAN saves the stack **including the unique JIT
   return address** → ~2M unique depot entries targeted.

Key observation (shapes the whole verdict): the reproducer is engineered
to flood *unique stacks*, not to demonstrate a leak. Syzbot's own `repro-c`
AI job produced it. So the make-or-break question became **leak vs
saturation-by-design** — answered in Ep 5 by code, confirmed by run in Ep 6.

## Ep 3 — Kernel config + build

```bash
cp .config.syzkaller .config
./scripts/config -e BPF_SYSCALL -e BPF_JIT -e FUNCTION_TRACER -e FUNCTION_GRAPH_TRACER
make olddefconfig
grep -E 'CONFIG_(BPF_SYSCALL|BPF_JIT|FUNCTION_TRACER|FUNCTION_GRAPH_TRACER|KASAN|STACKDEPOT)=y' .config
make -j6 bzImage > /tmp/build-stackdepot.log 2>&1
```

Result: all six `=y` confirmed, `BUILD_EXIT=0`. Wall time ≈ 2.5 h on 6
vcpus with KASAN inline in this sandbox (slow — plan future builds
accordingly; consider `ccache` or fewer debug options for iteration builds
vs one full KASAN build for final verification).

## Ep 4 — VM harness

Sandbox constraint: writes outside the workspace root are denied, so the
`~/kernel-work/rootfs` flow was cloned **into** the tree rather than
modified in place:

```bash
mkdir -p vm-stackdepot && cp -a ~/kernel-work/rootfs/. vm-stackdepot/rootfs/
cp /tmp/repro-stackdepot vm-stackdepot/rootfs/repro
# vm-stackdepot/init.stackdepot -> rootfs/init (watches dmesg for
# "Stack depot reached limit capacity", 40x30s budget, prints
# REPRODUCED/NOT, dumps trailing WARNING/BUG lines, poweroff -f)
cp vm-stackdepot/init.stackdepot vm-stackdepot/rootfs/init && chmod +x vm-stackdepot/rootfs/init
(cd vm-stackdepot/rootfs && find . -print0 | cpio --quiet -o -H newc --null | gzip -9 > ../rootfs-stackdepot.cpio.gz)
```

Boot command (mirrors `launch-qemu.sh` initrd mode; GDB server omitted for
an unattended run; `panic_on_warn=0` so the WARNING prints instead of
panicking):

```bash
timeout 1500 qemu-system-x86_64 -m 4G -smp 2 \
  -kernel arch/x86/boot/bzImage \
  -initrd vm-stackdepot/rootfs-stackdepot.cpio.gz \
  -nographic -serial mon:stdio -cpu max \
  -append "console=ttyS0 nokaslr earlyprintk=serial,ttyS0,115200 panic=1 panic_on_warn=0 quiet" \
  > /tmp/qemu-stackdepot.log 2>&1
```

Design notes: `-m 4G` (not the script's 2G) — 2500 JITed progs + KASAN
quarantine + up to ~128 MB of depot pools must not OOM and muddy the
signal. `timeout 1500` outer guard vs the init's own 20-min budget so a wedged
guest can never hang the session. Guest `poweroff -f` exits QEMU → the
command terminates on its own.

## Ep 5 — Mechanism analysis (code; verdict: saturation by design)

Chain, each link cited:

1. `kasan_save_track()` calls `kasan_save_stack(flags,
   STACK_DEPOT_FLAG_CAN_ALLOC)` — **without** `STACK_DEPOT_FLAG_GET`
   (`mm/kasan/common.c:78`). Only the HW-tags path uses GET (`mm/kasan/tags.c:107`).
2. Non-GET entries are permanent: `refcount_set(&stack->count,
   REFCOUNT_SATURATED)`, never touch the freelist (`lib/stackdepot.c:479`).
   The freelist/RCU recycling (`depot_pop_free`, `:396`) only serves GET users.
3. Capacity is bounded: `stack_max_pools ≤ 8192` (`:42`),
   `DEPOT_POOL_SIZE` = 4 pages (`include/linux/stackdepot.h:36`).
4. At the bound, `depot_init_pool()` returns false → save fails cleanly
   (callers handle NULL/0) after one `WARN_ONCE("Stack depot reached limit
   capacity")` (`lib/stackdepot.c:298-303`).

Conclusion: ~2M unique **persistent** stacks exhaust a bounded depot by
construction. No leak exists at the KASAN/depot layer; the WARN is the
designed backstop firing under deliberate privileged exhaustion
(`BPF_PROG_LOAD` requires privilege). The QEMU run (Ep 6) confirms the WARN
fires on our tree; it cannot change this verdict, only the harness.

Patch options, ranked:

1. **WARN hygiene** (small): downgrade/remove the `WARN_ONCE` with a
   "reachable by design under unique-stack flood; callers already handle
   failure" justification. Honest ceiling: weak-to-medium; a maintainer may
   reasonably reject it as hiding signal.
2. **Refcounted depot for generic KASAN** (large, REJECTED for this window):
   pass `GET` + `put` on free so freed objects release depot memory. Real
   value on long-lived debug systems, but core-mm blast radius (atomics on
   every alloc/free, RCU lifetime rules) and certain long review. Wrong risk
   profile for 21 days; revisit post-internship.

Defense notes (for review / interview): argue from the flags — GET-ness is
the entire question, and it is answered at one call site. Anticipate
"just raise the limit": limits are addressable-handle-constrained
(`DEPOT_POOL_INDEX_BITS`), not arbitrary. Anticipate "is exhaustion
harmful?": post-exhaustion saves fail closed (handle 0), KASAN loses stack
detail but stays correct — the WARN is informational, which is exactly why
downgrading it is defensible and also why the patch is small.

## Tradeoffs (consolidated)

- **TCG vs KVM**: sandbox has no KVM; TCG is ~10× slower but faithful for
  logic bugs. Cost paid in wall time (longer runs), not correctness.
- **initrd vs disk image**: initrd (1.6 MB, in-workspace, auto-run +
  auto-poweroff) beats disk+ssh for unattended repro loops; disk mode kept
  for interactive debugging later.
- **Static binary**: zero guest dependency risk; 791 KB is noise in a
  1.6 MB image.
- **Full-KASAN build cost**: 2.5 h wall. Lesson: start builds before analysis
  is finished; keep a `ccache` note for iteration speed.
- **Pick fit vs solidity**: this bug is net-triggered but depot-rooted and
  caps at a hygiene patch — taken deliberately as the *deterministic*
  anchor while the RDMA stretch (`__rxe_cleanup`, real defect shape,
  hand-written repro) carries the upside. See `syzbot_triage_2026-11-10.md`.

## Commands appendix (recreate everything)

```bash
# config + build
cp .config.syzkaller .config
./scripts/config -e BPF_SYSCALL -e BPF_JIT -e FUNCTION_TRACER -e FUNCTION_GRAPH_TRACER
make olddefconfig && make -j6 bzImage > /tmp/build-stackdepot.log 2>&1
# reproducer (saved copy: repro-stackdepot.c)
gcc -O2 -static -o /tmp/repro-stackdepot repro-stackdepot.c
# harness (staged copy: vm-stackdepot/)
cp vm-stackdepot/init.stackdepot vm-stackdepot/rootfs/init
(cd vm-stackdepot/rootfs && find . -print0 | cpio -o -H newc --null | gzip -9 > ../rootfs-stackdepot.cpio.gz)
# run (see Ep 4 for full QEMU line); verdict:
grep -E 'RESULT|Stack depot reached limit' /tmp/qemu-stackdepot.log
```

## Interview lens

- **Stack depot design**: deduped stack storage; integer handles; two entry
  classes (persistent vs refcounted+RCU-recycled) and why the default is
  persistent (lock-free readers, no atomics on hot path).
- **KASAN modes**: generic (persistent depot, quarantine) vs sw/hw-tags
  (ring + GET/put). Know which file implements each (`generic.c`,
  `tags.c`, `common.c`).
- **BPF_PROG_TEST_RUN**: runs a loaded prog in-kernel with supplied input —
  why fuzzers love it (no device/namespace setup needed to reach deep paths
  like `clone_redirect` → skb alloc).
- **Reading a WARNING splat**: RIP line → `Call Trace` bottom-up = entry
  point (`bpf_test_run`) to trigger (`stack_depot_save_flags`); `Tainted`,
  `CPU/PID/Comm` tell you the context (here: process, not irq — sleepable).
- **QEMU anatomy**: `-kernel` + `-initrd` vs disk; `console=ttyS0` +
  `-nographic` for serial capture; `nokaslr` for stable addresses;
  `poweroff -f` as a synchronization primitive for unattended runs.

## Ep 6 — QEMU verification, attempt 1: harness proven, TCG too slow

Result: `QEMU_EXIT=124` — the outer `timeout 1500` fired; the guest never
powered off. Serial log (`/tmp/qemu-stackdepot.log`, 88 lines):

- Boot clean (SeaBIOS → 7.4-rc2-KASAN → init → repro running). The two ACPI
  `_PRT` errors are standard QEMU noise, unrelated.
- Repro pace: 100 iters ≈ 600 s, 200 iters ≈ 1110 s → **≈5.5 s/iter under
  TCG** → 2500 iters ≈ 3.8 h. No WARNING at 200/2500 (expected — the depot
  fills near the end), no OOM, no guest errors.
- The init's own 20-min budget would also have expired early (it would have
  printed NOT REPRODUCED at 40×30 s) — raised to 500×30 s for attempt 2.

What this proves: the full path works (config → build → boot → repro runs →
dmesg watch). The WARN itself is purely a wall-time problem now, not a
technical one — and Ep 5 already settles the mechanism from code.

Attempt 2 (launched after this entry): same image, init budget 500×30 s
(≈4.2 h), outer `timeout 21600` (6 h); result appends as Ep 7. Faster
alternative on the host (KVM exists there, not in this sandbox): the same
QEMU line with `-enable-kvm -cpu host` — minutes instead of hours.

Lesson (interview-ready): TCG vs KVM is a 10–50× throughput gap on JIT-heavy
guest workloads (here: BPF verifier+JIT × 2500, every guest insn emulated).
Always measure iters/sec early and extrapolate before committing to a timeout.

## Ep 7 — QEMU verification, attempt 2: REPRODUCED

Result: `QEMU_EXIT=0`, guest powered off by itself after printing:

```text
TARGET WARNING DETECTED IN DMESG!
RESULT: REPRODUCED (stack depot limit WARNING fired)
[ 4263.765835] WARNING: lib/stackdepot.c:302 at stack_depot_save_flags+0x7d2/0x800, CPU#1: repro/74
```

Notable: the WARN fired at only ~500/2500 iterations (the log shows
`Completed 500` as the last milestone before detection). Sanity-check
against Ep 5's capacity math: 500 iters × 800 call sites × 2 (alloc-track
+ free-track saves, both unique-RIP stacks) ≈ 800K unique persistent
records — within range of the pool ceiling (≤8192 pools × a few hundred
variable-size records each). The flood exhausts the depot long before the
reproducer finishes; iteration count to WARN is a function of record size
vs pool geometry, not of any leak.

What is now proven end to end on our tree (`b3dfbde62cf19`, KASAN inline):

- config → build → boot → static repro runs → exact syzbot WARNING at the
  exact line (`lib/stackdepot.c:302`) → dmesg watch → verdict → poweroff.
- Combined with Ep 5's code proof (persistent entries + bounded pools),
  the bug is fully characterized: privileged unique-stack flood trips a
  designed backstop. Patch ceiling remains WARN hygiene (see Ep 5 options).

Full serial log: `/tmp/qemu-stackdepot-2.log` (attempt-1 log at
`/tmp/qemu-stackdepot-1.log`-equivalent `/tmp/qemu-stackdepot.log`).

## Ep 8 — Fix design + implementation

Decision (user: solve this bug): ship the WARN-hygiene fix, sized honestly
as a small patch. Design analysis of the three options:

1. **Delete the `WARN_ONCE`** — minimal, but loses the only signal explaining
   silently-missing KASAN stacks after exhaustion. Rejected: silent
   degradation is worse than a one-line notice.
2. **`WARN_ONCE` → `pr_warn_once`, same text (CHOSEN)** — exhaustion is a
   *handled resource limit* (all savers cope with failure), not a kernel-bug
   invariant, so it deserves the resource-exhaustion treatment (`pr_warn`,
   like page-allocation-failure notices), not a `WARN()` splat. Keeps
   operator visibility, kills the syzbot title. The two `WARN_ON_ONCE`s
   above it guard true invariants (never exceed max; prealloc logic) and
   stay untouched.
3. **Refcounted depot for generic KASAN (GET + put)** — the "real" bounded-
   memory fix, but a core-mm lifecycle redesign (atomics on every alloc/
   free, RCU freeing rules, KASAN-wide audit). Rejected for the Dec 1
   window; recorded as a follow-up idea, not this bug's fix. Scoping
   discipline: a fix that risks the subsystem is not a fix.

The diff (`lib/stackdepot.c`, in `depot_init_pool()`, still under
`pool_lock` — printk context unchanged):

```diff
 	if (unlikely(pools_num >= stack_max_pools)) {
 		/* Bail out if we reached the pool limit. */
 		WARN_ON_ONCE(pools_num > stack_max_pools); /* should never happen */
 		WARN_ON_ONCE(!new_pool); /* to avoid unnecessary pre-allocation */
-		WARN_ONCE(1, "Stack depot reached limit capacity");
+		/*
+		 * Exhaustion is a handled resource limit, not a kernel bug:
+		 * all users cope with a failed save, and privileged workloads
+		 * (e.g. BPF JIT churning unique stacks under KASAN) can reach
+		 * it legitimately. Keep a one-time notice, not a WARN() splat.
+		 */
+		pr_warn_once("Stack depot reached limit capacity");
 		return false;
 	}
```

Precedent/compat checks: message text referenced nowhere else in
`tools/testing/`, `Documentation/`, `lib/`, `mm/`, `include/` (no test
asserts on it). No `Fixes:` tag available — `git blame` hits the graft
boundary (`^ac7445c28e7a2`, longstanding defensive WARN); the commit
message will say so instead of fabricating one.

Console-loglevel subtlety (solved a log mystery here): attempt-2's serial
log showed ONLY the one-line `WARNING:` header (line 178) with no "cut
here"/trace — because that line came from the init's own `dmesg | grep`
dump, and live `WARNING` (level 4) never reaches serial under `quiet`
(suppress rule: `level >= console_loglevel=4` stays in the buffer only).
Consequences: (a) verdict logic must grep live `dmesg`, never serial
(already the case); (b) the verify run drops `quiet` (→ default level 7)
so the `pr_warn` line lands in the serial audit trail too.

Verify plan (Ep 9): trimmed repro copy (800 iters ≈ 1.28M unique stacks,
safely past the ~800K exhaustion point, ~75 min under TCG); new init
criteria — PASS = no `WARNING: lib/stackdepot` splat in dmesg AND
`reached limit capacity` present (same workload, same exhaustion, no
splat). The splat-pattern was pre-validated against the attempt-2 log
(1 match = would-have-failed correctly).

## Ep 9 — Verification run (setup; result appends below)

`checkpatch --strict`: clean (0 errors/warnings). Incremental rebuild:
`BUILD_EXIT=0`.

Verify workload: trimmed repro copy `repro-stackdepot-verify.c`
(`max_iters` 2500 → 800 ≈ 1.28M unique stacks, past the ~800K exhaustion
point; ~75 min under TCG). Verdict init (`vm-stackdepot/init.verify`):
PASS requires exhaustion reached (`reached limit capacity` in dmesg) AND
no `WARNING: lib/stackdepot` splat; FAIL on splat; INCONCLUSIVE if
exhaustion never reached. Boot drops `quiet` so the `pr_warn` line lands
in the serial audit trail. Image: `vm-stackdepot/rootfs-verify.cpio.gz`,
log: `/tmp/qemu-stackdepot-verify.log`, 3 h outer guard.

On a maintained in-tree test: none added — deliberately. A regression
test would need to flood ~1M unique depot stacks (minutes, KASAN-only,
privileged BPF, permanently consumes global depot pools); that is
disproportionate as committed collateral. Narrowest honest verification
is the syzbot reproducer itself in QEMU, which is what this episode runs.

RESULT: **PASS** (`QEMU_EXIT=0`, guest self-powered-off):

```text
[+] Completed 800 iterations...
[+] BPF execution loop completed.
[ 3770.960226] stackdepot: Stack depot reached limit capacity
RESULT: PASS (exhaustion reached, no splat, notice present)
```

Evidence: `WARNING: lib/stackdepot` count = 0 across the whole run;
`reached limit capacity` count = 2 (one live serial print — the `pr_warn`
with the file's `stackdepot: ` pr_fmt prefix, now visible because the run
dropped `quiet` — plus one in the init's dmesg dump). All 800 iterations
ran to completion, so the workload is unchanged in strength; only the
reporting path changed. Serial log: `/tmp/qemu-stackdepot-verify.log`.

Note for the defense: the notice keeps its exact historical text, so
existing `dmesg` greps and log monitors keep matching; only the
crash-report-grade splat is gone.

## Ep 10 — Submission prep

`get_maintainer.pl lib/stackdepot.c` → Andrew Morton
`<akpm@linux-foundation.org>` (LIBRARY CODE) + `linux-kernel@vger.kernel.org`.
No new build warnings in the rebuild log. Diff stat: 1 file, +7/−1.

Commit-message draft (user reviews, adds their own `Signed-off-by`, sends —
AI must not sign off per `Documentation/process/coding-assistants.rst`):

```text
stackdepot: demote pool-exhaustion WARNING to pr_warn_once

Pool exhaustion is a handled resource limit, not a bug: all
stack_depot_save() callers cope with a failed save. But a privileged
workload churning unique stacks (e.g. BPF JIT addresses under KASAN)
can legitimately fill the bounded depot and trip the WARN_ONCE splat,
which syzbot reports as WARNING in stack_depot_save_flags.

Keep the one-time notice with the same text so missing stacks stay
explainable, without the crash-report-grade splat.

Reported-by: syzbot+1827030ed7bc886dd0a5@syzkaller.appspotmail.com
Closes: https://syzkaller.appspot.com/bug?extid=1827030ed7bc886dd0a5
```

(Revised 2026-11-11 per user: concise, straight to the fix. Journal
copy kept in sync; user adds `Signed-off-by` at commit time.)

No `Fixes:` tag: blame hits the graft boundary (`^ac7445c28e7a2`) — the
WARN predates available history. Do not fabricate one.

Suggested send flow: `git commit` the one file → optional `#syz test` on
the syzbot thread (per mentorship doc, proves the fix to the bot) →
`git send-email` to akpm + linux-kernel, CC syzkaller-bugs so the bot
links the thread. Allow ~2 weeks for review; no content-free pings.

## Ep 11 — `#syz test` prep (assistant prepares, user sends)

Why test-before-upstream: the bot rebuilds its own tree + config and runs
the exact reproducer, giving independent proof in ~1 day — versus ~2 weeks
of human review latency. It also catches context drift on true upstream
that our 7.4-rc2-based tree cannot show.

Base choice: `torvalds/linux.git master`, zero-setup (no fork/push needed
— this tree has no personal fork remote). Verified safe today: master's
`lib/stackdepot.c:299-304` is byte-identical to our hunk context (same
lines, same text), so the 7-line patch applies cleanly on the bot's
checkout. (My first `git apply --check` "failure" was self-inflicted:
the fix is already in the working tree, so forward-apply trivially fails;
`--reverse` check passes, confirming patch ↔ tree consistency.)

Patch file for the email body: `stackdepot-syz-test.patch` (raw `git diff`
output, `a/`/`b/` prefixes — exactly what the bot applies).

Email draft (user sends; assistant sends nothing):

- To: `syzbot+1827030ed7bc886dd0a5@syzkaller.appspotmail.com`
- Subject: `Re: [syzbot] [net?] WARNING in stack_depot_save_flags (2)`
  (or just reply in the thread from lore/Google Groups)
- Body: ONLY these lines (no chatter — it can break patch application):

```text
#syz test: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git master

<contents of stackdepot-syz-test.patch>
```

Outcome interpretation:

| Bot reply | Meaning | Next step |
|---|---|---|
| OK / no crash | fix confirmed on upstream tree+config | proceed to upstream send (Ep 10) |
| still crashes | fix incomplete or wrong target | root-cause the new splat before sending anything |
| patch does not apply | master drifted since verification | rebase hunk, resend test |
| build error | config interaction on bot's tree | reproduce the config, fix, resend |

Note: questions/discussion with humans go in a SEPARATE email in the
thread, never in the `#syz test` body.

## Ep 12 — Comment wording iteration + test re-prep

User revised the in-code comment twice: first to a 2-line form, then back
to the fuller rationale with "not a kernel bug" → "not a bug". Final text
kept verbatim as directed. Net effect vs the verified build: comment-only
delta — compiled code identical, so the Ep 9 QEMU PASS stands without a
re-run; only compile + checkpatch re-proven (both clean, zero build
warnings). `stackdepot-syz-test.patch` regenerated from the new diff.
Torvalds-master applicability re-confirmed by inspection (hunk context
lines unchanged; only added comment lines differ).

Lesson: comment-only changes need compile + style proof, never a behavior
re-run — but say that explicitly in the record instead of silently
skipping verification.

## Ep 13 — Send-ready `#syz test` mail (user sends)

Built `syz-test-mail.txt` (26 lines: From/To/Subject/In-Reply-To headers +
`#syz test: ...torvalds/linux.git master` + raw diff bytes concatenated
from `stackdepot-syz-test.patch` — no retyping, no whitespace risk).
Validated with `git send-email --dry-run`: recipients resolve to the
syzbot bug address + self-cc, threading header intact, `Result: OK`,
nothing transmitted. Environment: `smtp.gmail.com` configured,
credential helper `store` set (password may already be cached).

Why a mail file instead of the classic commit-then-send-email: the bot
only needs the diff, so no local commit is required for the test — the
commit (with message + `Signed-off-by`) happens once, at upstream-send
time, keeping history clean. Standard alternative for later: commit,
then `git send-email --to=<bot> --in-reply-to=<msgid> HEAD~1` with the
`#syz` line added via `--annotate`.

Send command (user runs): `git send-email syz-test-mail.txt`
(password prompt, if any, takes a Gmail App Password, not the login
password). Fallback without SMTP: paste To/Subject/body into Gmail web.

## Ep 14 — `#syz test` sent by user (2026-11-11 ~22:00 CET)

User ran `git send-email syz-test-mail.txt`, accepted defaults at both
prompts (recipients + In-Reply-To came from the file headers), confirmed
`y`. Gmail accepted (`OK`, RCPTs acknowledged). Message-ID
`<20261111210000.302485-1-emmaonana18@gmail.com>`.

Clarification recorded for the journal: `#syz test` mails go to syzbot's
private Appspot inbox and correctly NEVER appear on lore. The watch
points are (a) a new row in the dashboard's "Last patch testing
requests" (User = sender, non-empty Patch column) and (b) the bot's
result email (~minutes to ~1 day).

## Ep 15 — `#syz test` via email is disabled; test will not run

User-found: [syzkaller#8122](https://github.com/google/syzkaller/issues/8122)
(opened 2026-11-11 by syzbot team): email `#syz test` processing is
**temporarily stopped** — "with the wide availability of
cybersecurity-focused LLM models, the `#syz test` functionality has become
especially vulnerable to external attacks"; to return once syzbot's
security posture is confirmed. Our test mail (sent ~22:00 CET, after the
13:04 UTC issue) will sit unprocessed — this fully explains the missing
dashboard row. No refusal reply is guaranteed either; silence is the
expected outcome.

Alternatives check (2026-11-11): current `docs/syzbot.md` ("Testing
patches") documents **email as the only test interface** — no web-UI or
other path exists. Docs not yet updated for the disablement. The
post-merge machinery (fuzzing, retests, fix-tracking on landed commits
via `Reported-by`) is the untouched core loop and still closes bugs
automatically.

Decision: do NOT wait on #8122 (no ETA; Dec 1 deadline). Proceed to
upstream send on the strength of local verification (exact C repro to
exhaustion, splat gone, notice present — Ep 7/9), which for this bug
exceeds what a bot re-run would add. Optional user action: comment on
#8122 asking for ETA/workaround. If the bot ever processes the queued
mail later, treat its verdict as bonus confirmation.

## Ep 16 — Comment dropped, fix committed (user takes it from here)

User directed: remove the in-code comment entirely, commit with the
revised message. Final diff is 1 line (`WARN_ONCE` → `pr_warn_once`,
same text). Checkpatch clean; committed as `13fea31fc629f` on branch
`bug-212991-calc-sq-size` (scope verified: only `lib/stackdepot.c`).

Deliberately NOT in the commit: `Signed-off-by` — only the human
submitter can certify the DCO. User must run `git commit --amend -s
--no-edit` themselves before sending upstream. `stackdepot-syz-test.patch`
refreshed to the committed bytes (the mailed syz-test version carried
the comment; moot — #8122 has intake disabled).

Note for the defense file: the rationale now lives ONLY in the commit
message, not the code. If a reviewer asks "why no WARN?", the answer is
the message's paragraph 1 (handled resource limit + privileged
reachability). Short diffs get *more* message scrutiny, not less.

## Ep 17 — Collision: identical fix already queued; DO NOT SEND

Lore search (for the `Fixes:` hunt) found, 2026-11-03 — a week before us:

- `[PATCH] stackdepot: don't WARN when the depot runs out of pools`,
  Breno Leitao: the SAME one-line change (`WARN_ONCE` →
  `pr_warn_once`, same text + `\n`), same core rationale (expected
  condition under heavy debug load, not a bug).
- 2026-11-04: akpm queued it as
  `stackdepot-dont-warn-when-the-depot-runs-out-of-pools.patch` in
  **mm-nonmm-unstable**. Marco Elver replied in-thread.

Decision: our commit `13fea31fc629f` stays local-only and is NEVER sent
upstream — mailing it now would be an embarrassing duplicate against a
queued patch. Keep it as a verification artifact only.

Syzbot also auto-replied to our `#syz test` mail on lore: "Patch testing
via #syz test is temporarily disabled. See issue #8122." Confirms Ep 15;
the reply is CC'd to the lists, which is why it (unlike our mail) is
visible on lore. Our syzbot bug will still close automatically: once
Breno's patch reaches upstream HEAD, the bot's periodic retests of the C
repro come back clean and fix-bisection attributes it.

Lessons worth more than the patch:

1. ALWAYS lore-search the exact warning/message string before finalizing a
   pick — not just the syzbot Discussions tab. The syzbot page showed zero
   human activity, but the fix existed in a parallel thread (Breno hit it
   via stress-ng on arm64, never linked our syzbot report). New triage
   rule, ranked with the Ep 1 filters.
2. Independent convergence is real validation: same file, same line, same
   macro, same rationale, derived from scratch. The method works.
3. Breno's message teaches the STRONGER arguments we missed: nbcon
   emergency-mode console flush under `pool_lock` + IRQs-off → hard
   lockup (with panic trace!), plus `panic_on_warn` machines crashing on
   a full depot. "Handled limit" was correct; "WARN path itself is
   dangerous here" is the senior-level argument. Steal this lens for the
   next bug: always ask what the *reporting path* costs under the locks
   held at the call site.
4. `Fixes:` answered (moot for sending, useful for learning): Breno used
   `Fixes: cd11016e5f52 ("mm, kasan: stackdepot implementation. Enable
   stackdepot for SLAB")`. His CC list (akpm, glider, ryabinin.a.a,
   elver, andreyknvl, dvyukov, vbabka, linux-mm) is also the true
   stackdepot audience — broader than bare `get_maintainer.pl` output.
   Lesson: subsystem judgment + `--git` history beat the default query.

## Status (updated 2026-11-11)

Patch 1 SUPERSEDED by Breno Leitao's queued identical fix — do not send.
Journal complete (Ep 1–17) as full-workflow evidence. Patch count resets:
RXE `__rxe_cleanup` (outlined, unclaimed, no parallel thread found yet —
VERIFY with a lore search first thing) becomes the effective Patch 1.
