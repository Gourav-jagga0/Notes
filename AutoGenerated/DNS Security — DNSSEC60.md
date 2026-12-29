# DNS Security — DNSSEC

## What it is
DNSSEC (DNS Security Extensions) is a set of IETF specifications that authenticate DNS response data using public-key cryptography. It enables resolvers to verify that DNS records originate from the authoritative zone and have not been altered in transit. DNSSEC provides origin authentication and data integrity, but not confidentiality.

## Why it matters
Without DNSSEC, an attacker can spoof DNS responses and redirect traffic to malicious endpoints because standard DNS lacks cryptographic validation of record authenticity. Developers encounter this when services depend on DNS-based service discovery, email routing (MX), or TLS certificate validation via CAA records.

## How it actually works
DNSSEC authenticates DNS data by attaching cryptographic signatures to RRsets rather than individual packets. The authoritative zone generates a key pair: a Zone Signing Key (ZSK) signs the zone's RRsets, and a Key Signing Key (KSK) signs the DNSKEY RRset that publishes the zone's public keys. The parent zone publishes a DS record containing a digest of the child's KSK public key, creating a verifiable link from parent to child.

Core record types (RFC 4034):

- `DNSKEY`: flags (2 octets), protocol (1 octet, value 3), algorithm (1 octet), public key (variable).
- `RRSIG`: type covered (2), algorithm (1), labels (1), original TTL (4), signature expiration (4), signature inception (4), key tag (2), signer's name (variable), signature (variable).
- `DS`: key tag (2), algorithm (1), digest type (1), digest (variable). SHA-256 is digest type 2; SHA-1 is type 1 and deprecated.
- `NSEC` / `NSEC3`: authenticated denial of existence.

Validation flow:

1. Resolver sends a query with the EDNS0 DO bit set (RFC 3225) over DNS port 53 (UDP/TCP).
2. Authoritative server returns the RRset plus its RRSIG.
3. Resolver fetches the zone DNSKEY and verifies the RRSIG using the public key, checking signature inception and expiration against current time.
4. Resolver walks up the delegation chain: the parent zone DS record must hash to the child's KSK DNSKEY; the parent DNSKEY is validated via its own DS in the grandparent, recursively to the root trust anchor.
5. If any signature fails, timestamps are invalid, or the chain cannot be anchored, the result is marked bogus and discarded.

Common signing algorithms include RSA/SHA-256 (algorithm 8), ECDSA P-256 (algorithm 13), and Ed25519 (algorithm 15). Verification cost is asymmetric-cryptography dependent and independent of zone size per RRset, but signed zones are larger because every RRset carries an RRSIG, frequently pushing UDP responses past the 512-byte limit and requiring EDNS0 or TCP fallback.

## Architecture / flow

```mermaid
sequenceDiagram
    participant R as Resolver
    participant C as Child Zone (example.com)
    participant P as Parent Zone (.com)
    participant ROOT as Root Zone
    R->>C: Query A, EDNS0 DO=1
    C-->>R: A + RRSIG(A), DNSKEY + RRSIG(DNSKEY)
    R->>P: Query DS example.com
    P-->>R: DS + RRSIG(DS)
    R->>ROOT: Query DS .com (recursive trust anchor walk)
    ROOT-->>R: DS + RRSIG(DS)
    R->>R: Verify signatures and timestamps to root trust anchor
```

## Key terms
- **Zone Signing Key (ZSK)** — private/public key pair used to sign a zone's RRsets; separate from the KSK to allow different rollover policies.
- **Key Signing Key (KSK)** — private/public key pair used to sign the zone's DNSKEY RRset; its public key is referenced by the parent's DS record.
- **Key tag** — 16-bit value derived from DNSKEY RDATA that lets an RRSIG reference a signing key without transmitting the full public key.
- **Authenticated denial** — cryptographic proof that a queried name or RR type does not exist, provided by NSEC or NSEC3 records.
- **Trust anchor** — configured DNSKEY or DS record, typically for the root zone, used as the cryptographic starting point for chain validation.
- **EDNS0** — DNS extension (RFC 6891) that carries the DNSSEC OK (DO) bit and supports larger UDP payloads.

## Example

```bash
dig @1.1.1.1 example.com A +dnssec +multiline
```

Requests DNSSEC records from a validating resolver; inspect the `ad` flag in the header to confirm chain validation.

## Common mistakes
- Believing DNSSEC provides confidentiality — it signs data but does not encrypt it; use DoT/DoH for privacy.
- Creating a DS record from the ZSK instead of the KSK — the parent DS must hash the KSK public key that signs the child DNSKEY RRset.
- Ignoring RRSIG inception and expiration — resolvers reject signatures outside their validity window, causing sudden validation failures after key rollover.
- Disabling EDNS0 or using a 512-byte UDP buffer — signed responses often exceed 512 bytes, leading to truncation and validation failure.

## Lesser-known internals
- NSEC records list existing owner names in sorted order and a type bitmask, allowing anyone to enumerate the entire zone; NSEC3 hashes names with salt and iterations to slow enumeration but does not prevent offline dictionary attacks.
- Recursive resolvers perform validation; authoritative servers only sign data and never validate the chain for clients.
- A signed child zone with no corresponding DS record in the parent yields a bogus result, because the resolver cannot cryptographically link the child's DNSKEY to the parent.

## Topics to explore further
- DNS over TLS (DoT) — encrypts DNS transport to complement DNSSEC authentication.
- DANE / TLSA — binds TLS certificates to domain names using DNSSEC-authenticated records.
- DNSSEC key rollover — operational procedures for rotating ZSK and KSK keys without breaking validation.
- NSEC3 salt and iteration tuning — balances enumeration resistance against resolver CPU cost.

## Learn next
- DNS over TLS (DoT) — encrypts DNS transport where DNSSEC only authenticates.
- DANE / TLSA — publishes TLS certificate bindings in DNSSEC-signed zones.
- DNSSEC key rollover — safe rotation of ZSK and KSK keys in production zones.