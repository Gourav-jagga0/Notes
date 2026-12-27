# Socket Programming Basics

## What it is
Socket programming is the use of the BSD socket API to create communication endpoints between processes, typically across a network, using transport protocols such as TCP or UDP. A socket is bound to a local address (IP and port) and optionally to a remote address, forming an endpoint identified by a 5-tuple.

## Why it matters
Nearly all networked services—HTTP servers, databases, message brokers—are built on sockets as the fundamental primitive for transporting bytes between processes on different hosts.

## How it actually works

Address families and socket types:
- `AF_INET` (IPv4), `AF_INET6` (IPv6), `AF_UNIX` (local inter-process communication).
- `SOCK_STREAM` provides reliable, ordered, connection-oriented byte streams over TCP (RFC 793). `SOCK_DGRAM` provides connectionless, unreliable datagrams over UDP (RFC 768).
- The `protocol` argument is usually `0`, selecting the default protocol for the given domain and type.

POSIX socket API signatures:
```c
int socket(int domain, int type, int protocol);
int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
int listen(int sockfd, int backlog);
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

Server passive-open sequence:
1. `socket()` creates an unbound socket and returns a file descriptor referencing an entry in the kernel socket table.
2. `bind()` assigns a local protocol address to the socket. The `sockaddr_in` structure uses network byte order: `sin_port` is set via `htons()`, and `sin_addr` is set to `INADDR_ANY` to listen on all interfaces or to a specific IP. Binding to port `0` requests an ephemeral port from the IANA range 49152–65535.
3. `listen()` marks the socket as a passive listener and sets the backlog, the maximum length of the queue of pending completed connections. The kernel maintains both an incomplete connection queue (SYN backlog) and a completed connection queue (accept queue). The operating system may clamp the requested backlog to a system maximum, such as `somaxconn` on Linux.
4. `accept()` removes the first completed connection from the accept queue and returns a new connected socket file descriptor. The original listening socket remains in the passive state and continues accepting new connections.

Client active-open sequence:
1. `socket()` creates a socket.
2. `connect()` initiates a TCP three-way handshake: the client sends `SYN`, the server replies `SYN-ACK`, the client sends `ACK`. The call blocks until the handshake completes or fails. For UDP, `connect()` performs no handshake; it only records the default destination address for subsequent `send()`/`recv()` calls.

Data transfer uses `send()`/`write()` and `recv()`/`read()` on the connected socket. `close()` terminates the socket; for TCP, this initiates connection teardown and may leave the socket in `TIME_WAIT`.

Byte order: Multi-byte integer fields in addresses and ports use network byte order (big-endian). Hosts convert with `htons()`/`htonl()` and `ntohs()`/`ntohl()`.

Blocking behavior: By default, socket operations are blocking. `accept()` and `connect()` block until an event completes. With `O_NONBLOCK`, they return `EAGAIN`/`EWOULDBLOCK` immediately if no data is available, or `EINPROGRESS` for `connect()` while the handshake is in flight.

Memory and complexity: Each socket consumes kernel memory for send and receive buffers. The syscalls themselves are O(1); connection establishment latency is dominated by one round-trip time (RTT) for the TCP handshake.

## Architecture / flow

```mermaid
sequenceDiagram
    autonumber
    participant S as Server
    participant K as Kernel
    participant C as Client
    S->>K: socket(AF_INET, SOCK_STREAM)
    S->>K: bind(sockfd, addr, port)
    S->>K: listen(sockfd, backlog)
    C->>K: socket(AF_INET, SOCK_STREAM)
    C->>K: connect(sockfd, server_addr)
    K->>K: TCP handshake: SYN, SYN-ACK, ACK
    K-->>C: connect returns
    S->>K: accept(sockfd)
    K-->>S: new connected fd
    S->>C: established byte stream
```

## Key terms
- **Socket** — communication endpoint identified by domain, type, protocol, and local/remote addresses.
- **File descriptor** — integer index into the per-process file descriptor table that references an open socket.
- **Three-way handshake** — TCP connection establishment sequence consisting of SYN, SYN-ACK, and ACK segments.
- **Ephemeral port** — transient transport port assigned by the OS, typically from the IANA range 49152–65535.
- **Network byte order** — big-endian byte order required for multi-byte integers in network protocol headers.

## Example
```c
int sfd = socket(AF_INET, SOCK_STREAM, 0);
struct sockaddr_in addr = {
    .sin_family = AF_INET,
    .sin_port = htons(8080),
    .sin_addr.s_addr = INADDR_ANY
};
bind(sfd, (struct sockaddr *)&addr, sizeof(addr));
listen(sfd, 128);
int cfd = accept(sfd, NULL, NULL);
```
Demonstrates the passive-open server sequence: socket creation, binding to port 8080 on all interfaces, listen, and accept.

## Common mistakes
- Assuming the `listen()` backlog equals the maximum concurrent connections; it bounds only the completed-connection queue and may be clamped by the kernel.
- Omitting `htons()` when assigning `sin_port`, which silently produces the wrong port on little-endian hosts.
- Calling `accept()` before `listen()`, which returns `EINVAL` because the socket is not in passive state.
- Assuming `connect()` on a UDP socket establishes a connection; it only sets the default destination address and performs no handshake.

## Lesser-known internals
- `accept()` creates a new socket file descriptor for the peer; the original listening socket never enters the connected state and cannot send or receive application data.
- A socket in `TIME_WAIT` blocks immediate rebinding to the same local address and port unless `SO_REUSEADDR` is set; even then, two sockets cannot share the same local and remote address pair simultaneously.
- A non-blocking `connect()` returns `EINPROGRESS`; completion must be detected later with `select()`, `poll()`, or `epoll()` by checking for writability or `EPOLLERR`.

## Topics to explore further
- I/O multiplexing with `select`, `poll`, or `epoll` to handle many sockets without one thread per connection.
- Socket options `SO_REUSEADDR` and `SO_REUSEPORT` for address rebinding and port sharing.
- TCP keepalive and tuning parameters such as `TCP_KEEPIDLE` for detecting dead peers.
- UNIX domain sockets (`AF_UNIX`) for local IPC using the same API without the IP stack.

## Learn next
- I/O multiplexing (epoll/kqueue) — scales socket handling beyond one connection per thread.
- TCP state machine — explains TIME_WAIT, SYN backlog, and connection teardown.
- UNIX domain sockets — same API, local-only transport without the IP stack.