# HTTP/3 & QUIC

## What it is
HTTP/3 is the third major version of the Hypertext Transfer Protocol, carrying HTTP semantics over QUIC instead of TCP. QUIC is an IETF-standardized transport protocol that runs over UDP and integrates the TLS 1.3 cryptographic handshake into connection establishment.

## Why it matters
Developers encounter HTTP/3 when clients negotiate it through the `Alt-Svc` response header, because it removes transport-level head-of-line blocking and permits encrypted connections to survive client IP address or port changes.

## How it actually works

QUIC runs over **UDP port 443** and is specified by RFC 9000, with HTTP/3 semantics in RFC 9114, header compression in RFC 8999 (QPACK), TLS integration in RFC 9001, and loss detection in RFC 9002.

**Packet types and header structure.** QUIC uses two header forms. Long-header packets begin with a first bit set to `0`, followed by reserved bits, a two-bit packet-type field, a 32-bit version identifier, variable-length source and destination connection IDs, an optional token, packet length, a variable-length packet number, and protected payload. Short-header packets begin with a first bit set to `1`, include key-phase bits, an optional destination connection ID, a packet number, and payload. Packet types include `Initial`, `0-RTT`, `Handshake`, `Retry`, `Version Negotiation`, and short-header `1-RTT` packets.

**Encryption and handshake.** QUIC performs a combined cryptographic and transport handshake. `Initial` packets are encrypted with keys derived from the destination connection ID and protocol version, not secret material. `Handshake` packets use keys derived from the TLS 1.3 handshake. Once complete, `1-RTT` packets use application traffic keys. The handshake encrypts transport headers and payloads, preventing middleboxes from inspecting or modifying stream multiplexing and congestion-control fields.

**0-RTT.** A client with a pre-shared key from a previous connection can send `0-RTT` packets containing early application data immediately after its `Initial` packet, before the handshake completes. The server either accepts or rejects the early data. Because an attacker can replay captured `0-RTT` packets, the data is not replay-safe by default; servers must restrict it to idempotent operations and enforce anti-replay using stored tokens or a bounded replay window.

**Stream independence.** QUIC multiplexes multiple streams over a single connection. Each stream is identified by a variable-length integer stream ID whose two least significant bits encode the initiator (client or server) and direction (bidirectional or unidirectional). Unlike TCP, packet loss on one stream does not stall delivery on other streams because QUIC tracks delivery and retransmission per stream rather than per byte stream. Flow control operates at both stream and connection levels using `MAX_STREAM_DATA` and `MAX_DATA` frames; a connection-level window can still couple streams when exhausted.

**Connection IDs.** Each QUIC packet carries source and destination connection IDs (CIDs) of negotiated length. CIDs allow a connection to remain valid when the client’s IP address or port changes, enabling connection migration. The peer must validate the new path with `PATH_CHALLENGE` and `PATH_RESPONSE` frames before sending data over it. Unused CIDs are retired with `RETIRE_CONNECTION_ID` frames.

**Loss detection and recovery.** QUIC maintains separate packet number spaces for `Initial`, `Handshake`, and `Application Data` packets. Each space tracks its own packet numbers, acknowledgments, and retransmissions. Loss recovery uses a Probe Timeout (PTO) with exponential backoff; when acknowledgments cease, the sender emits probe packets in the relevant space to detect loss or confirm connectivity.

**HTTP/3 framing.** HTTP/3 frames such as `HEADERS` and `DATA` are carried on QUIC streams. Header compression uses QPACK, which maintains static and dynamic tables and uses encoder and decoder streams. QPACK avoids HPACK’s cross-stream head-of-line blocking by referencing dynamic-table entries with an Insert Count and Base Index rather than requiring in-order stream processing.

**Adoption.** Clients discover HTTP/3 support via the `Alt-Svc` header, for example `alt-svc: h3=":443"; ma=86400`, which advertises HTTP/3 over UDP port 443 with a cache lifetime. Support requires UDP/443 egress through firewalls and NATs that may previously have only forwarded TCP/443.

## Architecture / flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Initial (ClientHello)
    S->>C: Initial + Handshake (ServerHello, EncryptedExtensions)
    C->>S: Handshake (Finished) + 0-RTT early data
    S->>C: 1-RTT (0-RTT accept/reject, application data)
    C->>S: 1-RTT (application data)
```

## Key terms

- **Packet number space** — independent QUIC namespace for packet numbers, acknowledgments, and retransmissions (Initial, Handshake, Application Data).
- **Stateless reset** — server mechanism to terminate a connection using a stateless reset token without retaining per-connection state.
- **Path validation** — `PATH_CHALLENGE` and `PATH_RESPONSE` frame exchange required before migrating a connection to a new network path.
- **MAX_DATA** — QUIC transport frame enforcing connection-level flow control across all streams.
- **Early data** — application-layer bytes transmitted in `0-RTT` packets before the cryptographic handshake completes.
- **Retry packet** — server packet that validates the client’s source address before allocating connection state.

## Example

```shell
curl --http3 --http3-only -v https://example.com/
```
Demonstrates an HTTP/3-only request.

## Common mistakes

- Assuming HTTP/3 runs over TCP; it is UDP-only, so firewall rules permitting only TCP block it.
- Treating 0-RTT data as replay-safe by default; it is vulnerable to replay attacks and should be limited to idempotent requests with server-side anti-replay enforcement.
- Assuming stream independence removes all coupling; connection-level flow control (`MAX_DATA`) can still stall every stream when the connection window is exhausted.
- Believing a new Connection ID alone completes migration; the peer must perform path validation with `PATH_CHALLENGE` and `PATH_RESPONSE` before routing traffic over the new path.

## Lesser-known internals

- QUIC retires old Connection IDs using `RETIRE_CONNECTION_ID` frames to prevent linkability after a connection migrates to a new network path.
- QPACK dynamic-table entries are referenced by relative index; a stalled encoder stream can block Base Index advancement and delay header decoding on unrelated streams.
- 0-RTT replay protection requires the server to track accepted early-data tokens or enforce a bounded replay window; QUIC transport does not replay-protect application data itself.

## Topics to explore further

- **WebTransport** — arbitrary bidirectional and unidirectional streams over QUIC built on HTTP/3 semantics.
- **QUIC DATAGRAM frame** — unreliable, unordered datagram delivery within a QUIC connection.
- **Explicit Congestion Notification (ECN)** — QUIC ECN propagation and validation across network paths.
- **HTTP/3 priority scheme** — stream and placeholder-based priority signaling replacing HTTP/2 priority weights.

## Learn next

- **WebTransport** — uses QUIC streams directly for low-latency bidirectional data after HTTP/3 connection setup.
- **QUIC loss detection and congestion control** — PTO, packet number spaces, and pluggable congestion-control algorithms.
- **QPACK dynamic table synchronization** — encoder/decoder stream mechanics and head-of-line blocking tradeoffs in header compression.