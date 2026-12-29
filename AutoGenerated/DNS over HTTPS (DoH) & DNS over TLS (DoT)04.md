# DNS over HTTPS (DoH) & DNS over TLS (DoT)

## What it is
DoH and DoT are protocols that encapsulate DNS queries and responses inside encrypted transport sessions between a client and a recursive resolver. DoH carries DNS messages over HTTP/2 or HTTP/3 using the `application/dns-message` media type. DoT carries DNS messages directly over a TLS session with a two-octet length prefix, typically on TCP port 853.

## Why it matters
Encrypted DNS causes application DNS resolution to bypass the OS stub resolver and system settings, so split-horizon DNS, local name resolution, and corporate filtering can fail silently. Developers must account for browser and operating system encrypted DNS defaults when debugging name resolution failures.

## How it actually works

DoT (RFC 7858) runs DNS over a persistent TLS session, typically on TCP port 853. Each DNS message is framed with a two-octet, big-endian length prefix that excludes the prefix bytes themselves; the receiver reads the length, then reads exactly that many octets as one complete DNS message because TLS provides a byte stream with no inherent message boundaries. TLS 1.2 or later is used; authentication operates in strict mode (certificate hostname verified against the resolver) or opportunistic mode (encryption without verification).

DoH (RFC 8484) encapsulates DNS messages inside HTTP/2 or HTTP/3 on TCP port 443, or UDP port 443 for HTTP/3. The DNS wire message is placed in the HTTP message body with Content-Type `application/dns-message`. Clients may use an HTTP POST with the binary DNS message as the request body, or an HTTP GET with the DNS message base64url-encoded without padding in the `dns` query parameter. The resolver returns an HTTP response whose body is the DNS wire message. HTTP/2 header compression (HPACK) and stream multiplexing reduce per-query overhead, though a single HTTP/2 connection remains subject to stream-level head-of-line blocking.

All encrypted DNS traffic begins with the standard DNS wire format defined in RFC 1035: a 12-byte header containing ID, flags, QDCOUNT, ANCOUNT, NSCOUNT, and ARCOUNT, followed by the Question, Answer, Authority, and Additional resource record sections. Parsing a DNS message is O(n) time and O(n) space where n is message size. The TLS handshake adds one round trip (1-RTT) before the first query can be sent; subsequent queries on a reused session avoid this handshake cost.

Resolution order:
1. The application requests a name through the OS stub resolver.
2. If encrypted DNS is configured, the stub resolver or browser forwards the DNS wire query to the DoH/DoT client.
3. The client establishes or reuses a TLS session to the recursive resolver.
4. The client sends the framed DNS message; the resolver decrypts it and performs recursive resolution, typically by issuing iterative queries to authoritative servers. Those upstream queries are usually unencrypted DNS unless the resolver itself is configured for encrypted transport.
5. The resolver returns the DNS response, framed per DoT or DoH, over the encrypted session.
6. The client parses the wire-format response and returns the answer to the application.

Browser implementation: Firefox exposes encrypted DNS through `network.trr.uri` (DoH endpoint template) and `network.trr.bootstrapAddress` (resolver IP used before DoH is available). Chromium uses `--dns-over-https-mode` and `--dns-over-https-templates`. Browsers may query the canary domain `use-application-dns.net`; if the network returns NXDOMAIN or a synthetic response, the browser disables DoH and falls back to the system resolver to avoid breaking captive portals and split-horizon DNS.

Privacy boundary: encryption protects the query payload and response from local network observers, but the recursive resolver sees the full query and client IP. Metadata such as query timing, response size, and resolver IP remain visible. Encrypted DNS does not validate DNS data origin; DNSSEC is a separate layer.

## Architecture / flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Stub as OS Stub Resolver
    participant Client as DoH/DoT Client
    participant Transport as TLS / HTTP Session
    participant Resolver as Recursive Resolver
    participant Auth as Authoritative Server

    App->>Stub: resolve(name)
    Stub->>Client: DNS wire query
    Client->>Transport: TLS handshake
    Transport->>Resolver: encrypted session established
    Client->>Resolver: framed DNS message
    Resolver->>Auth: iterative DNS query (optional)
    Auth-->>Resolver: DNS response
    Resolver-->>Client: framed DNS response
    Client-->>Stub: parsed DNS answer
    Stub-->>App: resolved address
```

## Key terms

**Recursive resolver** — DNS server that performs iterative queries to authoritative servers on behalf of a client and returns the final answer.

**Stub resolver** — lightweight client-side resolver that forwards requests to a recursive resolver rather than performing full recursion itself.

**DNS wire format** — binary message structure defined in RFC 1035, consisting of a 12-byte header followed by question, answer, authority, and additional sections.

**ALPN** — Application-Layer Protocol Negotiation TLS extension used to select HTTP/2 or HTTP/3 over an encrypted connection.

**Split-horizon DNS** — DNS configuration where different answers are returned based on client network location, often broken when encrypted DNS bypasses local resolvers.

**Middlebox** — network device that inspects or modifies traffic, such as a firewall or TLS inspection appliance.

## Example

```bash
curl -s 'https://cloudflare-dns.com/dns-query?name=example.com&type=A' \
  -H 'accept: application/dns-message' \
  --output example.com.bin
```
Demonstrates a DoH GET request; the response body is raw DNS wire format.

## Common mistakes

- Assuming DoT and DoH share the same default port; they use different default ports, so firewall rules for one do not cover the other.
- Configuring encrypted DNS in a browser while relying on split-horizon DNS or local `.local` names; encrypted DNS bypasses the OS stub resolver and local search domains, causing internal names to fail.
- Treating encrypted DNS as authentication of DNS data; it provides transport encryption only, not DNSSEC validation or origin proof.
- Assuming encryption hides the query from the resolver; the recursive resolver sees the full query name and client IP.

## Lesser-known internals

- DoH GET requests are subject to URL length limits; large DNS payloads, such as responses with many DNSSEC records, may require POST instead.
- Enterprise TLS inspection can terminate DoH or DoT at a middlebox, meaning encryption extends only to the inspection point, not the recursive resolver.
- DNS query names and transaction IDs remain in plaintext inside the encrypted tunnel; encryption protects transport, not query content from the resolver itself.

## Topics to explore further

- **DNSSEC** — provides origin authentication and data integrity for DNS records, complementary to transport encryption.
- **Oblivious DNS over HTTPS (ODoH)** — proxies DoH through a relay to separate client identity from query content.
- **Encrypted Client Hello (ECH)** — hides TLS SNI, preventing network observers from identifying the DoH or DoT resolver hostname.
- **Multicast DNS (mDNS) and LLMNR** — local name resolution protocols that encrypted DNS does not cover and may conflict with in split-horizon environments.

## Learn next

- **DNSSEC** — validates DNS response authenticity beyond transport encryption.
- **Oblivious DNS over HTTPS (ODoH)** — hides client IP from recursive resolver.
- **Encrypted Client Hello (ECH)** — conceals resolver SNI from network observers.