# TCP 3-Way Handshake

## What it is
The TCP 3-way handshake is the connection establishment procedure defined in RFC 793 that synchronizes **Initial Sequence Numbers (ISNs)** and exchanges **TCP options** between two endpoints before data transfer begins. It transitions both endpoints from `CLOSED` through `SYN_SENT`/`SYN_RCVD` to `ESTABLISHED` state via three segments: `SYN`, `SYN-ACK`, `ACK`.

## Why it matters
Every TCP connection incurs this 1-RTT latency penalty before application data flows, directly impacting connection setup time for HTTP/1.1, HTTP/2, database connections, and any protocol layered on TCP. Understanding its mechanics is essential for diagnosing connection failures, latency anomalies, and SYN flood attacks.

## How it actually works

### Segment exchange and state transitions

| Step | Sender | Segment flags | Seq # | Ack # | Sender state → | Receiver state → |
|------|--------|---------------|-------|-------|----------------|------------------|
| 1 | Client | `SYN=1, ACK=0` | `ISN_c` | — | `CLOSED` → `SYN_SENT` | `LISTEN` → `SYN_RCVD` |
| 2 | Server | `SYN=1, ACK=1` | `ISN_s` | `ISN_c + 1` | `SYN_RCVD` → `ESTABLISHED` | `SYN_SENT` → `ESTABLISHED` |
| 3 | Client | `SYN=0, ACK=1` | `ISN_c + 1` | `ISN_s + 1` | `ESTABLISHED` | `ESTABLISHED` |

**Key mechanics:**
- **SYN consumes 1 sequence number**: The `SYN` flag occupies one byte in the sequence space, so the first data byte uses `ISN + 1`.
- **ACK acknowledges `SYN`**: The acknowledgment number equals peer's `ISN + 1`, confirming receipt of the `SYN`.
- **Simultaneous open**: If both endpoints send `SYN` simultaneously, each transitions `SYN_SENT` → `SYN_RCVD` → `ESTABLISHED` upon receiving the other's `SYN`, then sends `SYN-ACK`. Both `SYN-ACK`s cross; each side processes the peer's `SYN-ACK` as the third handshake step.

### ISN generation (RFC 6528)
Modern kernels generate ISNs using a cryptographic hash to prevent spoofing and connection hijacking:
```
ISN = M + F(local_ip, local_port, remote_ip, remote_port, secret_key)
```
- `M`: 32-bit timer incrementing at 250 kHz (4 µs resolution), wrapping every ~4.77 hours
- `F`: SHA-1 or MD5 truncated to 32 bits, keyed with a per-boot secret
- **Purpose**: Ensures ISNs are unpredictable to off-path attackers while monotonically increasing per-connection to avoid overlap with delayed segments from prior incarnations (RFC 793 §3.3)

### TCP options negotiated in handshake
Options appear only in `SYN` and `SYN-ACK` segments (RFC 7414):

| Option | Kind | Length | Purpose |
|--------|------|--------|---------|
| **MSS** | 2 | 4 bytes | Maximum Segment Size (typically 1460 for Ethernet IPv4, 1440 for IPv6) |
| **Window Scale** | 3 | 3 bytes | Shift count (0–14) for 32-bit window field (RFC 1323) |
| **SACK Permitted** | 4 | 2 bytes | Enables Selective Acknowledgment (RFC 2018) |
| **Timestamps** | 8 | 10 bytes | PAWS (Protection Against Wrapped Sequences) & RTT measurement (RFC 1323) |
| **TCP Fast Open** | 34 | variable | Allows data in `SYN` (RFC 7413) |

**Option negotiation rules**: Both sides must include an option in their `SYN`/`SYN-ACK` for it to be active. Window Scale and Timestamps are symmetric; MSS uses the minimum of both advertised values.

### Retransmission behavior
- **SYN retransmission**: Exponential backoff starting at **1 second** (RFC 6298 §2.1), typically 5–6 retries before `ETIMEDOUT` (Linux default: `tcp_syn_retries = 6`, ~127 seconds total).
- **SYN-ACK retransmission**: Controlled by `tcp_synack_retries` (Linux default: 5), independent of `tcp_syn_retries`.
- **RTO calculation**: Not used for initial `SYN`; fixed 1s initial RTO per RFC 6298 §2.1.

### TIME_WAIT and connection termination
After active close, the endpoint entering `TIME_WAIT` waits **2 × MSL** (Maximum Segment Lifetime). RFC 793 defines MSL = 120 seconds; Linux uses **60 seconds** (`tcp_fin_timeout` affects `FIN_WAIT_2`, not `TIME_WAIT`). This prevents delayed segments from a previous incarnation corrupting a new connection with the same 4-tuple.

## Architecture / flow

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Note over Client,Server: TCP 3-Way Handshake
    Client->>Server: SYN (seq=ISN_c, SYN=1)
    Note right of Client: CLOSED → SYN_SENT
    Note left of Server: LISTEN → SYN_RCVD
    Server->>Client: SYN-ACK (seq=ISN_s, ack=ISN_c+1, SYN=1, ACK=1)
    Note left of Server: SYN_RCVD → ESTABLISHED
    Client->>Server: ACK (seq=ISN_c+1, ack=ISN_s+1, ACK=1)
    Note right of Client: SYN_SENT → ESTABLISHED
    Note over Client,Server: Data transfer begins
```

## Key terms
- **ISN (Initial Sequence Number)** — 32-bit starting sequence number chosen by each endpoint; incremented by 1 for the `SYN` flag.
- **SYN_RCVD** — Server state after receiving `SYN` and sending `SYN-ACK`; holds embryonic connection in the **SYN queue** (half-open connections).
- **SYN queue** — Kernel queue for connections in `SYN_RCVD`; distinct from the **accept queue** for `ESTABLISHED` connections awaiting `accept()`.
- **MSS (Maximum Segment Size)** — Largest TCP payload per segment; advertised in `SYN`/`SYN-ACK`, derived from interface MTU minus IP/TCP headers.
- **Window Scale** — Shift count (0–14) enabling receive windows > 65,535 bytes; negotiated only during handshake.
- **PAWS (Protection Against Wrapped Sequences)** — Timestamp-based mechanism (RFC 1323) to reject old duplicate segments when sequence numbers wrap at high throughput.

## Example
```bash
# Capture handshake with tcpdump: show flags, seq, ack, options
tcpdump -i eth0 -nn -S "tcp[tcpflags] & (tcp-syn|tcp-ack) != 0"
```
Output shows `SYN` (seq=ISN), `SYN-ACK` (seq=ISN, ack=ISN+1), `ACK` (seq=ISN+1, ack=ISN+1) with options `[mss 1460,sackOK,TS val=12345 ecr=0,nop,wscale 7]`.

## Common mistakes
- **Assuming `SYN` doesn't consume a sequence number** — it does; first data byte is `ISN + 1`, not `ISN`.
- **Confusing `tcp_syn_retries` (client) with `tcp_synack_retries` (server)** — they control different sides' retransmission counts and timeouts.
- **Thinking Window Scale can be changed mid-connection** — it is negotiated only in `SYN`/`SYN-ACK`; ignored in subsequent segments.
- **Believing `TIME_WAIT` duration is configurable via `tcp_fin_timeout`** — that controls `FIN_WAIT_2`; `TIME_WAIT` is fixed at 60s (2×MSL) on Linux.

## Lesser-known internals
- **SYN queue vs. accept queue separation**: `SYN_RCVD` connections sit in the **SYN queue** (size: `net.ipv4.tcp_max_syn_backlog`, default 1024). Only after the third `ACK` moves the connection to `ESTABLISHED` does it enter the **accept queue** (size: `somaxconn` / `listen()` backlog). SYN flood attacks fill the SYN queue, not the accept queue.
- **SYN cookies (RFC 4987)**: When SYN queue overflows, kernel encodes connection state into `ISN_s` (using MSS, timestamp, and a secret) instead of allocating queue entry. The `SYN-ACK` carries this encoded ISN; the client's `ACK` allows reconstruction. Enabled via `net.ipv4.tcp_syncookies = 1`.
- **Simultaneous open creates two `SYN_RCVD` entries** — each endpoint allocates a TCB in `SYN_RCVD` upon sending its `SYN`, then transitions to `ESTABLISHED` upon receiving the peer's `SYN`. No `LISTEN` socket is involved on either side.

## Topics to explore further
- **TCP Fast Open (RFC 7413)** — Sends data in initial `SYN` using a cookie, saving 1 RTT for repeat connections.
- **MPTCP (Multipath TCP, RFC 8684)** — Extends handshake with `MP_CAPABLE` option to establish multiple subflows over different paths.
- **TCP congestion control initialization** — `cwnd` starts at 10 MSS (RFC 6928) or 2–4 MSS (older); handshake completes before congestion control engages.

## Learn next
- **TCP state machine (full)** — Covers all 11 states, transitions, and `TIME_WAIT`/`CLOSE_WAIT` nuances that cause production issues.
- **TCP congestion control (CUBIC/BBR)** — Handshake establishes the connection; congestion control governs throughput afterward.
- **TLS 1.3 handshake** — Layered on TCP; its 1-RTT (or 0-RTT) handshake compounds with TCP's 1-RTT for total connection latency.