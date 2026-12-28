# DNS Record Types

## What it is
DNS resource records are typed entries in a zone file or DNS response that map a domain name to a specific type of data, such as an IP address, mail server, or canonical name. Each record has an owner name, TTL, class, type, and RDATA. The type determines the semantics and binary layout of the RDATA section.

## Why it matters
Developers configure DNS records to route traffic, deliver email, verify domain ownership, and service-discover endpoints; misconfigured record types cause resolution failures that appear as application or network errors.

## How it actually works

DNS operates over UDP and TCP on port 53, defined by RFC 1035. A DNS message consists of a 12-octet header followed by Question, Answer, Authority, and Additional sections. Each Answer, Authority, or Additional entry is a Resource Record (RR) with this wire format:

- NAME: variable-length domain name, label-compressed with 14-bit pointers
- TYPE: 2-octet record type
- CLASS: 2-octet class (1 = IN)
- TTL: 4-octet unsigned 32-bit seconds
- RDLENGTH: 2-octet RDATA length in octets
- RDATA: type-specific data

Record types:

- **A** (TYPE 1): RDATA is exactly 4 octets representing an IPv4 address.
- **AAAA** (TYPE 28): RDATA is exactly 16 octets representing an IPv6 address.
- **CNAME** (TYPE 5): RDATA is a single domain name; the owner name is an alias for that canonical name. A CNAME owner cannot coexist with any other record at the same name.
- **MX** (TYPE 15): RDATA is a 2-octet unsigned preference value followed by a domain name. Lower preference values are tried first.
- **TXT** (TYPE 16): RDATA is one or more length-prefixed character strings; each string is one length octet plus up to 255 octets.
- **NS** (TYPE 2): RDATA is a single domain name identifying an authoritative name server.
- **SOA** (TYPE 6): RDATA is MNAME (primary master domain), RNAME (administrative mailbox in domain format), SERIAL (32-bit), REFRESH (32-bit), RETRY (32-bit), EXPIRE (32-bit), and MINIMUM (32-bit), all in seconds except SERIAL.
- **PTR** (TYPE 12): RDATA is a single domain name; used with owner names under `in-addr.arpa` for IPv4 and `ip6.arpa` for IPv6 reverse lookups.
- **SRV** (TYPE 33): RDATA is 2-octet priority, 2-octet weight, 2-octet port, and target domain name. Clients contact the lowest priority first; among equal priority, selection probability is proportional to weight.

Class IN (1) is the Internet class; CH and HS are defined but rarely used. Responses are cached according to TTL; negative responses are cached using the SOA MINIMUM field.

## Key terms

**Resource Record (RR)** — the basic data element in DNS, consisting of owner name, type, class, TTL, and RDATA.
**RDATA** — type-specific data portion of a resource record, whose format is defined by the record TYPE.
**Zone apex** — the root domain name of a DNS zone where SOA and NS records reside.
**Glue record** — an A or AAAA record for a name server that is itself authoritative for the zone, preventing circular dependencies.
**Negative caching** — caching of nonexistent domain or record type responses based on SOA MINIMUM TTL.

## Example

```bind
$ORIGIN example.com.
@ 3600 IN SOA ns1.example.com. admin.example.com. (
 1 ; serial
 3600 ; refresh
 1800 ; retry
 604800 ; expire
 86400 ; minimum )
@ 3600 IN NS ns1.example.com.
@ 3600 IN A 192.0.2.1
@ 3600 IN AAAA 2001:db8::1
www 3600 IN CNAME example.com.
@ 3600 IN MX 10 mail.example.com.
@ 3600 IN TXT "v=spf1 mx -all"
_srv._tcp 3600 IN SRV 10 5 443 target.example.com.
```

Demonstrates SOA, NS, A, AAAA, CNAME, MX, TXT, and SRV records in a BIND zone file.

## Common mistakes

- Creating a CNAME at the zone apex (`@ IN CNAME ...`) while NS and SOA records also exist at that name; RFC 1034 prohibits any other record at a CNAME owner.
- Configuring an MX record with an IP address as the exchange; MX RDATA requires a domain name, so the address must be resolved via a separate A or AAAA lookup.
- Interpreting SRV priority as "higher number wins"; lower priority values are preferred, and weight only applies among records sharing the same priority.
- Creating a PTR record whose owner name is a forward domain instead of the reversed `in-addr.arpa` or `ip6.arpa` name; reverse lookup keys are derived from the IP address octets.

## Lesser-known internals

- DNS label compression encodes pointers by setting the first two bits of an octet to `11`, leaving 14 bits for an offset to a previously transmitted name, which reduces message size when RDATA contains repeated domain names.
- SOA SERIAL values use RFC 1982 serial arithmetic: sequence space is modulo 2^32, so a serial is considered newer if it is within 2^31 of the current value, preventing simple integer comparison from failing near wraparound.
- TXT RDATA is opaque to DNS; application protocols such as SPF, DKIM, and ACME impose their own parsing rules on the length-prefixed strings.

## Topics to explore further

- DNSSEC — introduces RRSIG, NSEC, and DNSKEY record types to authenticate DNS responses.
- EDNS0 — adds the OPT pseudo-record to support larger UDP payloads and extended DNS flags.
- Split-horizon DNS — serves different record data to clients based on source address or network context.
- Dynamic DNS (RFC 2136) — uses the DNS UPDATE opcode to add, delete, or modify records without editing zone files.

## Learn next

- DNS resolution and caching — how recursive resolvers select, follow, and cache record types.
- DNSSEC — authenticates records using cryptographic signatures and extra record types.
- Service discovery and load balancing — routes clients using SRV, A, and AAAA records.