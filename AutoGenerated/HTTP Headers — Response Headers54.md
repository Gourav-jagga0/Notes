# HTTP Headers — Response Headers

## What it is
Response headers are metadata fields sent from an HTTP server to a client within the response message, following the status line and preceding the optional message body. They are transmitted as `field-name: field-value` pairs separated by CRLF and terminated by an empty line. They govern caching, content negotiation, cookie state, and cross-origin access policies.

## Why it matters
Developers encounter these headers when debugging cache misses, CORS preflight failures, cookie scoping issues, or MIME type sniffing bugs that cause browsers to misinterpret response bodies.

## How it actually works

Response headers are transmitted after the status line and before the body, formatted as `field-name: field-value` lines separated by CRLF and terminated by an empty line. Header field names are case-insensitive. Per RFC 9110, a field value may contain leading and trailing optional whitespace (OWS) which is stripped. When multiple headers share the same name, semantics depend on the field: `Set-Cookie` must remain as separate field lines, while `Cache-Control` directives may be combined into a comma-separated list.

### Set-Cookie (RFC 6265)
Syntax: `Set-Cookie: name=value; attribute=value; ...`

Attributes:
- `Max-Age=<delta-seconds>`: lifetime in seconds; if absent, the cookie persists only for the session.
- `Expires=<HTTP-date>`: absolute expiry in IMF-fixdate format (`%d, %d %Y %H:%M:%S GMT`).
- `Domain=<host>`: controls which hosts can return the cookie; if omitted, defaults to the host that set it and is not sent to subdomains.
- `Path=<path>`: URL path prefix that must match for the cookie to be sent; defaults to the request path.
- `Secure`: cookie is only included in requests over TLS.
- `HttpOnly`: cookie is inaccessible to JavaScript via `document.cookie`.
- `SameSite=Strict|Lax|None`: controls cross-site inclusion; `None` requires `Secure`.
- Prefixes `__Secure-` and `__Host-` impose mandatory constraints: `__Host-` requires `Secure`, prohibits `Domain`, and requires `Path=/`.

The user agent parses these attributes into its cookie store. On subsequent requests, it constructs the `Cookie` request header by matching stored cookies against the request URI, domain, path, and same-site status.

### Content-Type (RFC 9110)
Syntax: `Content-Type: type/subtype; parameter=value`

Examples: `text/html; charset=utf-8`, `application/json`. The `charset` parameter declares the character encoding for text media types. The header labels the representation; it does not transform the body. If the header is absent or incorrect, user agents may perform MIME sniffing to guess the type, which can lead to execution or rendering of unintended content.

### Cache-Control (RFC 9111 Section 5.2)
Syntax: `Cache-Control: directive[, directive]*`

Key directives:
- `max-age=<delta-seconds>`: freshness lifetime in seconds for all caches.
- `s-maxage=<delta-seconds>`: overrides `max-age` for shared caches only.
- `no-cache`: response may be stored but must be validated with the origin before reuse.
- `no-store`: response must not be stored in any cache.
- `public`: response may be cached by shared caches even if it would otherwise be private.
- `private`: response is intended for a single user and must not be stored by shared caches.
- `must-revalidate`: caches must not serve stale responses without validation.
- `immutable`: response body will not change while fresh; clients skip conditional revalidation on reload.

Freshness is calculated by comparing the freshness lifetime against the response age. The `Age` header, inserted by caches (not the origin server), holds the estimated age in seconds since origination or validation. A response is fresh if `age < freshness_lifetime`. Conditional validators such as `ETag` and `Last-Modified` enable `304 Not Modified` responses when the client sends `If-None-Match` or `If-Modified-Since`.

### CORS headers (Fetch Standard / W3C CORS)
Response headers include `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, `Access-Control-Allow-Credentials`, `Access-Control-Expose-Headers`, and `Access-Control-Max-Age`.

- `Access-Control-Allow-Origin`: `*` or a single serialized origin. If `Access-Control-Allow-Credentials: true` is present, `*` is invalid; the server must echo the request's `Origin` header exactly.
- `Access-Control-Allow-Credentials: true`: permits the browser to expose responses containing cookies or HTTP authentication to the requesting origin.
- `Access-Control-Max-Age=<delta-seconds>`: indicates how long a preflight result may be cached.
- `Access-Control-Expose-Headers`: lists response headers JavaScript is allowed to read beyond the CORS-safelisted set.

CORS is enforced by the user agent after the response arrives. The network request is made regardless; the headers determine whether the response body is exposed to client-side JavaScript. Non-simple requests trigger a preflight `OPTIONS` request before the actual request.

## Architecture / flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant X as Cache
    participant K as Cookie store
    C->>S: HTTP request (includes Cookie header if applicable)
    S->>X: Evaluate Cache-Control, Age, validators
    X-->>S: Fresh / stale / miss
    S->>C: Response (status line, headers, body)
    C->>K: Parse Set-Cookie attributes into cookie store
    C->>C: Apply CORS policy using Access-Control-* headers
    C->>X: Store response if Cache-Control permits
```

## Key terms
- **Set-Cookie** — response header that instructs the user agent to store a name-value pair with attributes governing scope and lifetime.
- **Content-Type** — response header declaring the MIME media type and optional charset of the representation.
- **Cache-Control** — response header holding directives that define caching behavior and freshness lifetime for clients and intermediaries.
- **Access-Control-Allow-Origin** — CORS response header indicating which origins may read the response.
- **Vary** — response header listing request headers that caches must include in the cache key.
- **Age** — response header inserted by caches estimating the response's age in seconds since origination or validation.

## Example

```javascript
res.setHeader('Set-Cookie', 'session=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600');
res.setHeader('Content-Type', 'application/json; charset=utf-8');
res.setHeader('Cache-Control', 'private, max-age=60, must-revalidate');
res.setHeader('Access-Control-Allow-Origin', 'https://example.com');
res.setHeader('Access-Control-Allow-Credentials', 'true');
```

Demonstrates setting all four required response header families in a single HTTP response.

## Common mistakes
- Assuming `Cache-Control: no-cache` means "do not cache"; it means "must revalidate before reuse," while `no-store` prevents storage.
- Using `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`; browsers reject this combination and require the origin to be echoed exactly.
- Sending multiple `Set-Cookie` values in a single comma-separated header; user agents require each cookie in its own `Set-Cookie` field line.
- Omitting `Vary: Origin` when `Access-Control-Allow-Origin` reflects the request origin dynamically, causing caches to serve the wrong origin to other clients.

## Lesser-known internals
- `Set-Cookie` with `SameSite=None` requires the `Secure` attribute; otherwise the cookie is rejected by modern user agents.
- `Cache-Control: immutable` indicates the response body will not change while fresh, so clients skip conditional revalidation even on explicit reload; it is typically paired with `max-age`.
- The `Age` header is not set by the origin server; caches insert or update it, and freshness is calculated as `freshness_lifetime - age_value` per RFC 9111.

## Topics to explore further
- `Content-Encoding` and `Accept-Encoding` — negotiation of compressed representations that interacts with `Vary` and caching.
- `ETag` and `Last-Modified` — validators used in conditional requests to avoid retransmitting unchanged bodies.
- `X-Content-Type-Options: nosniff` — prevents MIME-type sniffing when `Content-Type` is missing or ambiguous.
- `Cookie` request header and `document.cookie` API — the client-side counterpart to `Set-Cookie`.

## Learn next
- HTTP Caching — explains freshness, validation, and shared cache semantics introduced by Cache-Control.
- CORS preflight — details the OPTIONS request flow triggered by non-simple cross-origin requests.
- Cookie storage and SameSite enforcement — covers client-side cookie jar behavior and CSRF mitigation.