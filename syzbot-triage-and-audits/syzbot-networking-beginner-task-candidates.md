# Syzbot Networking Subsystem: Beginner Task Candidates & Analysis

This document summarizes findings from querying and auditing active bugs on the [syzkaller upstream dashboard](https://syzkaller.appspot.com/upstream) specifically within the Linux kernel networking (`net`) subsystem. It highlights suitable entry-level tasks for kernel beginners, details root causes with code paths, and outlines reproduction workflows.

---

## 1. Selection Criteria for Beginner Tasks

When selecting an entry-level task from `syzbot` in the networking subsystem, a bug should satisfy four critical requirements:

1. **Standalone C Reproducer (`syz, C` or `C`)**:
   - The bug must have a generated `repro.c` program.
   - Syzlang-only reproducers require setting up the full syzkaller runtime, whereas a C reproducer can be compiled with `gcc -o repro repro.c -lpthread -static` and run directly inside a minimal QEMU VM.
2. **Deterministic, Localized Bug Class**:
   - **Recommended**: `WARNING in ...`, `UBSAN: ...` (e.g. array index out of bounds, shift out of bounds), `KMSAN: uninit-value in ...`, or missing length/NULL validation checks.
   - **Avoid for beginners**: `INFO: task hung ...`, `INFO: rcu detected stall ...`, or `possible deadlock ...`. These usually involve complex cross-subsystem locking hierarchies, RCU grace periods, or heavy memory pressure conditions.
3. **Contained Subsystem Scope**:
   - Subsystems like `net/bridge/`, `net/llc/`, `net/ethernet/`, `drivers/net/`, or `net/sched/` have clearly delineated state machines and packet flows compared to core scheduling or socket memory reclamation.
4. **No Merged or Active Patch Series on LKML / Netdev**:
   - The mailing list thread on `lore.kernel.org` should not already have an approved or near-completion v3/v4 patch submitted by another developer.

---

## 2. Top Recommended Task: `WARNING in nf_ct_bridge_post`

* **Syzbot Entry**: [WARNING in nf_ct_bridge_post](https://syzkaller.appspot.com/bug?extid=a8ba738fe2db6b4bb27f)
* **Subsystem**: Netfilter / Bridge (`net/bridge/netfilter/`)
* **Primary Source**: [`net/bridge/netfilter/nf_conntrack_bridge.c`](file:///home/user_nuel21/kernel-work/linux-stable/net/bridge/netfilter/nf_conntrack_bridge.c#L340-L365) (around line 356)
* **Reproducer**: Full C reproducer available ([syzbot C Repro](https://syzkaller.appspot.com/text?tag=ReproC&x=124c8161580000))
* **Current Status**: Open; no active human patch in flight.

### Crash Trace Summary
```text
WARNING: net/bridge/netfilter/nf_conntrack_bridge.c:356 at nf_ct_bridge_refrag net/bridge/netfilter/nf_conntrack_bridge.c:356 [inline]
WARNING: net/bridge/netfilter/nf_conntrack_bridge.c:356 at nf_ct_bridge_post+0x42e/0x1110 net/bridge/netfilter/nf_conntrack_bridge.c:407
RIP: 0010:nf_ct_bridge_refrag net/bridge/netfilter/nf_conntrack_bridge.c:356
Call Trace:
 <TASK>
 nf_hook_slow+0xc5/0x220 net/netfilter/core.c:619
 NF_HOOK+0x23e/0x3f0 include/linux/netfilter.h:316
 br_forward_finish+0xd3/0x130 net/bridge/br_forward.c:66
 NF_HOOK+0x360/0x3f0 include/linux/netfilter.h:318
 __br_forward+0x397/0x540 net/bridge/br_forward.c:115
 deliver_clone net/bridge/br_forward.c:131 [inline]
 br_flood+0x3e6/0x8d0 net/bridge/br_forward.c:245
 br_handle_frame_finish+0x1175/0x1990 net/bridge/br_input.c:229
 br_handle_frame+0x81b/0x1510 net/bridge/br_input.c:442
 __netif_receive_skb_core+0x989/0x30b0 net/core/dev.c:6099
```

### Technical Root Cause
In [`net/bridge/netfilter/nf_conntrack_bridge.c`](file:///home/user_nuel21/kernel-work/linux-stable/net/bridge/netfilter/nf_conntrack_bridge.c#L340-L365), re-fragmentation of forwarded packets is handled by `nf_ct_bridge_refrag`:

```c
static int nf_ct_bridge_refrag(struct sk_buff *skb, const struct nf_hook_state *state,
			       int (*output)(struct net *, struct sock *sk,
					     const struct nf_bridge_frag_data *data,
					     struct sk_buff *))
{
	struct nf_bridge_frag_data data;

	if (!BR_INPUT_SKB_CB(skb)->frag_max_size)
		return NF_ACCEPT;

	nf_ct_bridge_frag_save(skb, &data);
	switch (skb->protocol) {
	case htons(ETH_P_IP):
		nf_br_ip_fragment(state->net, state->sk, skb, &data, output);
		break;
	case htons(ETH_P_IPV6):
		nf_br_ip6_fragment(state->net, state->sk, skb, &data, output);
		break;
	default:
		WARN_ON_ONCE(1);   /* Line 356: Triggered */
		return NF_DROP;
	}

	return NF_STOLEN;
}
```

1. When a fragmented packet is received by a bridge interface and defragmented in `NF_BR_PRE_ROUTING`, its maximum fragment size is recorded in the bridge control buffer: `BR_INPUT_SKB_CB(skb)->frag_max_size`.
2. As the packet traverses bridge egress/forwarding, if VLAN tags are handled (e.g. VLAN filtering inserts/pushes 802.1Q or 802.1AD tags) or another protocol is present, `skb->protocol` becomes `htons(ETH_P_8021Q)` or similar (in the register dump, `RDI = 0x81`, matching `htons(0x8100)` in little-endian representation).
3. When reaching `nf_ct_bridge_refrag`, `BR_INPUT_SKB_CB(skb)->frag_max_size` is non-zero, but `skb->protocol` does not match `ETH_P_IP` or `ETH_P_IPV6`.
4. The switch falls through to `default:`, executing `WARN_ON_ONCE(1)`.

### Why It Makes a Great Beginner Task
- **Direct feedback**: Stack trace pinpoints the exact line [`net/bridge/netfilter/nf_conntrack_bridge.c:356`](file:///home/user_nuel21/kernel-work/linux-stable/net/bridge/netfilter/nf_conntrack_bridge.c#L356).
- **Clear objective**: Ensure that non-IP or VLAN-encapsulated protocols either extract the underlying L3 protocol for fragment handling or drop/pass through cleanly without triggering a kernel warning.

---

## 3. Alternative Task 1: `UBSAN: array-index-out-of-bounds in llc_conn_state_process`

* **Syzbot Entry**: [UBSAN: array-index-out-of-bounds in llc_conn_state_process (2)](https://syzkaller.appspot.com/bug?extid=628f93722c08dc5aabe0)
* **Subsystem**: Logical Link Control (`net/llc/`)
* **Primary Source**: [`net/llc/llc_conn.c`](file:///home/user_nuel21/kernel-work/linux-stable/net/llc/llc_conn.c#L355-L395) & [`net/llc/llc_conn.c:681`](file:///home/user_nuel21/kernel-work/linux-stable/net/llc/llc_conn.c#L670-L685)
* **Reproducer**: Full C reproducer available ([syzbot C Repro](https://syzkaller.appspot.com/text?tag=ReproC&x=17670805580000))
* **Current Status**: Open.

### Crash Trace Summary
```text
UBSAN: array-index-out-of-bounds in net/llc/llc_conn.c:681:24
index -1 is out of range for type 'int [12][5]'
Call Trace:
 <TASK>
 ubsan_epilogue+0xa/0x30 lib/ubsan.c:233
 __ubsan_handle_out_of_bounds+0xcc/0xf0 lib/ubsan.c:455
 llc_find_offset net/llc/llc_conn.c:681 [inline]
 llc_qualify_conn_ev net/llc/llc_conn.c:395 [inline]
 llc_conn_service net/llc/llc_conn.c:360 [inline]
 llc_conn_state_process+0x1392/0x1480 net/llc/llc_conn.c:66
 llc_conn_rcv net/llc/llc_conn.c:750 [inline]
 llc_conn_handler+0x599/0x1490 net/llc/llc_conn.c:817
 llc_rcv+0x55a/0xcb0 net/llc/llc_input.c:206
```

### Technical Root Cause
In [`include/net/llc_c_st.h`](file:///home/user_nuel21/kernel-work/linux-stable/include/net/llc_c_st.h#L15-L25), connection states are 1-indexed:
```c
#define LLC_CONN_OUT_OF_SVC          0       /* prior to allocation / closed */
#define LLC_CONN_STATE_ADM           1       /* disc, initial state */
...
#define LLC_CONN_STATE_TEMP         12
#define NBR_CONN_STATES             12
```

In [`net/llc/llc_conn.c`](file:///home/user_nuel21/kernel-work/linux-stable/net/llc/llc_conn.c#L355-L398):
```c
static int llc_conn_service(struct sock *sk, struct sk_buff *skb)
{
    ...
    if (llc->state > NBR_CONN_STATES)
        goto out;
    rc = 0;
    trans = llc_qualify_conn_ev(sk, skb);
```
- The check only guards against `llc->state > NBR_CONN_STATES`.
- If `llc->state == LLC_CONN_OUT_OF_SVC` (0), the check passes.
- In `llc_qualify_conn_ev()`:
  ```c
  struct llc_conn_state *curr_state = &llc_conn_state_table[llc->state - 1];
  ...
  llc_find_offset(llc->state - 1, ev->type);
  ```
- Because `llc->state` is `0`, `llc->state - 1` evaluates to `-1`.
- `llc_offset_table[state][ev_type]` accesses `llc_offset_table[-1][...]`, triggering the UBSAN out-of-bounds warning.

### Why It Makes a Great Beginner Task
- Classic 1-indexed boundary condition error.
- Simple, clean state-machine validation logic.

---

## 4. Alternative Task 2: `KMSAN: uninit-value in eth_type_trans`

* **Syzbot Entry**: [KMSAN: uninit-value in eth_type_trans (2)](https://syzkaller.appspot.com/bug?extid=0901d0cc75c3d716a3a3)
* **Subsystem**: Ethernet Core (`net/ethernet/`)
* **Primary Source**: [`net/ethernet/eth.c:176`](file:///home/user_nuel21/kernel-work/linux-stable/net/ethernet/eth.c#L155-L180)
* **Reproducer**: Full C reproducer available ([syzbot C Repro](https://syzkaller.appspot.com/text?tag=ReproC&x=1139453a580000))
* **Current Status**: Open.

### Crash Trace Summary
```text
BUG: KMSAN: uninit-value in eth_type_trans+0x6a2/0x9b0 net/ethernet/eth.c:176
 eth_type_trans+0x6a2/0x9b0 net/ethernet/eth.c:176
 __dev_forward_skb2+0x4b1/0x940 net/core/dev.c:2437
 dev_forward_skb_nomtu+0x3b/0xe0 net/core/dev.c:2476
 __bpf_rx_skb net/core/filter.c:2122 [inline]
 __bpf_redirect+0x14d7/0x1760 net/core/filter.c:2204
 bpf_prog_test_run_skb+0x2376/0x3200 net/bpf/test_run.c:1158
```

### Technical Root Cause
- [`eth_type_trans(skb, dev)`](file:///home/user_nuel21/kernel-work/linux-stable/net/ethernet/eth.c#L155-L180) assumes `skb->data` contains an Ethernet frame header of length `ETH_HLEN` (14 bytes).
- During certain BPF redirect and test-run paths into L2 devices, packets without sufficient header bytes reach `__dev_forward_skb2` without a minimum length check (`skb->len < ETH_HLEN`).
- `eth = eth_skb_pull_mac(skb)` pulls `ETH_HLEN`, and reading `eth->h_proto` accesses uninitialized bytes beyond the valid packet buffer.

---

## 5. Reproduction & Verification Workflow

To reproduce and work on any of these tasks locally:

### Step 1: Download the C Reproducer
Download `repro.c` from the syzbot bug report page into your scratch/working folder.

### Step 2: Build the Kernel with Sanitizers
Ensure relevant debug options are enabled in `.config`:
```bash
# General debugging
CONFIG_DEBUG_KERNEL=y
CONFIG_DEBUG_INFO=y
CONFIG_DEBUG_INFO_DWARF_TOOLCHAIN_DEFAULT=y

# Sanitizers & Warnings
CONFIG_UBSAN=y
CONFIG_UBSAN_BOUNDS=y
CONFIG_KASAN=y
CONFIG_KASAN_INLINE=y

# Subsystem specific (e.g. for Bridge/Netfilter)
CONFIG_BRIDGE=y
CONFIG_NETFILTER=y
CONFIG_NF_CONNTRACK=y
CONFIG_NF_CONNTRACK_BRIDGE=y
CONFIG_BRIDGE_NETFILTER=y
```
Compile the kernel:
```bash
make -j$(nproc)
```

### Step 3: Run Reproducer in QEMU
1. Boot the compiled kernel using QEMU with a minimal root filesystem (or syzbot's provided Debian disk image):
   ```bash
   qemu-system-x86_64 \
       -m 2G -smp 2 \
       -kernel arch/x86/boot/bzImage \
       -append "console=ttyS0 root=/dev/sda earlyprintk=serial" \
       -hda rootfs.img \
       -nographic
   ```
2. Inside the VM, compile and execute the reproducer:
   ```bash
   gcc -o repro repro.c -lpthread -static
   ./repro
   ```
3. Verify that the expected warning/UBSAN trace is triggered on the console.
4. Apply the proposed patch, recompile `bzImage`, and re-run `./repro` to verify that the bug is resolved without introducing regressions.
