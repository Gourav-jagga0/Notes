# SSH — Secure Shell Protocol

## What it is
SSH-2 is a cryptographic network protocol that operates network services securely over an unsecured network using a client-server architecture. It provides an encrypted transport, user authentication, and multiplexed channels over a single TCP connection. The protocol is specified by RFC 4251, RFC 4252, RFC 4253, RFC 4254, and RFC 4256.

## Why it matters
Developers use SSH for remote shell access, secure file transfer, and TCP port forwarding through untrusted networks without deploying a separate VPN.

## How it actually works

SSH-2 runs over TCP, default port 22, and is divided into three layers: transport, user authentication, and connection.

### Transport layer (RFC 4253)
After the TCP handshake, both sides exchange version strings in the format `SSH-2.0-software version comments`. Each side then sends `SSH_MSG_KEXINIT`, listing supported algorithms for key exchange, host key, symmetric cipher, MAC, and compression.

The client and server perform an authenticated Diffie-Hellman key exchange (finite-field DH, elliptic-curve DH, or curve25519) to derive a shared secret. The server proves possession of its host key by signing the exchange hash; the client verifies the signature against `known_hosts`. The shared secret is passed through the key derivation function defined in RFC 4253 to produce encryption keys, initialization vectors, and MAC keys. Supported algorithms include `diffie-hellman-group14-sha256`, `ecdh-sha2-nistp256`, `curve25519-sha256`, `aes128-ctr`, `chacha20-poly1305@openssh.com`, `hmac-sha2-256`, `ssh-ed25519`, `ssh-rsa`, and `ecdsa-sha2-nistp256`.

The cost of key exchange is dominated by modular exponentiation over a prime field.

### Packet format
Each encrypted packet follows this binary layout:

- `uint32 packet_length` — length of `padding_length + payload + padding`, excluding itself and the MAC
- `byte padding_length`
- `byte[payload_length]` payload
- `byte[padding_length]` padding
- `byte[mac_length]` message authentication code

The MAC is computed over `sequence_number || packet`, where `sequence_number` is a 32-bit counter initialized to zero and incremented per packet in each direction. Replayed or reordered packets fail MAC verification even if they decrypt correctly.

### User authentication layer (RFC 4252)
Runs over the encrypted transport. Methods include `password`, `publickey`, `keyboard-interactive`, and `hostbased`. For `publickey`, the client signs a challenge with its private key, and the server verifies the signature against `authorized_keys`.

### Connection layer (RFC 4254)
Multiplexes multiple logical channels over one encrypted connection. Each channel has a 32-bit local channel number, a 32-bit remote channel number, a window size, and a maximum packet size. Channel types include `session` (remote shell or command), `direct-tcpip` (local port forwarding), and `forwarded-tcpip` (remote port forwarding). Flow control uses `SSH_MSG_CHANNEL_WINDOW_ADJUST`; a sender blocks when its channel window reaches zero.

### Port forwarding
- Local (`-L [bind_address:]port:host:hostport`): forwards a local TCP port to `host:hostport` through the SSH server.
- Remote (`-R [bind_address:]port:host:hostport`): forwards a remote TCP port back to `host:hostport` through the client.
- Dynamic (`-D [bind_address:]port`): runs a SOCKS server on the client that tunnels traffic through the SSH connection.

### scp vs sftp
`scp` invokes the remote `scp` command over a session channel; it is the BSD RCP protocol tunneled through SSH and lacks resume, directory listing, and atomic rename semantics. `sftp` is the SSH File Transfer Protocol subsystem, invoked as a subsystem over a channel, providing random access, directory operations, and resume. It is not FTP over SSH.

## Architecture / flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: TCP SYN to port 22
    S-->>C: TCP SYN-ACK
    C->>S: SSH-2.0 version string
    S-->>C: SSH-2.0 version string
    C->>S: SSH_MSG_KEXINIT (algorithm lists)
    S-->>C: SSH_MSG_KEXINIT (algorithm lists)
    C->>S: DH public value + SSH_MSG_NEWKEYS
    S-->>C: DH public value + host key signature + SSH_MSG_NEWKEYS
    C->>S: SSH_MSG_USERAUTH_REQUEST (publickey/password)
    S-->>C: SSH_MSG_USERAUTH_SUCCESS
    C->>S: SSH_MSG_CHANNEL_OPEN (session)
    S-->>C: SSH_MSG_CHANNEL_OPEN_CONFIRMATION
    C->>S: SSH_MSG_CHANNEL_REQUEST (exec or shell)
```

## Key terms
- **Subsystem** — a named service, such as `sftp`, multiplexed over an SSH channel instead of a separate TCP connection.
- **authorized_keys** — the server-side file listing public keys accepted for `publickey` user authentication, typically `~/.ssh/authorized_keys`.
- **KEXINIT** — the first transport-layer message listing each side's supported algorithms for key exchange, encryption, MAC, and compression.
- **known_hosts** — the client-side file mapping hostnames to accepted host public keys, typically `~/.ssh/known_hosts`.
- **Session channel** — a channel type used for remote shell execution, command execution, or PTY allocation.
- **direct-tcpip** — a channel type used for local port forwarding from the client side.

## Example

```ssh-config
Host bastion
  HostName bastion.example.com
  Port 22
  User deploy
  IdentityFile ~/.ssh/id_ed25519
  LocalForward 5432 db.internal:5432
  StrictHostKeyChecking yes
```

Demonstrates `ssh_config` directives for identity selection and local port forwarding.

## Common mistakes
- Treating `scp` as a modern file protocol; it is RCP over SSH and lacks SFTP's resume, directory listing, and atomic operations.
- Setting `StrictHostKeyChecking no` globally, which silently accepts unknown host keys and removes MITM detection on host key rotation.
- Assuming a verified host key authorizes the user; host authentication occurs at transport setup, while user authentication is a separate layer that follows.
- Assuming the daemon listens on the default port; `sshd_config` `Port` can bind any TCP port, and clients must match with `-p`.

## Lesser-known internals
- Channel flow control is independent per channel; a zero window on one channel does not block other channels on the same connection.
- `SSH_MSG_CHANNEL_WINDOW_ADJUST` is the only mechanism the receiver uses to signal additional window space; without it, the sender blocks when the window hits zero.
- The `none` encryption cipher is defined in SSH-2 and provides no confidentiality; it is typically disabled in `sshd_config` via `Ciphers` but may be accepted if not explicitly restricted.

## Topics to explore further
- OpenSSH certificate format — CA-signed host and user keys that replace `known_hosts` and `authorized_keys` distribution.
- `ProxyJump` (`-J`) and `ProxyCommand` — multi-hop bastion traversal without agent forwarding.
- SSH agent protocol (`ssh-agent`, `SSH_AUTH_SOCK`) — key custody and forwarding semantics across hops.

## Learn next
- TLS — record-layer framing and authenticated key exchange applied to HTTPS and other application protocols.
- `sshd` server hardening — `sshd_config` directives that govern authentication, ciphers, and session limits.
- WireGuard — network-layer tunneling that reuses cryptographic handshake patterns similar to SSH transport.