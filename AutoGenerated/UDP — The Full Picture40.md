# UDP — The Full Picture

## What it is
UDP (User Datagram Protocol) is a minimal, connectionless transport protocol defined in **RFC 768** that provides **datagram** delivery over IP with no handshake, no sequencing, no retransmission, and no flow control. It adds only **port multiplexing** and an optional **checksum** atop raw IP packets.

## Why it matters
UDP is the foundation for **DNS, DHCP, NTP, SNMP, syslog, RIP, QUIC, DTLS, WebRTC, and real-time media** — any latency-sensitive or broadcast/multicast workload where head-of-line blocking or connection overhead is unacceptable.

## How it actually works

### Datagram structure (8-byte header)
```
 0      7 8     15 16    23 24    31
+--------+--------+--------+--------+
| Source | Destination | Length | Checksum |
| Port   | Port        |        |          |
+--------+--------+--------+--------+
```
| Field | Size | Value/Range |
|-------|------|-------------|
| Source Port | 16 bits | 0–65535 (0 = no port) |
| Destination Port | 16 bits | 1–65535 |
| Length | 16 bits | Header (8) + data, max **65,535** bytes |
| Checksum | 16 bits | One's complement sum (see below) |

**Maximum payload**: 65,535 − 8 (UDP) − 20 (IPv4) = **65,507 bytes** (IPv4); 65,535 − 8 − 40 = **65,487 bytes** (IPv6). Practical limit is **path MTU** (typically 1500 − 20/40 − 8 = **1472/1452 bytes** payload) to avoid fragmentation.

### Checksum algorithm (RFC 768, RFC 2460 for IPv6)
1. Construct **pseudo-header**:
   - **IPv4** (12 bytes): src IP (4), dst IP (4), zero (1), protocol=17 (1), UDP length (2)
   - **IPv6** (40 bytes): src IP (16), dst IP (16), UDP length (4), next header=17 (3), zero (1)
2. Append UDP header + data (pad to even length with zero byte)
3. Compute **16-bit one's complement sum** of all 16-bit words
4. Take **one's complement** of result → checksum field
5. **Result 0x0000 transmitted as 0xFFFF** (all-ones) to distinguish from "checksum disabled" (IPv4 only; IPv6 **requires** checksum)

**IPv4**: Checksum optional (value 0 = disabled). **IPv6**: Mandatory (no header checksum in IPv6).

### Socket API (POSIX / Linux)
```c
int sockfd = socket(AF_INET, SOCK_DGRAM, 0);  // or AF_INET6
// Optional: enable broadcast
int on = 1; setsockopt(sockfd, SOL_SOCKET, SO_BROADCAST, &on, sizeof(on));
// Optional: receive destination address / interface (IP_PKTINFO / IPV6_PKTINFO)
setsockopt(sockfd, IPPROTO_IP, IP_PKTINFO, &on, sizeof(on));
// Optional: receive ICMP errors (port unreachable, etc.)
setsockopt(sockfd, SOL_IP, IP_RECVERR, &on, sizeof(on));

sendto(sockfd, buf, len, 0, (struct sockaddr*)&dst, sizeof(dst));
recvfrom(sockfd, buf, len, 0, (struct sockaddr*)&src, &srclen);
// Or recvmsg() with CMSG for PKTINFO/ERRQUEUE
```

### Key protocol behaviors
- **No implicit binding**: `sendto()` on unbound socket → kernel assigns ephemeral port (range `/proc/sys/net/ipv4/ip_local_port_range`, default **32768–60999**)
- **No connection state**: Each `sendto`/`recvfrom` independent; `connect()` only filters traffic (binds peer address in kernel, enables `send`/`recv` without address args, delivers ICMP errors to socket)
- **ICMP Port Unreachable (Type 3 Code 3)**: Delivered to socket **only if** `connect()` called or `IP_RECVERR` enabled; otherwise silently dropped
- **Fragmentation**: IP layer fragments oversized datagrams; **any fragment loss = entire datagram lost** (no partial delivery). IPv6: **no router fragmentation** — sender must perform PMTUD (Packetization Layer Path MTU Discovery, RFC 8899) or limit to 1280 bytes (IPv6 minimum MTU)
- **Multicast**: `IP_ADD_MEMBERSHIP` / `IPV6_JOIN_GROUP`; TTL controlled via `IP_MULTICAST_TTL` / `IPV6_MULTICAST_HOPS`
- **UDP-Lite (RFC 3828)**: Partial checksum coverage via `IPPROTO_UDPLITE` (Linux) / `SOL_UDPLITE` `UDPLITE_SEND_CSCOV` / `UDPLITE_RECV_CSCOV` — useful for error-tolerant media

### Common well-known ports (IANA)
| Port | Service | RFC |
|------|---------|-----|
| 53 | DNS | 1035 |
| 67/68 | DHCP (server/client) | 2131 |
| 123 | NTP | 5905 |
| 161/162 | SNMP (agent/trap) | 1157 |
| 514 | Syslog | 5424 |
| 520 | RIP | 1058 |
| 631 | IPP (printing) | 2911 |
| 1900 | SSDP (UPnP) | — |
| 5353 | mDNS | 6762 |
| 4789 | VXLAN | 7348 |
| 8472 | Geneve | 8926 |

## Architecture / flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Sock as UDP Socket (kernel)
    participant IP as IP Layer
    participant Net as Network

    App->>Sock: sendto(buf, len, dst_addr)
    Sock->>Sock: Allocate skb, fill UDP header (src/dst port, len, checksum)
    Sock->>IP: ip_queue_xmit(skb, dst_ip)
    IP->>IP: Route lookup, PMTU check, fragment if needed
    IP->>Net: Transmit frame(s)
    Net-->>IP: Receive frame(s)
    IP->>IP: Reassemble fragments (if any)
    IP->>Sock: udp_rcv(skb) → checksum validate → queue to socket receive buffer
    Sock->>App: recvfrom(buf, len, src_addr) / recvmsg() with CMSG
```

## Key terms
- **Datagram** — Self-contained, independent packet with no sequencing or connection context
- **Pseudo-header** — Synthetic header (IP addresses, protocol, length) included in checksum to detect misdelivery
- **One's complement sum** — 16-bit addition with end-around carry; used for UDP/IP checksums
- **PMTUD** — Path MTU Discovery; sender learns max non-fragmenting packet size via ICMP "Packet Too Big"
- **Ephemereal port** — Short-lived source port auto-assigned by kernel from `ip_local_port_range`
- **UDP-Lite** — Variant with configurable checksum coverage length for error-resilient payloads

## Example
```bash
# Capture UDP DNS query/response showing header fields
tcpdump -i eth0 -nn -v udp port 53 -c 2
# Output shows: IP src/dst, UDP src/dst port, length, checksum 0xXXXX (correct/incorrect)
```
Demonstrates on-wire UDP header inspection: source/destination ports, length (header+data), and checksum validation.

## Common mistakes
- **Assuming checksum is always validated**: IPv4 allows zero checksum (disabled); middleboxes may corrupt payload silently
- **Ignoring ICMP errors**: Without `connect()` or `IP_RECVERR`, "Port Unreachable" never reaches application — silent blackhole
- **Sending > PMTU without PMTUD**: Causes fragmentation; **any fragment loss = total datagram loss**; IPv6 routers **drop** oversized packets
- **Treating `recvfrom` as atomic for large buffers**: Kernel copies up to `SO_RCVBUF` (default ~212 KB); datagrams larger than buffer are **silently discarded** (no error)

## Lesser-known internals
- **Receive buffer accounting**: `SO_RCVBUF` counts **skb overhead** (~256 bytes/skb) + payload; effective datagram capacity ≈ `(SO_RCVBUF - overhead) / datagram_count`. `net.core.rmem_max` caps `setsockopt` value
- **UDP checksum offload**: NICs compute/validate checksum in hardware; `ethtool -K eth0 rx-checksumming tx-checksumming on` — kernel skips software checksum when `CHECKSUM_PARTIAL`/`CHECKSUM_UNNECESSARY` flags set
- **RSS (Receive Side Scaling) for UDP**: Linux 4.1+ distributes UDP flows across CPU queues via **4-tuple hash** (src/dst IP/port); `SO_ATTACH_REUSEPORT_CBPF` / `SO_REUSEPORT` enables user-space load balancing (e.g., DNS servers)

## Topics to explore further
- **QUIC (RFC 9000)** — Reliable, encrypted, multiplexed transport built on UDP; replaces TCP+TLS for HTTP/3
- **DTLS (RFC 6347)** — TLS record layer adapted for datagram transport; used by WebRTC, CoAP, VPNs
- **DCCP (RFC 4340)** — Datagram Congestion Control Protocol; congestion-controlled unreliable transport (rarely deployed)
- **PMTUD / PLPMTUD (RFC 8899)** — Techniques for discovering path MTU without fragmentation; critical for high-throughput UDP

## Learn next
- **TCP — The Full Picture** — Connection-oriented counterpart; head-of-line blocking, flow/congestion control, state machine
- **IP Fragmentation & PMTUD** — How oversized packets traverse networks; ICMP "Packet Too Big" handling, IPv6 differences
- **Socket Programming Internals** — `struct sock`, `sk_buff`, receive queues, `epoll`/`io_uring` integration for high-performance UDP servers