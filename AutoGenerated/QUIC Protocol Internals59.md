# QUIC Protocol Internals

## What it is
QUIC is a standardized transport protocol (QUIC version 1, RFC 9000) that runs over UDP on default port 443. It integrates reliable stream multiplexing, encryption equivalent to TLS 1.3 (RFC 9001), and connection migration into a single protocol stack, replacing the separate TCP and TLS layers.

## Why it matters
Developers encounter QUIC when deploying HTTP/3, configuring firewalls or load balancers that must permit UDP traffic or route by connection ID, and debugging fallback behavior where QUIC is blocked and connections degrade to TCP/TLS.

## How it actually works

QUIC encapsulates each protocol packet inside a single UDP datagram. It defines two header formats: Long Header and Short Header. Long Header is used during the handshake and for 0-RTT; it carries a 32-bit protocol version, variable-length Destination Connection ID (`DCID`) and Source Connection ID (`SCID`), an optional token, a packet length field, and a variable-length packet number. Short Header is used after handshake keys are established; it omits the version and token fields and carries a Key Phase bit for key rotation. Packet numbers are encoded on one to four bytes and are protected by header protection, which XORs header bits—including packet number bits—with a mask derived from the payload, so observers cannot read packet numbers without the packet protection keys.

QUIC maintains four encryption levels: Initial, 0-RTT, Handshake, and 1-RTT. Each level uses a separate packet number space and separate AEAD keys. Initial packets are encrypted with keys derived from the protocol version and the client's Destination Connection ID, allowing the server to decrypt without prior handshake state. 0-RTT packets use keys derived from a previous session's resumption secret. Handshake packets use TLS handshake traffic secrets. 1-RTT packets use application traffic secrets and the Short Header. Loss detection timers run independently per packet number space.

QUIC provides reliable, ordered byte streams identified by a variable-length integer Stream ID. The two least significant bits of the Stream ID encode stream type: bit 0 indicates initiator (`0` = client, `1` = server) and bit 1 indicates directionality (`0` = bidirectional, `1` = unidirectional). Stream 0 is client-initiated bidirectional. QUIC frames are the unit of encapsulation inside packets; STREAM frames carry a Stream ID, an offset, a length, data, and an optional FIN bit. Frames from different streams can be interleaved in the same packet, and loss recovery operates per packet number space, so packet loss on one stream does not stall delivery on another stream. Within a single stream, byte order is preserved. Flow control is credit-based: receivers advertise `MAX_STREAM_DATA` for per-stream limits and `MAX_DATA` for connection-level limits, and senders may not transmit beyond the granted credit.

QUIC integrates the cryptographic handshake with transport parameter negotiation. The client sends a ClientHello inside a CRYPTO frame within an Initial packet. The server responds with ServerHello, EncryptedExtensions, Certificate, and Finished inside CRYPTO frames in Handshake packets. Transport parameters—such as `max_idle_timeout`, `max_udp_payload_size`, `initial_max_data`, `initial_max_stream_id`, and `active_connection_id_limit`—are exchanged during the TLS handshake. Once handshake keys are available, both endpoints switch to 1-RTT packets and Short Headers. The server may send a stateless Retry packet before accepting the handshake to validate the client's address without allocating connection state; the Retry packet contains a token the client must echo in a subsequent Initial.

A client with a session ticket or `NEW_TOKEN` from a previous connection may send 0-RTT application data immediately, encrypted with 0-RTT keys, without waiting for handshake completion. The server may reject 0-RTT and require retransmission after the handshake. 0-RTT data is replayable: an attacker can retransmit 0-RTT packets, so only idempotent operations are safe in early data. 0-RTT packets use their own packet number space and cannot be acknowledged until the handshake confirms.

Either endpoint may change its network address, for example when moving from Wi-Fi to cellular. Because the Connection ID remains stable across addresses, the peer can continue routing packets using the same DCID. Before sending data on a new path, the migrating endpoint must validate the path by sending a `PATH_CHALLENGE` frame; the peer responds with a `PATH_RESPONSE` frame containing the same challenge data. Only after validation is data sent over the new path. To prevent linkability across migrations, endpoints issue `NEW_CONNECTION_ID` frames to supply replacement connection IDs and retire old ones with `RETIRE_CONNECTION_ID` frames. If a server receives a packet for an unknown connection ID, it may respond with a Stateless Reset packet containing a stateless reset token, allowing the client to detect that server state was lost.

QUIC uses per-packet-number-space loss detection. Each space tracks sent packets and their send times. A Probe Timeout (`PTO`) fires when no acknowledgment is received within a computed interval; on PTO, the endpoint sends probe packets in the affected space to elicit acknowledgments. Congestion control maintains a congestion window and estimates round-trip time from ACK frames, which carry the largest acknowledged packet, an ACK delay, and one or more ACK ranges. Explicit Congestion Notification (`ECN`) is supported via ECN markings in the IP header and reported in ACK frames. QUIC does not mandate a single congestion control algorithm; implementations select one and expose it via configuration.

## Architecture / flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Initial (CRYPTO: ClientHello)
    S->>C: Retry (stateless token)
    C->>S: Initial (token + CRYPTO: ClientHello)
    S->>C: Handshake (CRYPTO: ServerHello, Certificate, EncryptedExtensions)
    C->>S: Handshake (CRYPTO: Finished)
    C->>S: 1-RTT (application data)
    C->>S: PATH_CHALLENGE (new path)
    S->>C: PATH_RESPONSE
    C->>S: 1-RTT (data via new path)
```

## Key terms
- **Explicit Congestion Notification (ECN)** — IP-layer congestion marking reported in QUIC ACK frames to enable congestion control signals without packet loss.
- **MAX_STREAM_DATA** — flow-control frame granting a sender permission to transmit additional bytes on a specific stream.
- **NEW_CONNECTION_ID** — frame supplying a replacement connection ID to support connection migration and prevent linkability.
- **ALPN** — TLS extension used to negotiate the application protocol (for example, `h3` for HTTP/3) over QUIC.
- **Stateless Reset Token** — token in a Stateless Reset packet that lets a client detect that server connection state has been lost.

## Example
```bash
curl --http3 --verbose https://example.com/
```
Demonstrates an HTTP/3 request over QUIC; verbose output shows QUIC/3 and ALPN negotiation.

## Common mistakes
- Assuming QUIC runs over TCP; it runs over UDP, so TCP-only firewall rules break it and force fallback to TCP/TLS.
- Assuming the server must accept all early application data; it may reject early data and require retransmission after the handshake completes.
- Sending data on a migrated path before path validation completes; QUIC requires a challenge-response exchange before data transfer on the new address.
- Assuming connection IDs are globally unique across all connections; they are locally scoped identifiers chosen by each endpoint and can rotate via `NEW_CONNECTION_ID`.

## Lesser-known internals
- Stream IDs, frame types, and length fields use variable-length integer encoding: a 2-bit prefix in the first byte indicates whether the integer occupies 1, 2, 4, or 8 bytes.
- Each endpoint independently chooses its own connection ID; the peer uses that value as the Destination Connection ID when sending packets back, so the two directions can use different identifiers.
- A zero-length connection ID is permitted if both endpoints agree via transport parameters, but it disables connection migration because no stable identifier survives an address change.

## Topics to explore further
- HTTP/3 (RFC 9114) — application protocol mapping QUIC streams to requests and responses with QPACK header compression.
- QUIC DATAGRAM extension — unreliable datagram service over QUIC for use cases such as real-time media.
- Connection ID load balancer routing — using server ID bits or out-of-band state to route QUIC packets across server nodes without decrypting the payload.
- Pluggable congestion control — QUIC implementations allow swapping congestion control algorithms without changing the transport framing.

## Learn next
- HTTP/3 — application-layer protocol that runs directly over QUIC streams.
- TCP Fast Open — TCP mechanism with similar zero-round-trip data goals but different deployment constraints.
- BBR congestion control — congestion control algorithm commonly adapted for QUIC implementations.