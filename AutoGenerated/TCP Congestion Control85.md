# TCP Congestion Control

## What it is
TCP congestion control is a set of algorithms that dynamically adjust the sender's transmission rate based on inferred network capacity, preventing congestion collapse by controlling the **congestion window (cwnd)** — a state variable limiting unacknowledged bytes in flight. It operates independently of flow control (receiver's **rwnd**) and uses packet loss, ECN marks, and RTT measurements as congestion signals. The effective sending window is `min(cwnd, rwnd)`.

## Why it matters
Misconfigured or misunderstood congestion control causes throughput collapse on high-BDP paths, bufferbloat-induced latency spikes, and unfair bandwidth sharing — directly impacting tail latency, retry storms, and cost in cloud/data-center environments.

## How it actually works

### Core state variables
| Variable | Meaning | Initial value (RFC 5681) |
|----------|---------|--------------------------|
| `cwnd` | Congestion window (bytes) | `10 * MSS` (RFC 6928) |
| `ssthresh` | Slow start threshold (bytes) | `∞` (typically `65535` or `UINT_MAX`) |
| `MSS` | Maximum Segment Size (bytes) | Path MTU - 40 (IPv4) / - 60 (IPv6) |
| `RTT` | Smoothed round-trip time | Measured per-connection |
| `RTO` | Retransmission timeout | `SRTT + 4 * RTTVAR` (RFC 6298) |

### Phase 1: Slow Start (RFC 5681 §5.1)
- **Trigger**: Connection start, timeout, or `cwnd` reset after RTO
- **Rule**: `cwnd += MSS` per **ACK received** (not per RTT)
- **Growth**: Exponential — `cwnd` doubles per RTT when ACKs arrive at line rate
- **Exit condition**: `cwnd >= ssthresh` → enter Congestion Avoidance
- **Implementation detail**: Linux counts **segments ACKed**, not bytes: `cwnd += min(acked_segments, cwnd / MSS) * MSS` (prevents ACK compression attacks)

### Phase 2: Congestion Avoidance (RFC 5681 §5.2)
- **Rule**: Additive Increase — `cwnd += MSS * (MSS / cwnd)` per **ACK received**
- **Per-RTT equivalent**: `cwnd += MSS` (linear growth)
- **Multiplicative Decrease** (on loss): `ssthresh = max(cwnd / 2, 2 * MSS)`, `cwnd = ssthresh` (Reno) or `cwnd = ssthresh + 3 * MSS` (Tahoe)
- **RFC 5681 mandates**: `ssthresh` update on **any** loss signal (timeout, 3 DupACKs, ECN-CE)

### Phase 3: Fast Retransmit / Fast Recovery (RFC 5681 §3.2, RFC 6582)
- **Trigger**: 3 duplicate ACKs (configurable via `net.ipv4.tcp_reordering`, default 3)
- **Fast Retransmit**: Retransmit lost segment immediately (before RTO)
- **Fast Recovery (Reno)**:
  1. `ssthresh = max(cwnd / 2, 2 * MSS)`
  2. `cwnd = ssthresh + 3 * MSS` (inflate for 3 DupACKs "left the network")
  3. For each additional DupACK: `cwnd += MSS` (artificial inflation)
  4. On new ACK (partial or full): `cwnd = ssthresh` (deflate), exit to Congestion Avoidance
- **SACK + FACK (RFC 6675)**: Tracks `pipe` (estimated in-flight) via SACK blocks; `cwnd` managed more precisely

### CUBIC (RFC 8312, Linux default since 2.6.19)
- **Design**: RTT-independent, uses cubic function of time since last congestion event
- **Window function**:
  ```
  W(t) = C * (t - K)^3 + W_max
  K = cbrt(W_max * (1 - β) / C)
  ```
  - `W_max`: `cwnd` at last congestion event
  - `β`: Multiplicative decrease factor (default **0.7** for CUBIC, vs 0.5 for Reno)
  - `C`: Aggressiveness constant (default **0.4**)
  - `t`: Elapsed time since last congestion event
- **Hybrid start (HyStart++)**: Detects end of slow start via RTT increase or packet train dispersion (RFC 9002 §7.3.1, adapted for TCP)
- **TCP Friendliness**: When `cwnd` near Reno-equilibrium, CUBIC mimics Reno's AIMD
- **Pacing**: Linux paces packets at `cwnd / RTT` (via `tcp_pacing_rate`) to reduce burst loss

### RTO Calculation (RFC 6298)
```
SRTT = (1 - α) * SRTT + α * R'      α = 1/8
RTTVAR = (1 - β) * RTTVAR + β * |SRTT - R'|   β = 1/4
RTO = SRTT + max(G, 4 * RTTVAR)     G = clock granularity (1ms Linux)
RTO bounds: 1s ≤ RTO ≤ 60s (Linux: tcp_rto_min=200ms, tcp_rto_max=120s)
```

### ECN (RFC 3168, RFC 8311)
- **ECT(0)/ECT(1)**: IP header ECN-Capable Transport bits
- **CE**: Congestion Experienced mark → treated as loss signal (multiplicative decrease)
- **TCP negotiation**: SYN with `ECE=1, CWR=1` → peer echoes in SYN-ACK
- **Linux sysctl**: `net.ipv4.tcp_ecn = 2` (default: negotiate, fallback to non-ECN)

### Proportional Rate Reduction (PRR, RFC 6937)
- **Problem**: Fast Recovery over-reduces `cwnd` during partial ACKs
- **Fix**: `cwnd = ssthresh + (bytes_delivered - bytes_retransmitted) * ssthresh / bytes_in_flight_at_loss`
- **Linux**: Enabled by default (`net.ipv4.tcp_prr = 1`)

### Key Linux sysctls (stable names)
| Parameter | Default | Meaning |
|-----------|---------|---------|
| `net.ipv4.tcp_congestion_control` | `cubic` | Algorithm module |
| `net.ipv4.tcp_slow_start_after_idle` | `1` | Reset `cwnd` to init after RTO/idle |
| `net.ipv4.tcp_no_metrics_save` | `0` | Cache `ssthresh`/`cwnd` in dst metrics |
| `net.ipv4.tcp_moderate_rcvbuf` | `1` | Auto-tune receive buffer |
| `net.ipv4.tcp_pacing` | `1` | Enable packet pacing (requires fq qdisc) |

## Architecture / flow

```mermaid
stateDiagram-v2
    [*] --> SlowStart : Connection start / RTO
    SlowStart --> CongestionAvoidance : cwnd >= ssthresh
    CongestionAvoidance --> FastRecovery : 3 DupACKs (Fast Retransmit)
    CongestionAvoidance --> SlowStart : RTO timeout
    FastRecovery --> CongestionAvoidance : New ACK (full/partial)
    FastRecovery --> SlowStart : RTO timeout during recovery
    SlowStart --> SlowStart : ACK received (cwnd += MSS)
    CongestionAvoidance --> CongestionAvoidance : ACK received (cwnd += MSS^2/cwnd)
    FastRecovery --> FastRecovery : DupACK (cwnd += MSS)
```

## Key terms
- **cwnd** — Sender-side limit on unacknowledged bytes; congestion control's primary control variable
- **ssthresh** — Threshold separating Slow Start (exponential) from Congestion Avoidance (linear)
- **MSS** — Maximum Segment Size; payload bytes per segment (excludes TCP/IP headers)
- **RTO** — Retransmission Timeout; computed from SRTT + 4*RTTVAR per RFC 6298
- **ECN-CE** — Congestion Experienced codepoint in IP header; signals congestion without loss
- **PRR** — Proportional Rate Reduction; bounds cwnd reduction during recovery to actual delivery rate

## Example
```bash
# Observe live congestion state for a TCP connection (Linux)
ss -ti sport = :443 | grep -A5 'cwnd\|ssthresh\|rtt'
# Output shows: cwnd:10 ssthresh:65535 rtt:1.234/0.123 ato:40 mss:1448
# cwnd=10 MSS, ssthresh=65535 (no loss yet), rtt=1.234ms ±0.123ms
```

## Common mistakes
1. **Confusing `cwnd` with `rwnd`** — `cwnd` is sender-side congestion limit; `rwnd` is receiver-advertised flow control limit. Effective window = `min(cwnd, rwnd)`.
2. **Assuming `cwnd` grows per RTT in Slow Start** — It grows **per ACK**; delayed ACKs (2 segments/ACK) halve the growth rate vs. per-RTT mental model.
3. **Setting `net.ipv4.tcp_slow_start_after_idle=0` on long-lived connections** — Prevents `cwnd` reset after idle periods, but risks overwhelming path if capacity changed (e.g., route flap).
4. **Disabling ECN (`tcp_ecn=0`)** — Removes lossless congestion signal; forces loss-based reaction, increasing latency and reducing throughput on AQM-managed queues (fq_codel, cake).

## Lesser-known internals
- **TSO/LRO interaction**: With TSO (TCP Segmentation Offload), the NIC segments a large SKB; `cwnd` accounting happens at **segment granularity** in software, but pacing (`tcp_pacing_rate`) operates at **packet granularity** — mismatch can cause bursty NIC DMA if pacing not enforced in hardware.
- **CUBIC's `epoch_start` reset**: On RTO, `epoch_start` = 0, forcing CUBIC into "TCP-friendly" region (concave growth) until next congestion event — avoids aggressive ramp after spurious timeout.
- **`tcp_notsent_lowat` (default 0)**: Controls `TCP_NOTSENT_LOWAT` socket option; when set, limits unsent bytes in kernel queue, reducing application-level buffering latency (critical for gRPC/HTTP/2 prioritization).

## Topics to explore further
- **BBR (Bottleneck Bandwidth and RTT)** — Model-based congestion control (RFC 9806); estimates `BtlBw` and `RTprop` instead of loss/ECN signals
- **QUIC congestion control** — Pluggable, user-space; integrates loss/ECN with stream multiplexing (RFC 9002); default CUBIC or BBRv3
- **AQM (Active Queue Management)** — fq_codel, cake, PIE; router-side complement to endpoint congestion control; marks/drops before buffer full

## Learn next
- **BBR congestion control** — Model-based alternative replacing loss/ECN signals with bandwidth/RTT estimation; directly addresses CUBIC's bufferbloat sensitivity
- **QUIC transport protocol** — User-space congestion control with stream multiplexing; exposes congestion signals to application layer
- **Active Queue Management (fq_codel/cake)** — Router-side congestion signaling; completes the feedback loop endpoint algorithms depend on