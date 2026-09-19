# Fuzzing the Linux Kernel from Windows: My Syzkaller Adventure

*How I set up Google's kernel fuzzer on WSL2 to hunt networking bugs — and the string of unforced errors along the way.*

## What is syzkaller, and why should you care?

The Linux kernel is ~30 million lines of C. Nobody can review all of it, and normal tests only check behavior the programmer thought of. **Syzkaller** flips that around: instead of testing what *should* happen, it throws millions of weird, random-ish system calls at the kernel and watches for the kernel to crash, corrupt memory, or hang. That's called **fuzzing**.

Three ingredients make it work:

1. **Coverage guidance.** The kernel is built with `KCOV`, which reports which lines of code each test program reached. Syzkaller keeps programs that reach *new* code and mutates them — so over hours it explores deeper into subsystems instead of repeating the same paths.
2. **Bug detectors.** The kernel is built with sanitizers like `KASAN` (detects use-after-free, out-of-bounds) plus lockdep, UBSAN, etc. They turn silent memory corruption into loud, reportable crashes.
3. **Reproduction.** When something crashes, syzkaller automatically minimizes the guilty program down to a tiny reproducer you can hand to a maintainer.

My goal, as part of a Linux mentee program, is to aim all of that at the **networking stack** (`net/`, `drivers/net/`): sockets, TCP, netlink, tunnels, virtual devices.

## The cast of characters

If you've never touched syzkaller, the architecture is the first thing to learn. There are four players:

- **The host.** A normal Linux machine that orchestrates everything. In my case: Ubuntu 24.04 inside **WSL2 on Windows 11**.
- **`syz-manager`.** The brain. It generates test programs, distributes them, collects coverage, and serves a **web dashboard** (a page showing corpus size, coverage, crashes).
- **QEMU guest VMs.** The crash dummies. The manager boots several virtual machines, each running a Debian disk image plus *my* freshly built kernel. Fuzzing happens *inside* these guests, so crashes only kill a VM, never my machine.
- **`syz-executor` + `syz-fuzzer`.** Small agents the manager copies into each guest over SSH. The executor runs the test programs; the fuzzer talks back to the manager.

So the data flow is: manager → SSH → guest → executor runs program → coverage comes back → manager mutates → repeat, millions of times.

## My setup: Windows → WSL2 → QEMU → guest

My machine runs Windows. I installed WSL2 (a real Linux VM managed by Hyper-V) and did all kernel work there. That creates a nesting doll:

```
Windows 11 → WSL2 (Ubuntu) → QEMU+KVM guest (Debian + my kernel)
```

This is called **nested virtualization**, and the first question was whether it works at all. It does: `/dev/kvm` exists in WSL2, and the guest boot log literally says `Hypervisor detected: KVM`. A smoke test later proved VMs boot and fuzz.

Two tools caused confusion and deserve a clear verdict:

- **virt-manager?** Unnecessary. It's a GUI around QEMU. Syzkaller spawns `qemu-system-x86_64` itself with its own networking (user-mode + an SSH port forward per VM). Routing through libvirt adds nothing but pain in WSL.
- **virtme-ng?** Wrong tool for this job. `vng` is fantastic for *quickly booting* a kernel to see if it works (`vng --run --kernel bzImage`), but syzkaller has no virtme-ng backend — it only speaks QEMU (and GCE, Android, etc.). Use virtme-ng for fast boot checks, QEMU for fuzzing.

## Error #1: the VMs booted, but SSH timed out

The first symptom: `syz-manager` reported `can't ssh into the instance … Connection timed out`. The kernel had clearly booted (pages of boot log!), `ssh.service` had even started — yet no connection.

The decoded boot log told the story in two lines:

```
e1000 … ens4: renamed from eth0
FAILED … networking.service - Raise network interfaces
```

Modern Linux renames network cards to "predictable names" (`ens4`). But our Debian image was configured the old way (`auto eth0` in `/etc/network/interfaces`). So the guest had a network card with no IP address, and SSH could never arrive. This had nothing to do with WSL — it's the classic syzkaller gotcha, documented in `docs/linux/troubleshooting.md`.

**Fix:** one line in the manager config (`my.cfg`), inside the `vm` block:

```json
"cmdline": "net.ifnames=0"
```

That kernel parameter disables the renaming, `eth0` stays `eth0`, DHCP works, SSH connects. Smoke test passed immediately after: VMs ran 44 seconds of test programs, 2361 syscalls enabled.

## Error #2: a kernel configured for nothing

Passing smoke test isn't the same as *useful* fuzzing. The feature report card said:

```
NetInjection : tun: can't open /dev/net/tun
VhciInjection: address family not supported
WifiEmulation: no such device
syscalls     : 2361/8307
```

My kernel (a bare `defconfig` + a few syzkaller options) was missing the options networking fuzzing needs: `CONFIG_TUN` (virtual NICs for packet injection), `CONFIG_VETH`, `CONFIG_BRIDGE`, `CONFIG_VLAN_8021Q`, `CONFIG_MACVLAN`, `CONFIG_IPVLAN`, `CONFIG_BPF_SYSCALL`, `CONFIG_NETLINK_DIAG`, Bluetooth (`CONFIG_BT`, `CONFIG_BT_HCIVHCI`), Wi-Fi simulation (`CONFIG_MAC80211_HWSIM`), radio simulation (`CONFIG_MAC802154`, `CONFIG_IEEE802154_HWSIM`).

**Fix:** enable them with the kernel's `scripts/config` tool, `make olddefconfig`, rebuild. On WSL with 6 CPUs and 8 GB RAM, the lesson was to use `make -j4` (not `-j6`, which thrashed and timed out) in the background with `nohup`, watching `tail -f /tmp/kbuild.log` until `Kernel: arch/x86/boot/bzImage is ready`. Result: image grew 34M → 37M, and the next smoke test showed `NetInjection: enabled`, `VhciInjection: enabled`, `WifiEmulation: enabled`, 2512 syscalls.

## Error #3: JSON in the wrong nesting level

To aim at networking I added a coverage filter (`focus_areas`: weight `net/` 10x, everything else 1x). The manager refused to start:

```
failed to parse config file: json: unknown field "focus_areas"
```

Because in this syzkaller version `focus_areas` lives under the **`experimental`** object, not at the top level of the config. Moving it one level down fixed parsing. (Config schemas drift — when in doubt, read `pkg/mgrconfig/config.go`, not old blog posts.)

## The night we thought we'd caught a bug (twice)

This is the part worth telling carefully, because false alarms are the rite of passage.

With the new kernel and a networking-focused config, smoke tests started dying with:

```
VM 0: crash: SYZFAIL: failed to recv rpc
[FATAL] kernel crashed in smoke testing mode, exiting
```

A "crash"! Had we found a kernel bug on day one? No — and learning to tell the difference is the skill.

**A real kernel bug** looks like an *oops or panic*: a stack trace, `BUG: KASAN: use-after-free`, register dumps — decoded in `workdir/report.json` under kernel console output, with a guilty file and line. **Our report had none of that.** Just normal boot messages, swap setup, and then `SYZFAIL: failed to recv rpc / recv=0 (errno 2)`. That message comes from the *fuzzer on the host*: the executor inside the guest died silently. That's a **harness/infrastructure failure**, not a kernel bug.

Through A/B testing (same machine, same minute) we isolated two independent triggers, both deterministic:

1. **`sandbox: namespace`.** The plain config (default sandbox) passed; the namespace-sandbox config died right after swap setup every time. The debug log showed the executor fighting systemd over cgroups inherited from the Debian image world (`mount(/syzcgroup/…/blkio) failed: EBUSY`, `Unknown subsys name 'cpuset'`…). Namespace sandboxing wants cgroup v1 controllers that the image's systemd (cgroup v2) already owns. Verdict: environment quirk, not a kernel bug. And per syzkaller's own docs, `sandbox: none` "gives the most coverage" — it's the right default for local learning; namespace only adds isolation.
2. **`experimental.focus_areas` with a `^net/` filter.** Even under sandbox `none`, adding the filter reproduced the exact same silent executor death, while removing it passed back-to-back. The filter path itself is the trigger on this setup — plausibly a genuine upstream syzkaller issue, and therefore a candidate bug report *against syzkaller*, which is itself a fine mentee contribution. But it is not a Linux kernel networking bug.

The meta-lesson: **a crash without a kernel stack trace is a lab problem, not a trophy.** Check `report.json`'s `Title` and console output before celebrating.

## Other unforced errors (honorable mentions)

- **Running a smoke test *during* a kernel build** on an 8 GB WSL box: 2 VMs x 2 GB plus `make -j4` plus the manager is a recipe for OOM and phantom failures. One heavy thing at a time.
- **Aborting smoke tests early.** They take minutes (boot VMs, run programs). `tail -2` mid-run proves nothing; wait for `smoke-test finished`.
- **Chasing every `failed:` line in `-debug` output.** Most are best-effort probes (`fail injection`, `kmemleak`, `kcsan`, `raw-gadget`) for optional features. Only the `FATAL`/oops lines matter.

## Where we landed

- `my.cfg`: base QEMU config (works, sandbox none).
- `my-net.cfg`: networking config — QEMU, `net.ifnames=0`, sandbox none, new 37 MB kernel with the full net option set. (Namespace sandbox + coverage filter parked as follow-ups.)
- Final smoke test: **passed**, `NetInjection: enabled`, 2512/8307 syscalls.
- The manager ran for real (dashboard green at `http://127.0.0.1:56741`, seeds loading) — then shut down cleanly to continue later.

Next session: start the manager, let it fuzz for hours, watch corpus and coverage grow on the dashboard, and when the first *real* crash with a stack trace arrives — reproduce it with `syz-repro`, minimize it, and read the guilty code. That's where the mentee work actually begins.
