# TCP vs UDP — When to Use Each

## What it is
TCP (Transmission Control Protocol, RFC 793) provides reliable, ordered, byte-stream delivery over IP with flow control, congestion control, and connection state. UDP (User Datagram Protocol, RFC 768) provides minimal, connectionless, best-effort datagram delivery with no ordering, retransmission, or flow control guarantees.

## Why it matters
Every networked application must choose between reliability/latency tradeoffs at the transport layer; this decision fundamentally shapes protocol design, error handling, and performance characteristics across gaming, streaming, DNS, and distributed systems.

## How it actually works

### TCP internals
**Connection establishment (3-way handshake):**
1. Client sends `SYN` (seq=x, win=65535, MSS=1460, SACK_PERM, TSopt, WS=7)
2. Server responds `SYN-ACK` (seq=y, ack=x+1, win=65535, MSS=1460, SACK_PERM, TSopt, WS=7)
3. Client sends `ACK` (seq=x+1, ack=y+1)

**Sequence/acknowledgment mechanics:**
- 32-bit sequence numbers track byte offsets, not packets
- ACK number = next expected byte (cumulative acknowledgment)
- Window scaling (RFC 1323): 14-bit shift count in SYN allows windows up to 1 GB (65535 × 2^14)
- Selective Acknowledgment (SACK, RFC 2018): receiver reports non-contiguous blocks via TCP options

**Congestion control (RFC 5681 / RFC 8312):**
- **Slow start**: cwnd += 1 MSS per ACK (exponential growth) until ssthresh
- **Congestion avoidance**: cwnd += 1 MSS per RTT (additive increase)
- **Fast retransmit**: 3 duplicate ACKs → retransmit without RTO expiry
- **Fast recovery**: cwnd = ssthresh + 3 MSS, then congestion avoidance
- **RTO calculation**: SRTT + 4×RTTVAR (Jacobson/Karels algorithm, RFC 6298), min 1s (Linux), max 120s
- **CUBIC (default Linux since 2.6.19)**: cubic function of time since last congestion event, RTT-fair

**Flow control:**
- Receiver advertises `rwnd` in every ACK (16-bit, scaled by window scale option)
- Sender window = min(cwnd, rwnd)
- Zero-window probing: persistent timer (exponential backoff, 5s–240s) sends 1-byte probes

**Connection termination (4-way):**
1. Active closer sends `FIN` (seq=u)
2. Passive sends `ACK` (ack=u+1), enters `CLOSE_WAIT`
3. Passive sends `FIN` (seq=v)
4. Active sends `ACK` (ack=v+1), enters `TIME_WAIT` (2×MSL = 60s default)

**Default ports:** TCP/80 (HTTP), TCP/443 (HTTPS), TCP/22 (SSH), TCP/5432 (PostgreSQL), TCP/3306 (MySQL)

### UDP internals
**Header (8 bytes fixed):**
```
 0      7 8     15 16    23 24    31
+--------+--------+--------+--------+
| Source | Destination | Length | Checksum |
| Port   | Port        |        |          |
+--------+--------+--------+--------+
```
- Length: UDP header + data (min 8, max 65535 bytes)
- Checksum: pseudo-header (src/dst IP, protocol=17, UDP length) + UDP header + data, ones-complement sum; 0x0000 means "no checksum" (IPv4 only)

**No connection state, no sequencing, no flow control, no congestion control.**
- Application handles fragmentation (IP layer fragments > MTU, but IPv6 requires path MTU discovery)
- Maximum practical payload: 1472 bytes (1500 MTU - 20 IPv4 - 8 UDP) or 1452 bytes (IPv6)

**Default ports:** UDP/53 (DNS), UDP/67/68 (DHCP), UDP/123 (NTP), UDP/161/162 (SNMP), UDP/500/4500 (IPsec/IKE)

### Reliability tradeoffs quantified
| Property | TCP | UDP |
|----------|-----|-----|
| Header overhead | 20–60 bytes | 8 bytes |
| Min RTT for data | 1.5 RTT (handshake) | 0 RTT |
| Head-of-line blocking | Yes (stream) | No (datagram) |
| Congestion control | Mandatory (CUBIC/BBR) | None (app responsibility) |
| NAT traversal | Harder (stateful) | Easier (stateless, hole punching) |
| Max throughput (100ms RTT, 1% loss) | ~1.2 Mbps (Mathis formula) | Unlimited (app-controlled) |

**Mathis formula (TCP throughput upper bound):**
```
Throughput ≤ (MSS / RTT) × (1 / √p)
```
where p = packet loss rate. At 1% loss, 1500-byte MSS, 100ms RTT: ~1.2 Mbps.

## Architecture / flow

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Note over Client,Server: TCP Connection Establishment
    Client->>Server: SYN (seq=x, win=65535, MSS=1460, WS=7, SACK, TS)
    Server->>Client: SYN-ACK (seq=y, ack=x+1, win=65535, MSS=1460, WS=7, SACK, TS)
    Client->>Server: ACK (seq=x+1, ack=y+1)
    Note over Client,Server: Data Transfer
    Client->>Server: PSH+ACK (seq=x+1, len=1460)
    Server->>Client: ACK (ack=x+1461, win=65535)
    Note over Client,Server: Congestion Event (3 DupACKs)
    Client->>Server: PSH+ACK (seq=x+1461, len=1460)
    Server->>Client: ACK (ack=x+1461)  %% DupACK 1
    Client->>Server: PSH+ACK (seq=x+2921, len=1460)
    Server->>Client: ACK (ack=x+1461)  %% DupACK 2
    Client->>Server: PSH+ACK (seq=x+4381, len=1460)
    Server->>Client: ACK (ack=x+1461)  %% DupACK 3 → Fast Retransmit
    Client->>Server: PSH+ACK (seq=x+1461, len=1460)  %% Retransmit
    Server->>Client: ACK (ack=x+5841)  %% Cumulative ACK
    Note over Client,Server: Connection Termination
    Client->>Server: FIN+ACK (seq=u)
    Server->>Client: ACK (ack=u+1)
    Server->>Client: FIN+ACK (seq=v)
    Client->>Server: ACK (ack=v+1)  %% TIME_WAIT starts
```

## Key terms
**MSS (Maximum Segment Size)** — Largest TCP payload per segment (typically 1460 bytes for Ethernet IPv4), negotiated in SYN.
**cwnd (Congestion Window)** — Sender-side limit on in-flight bytes, adjusted by congestion control algorithm.
**rwnd (Receive Window)** — Receiver-advertised buffer space, scaled by window scale option.
**RTO (Retransmission Timeout)** — Dynamic timeout for unacknowledged segments, computed from SRTT and RTTVAR.
**TIME_WAIT** — 2×MSL (60s) state after active close to handle delayed packets and prevent port reuse collisions.
**Pseudo-header** — IPv4/IPv6 source/destination addresses, protocol, and length included in UDP/TCP checksum calculation.

## Example
```python
# TCP: explicit connection, stream semantics
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)  # Disable Nagle
s.connect(("192.0.2.1", 443))
s.sendall(b"GET / HTTP/1.1\r\nHost: example.com\r\n\r\n")
data = s.recv(65535)

# UDP: datagram, no connection
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.sendto(b"\x00\x01\x00\x00\x00\x01\x00\x00\x00\x00\x00\x00\x07example\x03com\x00\x00\x01\x00\x01", ("192.0.2.1", 53))
data, addr = s.recvfrom(4096)
```
Demonstrates TCP_NODELAY for latency-sensitive streams and raw DNS query over UDP.

## Common mistakes
- **Assuming TCP preserves message boundaries** — TCP is a byte stream; `send()`/`recv()` calls do not map 1:1 to application messages. Implement framing (length prefix, delimiter, or protocol buffers).
- **Disabling Nagle (TCP_NODELAY) without application-level buffering** — Causes tiny packets (1 byte + 40 byte header), wasting bandwidth and increasing CPU/interrupt load.
- **Using UDP without application-layer congestion control** — Triggers congestion collapse; implement at minimum AIMD or use QUIC/LEDBAT (RFC 6817).
- **Ignoring TIME_WAIT exhaustion on high-connection-rate servers** — `SO_REUSEADDR` on listening socket only; client-side ephemeral port exhaustion requires `tcp_tw_reuse` (Linux) or increasing ephemeral port range (`net.ipv4.ip_local_port_range`).

## Lesser-known internals
- **TCP_DEFER_ACCEPT (Linux)**: Defers `accept()` wakeup until data arrives on SYN-RECEIVED socket, reducing SYN flood surface; default 0 (disabled), set via `setsockopt(IPPROTO_TCP, TCP_DEFER_ACCEPT, seconds)`.
- **UDP checksum offload interaction**: Hardware checksum offload (TX/RX) may skip pseudo-header validation on receive; `ethtool -K eth0 rx off` forces software verification for debugging.
- **TCP_NOTSENT_LOWAT (Linux 4.1+)**: Sets low-water mark for unsent bytes in send buffer; `setsockopt(IPPROTO_TCP, TCP_NOTSENT_LOWAT, 16384)` prevents application from queuing excessive data, reducing bufferbloat.

## Topics to explore further
- **QUIC (RFC 9000)**: UDP-based transport with TLS 1.3, streams, 0-RTT, and pluggable congestion control — solves head-of-line blocking and middlebox ossification.
- **BBR (Bottleneck Bandwidth and RTT)**: Model-based congestion control (RFC 9803) measuring BTL bandwidth and min RTT instead of loss; default in Linux 5.10+, Chrome, YouTube.
- **ECN (Explicit Congestion Notification, RFC 3168)**: IP/TCP flags (ECT/CE) signal congestion before loss; requires router and endpoint support.
- **DTLS (RFC 6347)**: TLS over UDP for datagram security; handles reordering/loss with record sequence numbers and replay windows.

## Learn next
- **QUIC/HTTP/3** — Direct evolution of TCP+TLS over UDP, eliminates head-of-line blocking and reduces connection latency.
- **Congestion control algorithms (CUBIC, BBR, Vegas, Copa)** — Understanding model-based vs loss-based approaches is essential for tuning high-throughput or low-latency paths.
- **Socket buffer tuning (SO_RCVBUF, SO_SNDBUF, net.core.rmem_max, net.ipv4.tcp_rmem)** — Buffer sizing directly interacts with BDP (Bandwidth-Delay Product) and congestion control efficiency.