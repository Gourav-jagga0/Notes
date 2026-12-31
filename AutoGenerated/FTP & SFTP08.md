# FTP & SFTP

## What it is
FTP (File Transfer Protocol, RFC 959) is an application-layer protocol that uses two separate TCP connections: a control connection for commands and responses, and a data connection for file content and directory listings. SFTP (SSH File Transfer Protocol) is a distinct protocol that runs as a subsystem over SSH-2, carrying both control and file data on a single encrypted TCP connection.

## Why it matters
Developers encounter FTP when integrating with legacy systems or exchanging files with external partners, and SFTP when automated, encrypted file transfer is required over untrusted networks.

## How it actually works

### FTP
- **Protocol and ports:** RFC 959. Default ports are `21/tcp` for the control connection and `20/tcp` for the data connection in active mode.
- **Control connection:** A persistent TCP connection. Commands are NVT ASCII lines terminated by CRLF. Server responses begin with a 3-digit code (e.g., `220`, `331`, `230`, `150`, `226`, `425`, `530`).
- **Transfer parameters:** `TYPE A` (ASCII), `TYPE I` (image/binary), `MODE S` (stream, default), `STRU F` (file structure).
- **Data transfer complexity:** Streaming a file is O(n) in bytes with O(1) additional protocol state beyond the control connection.
- **Active mode:** The client opens an ephemeral data port and sends `PORT h1,h2,h3,h4,p1,p2`, where the data port equals `p1 * 256 + p2`. The server initiates a TCP connection from its port `20` to the client-specified address and port.
- **Passive mode:** The client sends `PASV`. The server replies `227 Entering Passive Mode (h1,h2,h3,h4,p1,p2)`. The client then initiates the data connection to the server.
- **Per-transfer connections:** Each `RETR`, `STOR`, or `LIST` command opens a new data connection, which is closed when the transfer ends; a transfer-complete response is then sent on the control channel.
- **Security:** FTP transmits commands, credentials, and file data in plaintext by default.

### SFTP
- **Protocol and ports:** Not FTP over SSH. It is the SSH File Transfer Protocol, carried inside an SSH-2 connection (RFC 4253 transport, RFC 4254 connection) on default port `22/tcp`.
- **Subsystem:** The server exposes the `sftp` subsystem. After SSH authentication, the client requests the subsystem, then SFTP version negotiation occurs.
- **Packet framing:** Each packet is a 4-byte big-endian length prefix, a 1-byte type code, and a payload. Client requests carry a 4-byte request ID; server responses echo the ID for matching.
- **Key packet types:** `SSH_FXP_INIT` (1), `SSH_FXP_VERSION` (2), `SSH_FXP_OPEN` (3), `SSH_FXP_CLOSE` (4), `SSH_FXP_READ` (5), `SSH_FXP_WRITE` (6), `SSH_FXP_OPENDIR` (11), `SSH_FXP_READDIR` (12), `SSH_FXP_REMOVE` (13), `SSH_FXP_STAT` (17).
- **Handles:** `OPEN` and `OPENDIR` return opaque byte-string handles used in subsequent `READ`, `READDIR`, and `CLOSE` calls.
- **Security:** Encryption, integrity (MAC), and authentication (password or public key) are provided by the underlying SSH layer. There is no separate data port.

### Why SFTP replaced FTP
- One TCP connection eliminates the separate data channel, avoiding firewall and NAT traversal problems inherent to FTP's `PORT` and `PASV` commands.
- SSH host keys and public-key authentication replace FTP's plaintext password scheme.

## Architecture / flow
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: TCP 21 (control)
    S-->>C: 220 Service ready
    C->>S: USER / PASS
    S-->>C: 230 Logged in
    C->>S: PASV
    S-->>C: 227 Entering Passive Mode (ip,port)
    C->>S: TCP data port (RETR/STOR/LIST)
    S-->>C: file data or directory listing
    S-->>C: 226 Transfer complete
```

## Key terms
- **Control connection** — persistent TCP channel carrying FTP commands and responses.
- **Data connection** — separate TCP channel carrying file bytes and directory listings.
- **PASV** — FTP command instructing the server to await a client-initiated data connection.
- **PORT** — FTP command instructing the server to initiate a data connection to a client-specified address and port.
- **NVT ASCII** — default character encoding for FTP control-channel commands and responses.
- **SSH subsystem** — named server-side component (e.g., `sftp`) multiplexed over an authenticated SSH connection.

## Example
```bash
sftp -oPort=22 user@example.com <<'EOF'
put ./report.pdf /uploads/report.pdf
get /uploads/report.pdf ./report.pdf
bye
EOF
```
Demonstrates SFTP batch file transfer over SSH.

## Common mistakes
- Assuming SFTP is FTP encrypted with TLS; that combination is FTPS, a different protocol.
- Opening only port 21 in a firewall for FTP and neglecting port 20 (active) or the server's ephemeral passive range.
- Using active mode (`PORT`) from a client behind NAT, which requires the server to open an inbound connection to a non-routable address.
- Assuming FTP encrypts credentials or file contents by default.

## Lesser-known internals
- FTP opens a new data TCP connection for every `RETR`, `STOR`, or `LIST` operation, so transferring many small files repeats TCP handshake and slow-start overhead on top of the control session.
- SFTP multiplexes all file operations over one SSH channel using 32-bit request IDs; responses are matched to requests by ID and are not required to arrive in strict order.
- A `PASV` reply can contain the server's private RFC 1918 address when the server sits behind NAT, so the client attempts a data connection to an unreachable internal IP unless the server is configured with a public `pasv_address` or masquerade setting.

## Topics to explore further
- FTPS (RFC 4217) — FTP layered over explicit or implicit TLS.
- SCP — legacy SSH-based file copy protocol with semantics distinct from SFTP.
- rsync over SSH — delta-transfer algorithm for efficient file synchronization.
- WebDAV — HTTP extension for remote file authoring and versioning.

## Learn next
- FTPS — FTP with TLS encryption over separate control and data channels.
- SSH multiplexing — shell, SFTP, and port forwarding sharing one TCP connection.
- rsync — block-level delta transfer for synchronizing files efficiently.