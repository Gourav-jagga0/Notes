# TCP Flow Control

## What it is
TCP flow control is a receiver-driven mechanism that prevents the sender from overwhelming the receiver's buffer capacity by advertising a **receive window (rwnd)** in every TCP segment header. The receiver communicates its current available buffer space as a 16-bit window field (scaled via the Window Scale option), and the sender must not transmit more unacknowledged data than the most recently advertised window permits. This operates independently of congestion control, which addresses network capacity rather than receiver capacity.

## Why it matters
Mismatched send/receive rates cause packet loss at the receiver, triggering retransmissions that waste bandwidth and increase latency — flow control eliminates this class of loss entirely when configured correctly. Applications that ignore buffer sizing (e.g., default `SO_RCVBUF` on high-BDP paths) artificially cap throughput far below the physical link capacity.

## How it actually works

### Core mechanism: sliding window with rwnd
The receiver maintains a **receive buffer** (size = `SO_RCVBUF`, typically 128 KiB–4 MiB default on Linux, auto-tuned via `tcp_rmem`). At any moment, the **advertised window** = `buffer_size - (bytes_received_but_not_read_by_application)`. This value is placed in the 16-bit **Window Size** field of every outgoing TCP header (offset 14, 2 bytes, big-endian).

The sender tracks **bytes_in_flight** = `SND.NXT - SND.UNA` (next sequence to send minus oldest unacknowledged sequence). It may transmit only while `bytes_in_flight < rwnd`. When `rwnd == 0`, the sender enters **zero-window probing** (persist timer).

### Window Scale option (RFC 1323)
The 16-bit window field caps at 65,535 bytes. To support larger windows on high-BDP paths, the **Window Scale (WS) option** (Kind=3, Length=3, Shift.Count=1 byte) is sent in the **SYN** and **SYN-ACK** only. The shift count `S` (0–14) means the true window = `header_window << S`. Maximum scaled window = 65,535 × 2^14 = **1,073,725,440 bytes (≈1 GiB)**. Both ends must send WS in their SYN for scaling to activate; if either omits it, scaling is disabled for that direction.

### Zero-window probing (persist timer)
When the sender receives `rwnd == 0`, it starts a **persist timer** (initial RTO, exponential backoff to 60s max per RFC 1122). On expiry, it sends a **1-byte probe segment** (sequence = `SND.UNA`) to force the receiver to re-advertise its window. This avoids deadlock if the window update ACK is lost. The probe carries no new data; it elicits a current window advertisement.

### Silly Window Syndrome (SWS) prevention
Two complementary algorithms prevent the receiver from advertising tiny window increments that cause the sender to transmit tiny segments:
- **Receiver-side (RFC 1122, §4.2.3.4)**: Do not advertise a new window until `available_buffer >= max(MSS, buffer_size/2)`. Linux implements this via `tcp_rcv_space` logic.
- **Sender-side (Nagle's algorithm, RFC 896)**: Buffer small writes until either `bytes_in_flight == 0` or `unsent_data >= MSS`. Controlled by `TCP_NODELAY` (disables Nagle).

### Buffer auto-tuning (Linux)
Since kernel 2.6, Linux dynamically adjusts `SO_RCVBUF` within `net.ipv4.tcp_rmem = min default max` (default: `4096 131072 6291456` bytes). The **moderate receive buffer** algorithm (`tcp_moderate_rcvbuf=1`) grows the buffer based on measured BDP: `rwnd ≈ BDP = bandwidth × RTT`. The upper bound is `tcp_rmem[2]` (max). Applications can override with `setsockopt(SO_RCVBUF)`, which doubles the value (kernel reserves half for overhead) and disables auto-tuning for that socket.

### Key RFCs
- **RFC 793** — Original TCP spec, 16-bit window, basic sliding window
- **RFC 1122** — Host requirements, SWS prevention, persist timer rules
- **RFC 1323** — Window Scale option, timestamps (PAWS)
- **RFC 5681** — Congestion control (interacts with flow control via `cwnd`)

### Interaction with congestion control
The sender's effective window = `min(rwnd, cwnd)`. Flow control (`rwnd`) and congestion control (`cwnd`) operate orthogonally; the stricter limit applies. `cwnd` is in **segments** (MSS units), `rwnd` in **bytes** — conversion: `cwnd_bytes = cwnd_segments × MSS`.

### BDP calculation for sizing
`BDP (bytes) = bandwidth (bits/sec) × RTT (sec) / 8`. Example: 10 Gbps × 50 ms RTT = 62.5 MiB. Without window scaling (max 64 KiB), throughput caps at `64 KiB / 0.05 s ≈ 10 Mbps` — **1000× below link capacity**.

## Architecture / flow

```mermaid
sequenceDiagram
    participant Sender
    participant Receiver
    Note over Sender,Receiver: Connection establishment
    Sender->>Receiver: SYN (WS=7)
    Receiver->>Sender: SYN-ACK (WS=7)
    Sender->>Receiver: ACK
    Note over Sender,Receiver: Data transfer
    loop While data to send
        Sender->>Sender: bytes_in_flight = SND.NXT - SND.UNA
        Sender->>Sender: effective_win = min(rwnd, cwnd*MSS)
        alt bytes_in_flight < effective_win
            Sender->>Receiver: DATA (seq=SND.NXT, len<=MSS)
            Sender->>Sender: SND.NXT += len
        else
            Sender->>Sender: wait for ACK or persist timer
        end
    end
    Note over Sender,Receiver: Receiver processing
    Receiver->>Receiver: app reads from socket buffer
    Receiver->>Receiver: new_rwnd = buffer_size - unread_bytes
    alt new_rwnd >= max(MSS, buffer_size/2)
        Receiver->>Sender: ACK (rwnd=new_rwnd<<S)
    else
        Receiver->>Receiver: defer window update (SWS prevention)
    end
    Note over Sender,Receiver: Zero-window scenario
    Receiver->>Sender: ACK (rwnd=0)
    Sender->>Sender: start persist timer (RTO)
    loop persist timer expires
        Sender->>Receiver: PROBE (1 byte, seq=SND.UNA)
        Receiver->>Sender: ACK (current rwnd)
        alt rwnd > 0
            Sender->>Sender: resume transmission
        else
            Sender->>Sender: restart persist timer (backoff)
        end
    end
```

## Key terms
- **rwnd (Receive Window)** — Receiver-advertised available buffer space in bytes, scaled by shift count from WS option.
- **Window Scale (WS) option** — TCP option (Kind=3) sent only in SYN/SYN-ACK; shift count 0–14 multiplies 16-bit window field by 2^S.
- **Persist timer** — Sender timer (initial RTO, exponential backoff) that triggers 1-byte probes when rwnd=0 to avoid deadlock.
- **Silly Window Syndrome (SWS)** — Pathological state where tiny window increments elicit tiny segments; prevented by receiver deferral and Nagle's algorithm.
- **BDP (Bandwidth-Delay Product)** — Minimum buffer size (bytes) to fully utilize a link: `bandwidth × RTT / 8`.
- **tcp_rmem** — Linux kernel tuple (min, default, max) controlling auto-tuned receive buffer bounds in bytes.

## Example
```bash
# Linux: inspect and tune per-socket receive buffer (bytes)
# View current defaults
sysctl net.ipv4.tcp_rmem
# Output: net.ipv4.tcp_rmem = 4096 131072 6291456

# For 10Gbps/50ms path (BDP≈62.5MiB), raise max to 128MiB
sysctl -w net.ipv4.tcp_rmem='4096 131072 134217728'

# Verify window scaling enabled (default=1)
sysctl net.ipv4.tcp_window_scaling
```
Demonstrates checking BDP against default buffer limits and scaling the max receive buffer to match path capacity.

## Common mistakes
1. **Assuming default `SO_RCVBUF` (≈128 KiB) suffices for high-BDP paths** — on a 10 Gbps / 50 ms link, this caps throughput at ~20 Mbps; must tune `tcp_rmem[2]` or call `setsockopt(SO_RCVBUF, 128<<20)`.
2. **Disabling Nagle (`TCP_NODELAY`) without application-level buffering** — causes SWS on the sender side, generating 40-byte segments for each `write()` call and collapsing throughput.
3. **Expecting window scaling to work if only one side sends WS in SYN** — both endpoints must include the option in their SYN for scaling to activate in that direction; middleboxes stripping options break it silently.
4. **Confusing `rwnd` (flow control) with `cwnd` (congestion control)** — setting huge receive buffers won't help if `cwnd` is limited by loss; conversely, large `cwnd` with tiny `rwnd` wastes sender memory.

## Lesser-known internals
- **Window clamping (`TCP_WINDOW_CLAMP`)** — Linux internal limit (default 65535 << `rcv_wscale`) that caps advertised window even if buffer is larger; prevents excessive memory commitment before application reads. Visible via `ss -ti` as `rcv_wnd` vs `rcv_space`.
- **Zero-window ACKs are not cumulative for window updates** — A receiver sending `rwnd=0` then later `rwnd>0` must send a **pure ACK** (no data) with the new window; piggybacking on data segments delays the update by up to delayed-ACK timeout (40–200 ms).
- **Persist timer probes carry `PSH` flag** — Linux sets `PSH` on zero-window probes to push the receiver's TCP stack to process the probe immediately and respond with a window update, reducing stall latency.

## Topics to explore further
- **TCP Congestion Control (CUBIC/BBR)** — interacts with flow control via `min(rwnd, cwnd)`; BBR's pacing changes how `cwnd` maps to sending rate.
- **Selective Acknowledgment (SACK, RFC 2018)** — reduces retransmissions when flow control stalls cause loss; works with window scaling.
- **QUIC Flow Control** — stream-level and connection-level credit-based flow control (not window-based); avoids head-of-line blocking.
- **Receive Side Scaling (RSS) / RFS** — hardware/software steering of packets to CPU cores; affects per-socket buffer contention and effective `rwnd` processing latency.

## Learn next
- **TCP Congestion Control (CUBIC/BBR)** — flow control's counterpart; the `min(rwnd, cwnd)` coupling means you cannot tune one in isolation.
- **TCP Retransmission & RTO Calculation** — zero-window probes use the same RTO/persist timer machinery; understanding Karn's algorithm and Jacobson/Karels RTO explains probe backoff behavior.
- **Linux Socket Buffer Tuning (`tcp_rmem`, `tcp_wmem`, `net.core.rmem_max`)** — the practical knobs that translate BDP math into actual throughput; auto-tuning heuristics differ by kernel version.