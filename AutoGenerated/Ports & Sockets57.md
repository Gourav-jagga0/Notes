# Ports & Sockets

## What it is
A **port** is a 16-bit unsigned integer (0–65535) used by transport-layer protocols (TCP, UDP, SCTP, DCCP) to identify a specific process or service endpoint on a host. A **socket** is the kernel data structure representing one endpoint of a communication channel, uniquely identified by a **socket pair** (4-tuple): `{protocol, local IP, local port, remote IP, remote port}`. The socket API (`socket()`, `bind()`, `listen()`, `accept()`, `connect()`) is the standard userspace interface for creating and manipulating these endpoints.

## Why it matters
Every networked application — from HTTP servers to database clients — must manage port allocation, socket lifecycle, and 4-tuple uniqueness to establish connections; misconfiguration causes `EADDRINUSE`, connection failures, or security exposure.

## How it actually works

### Port number space (IANA allocation, RFC 6335)
| Range | Name | Assignment policy |
|-------|------|-------------------|
| 0 | Reserved | Not usable as source/destination port; `bind(port=0)` requests kernel-assigned ephemeral port |
| 1–1023 | **Well-known ports** | Assigned by IANA "IETF Review" or "IESG Approval"; require root/CAP_NET_BIND_SERVICE to bind |
| 1024–49151 | **Registered ports** | Assigned by IANA "Specification Required"; usable by unprivileged processes |
| 49152–65535 | **Dynamic/ephemeral ports** | Never assigned by IANA; kernel selects from this range for outgoing connections and `bind(0)` |

**Linux default ephemeral range**: `/proc/sys/net/ipv4/ip_local_port_range` = `32768 60999` (configurable, RFC 6056 compliant).  
**Windows default**: 49152–65535 (Vista+), configurable via `netsh int ipv4 set dynamicport tcp start=10000 num=50000`.

### Socket creation and binding
```c
int sockfd = socket(AF_INET, SOCK_STREAM, 0);  // PF_INET=2, SOCK_STREAM=1, protocol=0 → TCP
```
- `socket()` allocates a `struct socket` + `struct sock` in kernel, returns file descriptor.
- `bind(sockfd, (struct sockaddr*)&addr, sizeof(addr))` associates local IP:port.
  - `INADDR_ANY` (0.0.0.0) binds to all local IPv4 interfaces.
  - `in6addr_any` (::) binds to all IPv6 interfaces; with `IPV6_V6ONLY=0` (default on Linux), also accepts IPv4-mapped IPv6 connections.
- `bind(port=0)` triggers **ephemeral port selection**: kernel scans `ip_local_port_range` for a free port not in `TIME_WAIT` (or respecting `tcp_tw_reuse`), using a per-CPU hash table for O(1) average lookup.

### Listening and connection establishment (TCP)
```c
listen(sockfd, SOMAXCONN);  // SOMAXCONN = 4096 (Linux), 128 (BSD default)
```
- Moves socket to `TCP_LISTEN` state; allocates **two queues**:
  1. **SYN queue** (incomplete connections): holds `struct request_sock` for SYN received, SYN-ACK sent, awaiting ACK. Size controlled by `net.ipv4.tcp_max_syn_backlog` (default 1024).
  2. **Accept queue** (completed connections): holds fully established `struct sock` ready for `accept()`. Size = `min(backlog, net.core.somaxconn)`.
- `accept()` dequeues from accept queue, creates new fd referencing the child `struct sock`.

### Socket pair (4-tuple) uniqueness
For TCP, the kernel enforces uniqueness of `{local_ip, local_port, remote_ip, remote_port}` in the **established hash table** (`tcp_ehash`).  
- `connect()` on client side: kernel picks ephemeral source port, sends SYN, enters `TCP_SYN_SENT`.
- Simultaneous `connect()` to same server:port from same client IP:port fails with `EADDRINUSE` unless `SO_REUSEADDR` set *before* `bind()`.
- `SO_REUSEPORT` (Linux 3.9+, SO_REUSEPORT_LB on BSD): allows multiple sockets to bind identical IP:port; kernel distributes incoming SYNs via hash of 4-tuple across listening sockets (load balancing).

### UDP sockets
- `SOCK_DGRAM`: no connection state; `bind()` optional. `sendto()`/`recvfrom()` specify remote endpoint per call.
- `connect()` on UDP socket: **filters** incoming packets to only those matching the connected 4-tuple; enables `send()`/`recv()` and ICMP error delivery (e.g., `ECONNREFUSED`).
- No listen/accept; single socket handles all peers.

### Socket options (selected, `setsockopt`/`getsockopt`)
| Option | Level | Effect |
|--------|-------|--------|
| `SO_REUSEADDR` | SOL_SOCKET | Allows bind to port in `TIME_WAIT`; permits multiple binds if all set before first `listen()` |
| `SO_REUSEPORT` | SOL_SOCKET | Enables multi-socket bind to same IP:port with kernel load balancing |
| `TCP_NODELAY` | IPPROTO_TCP | Disables Nagle algorithm; sends segments immediately (critical for latency-sensitive RPC) |
| `TCP_CORK` | IPPROTO_TCP | Accumulates data until uncorked or MSS reached; opposite of NODELAY |
| `SO_RCVBUF`/`SO_SNDBUF` | SOL_SOCKET | Receive/send buffer sizes (doubled by kernel; see `net.core.rmem_max`) |
| `SO_LINGER` | SOL_SOCKET | Controls `close()` behavior: `l_onoff=1, l_linger=0` → RST sent (hard close) |
| `IP_TRANSPARENT` | SOL_IP | Allows binding to non-local IPs (used by proxies/TPROXY) |

### TIME_WAIT and port reuse
- Active closer enters `TIME_WAIT` for **2×MSL** (Maximum Segment Lifetime = 60s per RFC 793 → 120s). Linux uses `tcp_fin_timeout` (default 60s) for orphaned sockets, but strict `TIME_WAIT` is 60s.
- `tcp_tw_reuse` (default 2): allows reuse of `TIME_WAIT` sockets for new outgoing connections if timestamp option (RFC 1323) permits PAWS safety.
- `tcp_tw_recycle` (removed Linux 4.12): was broken with NAT; never enable.

### IPv6 specifics
- `AF_INET6` socket with `IPV6_V6ONLY=0` (Linux default) creates **dual-stack** socket: accepts IPv6 and IPv4-mapped (`::ffff:0:0/96`) connections.
- `bind(::, port)` on dual-stack socket reserves port for both IPv4 and IPv6.
- `IPV6_V6ONLY=1` restricts to IPv6 only; separate IPv4 socket needed for 0.0.0.0.

### Kernel data structures (Linux)
- `struct socket`: VFS inode wrapper, holds `struct sock *sk`, file operations.
- `struct sock`: protocol-agnostic network layer state (queues, timers, buffers, 4-tuple).
- `struct tcp_sock`: TCP-specific (congestion control, SACK, retransmit queues).
- Hash tables: `tcp_ehash` (established), `tcp_listen_hash` (listening), `tcp_bind_hash` (bound ports).
- Per-CPU `tcp_port_rover` for ephemeral allocation.

## Architecture / flow

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Note over Client,Server: TCP 3-way handshake
    Client->>Server: SYN (seq=x, sport=ephemeral, dport=80)
    Server->>Client: SYN-ACK (seq=y, ack=x+1)
    Client->>Server: ACK (ack=y+1)
    Note over Client,Server: Connection established
    Client->>Server: Data segments
    Server->>Client: ACK + Data
    Note over Client,Server: Active close (Client)
    Client->>Server: FIN (seq=u)
    Server->>Client: ACK (ack=u+1)
    Server->>Client: FIN (seq=v)
    Client->>Server: ACK (ack=v+1)
    Note over Client: TIME_WAIT (2*MSL)
```

## Key terms
**Ephemeral port** — Short-lived source port automatically assigned by kernel from dynamic range (49152–65535) for outgoing connections or `bind(0)`.

**Socket pair (4-tuple)** — Unique connection identifier: `{protocol, local IP, local port, remote IP, remote port}`; two connections cannot share the same 4-tuple.

**SOMAXCONN** — Kernel cap on `listen()` backlog argument; Linux 4096, BSD 128; actual queue size = `min(backlog, net.core.somaxconn)`.

**TIME_WAIT** — Mandatory 2×MSL (120s RFC 793, 60s Linux `tcp_fin_timeout`) state after active close to handle delayed packets; prevents port reuse until expiry.

**SYN queue / Accept queue** — Two distinct kernel queues in `TCP_LISTEN`: SYN queue holds half-open connections (SYN received), accept queue holds fully established connections ready for `accept()`.

**SO_REUSEPORT** — Socket option (Linux 3.9+) allowing multiple sockets to bind identical IP:port; kernel distributes incoming connections via 4-tuple hash.

## Example
```bash
# Show all listening TCP sockets with PIDs, including kernel port allocation
ss -ltnp 'sport = :80'
# Output:
# State   Recv-Q Send-Q Local Address:Port  Peer Address:Port  Process
# LISTEN  0      4096   0.0.0.0:80         0.0.0.0:*          users:(("nginx",pid=1234,fd=6))
```
Demonstrates `ss` (iproute2) inspecting kernel socket table: LISTEN state, backlog 4096 (SOMAXCONN), bound to 0.0.0.0:80 (INADDR_ANY), held by nginx PID 1234.

## Common mistakes
1. **Assuming `bind(port=0)` guarantees a port outside `ip_local_port_range`** — kernel *only* allocates from that range; `bind(0)` never uses well-known/registered ports.
2. **Setting `SO_REUSEADDR` after `bind()`** — must be set *before* `bind()` to allow reuse of `TIME_WAIT` ports; post-bind has no effect.
3. **Confusing `listen()` backlog with accept queue size** — backlog caps *both* SYN queue and accept queue; actual accept queue = `min(backlog, somaxconn)`; SYN queue controlled separately by `tcp_max_syn_backlog`.
4. **Expecting `connect()` on UDP to establish a connection** — UDP `connect()` only sets a default remote endpoint and filters incoming packets; no handshake, no state in kernel beyond the filter.

## Lesser-known internals
- **Port allocation uses per-CPU `tcp_port_rover`** — each CPU caches a roving pointer into the ephemeral range to avoid global lock contention; allocation scans forward from rover, wraps at range end.
- **`TCP_REPAIR` socket option (Linux 3.5+)** — allows userspace to manipulate TCP state machine directly (e.g., for checkpoint/restore, connection migration); requires `CAP_NET_ADMIN`.
- **Dual-stack `IPV6_V6ONLY=0` binds port for both AF families** — a single `bind(::, 80)` on dual-stack socket reserves port 80 for IPv4 *and* IPv6; subsequent `bind(0.0.0.0, 80)` fails with `EADDRINUSE` even though `ss -ltnp` shows only one entry.

## Topics to explore further
- **TCP congestion control algorithms** (CUBIC, BBR, Reno) — how kernel manages cwnd/ssthresh per socket; `setsockopt(TCP_CONGESTION)`
- **Socket buffer tuning** — `net.core.rmem_max`, `wmem_max`, `tcp_rmem`, `tcp_wmem` interaction with `SO_RCVBUF`/`SO_SNDBUF` and autotuning
- **XDP/AF_XDP** — bypassing kernel socket layer for high-performance packet processing; zero-copy to userspace
- **QUIC/UDP socket APIs** — `sendmsg`/`recvmsg` with `UDP_SEGMENT`/`UDP_GRO` for batched transmission; kernel offloads

## Learn next
- **TCP internals** — congestion control, retransmission timers, SACK, window scaling; directly builds on socket state machine
- **Linux network stack architecture** — sk_buff, netfilter, qdisc, XDP; explains where sockets sit in packet path
- **TLS/SSL over sockets** — `SSL_CTX`, `SSL_new`, `SSL_set_fd`; application-layer security atop raw TCP sockets