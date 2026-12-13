# `linux-kernel-vscode` Setup — Status & Capabilities

## 1. Do you have the setup? Yes, mostly

Repo: `https://github.com/FlorentRevest/linux-kernel-vscode` (353 stars, 47 forks), LPC 2023 talk.

Your tree `/home/user_nuel21/kernel-work/linux-stable` has `.vscode/` cloned from it (`origin = FlorentRevest/linux-kernel-vscode`, HEAD `329b5e8` `'update deprecated api'`, Jul 29). Files present: `tasks.json`, `tasks.sh`, `launch.json`, `extensions.json`, `settings.jsonnet`, `settings.json` (generated), `local.sh` (defaults), `autostart/`, `syzbot.ipynb`. `.config` exists (Jul 28). System tools present: `gdb-multiarch`, `qemu-system-x86_64`, `clangd 18.1.3`, `bear`, `gcc`, `mkosi`, `proot`, `bindfs`, `jsonnet`. Missing binaries: `trace-cmd`, `stap` (systemtap) not on `PATH`.

### Extensions: 13/16 recommended installed

- **HAVE:** `patchwork`, `git-send-email`, `vscode-syzlang`, `syzkaller-coverage`, `addr2line`, `systemtap-assistant`, `vscode-clangd`, `checkpatch` (`idanp`), `gitlens`, `cpptools` (GDB only), `vscode-arm64`, `systemtap-syntax`, `trailing-spaces`.
- **MISS:** `luveti.kconfig` (Kconfig highlighting), `plorefice.devicetree` (DTS highlighting), `13xforever.language-x86-64-assembly` (x86 asm highlighting). Optional vim/emacs emulation not installed (fine).
- **Fix:** open the tree in VS Code, search `@recommended` in Extensions tab, install the 3 missing.

### One gap: no `compile_commands.json` yet

No `compile_commands.json` at tree root, so clangd symbol lookup / go-to-definition / squiggles are not fully live yet. Generate it with one kernel build (`Ctrl+Shift+B`) or `scripts/clang-tools/gen_compile_commands.py`. Then wait for clangd to index.

## 2. Capabilities (what the setup gives you)

### Editor

- Config-aware symbol lookup (go-to-definition `F12`, rename `F2`) via `compile_commands.json` + `.config`.
- Live clangd squiggles, kernel-style format (`Ctrl+Shift+I`), refactoring.
- Live checkpatch squiggles on save (`idanp.checkpatch`) — directly relevant to your kdoc patch hygiene.
- Syntax highlighting for Kconfig, x86-64 + ARM64 asm, device trees, systemtap, syzlang.

### Build

- `Ctrl+Shift+B` builds (auto defconfig that boots in a VM if no `.config`).
- `TARGET_ARCH=arm64` in `.vscode/local.sh` for transparent cross builds.
- `Ctrl+Click` on build errors jumps to code. `lkv build` alias works outside VS Code.

### Run / test on a local VM

- `F5` boots a minimal Debian VM (`mkosi`/`libguestfs`); `.vscode/autostart/` payloads run at boot.
- Integrated serial console, SSH in (`lkv ssh`), file push/pull, chroot. `lkv start`/`stop`/`ssh`/`run` outside VS Code.

### Patch workflow

- `git-send-email` assistant (`format-patch` + `send-email`), Patchwork explorer (browse/apply linux patchwork), cgit link generation from file+line. Matches your "What's next" submit step: `checkpatch`, `get_maintainer`, send to lists.

### Debug

- GDB attached to the VM via `launch.json`: function/conditional breakpoints, watchpoints (max 4), backtraces, variable inspection, step, disassembly. `ms-vscode.cpptools` used for GDB only; code features stay on clangd.
- `addr2line`: `Ctrl+Click` `'__sys_sendmsg+0x284/0x370'` resolves to source line.
- SystemTap assistant: right-click "Trace this function", deep arg inspection, log buffer auto-opens.
- ftrace IPython analysis, BPF selftests cross-compile + run tasks.

### Syzkaller / syzbot

- Syzkaller setup helpers, syzlang highlighting + coverage gutters, `syzbot.ipynb` guided reproducer notebook (`KERNEL_CMDLINE_EXTRA=init=/root/syzbot-repro`, `SYZ_MANAGER_CFG_EXTRA` knobs in `local.sh`).

### Other

- Remote-friendly (you are on VS Code remote/WSL already), everything is bash in `tasks.sh` + `settings.jsonnet`, auto-update task pulls upstream `.vscode` changes; local overrides live in `local.sh` / `settings-extra.json`.

## 3. Commands to close the gaps

```bash
# 1. Install the 3 missing extensions (or via '@recommended' UI)
code --install-extension luveti.kconfig
code --install-extension plorefice.devicetree
code --install-extension 13xforever.language-x86-64-assembly

# 2. Optional system tools for tracing (absent)
sudo apt install trace-cmd systemtap

# 3. Generate compile DB + first build (enables clangd)
.vscode/tasks.sh build         # or Ctrl+Shift+B in VS Code
ls compile_commands.json

# 4. Keep setup fresh
.vscode/tasks.sh update

# 5. Useful daily aliases (tasks.sh works outside VS Code)
alias lkv=~/kernel-work/linux-stable/.vscode/tasks.sh
lkv build; lkv start; lkv ssh; lkv stop
```

## 4. Suggested next step for you

Install the 3 highlighting extensions, run one build to produce `compile_commands.json`, then use `F12` / clangd squiggles while editing `tools/lib/python/kdoc/*` and checkpatch squiggles on save before submitting the `struct_group_tagged` fix.

Source: `README.md` + `extensions.json` + `tasks.json` in `FlorentRevest/linux-kernel-vscode`; local state verified Sep 2026 in your tree.
