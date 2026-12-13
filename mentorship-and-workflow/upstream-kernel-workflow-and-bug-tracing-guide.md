# Comprehensive Guide: Upstream Kernel Workflow, Bug Tracing & Reproducing

This guide covers:
1. **Working with Upstream Linux** (Fetching, checking out, configuring, and building).
2. **Tracing Bug-Affected Files Without a Reproducer** (Static analysis, stacktrace decoding, lockdep tracking, commit history).
3. **Reproducing Bugs Reliably** (Kernel configs, running reproducers, troubleshooting reproduction issues).

---

## Part 1: Working with Upstream Linux

### 1. Managing Remotes and Branches
To sync with mainline Linux or stable releases:

```bash
# Add upstream mainline if not already added
git remote add upstream https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git 2>/dev/null || true

# Add linux-stable
git remote add stable https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git 2>/dev/null || true

# Fetch the latest tags and branches
git fetch upstream --tags
git fetch stable --tags
```

### 2. Switching to Upstream Commits / Tags
```bash
# Checkout a specific upstream tag (e.g. v6.12, v6.13, etc.)
git checkout v6.12 -b my-upstream-work

# Or checkout the exact syzbot commit (e.g. 8d3ae592...)
git checkout -b syzbot-analysis <commit-hash>
```

### 3. Configuring and Compiling Upstream Fast
To compile quickly with Clang / LLVM (or GCC) and ccache:

```bash
# 1. Use standard x86_64 defconfig + recommended debug options
make defconfig
./scripts/config -e DEBUG_INFO_DWARF_TOOLCHAIN_DEFAULT \
                 -e GDB_SCRIPTS \
                 -e LOCKDEP \
                 -e PROVE_LOCKING \
                 -e KASAN

# 2. Update config to resolve dependencies
make olddefconfig

# 3. Build bzImage and vmlinux (fast multi-core build)
make -j$(nproc) bzImage scripts_gdb
```

---

## Part 2: Tracing Bug-Affected Files (Without Running a Reproducer)

When reproduction is difficult or fails, you can trace the exact affected files and root causes purely through **static analysis** and **crash logs**.

### Step 1: Decode the Crash Report
If you have a log from syzbot or a terminal panic:
```bash
# Decodes symbols, source files, and exact line numbers
./scripts/decode_stacktrace.sh vmlinux < crash.log
```

### Step 2: Trace the Call Chain & Locking Order
In deadlocks or hung tasks (like `INFO: task hung in genl_rcv_msg`):
1. **Identify the Locks:**
   - Look for mutexes, semaphores, and spinlocks in the trace (`mutex_lock`, `down_read`, `wiphy_lock`).
2. **Find Where They Are Defined:**
   - Search the codebase:
     ```bash
     grep -rn "genl_mutex" net/
     grep -rn "wiphy_lock" net/wireless/
     ```
3. **Trace the Cross-Subsystem Calls:**
   - Find which functions bridge the caller and callee:
     ```bash
     git grep -n "genlmsg_put" net/
     ```

### Step 3: Inspect Code History & Related Fixes
Often a bug was introduced or partially modified by a specific commit:
```bash
# 1. View changes touching a specific function
git log -L :<function_name>:<path/to/file.c>

# Example:
git log -L :genl_rcv_msg:net/netlink/genetlink.c

# 2. Check if a fix was already committed upstream
git log --grep="fix" --grep="deadlock" -n 20 net/netlink/
```

### Step 4: Identify the Subsystem & Maintainers
```bash
# Find who maintains the code and which mailing list to search
./scripts/get_maintainer.pl net/netlink/genetlink.c
```

---

## Part 3: Reproducing Bugs Reliably (When You Want to Repro)

If a reproducer is failing to trigger the bug, here is how to resolve common reproduction issues:

### 1. Match the Required Kernel Config
Syzbot bugs usually require specific sanitizers and debug features:
* **KASAN** (`CONFIG_KASAN=y`) for memory corruptions / UAF.
* **Lockdep** (`CONFIG_PROVE_LOCKING=y`, `CONFIG_LOCKDEP=y`) for deadlocks.
* **Hung task detector** (`CONFIG_DETECT_HUNG_TASK=y`, `CONFIG_DEFAULT_HUNG_TASK_TIMEOUT=120`).

To load the exact syzbot config:
```bash
# If you have syzbot.config
cp syzbot.config .config
make olddefconfig
make -j$(nproc) bzImage
```

### 2. Initramfs vs Full Disk Image
* **Busybox Initramfs (`launch-qemu.sh -i`)**: Boots in < 2 seconds, but does **not** include systemd, complete `/dev` nodes, or kernel modules.
* **Full Debian Disk (`launch-qemu.sh -d`)**: Contains all standard userland binaries, network utilities, and full `/sys` & `/dev` hierarchies. Many network/wifi reproducers require this.

### 3. Compiling and Running the Reproducer
```bash
# Compile statically on host so it runs anywhere without glibc mismatches
gcc -static -O2 repro.c -o repro -pthread

# Test in QEMU:
./debug-tmux.sh
```

### 4. Running the Reproducer in a Loop
Many race conditions and deadlocks take several iterations to trigger:
```bash
# Inside the VM shell:
while true; do ./repro; sleep 0.1; done
```

---

## Part 4: Quick Reference Command Cheat Sheet

| Task | Command |
|---|---|
| **Sync Upstream** | `git fetch upstream --tags` |
| **Decode Crash Stack** | `./scripts/decode_stacktrace.sh vmlinux < crash.log` |
| **Find Symbol Source Line** | `addr2line -e vmlinux -f -i <address>` |
| **Track Function Changes** | `git log -L :<func>:<file.c>` |
| **Launch QEMU + GDB** | `./debug-tmux.sh` |
| **Launch QEMU + Debian Disk** | `./debug-tmux.sh -d` |
| **Set HW Breakpoint** | `(gdb) hbreak start_kernel` |
