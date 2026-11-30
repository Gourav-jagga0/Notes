# TCP Options & Tuning

## What it is
TCP options are variable-length fields in the TCP header (beyond the fixed 20 bytes) that negotiate capabilities and carry control data during connection establishment and data transfer. They enable **MSS** (Maximum Segment Size), **Window Scaling**, **SACK** (Selective Acknowledgment), and **Timestamps** (PAWS/RTT measurement), each identified by a 1-byte **Kind** field followed by a 1-byte **Length** and option-specific data.

## Why it matters
Default TCP behavior (no options) caps throughput at 65,535 bytes in flight and cannot recover efficiently from multiple losses per window — both fatal for high-BDP paths (e.g., 10 Gbps cross-continent links) and lossy wireless. Proper option negotiation and tuning directly determine achievable throughput, loss recovery latency, and RTT estimation accuracy.

## How it actually works

### Option format and negotiation
TCP options occupy the **variable-length option field** (offset 20–60 bytes) in the header. Each option uses **TLV encoding**: Kind (1 byte), Length (1 byte, includes Kind+Length), Data (Length-2 bytes). **Kind 0** (EOL) and **Kind 1** (NOP) are single-byte padding/alignment. All other options **must** be negotiated in the **SYN** and **SYN-ACK** packets; options sent in non-SYN segments are ignored unless previously negotiated.

| Kind | Name | Length | Data | RFC |
|------|------|--------|------|-----|
| 2 | MSS | 4 | 16-bit MSS value (big-endian) | 793, 879 |
| 3 | Window Scale | 3 | 8-bit shift.cnt (0–14) | 1323, 7323 |
| 4 | SACK Permitted | 2 | (none) | 2018, 6675 |
| 5 | SACK | 2+8n | n × (left edge, right edge) 32-bit pairs | 2018, 6675 |
| 8 | Timestamps | 10 | TSval (32-bit), TSecr (32-bit) | 1323, 7323 |

**Negotiation rules**:
- **MSS**: Sent only in SYN. Value = min(interface MTU - 40, 65495). Typical Ethernet: **1460** (1500 - 20 IP - 20 TCP). IPv6: **1440** (1500 - 40 IPv6 - 20 TCP).
- **Window Scale**: Sent only in SYN. Shift count **0–14**; effective window = `rcv_wnd << shift.cnt`. Max scaled window = **1,073,725,440** bytes (65535 << 14). Both ends must send the option for scaling to activate.
- **SACK Permitted**: Sent only in SYN. Enables Kind 5 SACK blocks in subsequent ACKs. No data in SYN.
- **Timestamps**: Sent only in SYN. If both ends offer, **PAWS** (Protection Against Wrapped Sequence) activates: segments with `SEG.TSval < rcv.TS_recent` are discarded as old duplicates. Also enables **RTTM** (RTT Measurement) via `TSecr` echo.

### MSS clamping and PMTUD interaction
MSS announced in SYN is **not** a hard limit — the sender must respect the **Path MTU** discovered via ICMP Packet Too Big (IPv4) or ICMPv6 Packet Too Big (IPv6). Linux `tcp_mtu_probing=1` (RFC 4821) enables **PLPMTUD** (Packetization Layer PMTUD) using probe packets when ICMP is blocked. The effective send MSS = `min(announced MSS, PMTU - 40/60)`.

### Window Scaling mechanics
- Shift count is **fixed at SYN exchange**; cannot change mid-connection.
- `rcv_wnd` in TCP header remains 16-bit; **true window** = `header.wnd << shift.cnt`.
- **Zero-window probes** persist with scaled windows; the probe carries 1 byte of data to elicit a window update.
- **Autotuning** (Linux `tcp_moderate_rcvbuf`, `tcp_rmem`): kernel dynamically grows `rcvbuf` up to `tcp_rmem[2]` (max), advertising scaled window accordingly. `net.ipv4.tcp_window_scaling=1` (default on).

### SACK operation
- **SACK blocks** (Kind 5) carried in **ACK packets** (not SYN). Each block: `left_edge` (inclusive), `right_edge` (exclusive) — both 32-bit sequence numbers.
- Max **3 blocks** per ACK (24 bytes data + 2 bytes kind/len = 26 bytes; fits in 40-byte option space with timestamps).
- **SACK Permitted** (Kind 4) in SYN only advertises willingness; actual blocks use Kind 5.
- **Fast Recovery with SACK** (RFC 6675): `pipe` = outstanding data = `snd_nxt - snd_una - sacked_bytes + retransmitted_bytes`. Retransmit when `pipe < cwnd` and data is marked lost via SACK gaps.

### Timestamps and PAWS
- **TSval**: sender's timestamp clock (typically 1 ms–1 s resolution, monotonic). **TSecr**: echo of peer's last TSval (valid only when ACK bit set).
- **PAWS check**: on receive, if `SEG.TSval < ts_recent` and `SEG.seq` in window → drop as old duplicate. `ts_recent` updated only for segments with valid TSval and `SEG.seq >= rcv_nxt`.
- **RTT measurement**: `RTT = now - TSecr` when ACK arrives. Used for **RTO** calculation (Jacobson/Karels algorithm: `SRTT`, `RTTVAR`, `RTO = SRTT + 4*RTTVAR`).
- **Timestamp clock** must not wrap within **PAWS window** (24 days at 1 ms tick, 68 years at 1 µs). Linux uses 1 ms (`tcp_timestamps=1` default).

### Option ordering in SYN (Linux)
```
Kind 2 (MSS) → Kind 3 (WScale) → Kind 4 (SACK Permitted) → Kind 8 (Timestamps) → NOP padding
```
Order matters for middlebox compatibility; some firewalls drop SYN with options > 40 bytes or non-standard ordering.

## Architecture / flow

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Note over Client,Server: Active Open
    Client->>Server: SYN, MSS=1460, WS=7, SACK Perm, TSval=1234
    Note right of Client: Options negotiated in SYN
    Server->>Client: SYN-ACK, MSS=1460, WS=7, SACK Perm, TSval=5678, TSecr=1234
    Note left of Server: Echo client TSval in TSecr
    Client->>Server: ACK, TSval=1235, TSecr=5678
    Note over Client,Server: Connection Established
    loop Data Transfer
        Client->>Server: DATA, TSval=1236
        Server->>Client: ACK, TSval=5679, TSecr=1236, SACK blocks (if loss)
    end
```

## Key terms
**Kind** — 1-byte option identifier (0=EOL, 1=NOP, 2=MSS, 3=Window Scale, 4=SACK Permitted, 5=SACK, 8=Timestamps).  
**Shift.cnt** — 8-bit value (0–14) in Window Scale option; true receive window = `header.wnd << shift.cnt`.  
**TSval/TSecr** — 32-bit timestamp value and timestamp echo reply in Timestamps option; enable PAWS and RTT measurement.  
**SACK block** — Pair of 32-bit sequence numbers (left edge inclusive, right edge exclusive) reporting a contiguous received range.  
**PAWS** — Protection Against Wrapped Sequence; uses timestamps to reject old duplicate segments when sequence space wraps.  
**BDP** — Bandwidth-Delay Product; `bandwidth (bits/sec) × RTT (sec) / 8` = bytes in flight needed to fill the pipe.

## Example
```bash
# Linux sysctl: enable all modern TCP options (defaults on modern kernels)
net.ipv4.tcp_timestamps = 1
net.ipv4.tcp_sack = 1
net.ipv4.tcp_window_scaling = 1
net.ipv4.tcp_mtu_probing = 1          # PLPMTUD for ICMP-blackholed paths
net.ipv4.tcp_rmem = 4096 87380 6291456  # min, default, max receive buffer (bytes)
net.ipv4.tcp_wmem = 4096 65536 6291456  # min, default, max send buffer
```
Demonstrates kernel knobs controlling option negotiation and buffer autotuning for high-BDP paths.

## Common mistakes
- **Assuming MSS = MTU - 40 always** — ignores IPv6 (60 bytes overhead), PPPoE (8 bytes), IPsec ESP (variable), and PMTU black holes; use `tcp_mtu_probing=1`.
- **Setting `tcp_window_scaling=0` to "fix" middlebox bugs** — caps window at 64 KiB, killing throughput on any path > ~5 Mbps × 100 ms RTT; instead fix the middlebox or use `tcp_no_metrics_save=1` to avoid caching bad path MTU.
- **Believing SACK retransmits only the missing segment** — RFC 6675 retransmits **one segment per ACK** (or per `reordering` threshold); multiple losses need multiple RTTs without FACK/Forward Acknowledgment.
- **Ignoring timestamp wrap** — on 1 GHz timestamp clocks (some embedded), PAWS window shrinks to **4.29 seconds**; sequence wrap at 10 Gbps takes **3.4 seconds** — PAWS fails silently.

## Lesser-known internals
- **MSS option is not echoed** — the SYN-ACK carries the **server's** MSS, not the client's; each direction uses its own announced MSS. Asymmetric MSS is valid and common (e.g., server behind VPN with lower MTU).
- **Window Scale shift.cnt is not symmetric** — client and server may advertise different shift counts; each direction scales independently. `shift.cnt=14` on one side, `0` on the other is legal.
- **SACK blocks are cumulative but not mandatory** — receiver **may** omit SACK blocks even with SACK Permitted; sender must handle pure cumulative ACKs. Linux `tcp_sack=1` enables generation; `tcp_dsack=1` (default) adds **D-SACK** (duplicate SACK) for spurious retransmission detection.
- **Timestamps on retransmissions** — RFC 7323: retransmitted segments **must** carry a **new TSval** (current clock), not the original; TSecr echoes peer's last TSval. This prevents PAWS from discarding legitimate retransmits as "old."

## Topics to explore further
- **TCP Fast Open (TFO, RFC 7413)** — data in SYN/SYN-ACK using cookies; interacts with MSS/options negotiation.
- **MPTCP (Multipath TCP, RFC 8684)** — option negotiation for subflow creation; uses TCP option Kind 30 (MP_CAPABLE).
- **TCP-AO (Authentication Option, RFC 5925)** — replaces MD5 Signature Option (Kind 19) for BGP/long-lived connections.
- **RACK/TLP (Recent ACKnowledgment / Tail Loss Probe, RFC 8985)** — modern loss detection replacing dupack counting; depends on SACK and timestamps.

## Learn next
- **Congestion Control Algorithms (CUBIC, BBR, Vegas)** — directly consumes the window scaled by options; BBR uses RTT from timestamps.
- **QUIC Transport Protocol** — reimplements TCP options (MSS, flow control, ACK frames, timestamps) in userspace over UDP; understanding TCP options clarifies QUIC design choices.
- **Linux TCP Internals (sk_buff, tcp_sock, congestion_ops)** — kernel data structures where option state (rcv_wscale, snd_wscale, ts_recent, sack_blocks) lives and is manipulated.