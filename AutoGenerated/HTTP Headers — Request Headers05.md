# HTTP Headers — Request Headers

## What it is
HTTP request headers are metadata fields transmitted by the client in the header section of an HTTP request message, preceding the optional message body. They communicate request modifiers, client capabilities, authentication credentials, and request context to the server and any intermediaries.

## Why it matters
These headers determine routing, content negotiation, authentication, and session restoration before application code executes, so misconfiguration causes failures at the protocol layer rather than the application layer.

## How it actually works
HTTP request messages follow the format defined in RFC 7230: a request line, followed by zero or more header fields, followed by an empty line (CRLF), then an optional body. Each header field uses the syntax `field-name: OWS field-value OWS`; field names are case-insensitive. Multiple fields with the same name may be combined into a single header by separating values with commas, unless the field definition prohibits it.

**Host** — Required in HTTP/1.1 (RFC 7230 section 5.4). Contains the target host and TCP port if the port is not the default (80 for `http`, 443 for `https`). It must not include the URI scheme. Servers use it for virtual hosting: multiple domain names resolve to the same IP, and the Host value selects the correct site configuration. An HTTP/1.1 request lacking Host must be answered with 400 Bad Request.

**Accept** — Defined in RFC 7231 section 5.3.2. Lists media types the client is willing to receive, each with an optional weight parameter `q` ranging from 0.000 to 1.000. The default q-value is 1 when omitted. The server selects a representation based on these preferences; `*/*;q=0` explicitly excludes all unlisted types rather than merely deprioritizing them.

**Authorization** — Defined in RFC 7235. Carries authentication credentials using the syntax `Authorization: <scheme> <credentials>`. Common schemes include `Basic`, where credentials are the base64 encoding of `user:password` (encoding, not encryption), and `Bearer`, where credentials are an opaque access token. The server validates the scheme and credentials before authorizing the request.

**Cookie** — Defined in RFC 6265. Sent by the client to return previously stored name-value pairs to the server that originated them. Syntax: `Cookie: name=value; name2=value2`. Only cookie names and values are transmitted back; attributes such as `Secure`, `HttpOnly`, and `SameSite` are set by the server via the `Set-Cookie` response header and are not included in the request `Cookie` header.

**User-Agent** — Defined in RFC 7231 section 5.5.3. Identifies the client software using the format `product/version [comment] product/version`. Servers and proxies use it for analytics, content negotiation, or client-specific behavior, though no strict validation is enforced.

**Referer** — Defined in RFC 7231 section 5.5.2. Contains the URI of the resource from which the request URI was obtained. Browsers may omit or truncate it based on the `Referrer-Policy` response header for privacy.

Header processing order: the server parses the request line, then reads header fields until the empty line, then applies routing (Host), negotiation (Accept), authentication (Authorization), and session restoration (Cookie) before invoking the application handler. User-Agent and Referer are typically logged or used for access control but do not alter routing.

## Architecture / flow
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: TCP/TLS connection
    C->>S: Request line + header block (Host, Accept, Authorization, Cookie, User-Agent, Referer)
    S->>S: Parse headers per RFC 7230
    S->>S: Route via Host (virtual hosting)
    S->>S: Negotiate representation via Accept q-values
    S->>S: Validate Authorization scheme and credentials (RFC 7235)
    S->>S: Restore session from Cookie name=value pairs
    S->>S: Record User-Agent and Referer context
    S-->>C: HTTP response
```

## Key terms
**Header field** — A name-value pair in the header section of an HTTP message.
**Virtual hosting** — Serving multiple domain names from one IP address by selecting the site configuration based on the `Host` header value.
**Bearer token** — An opaque access token carried in the `Authorization` header to authenticate a request.
**Cookie store** — Client-side storage of name-value pairs returned to the server in the `Cookie` header.
**Referrer-Policy** — A response header that controls whether and how much referrer information is sent in the `Referer` header.

## Example
```bash
curl -H "Host: api.example.com" \
     -H "Accept: application/json; q=1.0, text/plain; q=0.5" \
     -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9" \
     -H "Cookie: session_id=abc123; theme=dark" \
     -H "User-Agent: my-client/1.0" \
     -H "Referer: https://example.com/dashboard" \
     https://api.example.com/resource
```
Demonstrates setting all six request headers in a single client call.

## Common mistakes
- Assuming the first media type listed in `Accept` is always selected; server selection depends on q-values and server-side priority, not list order.
- Transmitting `Authorization: Bearer` tokens over plaintext HTTP without TLS; the token is sent in the clear.
- Assuming the `Referer` header is always present; clients may omit it based on `Referrer-Policy` or when navigating from a secure context to an insecure one.

## Lesser-known internals
- The `Referer` header name is misspelled (`Referer` rather than `Referrer`) because the spelling was standardized in early HTTP specifications and preserved for backward compatibility.
- A client may send multiple cookies with the same name but different paths or domains in a single `Cookie` header; the server receives only semicolon-separated name-value pairs and cannot distinguish each cookie's originating path or domain from the request header alone.
- The `User-Agent` string is client-declared and unverified; servers cannot trust it for authentication or access control because any client can spoof it.

## Topics to explore further
- HTTP response headers — the server-side counterpart, including `Set-Cookie`, `Content-Type`, and `Cache-Control`.
- Content negotiation — server-side selection logic driven by `Accept`, `Accept-Language`, and `Accept-Encoding`.
- HTTP/2 HPACK — header compression and indexed field representation that changes how these headers are transmitted on the wire.
- Referrer-Policy — controls how browsers populate the `Referer` header across same-origin and cross-origin navigations.

## Learn next
- HTTP Response Headers — direct counterpart governing server-to-client metadata for the same request-response exchange.
- Content Negotiation — server selection logic driven by Accept-family request headers.
- HTTP/2 HPACK — header compression and indexing that changes how request headers are transmitted.