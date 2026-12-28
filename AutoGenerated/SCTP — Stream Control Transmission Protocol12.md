# SCTP — Stream Control Transmission Protocol

## What it is
SCTP (Stream Control Transmission Protocol) is a reliable, message-oriented transport-layer protocol defined in RFC 4960 that runs directly over IP using protocol number 132. It provides multi-streaming and multi-homing within a single association, offering sequenced delivery within independent logical streams and redundancy across multiple network interfaces.

## Why it matters
Developers encounter SCTP primarily in telecommunications signaling (SIGTRAN, Diameter, M2UA/M3UA/SUA) where transport must survive interface failures, preserve message boundaries, and avoid head-of-line blocking across independent streams.

## How it actually works
SCTP establishes an **association** via a four-way handshake: `INIT`, `INIT-ACK`, `COOKIE-ECHO`, `COOKIE-ACK`. The state-cookie exchange defers state allocation until the peer proves reachability, mitigating SYN-flood style attacks without requiring SYN cookies. An association is identified by a transport address tuple but may include multiple IP addresses per endpoint.

Every SCTP packet begins with a 16-byte common header:
- Source Port: 16 bits
- Destination Port: 16 bits
- Verification Tag: 32 bits
- Checksum: 32 bits (CRC-32c, Castagnoli polynomial)

Following the header are chunks. Each chunk uses a 4-byte header: Chunk Type (8 bits), Chunk Flags (8 bits), Chunk Length (16 bits), then variable Chunk Value. The `DATA` chunk (type 0) carries user messages and contains: TSN (32 bits), Stream Identifier (16 bits), Stream Sequence Number (16 bits), Payload Protocol Identifier (PPID, 32 bits), and user data. DATA chunk flags include Unordered (0x01), Beginning (0x02), and Ending (0x04) for fragmentation and stream ordering control.

The **Transmission Sequence Number (TSN)** is a 32-bit sequence space shared across all streams in an association. It drives cumulative acknowledgment and duplicate detection. The **Stream Sequence Number (SSN)** is a 16-bit per-stream sequence used to enforce ordered delivery within a stream. Streams are negotiated during association setup (Number of Outbound Streams and Number of Inbound Streams in `INIT`/`INIT-ACK`). Loss or reordering in one stream does not block delivery in another, eliminating cross-stream head-of-line blocking.

**Multi-homing** allows an endpoint to bind multiple IP addresses to one association. Addresses are exchanged in `INIT`/`INIT-ACK` address parameters. One address is the primary path; others are secondary. Congestion-control state (cwnd, ssthresh, error count) and RTT estimates are maintained per destination address. `HEARTBEAT` chunks probe idle paths; on primary-path failure, SCTP fails over to a secondary address and may fail back when the primary recovers.

Reliability uses selective repeat via `SACK` chunks, which report a cumulative TSN acknowledgment plus gap blocks for out-of-order data. Retransmission occurs on timeout or after duplicate TSN reports exceed the retransmission threshold. Congestion control follows slow start, congestion avoidance, and fast retransmit/fast recovery, executed independently per destination address. Shutdown is a three-way exchange (`SHUTDOWN`, `SHUTDOWN ACK`, `SHUTDOWN COMPLETE`) after all data is acknowledged.

SCTP performs its own transport-layer fragmentation using the Beginning and Ending flags rather than relying on IP fragmentation. Path MTU discovery is used to size messages. Processing complexity is O(1) amortized per chunk; `SACK` gap-block processing is O(g) where g is the number of gap blocks; per-association state scales O(P) with the number of remote addresses P.

## Architecture / flow
```mermaid
sequenceDiagram
    participant A as Endpoint A
    participant B as Endpoint B
    A->>B: INIT (tag, a_rwnd, streams, initial TSN)
    B->>A: INIT-ACK (tag, a_rwnd, streams, initial TSN, state cookie)
    A->>B: COOKIE-ECHO (state cookie)
    B->>A: COOKIE-ACK
    note over A,B: Association ESTABLISHED
    A->>B: DATA (TSN, stream ID, SSN, payload)
    B->>A: SACK (cumulative TSN ack, gap blocks)
    A->>B: SHUTDOWN
    B->>A: SHUTDOWN ACK
    A->>B: SHUTDOWN COMPLETE
```

## Key terms
- **PPID** — Payload Protocol Identifier; 32-bit field in a `DATA` chunk identifying the upper-layer message type.
- **State Cookie** — opaque blob sent in `INIT-ACK` and returned in `COOKIE-ECHO` to validate the peer before allocating association state.
- **Heartbeat** — `HEARTBEAT` chunk sent on idle destination addresses to measure reachability and round-trip time.
- **Primary Path** — the currently preferred destination address for transmitting data within a multi-homed association.
- **Gap Block** — `SACK` field describing a contiguous range of TSNs received but not yet cumulatively acknowledged.

## Example
```c
#include <sys/socket.h>
#include <netinet/sctp.h>

int fd = socket(AF_INET, SOCK_STREAM, IPPROTO_SCTP);
sctp_sendmsg(fd, "REGISTER", 8, NULL, 0, 0, 2, 0, 0, 0);
```
Demonstrates sending a message on stream 2 using the SCTP sockets API.

## Common mistakes
- Assuming SCTP is encapsulated in UDP or TCP; it uses IP protocol number 132 directly, so middleboxes that only forward TCP/UDP drop it.
- Expecting ordered delivery across all streams; ordering is guaranteed only within a single stream, and only unless the Unordered flag is set.
- Configuring multi-homing expecting automatic load balancing; SCTP uses a primary path and fails over to secondary addresses on failure, it does not inherently spread traffic across all addresses.
- Assuming SCTP associations survive peer IP address changes without rehandshake; the address set is fixed at association setup.

## Lesser-known internals
- SCTP fragments large user messages at the transport layer using the Beginning (B) and Ending (E) flags in the `DATA` chunk header, rather than relying on IP fragmentation; the receiver reassembles using TSN and per-stream sequence state.
- The Verification Tag is direction-specific: each endpoint advertises its own tag during `INIT`/`INIT-ACK`, and every subsequent packet must carry the peer's tag in the common header; mismatched tags are silently dropped.
- `SACK` chunks can be generated independently of new data arrival, such as on a timer, to inform the sender of gap blocks and accelerate loss recovery on idle or high-latency paths.

## Topics to explore further
- PR-SCTP (RFC 3758) — partial reliability semantics for abandoning delayed messages.
- SIGTRAN and Diameter over SCTP — telecom signaling transport and application-layer mapping.
- NAT and firewall traversal for IP protocol 132 — middlebox behavior and encapsulation options.
- SCTP socket extensions — `sctp_sendmsg`, `sctp_recvmsg`, and `struct sctp_sndrcvinfo` for advanced stream and notification control.

## Learn next
- TCP congestion control — SCTP reuses slow start, congestion avoidance, and fast recovery but tracks state per destination address.
- QUIC — user-developer transport that provides multi-streaming and connection migration over UDP, solving similar problems to SCTP.
- BGP — inter-domain routing protocol that benefits from transport redundancy and multi-homing concepts similar to SCTP associations.