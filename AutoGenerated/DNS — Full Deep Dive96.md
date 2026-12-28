# DNS — Full Deep Dive

## What it is
DNS (Domain Name System) is a hierarchical, distributed database that maps domain names to resource records, primarily IP addresses, using a query/response protocol. It operates through delegation from the root zone to top-level zones to authoritative name servers.

## Why it matters
Applications must resolve hostnames before establishing network connections, so DNS resolution failures, cache poisoning, or misconfiguration directly cause service outages and security incidents.

## How it actually works

**Protocol and transport**
DNS uses **UDP port 53** by default and **TCP port 53** when responses exceed the UDP size limit or during zone transfers. The default UDP payload limit is 512 bytes; oversized responses set the **TC** (Truncated) flag and the client retries over TCP. **EDNS0** (RFC 6891) negotiates larger payloads through an `OPT` pseudo-record without changing the port.

**Message format (RFC 1035)**
Every DNS message starts with a fixed 12-byte header containing: `ID` (16 bits), `QR` (1 bit; 0 = query, 1 = response), `OPCODE` (4 bits), `AA` (1 bit; Authoritative Answer), `TC` (1 bit), `RD` (1 bit; Recursion Desired), `RA` (1 bit; Recursion Available), `Z` (3 bits; reserved), `RCODE` (4 bits), and four 16-bit counts: `QDCOUNT`, `ANCOUNT`, `NSCOUNT`, `ARCOUNT`. The Question section carries `QNAME` (length-prefixed labels terminated by a zero-length root label), `QTYPE` (16 bits), and `QCLASS` (16 bits; `1` = `IN`). Each Resource Record in the answer, authority, or additional sections consists of `NAME`, `TYPE`, `CLASS`, `TTL` (32-bit unsigned seconds), `RDLENGTH` (16 bits), and `RDATA`.

**Namespace hierarchy and delegation**
The namespace is a rooted tree. The root zone (`.`) delegates to top-level zones such as `.com` and `.org`, which delegate to authoritative zones for individual domains. Delegation uses `NS` records in the parent zone. When a child zone's name servers are named inside that child zone, the parent supplies glue records (`A` or `AAAA`) to resolve the circular dependency.

**Resolver types**
- **Stub resolver**: client-side resolver (e.g., `getaddrinfo`, configured via `/etc/resolv.conf`) that sends a recursive query and cannot follow referrals.
- **Recursive resolver**: server that accepts recursive queries from stubs, performs the full lookup across the hierarchy, and caches results.
- **Authoritative name server**: server that stores original zone data and sets the `AA` bit in responses.

**Recursive versus iterative queries**
A recursive query (`RD=1`) requires the responding server to return the final answer or an error; it may not refer the client elsewhere. An iterative query (`RD=0`) returns the best answer available, usually a referral to a closer name server. Stub resolvers send recursive queries to recursive resolvers; recursive resolvers send iterative queries to root, TLD, and authoritative servers.

**Resolution order**
1. The stub resolver checks its local cache and hosts file.
2. On a miss, it sends a recursive query to its configured recursive resolver.
3. The recursive resolver queries a root server iteratively and receives a TLD referral.
4. It queries the TLD server iteratively and receives a referral to the domain's authoritative servers.
5. It queries an authoritative server iteratively and receives the resource record or `NXDOMAIN`.
6. The recursive resolver caches the answer according to its `TTL` and returns it to the stub.

**Caching**
Recursive resolvers cache resource records keyed by owner name, type, and class. Each record's `TTL` field governs retention time in seconds. Negative caching of `NXDOMAIN` uses the `MINIMUM` field of the zone's `SOA` record (RFC 2308).

**Common record types**
- `A` (1): IPv4 address.
- `AAAA` (28): IPv6 address.
- `NS` (2): authoritative name server for a zone.
- `CNAME` (5): canonical name alias.
- `MX` (15): mail exchange with a 16-bit preference value.
- `SOA` (6): zone metadata including primary server, responsible person, serial, refresh, retry, expire, and minimum.
- `PTR` (12): reverse name mapping under `in-addr.arpa` or `ip6.arpa`.
- `TXT` (16): arbitrary text.

**DNSSEC**
DNSSEC authenticates responses using `DNSKEY` (public key), `RRSIG` (signature), and `DS` (delegation signer) records, allowing resolvers to verify data origin and integrity.

## Architecture / flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Stub as Stub Resolver
    participant Rec as Recursive Resolver
    participant Root as Root Name Server
    participant TLD as TLD Name Server
    participant Auth as Authoritative Name Server

    App->>Stub: resolve hostname
    Stub->>Rec: recursive query
    Rec->>Root: iterative query
    Root-->>Rec: referral to TLD servers
    Rec->>TLD: iterative query
    TLD-->>Rec: referral to authoritative servers
    Rec->>Auth: iterative query
    Auth-->>Rec: resource record
    Rec-->>Stub: final answer
    Stub-->>App: IP address
```

## Key terms
**Recursive resolver** — server that performs iterative queries across the DNS hierarchy on behalf of a stub resolver and returns the final answer.
**Authoritative name server** — server that stores original zone data and answers with the `AA` bit set.
**Stub resolver** — lightweight client resolver that forwards recursive queries to a recursive resolver and cannot follow referrals.
**Resource Record (RR)** — DNS data unit consisting of owner name, type, class, TTL, and RDATA.
**Glue record** — `A` or `AAAA` record in a parent zone that provides the IP address of a child zone's name server.
**Zone** — contiguous portion of the DNS namespace served by one authoritative server.

## Example

```bash
$ dig +noall +answer example.com A
```
Sends a standard query for an IPv4 address record and prints only the answer section.

## Common mistakes
- Assuming UDP responses are always delivered whole; oversized responses are truncated (`TC=1`) and require a TCP retry.
- Placing a `CNAME` record at a zone apex; RFC 1034 requires `SOA` and `NS` records at the apex, which cannot coexist with a `CNAME`.
- Assuming `AA=1` proves the recursive resolver performed a fresh iterative lookup; the bit only indicates the responding server is authoritative for the zone, and the answer may have been served from its local cache.
- Blocking the TCP fallback path while permitting UDP; large responses fail after truncation because the client cannot complete the retry.

## Lesser-known internals
- DNS name compression replaces repeated domain name suffixes with two-byte pointers (leading bits `11`, followed by a 14-bit offset) to earlier bytes in the same message, reducing packet size.
- A `CNAME` record contains no IP address; the resolver must perform a separate lookup for the canonical name's `A` or `AAAA` record, and CNAME chains require multiple resolution steps.
- The `RD` query bit and the `RA` response bit are independent; a server may advertise recursion (`RA=1`) without being asked, and a client may request recursion (`RD=1`) from a server that does not provide it.

## Topics to explore further
- DNSSEC (RFC 4033–4045): origin authentication and data integrity using `DNSKEY`, `RRSIG`, and `DS` records.
- Split-horizon DNS: different zone data returned based on the client's source address or network.
- Anycast routing: multiple name servers share one IP address, with BGP directing clients to the nearest instance.
- DNS over TLS (RFC 7858) and DNS over HTTPS (RFC 8484): encrypted transport between stub and recursive resolver.

## Learn next
- DHCP — supplies stub resolvers with recursive resolver addresses via DHCP option 6.
- TCP/TLS handshake — requires DNS resolution before an application can connect to a hostname.
- BGP — underlies anycast routing used by root and TLD name server clusters.