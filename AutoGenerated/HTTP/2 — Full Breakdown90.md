# HTTP/2 — Full Breakdown

## What it is

HTTP/2 is a binary framing protocol that carries HTTP semantics over a single TCP connection. It is standardized in RFC 7540, with header compression specified in RFC 7541. The protocol replaces HTTP/1.1’s textual request/response model with interleaved frames on independent streams.

## Why it matters

Developers encounter HTTP/2 because browsers and servers negotiate it via ALPN during the TLS handshake, and it changes how concurrent requests are scheduled, how headers are compressed, and how flow control is applied compared to HTTP/1.1.

## How it actually works

### Binary framing layer

All communication occurs in **frames**, the smallest unit of the protocol. Every frame begins with a fixed 9-byte header:

- `Length` (24 bits): payload length in bytes; maximum frame payload is governed by `SETTINGS_MAX_FRAME_SIZE`, defaulting to 16,384 octets.
- `Type` (8 bits): frame type identifier.
- `Flags` (8 bits): type-specific boolean flags.
- `Stream Identifier` (31 bits): stream ID; the most significant bit is reserved and unused.

Frame types include:

- `DATA` (0x0): request/response body payload; subject to flow control.
- `HEADERS` (0x1): header block; opens or modifies a stream.
- `PRIORITY` (0x2): stream priority and dependency.
- `RST_STREAM` (0x3): immediate stream termination.
- `SETTINGS` (0x4): connection parameters; requires an ACK when flag `0x1` is set.
- `PUSH_PROMISE` (0x5): server push notification.
- `PING` (0x6): round-trip measurement.
- `GOAWAY` (0x7): connection shutdown.
- `WINDOW_UPDATE` (0x8): flow-control window adjustment.
- `CONTINUATION` (0x9): continuation of a header block.

### Streams

A **stream** is a bidirectional sequence of frames identified by a 31-bit stream ID. Stream ID `0` is reserved for connection-control frames such as `SETTINGS` and `PING`.

Stream identifiers are direction-specific:

- Clients open odd-numbered streams starting at `1`.
- Servers open even-numbered streams starting at `2`.
- Server push uses even-numbered streams initiated by the server.

Once a stream is fully closed, its identifier cannot be reused. Streams can be half-closed independently in each direction using the `END_STREAM` flag.

### Multiplexing

Multiple streams are interleaved on a single TCP connection. Frames from different streams may be sent in any order and reassembled by stream ID at the receiver. This eliminates head-of-line blocking at the stream level: a stalled `DATA` frame on stream 1 does not block frames on stream 3.

Head-of-line blocking still exists at the TCP layer because all streams share one underlying connection; packet loss stalls all streams until retransmission completes.

### Flow control

Flow control is hop-by-hop and applies only to `DATA` frames. Each stream and the connection itself maintain a flow-control window. The sender may not transmit `DATA` octets beyond the receiver’s advertised window.

The receiver advertises window availability using `WINDOW_UPDATE` frames. The default initial window size is 65,535 octets for both stream-level and connection-level flow control, configurable via `SETTINGS_INITIAL_WINDOW_SIZE`.

### HPACK header compression

HTTP/2 compresses request and response headers using HPACK (RFC 7541). It maintains:

- A **static table** of common header fields defined in RFC 7541 Appendix A.
- A **dynamic table** built during the connection from previously seen headers.

The dynamic table size is bounded by `SETTINGS_HEADER_TABLE_SIZE`, defaulting to 4,096 octets. If the sender reduces this setting, entries are evicted oldest-first and both sides must track evictions to remain synchronized.

Header fields are represented as indexed references to the static or dynamic table, or as literal values with optional Huffman encoding. Indexed representation is O(1) lookup by table index; dynamic table search is O(n) in table size.

### Server push

A server may proactively push responses to a client by sending a `PUSH_PROMISE` frame on an existing stream, followed by `HEADERS` and `DATA` on a new, server-initiated even-numbered stream. The promised stream references the originating stream ID.

The client may reject a pushed stream by sending `RST_STREAM` on that stream. Server push is controlled by `SETTINGS_ENABLE_PUSH`, which defaults to `1` (enabled), but clients can disable it by sending `SETTINGS_ENABLE_PUSH = 0` in the connection preface.

### Connection establishment

For TLS deployment, the application-layer protocol negotiation (ALPN) token is `h2`. For cleartext TCP, the token is `h2c`. Default ports are `443` for HTTPS and `80` for HTTP.

The client must send a connection preface before any other frame:

```
PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n
```

This 24-byte preface is followed immediately by a `SETTINGS` frame. The server must not send frames until it receives the client preface, though it may send its own `SETTINGS` frame immediately after the TCP connection is established.

Key `SETTINGS` parameters include:

- `SETTINGS_MAX_CONCURRENT_STREAMS`: default is unlimited.
- `SETTINGS_INITIAL_WINDOW_SIZE`: default 65,535 octets.
- `SETTINGS_MAX_FRAME_SIZE`: default 16,384 octets.
- `SETTINGS_MAX_HEADER_LIST_SIZE`: default is unlimited.
- `SETTINGS_HEADER_TABLE_SIZE`: default 4,096 octets.
- `SETTINGS_ENABLE_PUSH`: default 1.

## Architecture / flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: TCP connect (port 443 or 80)
    C->>S: Connection preface + SETTINGS
    S->>C: SETTINGS
    C->>S: HEADERS (stream 1, END_STREAM)
    S->>C: HEADERS (stream 1)
    S->>C: DATA (stream 1)
    C->>S: HEADERS (stream 3)
    S->>C: PUSH_PROMISE (stream 2)
    S->>C: HEADERS (stream 2)
    S->>C: DATA (stream 2)
    C->>S: RST_STREAM (stream 2)
```

## Key terms

**Frame** — the 9-byte-header protocol unit carrying typed payloads on a stream.  
**Stream** — a bidirectional, independently identified sequence of frames within one HTTP/2 connection.  
**Multiplexing** — interleaving frames from multiple streams over a single TCP connection.  
**HPACK** — the header compression format using static and dynamic tables with optional Huffman encoding.  
**Flow control** — hop-by-hop window management for `DATA` frames using `WINDOW_UPDATE`.  
**Server push** — server-initiated response delivery announced via `PUSH_PROMISE` on an even-numbered stream.

## Example

```bash
curl --http2 --http2-prior-knowledge -v http://127.0.0.1:8080/
```

Demonstrates cleartext HTTP/2 (`h2c`) with prior knowledge, bypassing ALPN negotiation.

## Common mistakes

- Assuming HTTP/2 removes all head-of-line blocking; stream-level blocking is removed, but TCP-level head-of-line blocking persists because all streams share one connection.
- Assuming server push always improves performance; pushed responses consume client cache space and flow-control windows, and clients can reject them with `RST_STREAM`.
- Expecting browsers to support HTTP/2 over plaintext without TLS; browsers require `h2` negotiated via ALPN over TLS, while `h2c` is primarily for non-browser clients.
- Treating stream identifiers as reusable; IDs are monotonic per direction and are retired after a stream closes.

## Lesser-known internals

- A `HEADERS` block larger than `SETTINGS_MAX_FRAME_SIZE` is split across `HEADERS` and `CONTINUATION` frames; the `END_HEADERS` flag is set only on the final frame.
- The client connection preface (`PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n`) must be sent before any other frame; the server must not send frames until it receives the preface, though it may send its own `SETTINGS` immediately.
- Flow control applies only to `DATA` frames; `HEADERS` frames are not flow-controlled but count toward `SETTINGS_MAX_HEADER_LIST_SIZE`.
- Stream identifiers are direction-specific: clients open odd-numbered streams, servers open even-numbered streams, and server push uses even-numbered streams initiated by the server.

## Topics to explore further

- HTTP/3 over QUIC — replaces TCP with UDP to eliminate head-of-line blocking across streams.
- ALPN — TLS extension used to negotiate the `h2` protocol identifier during the handshake.
- Connection coalescing — sharing one TLS/TCP connection across multiple origins.
- TCP Fast Open — reduces connection establishment latency for HTTP/2 clients.

## Learn next

- HTTP/3 — replaces TCP with QUIC to remove head-of-line blocking
- TLS 1.3 — required for browser HTTP/2 deployment via ALPN
- gRPC — RPC framework built directly on HTTP/2 streams and framing