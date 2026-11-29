# TCP — The Full Picture

## What it is
TCP (Transmission Control Protocol) is a connection-oriented, reliable, byte-stream transport protocol defined in RFC 793 that provides in-order delivery, flow control, congestion control, and error detection over IP networks. It establishes logical connections via a three-way handshake and manages state machines at both endpoints to guarantee data integrity and sequencing.

## Why it matters
Every networked application relies on TCP's guarantees — HTTP/1.1, HTTP/2, gRPC, database protocols, SSH, and TLS all run atop TCP; understanding its mechanics is essential for debugging latency, throughput, connection storms, and production outages.

## How it actually works

### Segment structure (RFC 793, RFC 7323)
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Data |           |U|A|P|R|S|F|                               |
| Offset| Reserved  |R|C|S|S|Y|I|            Window Size        |
|       |           |G|K|H|T|N|N|                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |         Urgent Pointer        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options (variable)                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      Data (variable)                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Fixed header: 20 bytes minimum, 60 bytes maximum (with options).**
- **Source/Destination Port**: 16-bit each (0–65535)
- **Sequence Number**: 32-bit — byte offset of first data byte in this segment
- **Acknowledgment Number**: 32-bit — next expected byte (valid only if ACK flag set)
- **Data Offset**: 4-bit — header length in 32-bit words (5 = 20 bytes, 15 = 60 bytes)
- **Flags** (6 bits): URG, ACK, PSH, RST, SYN, FIN
- **Window Size**: 16-bit — receive window in bytes (scaled via Window Scale option)
- **Checksum**: 16-bit — ones' complement of ones' complement sum of pseudo-header + TCP header + data
- **Urgent Pointer**: 16-bit — offset from sequence number (only if URG set)

### Key options (RFC 7323, RFC 1323, RFC 1072)
| Option | Kind | Length | Purpose |
|--------|------|--------|---------|
| MSS | 2 | 4 | Maximum Segment Size (typically 1460 for Ethernet MTU 1500) |
| Window Scale | 3 | 3 | Shift count (0–14) to scale 16-bit window to 32-bit (max 1 GiB) |
| SACK Permitted | 4 | 2 | Enable Selective Acknowledgment (RFC 2018) |
| SACK | 5 | variable | Report non-contiguous received blocks |
| Timestamps | 8 | 10 | PAWS (Protection Against Wrapped Sequences) + RTT measurement |
| TCP Fast Open | 34 | variable | Data in SYN (RFC 7413) |

### Connection establishment: Three-way handshake
```
Client                    Server
  |                         |
  |---- SYN, seq=x -------->|
  |                         |
  |<--- SYN+ACK, seq=y, ack=x+1 ---|
  |                         |
  |---- ACK, seq=x+1, ack=y+1 ---->|
  |                         |
  ESTABLISHED           ESTABLISHED
```
- **SYN** consumes 1 sequence number; **FIN** consumes 1 sequence number
- Initial Sequence Number (ISN) generated per RFC 6528 (cryptographic hash of 4-tuple + counter) to prevent spoofing
- **Simultaneous open**: Both send SYN, both receive SYN, both send SYN+ACK — results in single connection

### Connection termination: Four-way handshake
```
Active closer            Passive closer
  |                         |
  |---- FIN, seq=u -------->|
  |                         |
  |<--- ACK, ack=u+1 -------|
  |      (CLOSE_WAIT)       |
  |                         |
  |<--- FIN, seq=v --------|  (after app closes)
  |                         |
  |---- ACK, ack=v+1 ------>|
  |      (TIME_WAIT)        |
  |                         |
  (2*MSL timeout)        CLOSED
  CLOSED
```
- **TIME_WAIT**: 2 × MSL (Maximum Segment Lifetime) = **60 seconds** (Linux default `net.ipv4.tcp_fin_timeout` = 60, MSL = 30s per RFC 793)
- **SO_LINGER** with `l_onoff=1, l_linger=0` → sends RST instead of FIN (abortive close)
- **SO_REUSEADDR** allows binding to port in TIME_WAIT (server restart)

### Sequence numbers & acknowledgments
- **Byte-stream semantics**: Each byte has a sequence number; SEQ = first byte in segment; ACK = next expected byte
- **Cumulative ACK**: ACK `n` acknowledges all bytes `< n`
- **Delayed ACK** (RFC 1122): Receiver delays ACK up to **200–500 ms** (Linux `net.ipv4.tcp_delack_min`/`max`) hoping to piggyback on data; max 2 segments per ACK
- **SACK** (RFC 2018): Receiver reports non-contiguous blocks via SACK options; sender retransmits only missing segments

### Flow control: Sliding window
- **Receiver window (rwnd)**: Advertised in Window Size field (scaled by Window Scale option)
- **Sender window**: `min(cwnd, rwnd)` — constrained by both congestion and flow control
- **Zero window**: Receiver advertises 0 → sender enters **persist mode**, sends **window probes** (1 byte) at exponential backoff (RFC 1122)
- **Window clamping**: Linux clamps advertised window to `tcp_rmem` sysctl values

### Congestion control (RFC 5681, RFC 8312)
**State machine**: Slow Start → Congestion Avoidance → Fast Recovery → Congestion Avoidance

| Phase | cwnd growth | Trigger |
|-------|-------------|---------|
| Slow Start | `cwnd += MSS` per ACK (exponential) | Start, after RTO, after idle |
| Congestion Avoidance | `cwnd += MSS² / cwnd` per RTT (linear) | `cwnd >= ssthresh` |
| Fast Recovery | `cwnd = ssthresh + 3×MSS`, then CA | 3 duplicate ACKs |
| Timeout | `ssthresh = cwnd/2`, `cwnd = 1 MSS` | RTO expiration |

**Key variables**:
- `cwnd` (congestion window): bytes in flight allowed by congestion control
- `ssthresh` (slow start threshold): boundary between slow start and CA
- `rwnd` (receiver window): flow control limit
- **Flight size**: `unacked = snd_nxt - snd_una`

**Modern algorithms** (pluggable in Linux via `net.ipv4.tcp_congestion_control`):
- **CUBIC** (default since Linux 2.6.19, RFC 8312): `cwnd = C×(t−K)³ + W_max`, RTT-independent, high-BDP friendly
- **BBR** (Bottleneck Bandwidth and RTT, RFC 9803): Model-based, measures `BtlBw` and `RTprop`, avoids loss-based signals
- **Reno** (RFC 5681): Classic AIMD, baseline
- **Vegas**: Delay-based, preemptive

### Retransmission timeout (RTO) calculation (RFC 6298)
```
SRTT ← (1 - α) × SRTT + α × R'        α = 1/8
RTTVAR ← (1 - β) × RTTVAR + β × |SRTT - R'|   β = 1/4
RTO ← SRTT + max(G, 4 × RTTVAR)       G = clock granularity (1 ms Linux)
```
- **Minimum RTO**: 200 ms (Linux `net.ipv4.tcp_rto_min`)
- **Maximum RTO**: 120 s (Linux `net.ipv4.tcp_rto_max`)
- **Karn's algorithm**: RTO not updated for retransmitted segments (ambiguous RTT sample)
- **Exponential backoff**: RTO doubles on each retransmission (max 15 retries → `tcp_retries2` default 15)

### Nagle's algorithm (RFC 896) & interaction with Delayed ACK
- **Rule**: Send new data only if `flight_size < MSS` OR all outstanding data acknowledged
- **Disabled via**: `TCP_NODELAY` socket option (critical for request/response latency)
- **Deadly embrace**: Nagle + Delayed ACK → 200–500 ms latency spikes for small writes

### PAWS (Protection Against Wrapped Sequences) — RFC 7323
- **Problem**: 32-bit sequence space wraps at ~4 GiB; at 10 Gbps, wraps in ~3.4 seconds
- **Solution**: Timestamp option (TSval, TSEcho) provides 32-bit monotonic clock; receiver rejects segments with `TSval < TS_recent` (unless RST)
- **Requirement**: Window Scale option must be negotiated

### Urgent data (URG flag + Urgent Pointer)
- **RFC 793**: Urgent pointer = offset from current sequence number to last urgent byte
- **BSD interpretation** (Linux default): Urgent pointer points to byte **after** last urgent byte
- **SO_OOBINLINE**: Controls whether urgent data delivered in-band or via `MSG_OOB` flag
- **Rarely used correctly**; mostly historical (Telnet interrupt)

### TCP checksum
- **Pseudo-header** (12 bytes): Source IP, Dest IP, Zero, Protocol (6), TCP Length
- **Algorithm**: Ones' complement sum of 16-bit words; final complement
- **Offload**: NIC hardware checksum (TX/RX) via `ethtool -K eth0 tx on rx on`
- **IPv6**: Pseudo-header uses 128-bit addresses, next header = 6

### Linux kernel tunables (selected, `/proc/sys/net/ipv4/`)
| Parameter | Default | Purpose |
|-----------|---------|---------|
| `tcp_rmem` | `4096 131072 6291456` | min, default, max receive buffer (bytes) |
| `tcp_wmem` | `4096 16384 4194304` | min, default, max send buffer (bytes) |
| `tcp_max_syn_backlog` | 1024 | SYN queue length (SYN_RECV state) |
| `tcp_synack_retries` | 5 | SYN+ACK retransmits before giving up |
| `tcp_retries2` | 15 | Data retransmits before killing connection |
| `tcp_keepalive_time` | 7200 | Idle seconds before keepalive probes |
| `tcp_keepalive_intvl` | 75 | Interval between keepalive probes |
| `tcp_keepalive_probes` | 9 | Probes before declaring dead |
| `tcp_tw_reuse` | 0 | Allow TIME_WAIT reuse for new connections (client) |
| `tcp_fastopen` | 1 | Enable TFO (bitmask: 1=client, 2=server) |

## Architecture / flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Connection Establishment
    C->>S: SYN (seq=ISN_c, MSS=1460, WS=7, SACK_PERM, TS)
    S->>C: SYN+ACK (seq=ISN_s, ack=ISN_c+1, MSS=1460, WS=7, SACK_PERM, TS)
    C->>S: ACK (seq=ISN_c+1, ack=ISN_s+1)
    Note over C,S: Data Transfer (bidirectional)
    C->>S: DATA (seq=ISN_c+1, len=1000)
    S->>C: ACK (ack=ISN_c+1001)
    S->>C: DATA (seq=ISN_s+1, len=500)
    C->>S: ACK (ack=ISN_s+501)
    Note over C,S: Connection Termination (active close by client)
    C->>S: FIN (seq=ISN_c+1001)
    S->>C: ACK (ack=ISN_c+1002)
    S->>C: FIN (seq=ISN_s+501)
    C->>S: ACK (ack=ISN_s+502)
    Note over C: TIME_WAIT (2*MSL = 60s)
```

## Key terms
**MSS (Maximum Segment Size)** — Largest TCP payload per segment; typically 1460 bytes (1500 MTU - 20 IP - 20 TCP), negotiated in SYN.
**cwnd (Congestion Window)** — Sender-side limit on bytes in flight imposed by congestion control; distinct from receiver window.
**rwnd (Receiver Window)** — Flow-control limit advertised by receiver in Window Size field (scaled by Window Scale option).
**SACK (Selective Acknowledgment)** — Option allowing receiver to acknowledge non-contiguous data blocks, reducing unnecessary retransmissions.
**RTO (Retransmission Timeout)** — Dynamically calculated timeout for unacknowledged data; based on smoothed RTT and variance per RFC 6298.
**TIME_WAIT** — State held by active closer for 2×MSL (60s) to handle delayed segments and ensure passive closer received final ACK.

## Example
```c
// Linux: Disable Nagle's algorithm for low-latency request/response
int sock = socket(AF_INET, SOCK_STREAM, 0);
int flag = 1;
setsockopt(sock, IPPROTO_TCP, TCP_NODELAY, &flag, sizeof(flag));
// Demonstrates: TCP_NODELAY bypasses Nagle's algorithm, critical for RPC latency
```

## Common mistakes
- **Assuming `send()` = packet sent**: `send()` copies to kernel send buffer; actual transmission depends on cwnd, rwnd, Nagle, and pacing.
- **Ignoring `TCP_NODELAY` for request/response**: Small writes + Delayed ACK = 200–500 ms tail latency per RPC.
- **Setting `SO_LINGER` with `l_linger=0` on servers**: Sends RST on close, breaking client-side connection reuse and obscuring errors.
- **Treating `recv()` return value as message boundary**: TCP is a byte stream; application must implement framing (length prefix, delimiter, etc.).

## Lesser-known internals
- **TCP_NOTSENT_LOWAT** (Linux 3.12+): Socket option to limit unsent bytes in kernel buffer; enables application-level backpressure before `send()` blocks — critical for HTTP/2 flow control.
- **TLP (Tail Loss Probe)** (RFC 8985): After 2×RTO with no ACK, sends probe segment (new data or retransmit) to trigger Fast Recovery instead of waiting for RTO; reduces tail latency.
- **RACK (Recent Acknowledgment)** (RFC 8985): Replaces 3-dupACK threshold with time-based detection; marks segments lost if not ACKed within `RTT/4` after a later segment is SACKed — faster recovery on reordering.

## Topics to explore further
- **QUIC (RFC 9000)**: UDP-based transport with TLS 1.3, streams, 0-RTT, and pluggable congestion control — solves head-of-line blocking and middlebox ossification.
- **TCP BBR v2/v3**: Model-based congestion control measuring bottleneck bandwidth and RTT; replaces loss-based signals with pacing and probe-RTT phases.
- **MPTCP (Multipath TCP, RFC 8684)**: Single TCP connection across multiple paths/interfaces; subflow management, scheduler, and congestion control coupling.

## Learn next
- **TLS 1.3** — Runs atop TCP; 0-RTT, encrypted SNI, and handshake latency directly impacted by TCP handshake and congestion control.
- **HTTP/2 & HTTP/3** — HTTP/2 multiplexing over single TCP connection suffers head-of-line blocking; HTTP/3 moves to QUIC to eliminate it.
- **Linux kernel networking** — `tcp_probe`, `ss -ti`, `tcptrace`, and eBPF tools (bpftrace, bcc) for observing TCP internals in production.