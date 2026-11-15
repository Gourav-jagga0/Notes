# DHCP Deep Dive

## What it is
DHCP (Dynamic Host Configuration Protocol) is a UDP-based client-server protocol that automates IPv4 address assignment, subnet mask, default gateway, DNS servers, and other network configuration parameters. Defined in RFC 2131 (with updates in RFC 2132 for options), it operates on UDP ports 67 (server) and 68 (client), using a four-message exchange (DORA) to allocate leases with configurable durations.

## Why it matters
Every device joining an IPv4 network requires DHCP for zero-touch provisioning; misconfiguration causes address conflicts, routing failures, or DNS resolution breaks — common production incidents that manifest as intermittent connectivity or "works on my machine" failures.

## How it actually works

### DORA Exchange (RFC 2131 Section 4)
The four-message handshake uses **broadcast** for client→server (client has no IP) and **unicast/broadcast** for server→client based on `BROADCAST` flag (bit 0 of `flags` field):

1. **DHCPDISCOVER** — Client broadcasts (src: 0.0.0.0:68, dst: 255.255.255.255:67) with `chaddr` (MAC), `xid` (transaction ID), optional `parameter request list` (option 55)
2. **DHCPOFFER** — Server responds with offered `yiaddr` (your IP), `siaddr` (server IP), lease time (option 51), subnet mask (option 1), router (option 3), DNS (option 6); may include `xid` match
3. **DHCPREQUEST** — Client broadcasts acceptance, includes `server identifier` (option 54) to select offer, `requested IP address` (option 50) echoing `yiaddr`
4. **DHCPACK** — Server confirms, repeats lease parameters; client enters **BOUND** state

**Timing**: Client retransmits with exponential backoff (initial 4s, max 64s, RFC 2131 Section 4.4.1). `xid` (32-bit random) correlates messages; collisions are statistically negligible.

### Lease State Machine (RFC 2131 Section 4.4)
| State | Trigger | Action |
|-------|---------|--------|
| INIT | Startup | Send DHCPDISCOVER |
| SELECTING | DHCPOFFER received | Send DHCPREQUEST |
| REQUESTING | DHCPACK received | Enter BOUND, start T1/T2 timers |
| BOUND | T1 (50% lease) expires | Enter RENEWING, unicast DHCPREQUEST to server |
| RENEWING | DHCPACK received | Reset timers, stay BOUND |
| RENEWING | T2 (87.5% lease) expires | Enter REBINDING, broadcast DHCPREQUEST |
| REBINDING | DHCPACK received | Reset timers, stay BOUND |
| REBINDING | Lease expires | Enter INIT, release IP, restart |

**T1 = 0.5 × lease_time**, **T2 = 0.875 × lease_time** (RFC 2131 Section 4.4.5). Default lease: often 86400s (24h) but configurable per scope.

### DHCP Message Format (RFC 2131 Section 2)
Fixed 236-byte header + variable options (max 312 bytes over UDP, 576 MTU minus IP/UDP headers):

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|     op (1)    |   htype (1)   |   hlen (1)    |   hops (1)    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                            xid (4)                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           secs (2)            |           flags (2)           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          ciaddr (4)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          yiaddr (4)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          siaddr (4)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          giaddr (4)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                          chaddr (16)                          |
|                                                               |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                          sname (64)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                          file (128)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                          options (var)                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

- `op`: 1=BOOTREQUEST, 2=BOOTREPLY
- `htype`: 1=Ethernet (10Mb), 6=IEEE 802 (per RFC 1700)
- `hlen`: hardware address length (6 for Ethernet)
- `hops`: relay agent count (incremented per hop, max 16)
- `flags`: bit 0 = BROADCAST flag (1=client cannot receive unicast)
- `ciaddr`: client IP (only valid in BOUND/RENEWING/REBINDING)
- `yiaddr`: assigned IP (server→client)
- `siaddr`: server IP (next bootstrap server)
- `giaddr`: relay agent IP (0 if no relay)
- `chaddr`: client hardware address (MAC, padded to 16 bytes)
- `sname`: optional server hostname (null-terminated)
- `file`: boot filename (for PXE)

### Options (RFC 2132)
TLV format: **Tag (1 byte) | Length (1 byte) | Value (Length bytes)**. Terminator: tag 255 (end), tag 0 (pad).

| Tag | Name | Length | Description |
|-----|------|--------|-------------|
| 1 | Subnet Mask | 4 | Client subnet mask |
| 3 | Router | 4×N | Default gateway(s) |
| 6 | DNS Server | 4×N | Recursive resolvers |
| 15 | Domain Name | var | DNS suffix |
| 51 | IP Address Lease Time | 4 | Seconds (uint32, network order) |
| 53 | DHCP Message Type | 1 | 1=DISCOVER, 2=OFFER, 3=REQUEST, 4=DECLINE, 5=ACK, 6=NAK, 7=RELEASE, 8=INFORM |
| 54 | Server Identifier | 4 | Server IP (required in OFFER/ACK/NAK) |
| 55 | Parameter Request List | var | Client-requested options |
| 58 | Renewal Time (T1) | 4 | Seconds |
| 59 | Rebinding Time (T2) | 4 | Seconds |
| 60 | Vendor Class Identifier | var | Client vendor string |
| 61 | Client Identifier | var | Unique client ID (often MAC + type) |
| 82 | Relay Agent Information | var | Circuit ID + Remote ID (RFC 3046) |
| 121 | Classless Static Route | var | Destination/mask + router (RFC 3442) |

**Option 82 (Relay Agent Information)**: Added by relay agents; sub-option 1 = Circuit ID (port/VLAN), sub-option 2 = Remote ID (client MAC). Enables policy-based assignment.

### DHCP Relay Agent (RFC 1542, RFC 3046)
Forwards DHCP across subnets. Listens on UDP 67, encapsulates client broadcast as unicast to configured server IP(s):
1. Receives broadcast on `giaddr=0` interface
2. Sets `giaddr` = relay's IP on client-facing interface
3. Increments `hops`
4. Unicasts to DHCP server(s)
5. Server replies to `giaddr`; relay strips option 82, forwards to client via `chaddr`

**Cisco IOS example**:
```cisco
interface Vlan10
 ip helper-address 10.1.1.10
 ip dhcp relay information trusted
```

### DHCP Snooping (Cisco proprietary, widely implemented)
Layer 2 security feature on switches: builds **binding database** (MAC, IP, lease, VLAN, interface) from trusted DHCP traffic.

- **Trusted ports**: Uplinks to DHCP servers/relays — allow DHCP server messages (OFFER, ACK, NAK)
- **Untrusted ports**: Access ports — drop server messages, rate-limit client messages (default 10 pps), validate `chaddr` vs source MAC, insert option 82
- **Binding database**: Stored in NVRAM or remote (TFTP/FTP); survives reload via `ip dhcp snooping database`

**Attack mitigated**: Rogue DHCP server (DHCP starvation, MITM via fake gateway/DNS).

## Architecture / flow

```mermaid
sequenceDiagram
    participant C as Client (0.0.0.0:68)
    participant R as Relay Agent (giaddr)
    participant S as DHCP Server (10.1.1.10:67)
    
    Note over C,S: DORA with Relay Agent
    C->>R: DHCPDISCOVER (broadcast, chaddr=MAC, xid=0x12345678)
    R->>S: DHCPDISCOVER (unicast, giaddr=192.168.10.1, hops=1, opt82 added)
    S->>R: DHCPOFFER (unicast to giaddr, yiaddr=192.168.10.50, opt51=86400, opt54=10.1.1.10)
    R->>C: DHCPOFFER (broadcast if flags.broadcast=1, stripped opt82)
    C->>R: DHCPREQUEST (broadcast, opt50=192.168.10.50, opt54=10.1.1.10)
    R->>S: DHCPREQUEST (unicast to server, giaddr=192.168.10.1)
    S->>R: DHCPACK (unicast to giaddr, lease confirmed)
    R->>C: DHCPACK (broadcast/unicast, client enters BOUND)
    
    Note over C,S: Lease Renewal (T1=50%)
    C->>S: DHCPREQUEST (unicast to server IP, ciaddr=192.168.10.50)
    S->>C: DHCPACK (unicast, timers reset)
```

## Key terms
**giaddr** — Gateway IP address field in DHCP header; set by relay agent to its client-facing interface IP, used by server for scope selection and reply routing.  
**xid** — Transaction ID (32-bit random); correlates DORA messages, prevents cross-talk between concurrent clients.  
**chaddr** — Client hardware address (MAC); 16-byte field, primary key in DHCP snooping binding database.  
**Option 82** — Relay Agent Information option; carries Circuit ID (switch port/VLAN) and Remote ID (client MAC) for policy-based assignment and snooping validation.  
**T1/T2** — Renewal (50% lease) and rebinding (87.5% lease) timers; drive state transitions from BOUND→RENEWING→REBINDING.  
**Binding database** — DHCP snooping table mapping (MAC, IP, lease, VLAN, interface); persisted to survive switch reloads.

## Example
```bash
# tcpdump capture of DORA on client interface (eth0)
tcpdump -i eth0 -n -v port 67 or port 68

# Sample output showing xid correlation and option 53 (message type)
# 0.000000 IP 0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request from aa:bb:cc:dd:ee:ff, length 300, xid 0x1a2b3c4d
# 0.002145 IP 10.1.1.10.67 > 255.255.255.255.67: BOOTP/DHCP, Reply, length 300, xid 0x1a2b3c4d
# 0.002189 IP 0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request from aa:bb:cc:dd:ee:ff, length 300, xid 0x1a2b3c4d
# 0.002312 IP 10.1.1.10.67 > 255.255.255.255.67: BOOTP/DHCP, Reply, length 300, xid 0x1a2b3c4d
```

## Common mistakes
- **Assuming unicast replies by default**: Client sets `flags.broadcast=1` if it cannot receive unicast before IP assignment; server must honor this or client never gets OFFER/ACK.
- **Ignoring `giaddr` in multi-scope servers**: Server selects scope based on `giaddr` (relay IP), not incoming interface; wrong `giaddr` = wrong subnet assignment.
- **Forgetting option 82 on relay**: Without it, snooping cannot validate `chaddr` against switch port, enabling MAC spoofing attacks.
- **Setting lease time < 2× max network RTT**: If T1 expires before renewal completes (e.g., high latency), client enters REBINDING and broadcasts, increasing collision risk.

## Lesser-known internals
- **DHCPINFORM (message type 8)**: Client with static IP requests only options (DNS, domain); server replies with ACK containing options but no `yiaddr`. Used by Windows for WPAD/proxy discovery.
- **Client Identifier (option 61) overrides `chaddr`**: If present, server uses option 61 as lease key; enables non-MAC identifiers (e.g., DUID in DHCPv6, or custom strings). Two clients with same MAC but different option 61 get separate leases.
- **Decline/NAK race condition**: Client sends DECLINE (option 50) if ARP detects IP conflict; server marks address BAD. If server NAKs REQUEST (e.g., scope exhausted), client must restart DORA — but some implementations retry REQUEST indefinitely, causing broadcast storms.

## Topics to explore further
- **DHCPv6 (RFC 8415)**: Stateful/stateless modes, DUID instead of MAC, prefix delegation (IA_PD), no broadcast (uses ff02::1:2)
- **DHCP Failover Protocol (RFC 7473)**: Hot standby / load balancing between servers, MCLT (Maximum Client Lead Time) for lease synchronization
- **PXE Boot (RFC 4578)**: DHCP options 60 (vendor class), 66 (TFTP server), 67 (bootfile) for network booting
- **DHCP Authentication (RFC 3118)**: HMAC-MD5 signed messages; rarely deployed due to key management complexity

## Learn next
- **DHCPv6** — IPv6 addressing uses DHCPv6 for stateful config; fundamentally different (no broadcast, DUID-based, prefix delegation)
- **IPv4 Subnetting & VLSM** — DHCP scope design requires precise subnet math; /24 vs /23 vs VLSM changes lease pool size and broadcast domain
- **Network Boot / PXE** — DHCP options 66/67 + TFTP/HTTP boot flow; critical for bare-metal provisioning and diskless workstations