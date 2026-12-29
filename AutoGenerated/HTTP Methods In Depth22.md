# HTTP Methods In Depth

## What it is
HTTP methods are case-sensitive request verbs defined in RFC 9110 that indicate the action to perform on a target resource. In HTTP/1.1 the method appears in the request line; in HTTP/2 and HTTP/3 it is carried in the `:method` pseudo-header. Each method is classified by three formal properties: safe, idempotent, and cacheable.

## Why it matters
Method selection controls whether intermediaries may automatically retry a failed request, whether a response may be stored in a shared cache, and whether the request is permitted to change server state. Using the wrong method breaks idempotency guarantees, causes duplicate writes, and prevents correct caching behavior.

## How it actually works
HTTP/1.1 uses TCP port 80 by default; HTTPS uses port 443. HTTP/2 and HTTP/3 negotiate the same default ports via ALPN but frame the method as the `:method` pseudo-header instead of a request-line token.

When a client sends a request, the following occurs in order:
1. The method token is parsed and compared case-sensitively against the registered method set.
2. The client evaluates the method's safety and idempotency to decide whether an automatic retry is safe if the connection fails before a response is received.
3. The request is routed to the origin server, which resolves the method against a handler for the target URI.
4. The server validates method-specific constraints, such as requiring a complete representation for `PUT` or a patch document for `PATCH`.
5. The server returns a status code and header fields; for `HEAD`, the header fields match those of `GET` but the message body must be empty.
6. Intermediaries apply cacheability rules: `GET` and `HEAD` responses are cacheable by default; `POST` responses are cacheable only when explicit freshness information is present; `PUT`, `DELETE`, and `PATCH` responses are not cacheable and invalidate stored representations.

Method properties:

| Method | Safe | Idempotent | Cacheable | Request body | Typical use |
|--------|------|------------|-----------|--------------|-------------|
| `GET` | Yes | Yes | Yes by default | Not defined | Retrieve a representation |
| `HEAD` | Yes | Yes | Yes by default | Not defined | Retrieve headers only |
| `POST` | No | No | Only with explicit freshness | Required for processing | Create subordinate resource or process representation |
| `PUT` | No | Yes | No | Required | Replace the target resource |
| `PATCH` | No | No | No | Required | Apply partial modifications |
| `DELETE` | No | Yes | No | Not defined | Remove the target resource |
| `OPTIONS` | Yes | Yes | Yes | Not defined | Describe communication options |
| `TRACE` | Yes | Yes | No | Not defined | Message loop-back test |

A safe method is intended to be read-only and must not cause state changes on the origin server. An idempotent method guarantees that multiple identical requests have the same intended effect on the server as a single request, although the status codes returned may differ. `POST` and `PATCH` are not idempotent by default, so automatic retries after a timeout can create duplicate resources or apply conflicting partial updates.

## Architecture / flow
```mermaid
sequenceDiagram
    participant C as Client
    participant P as Proxy / Cache
    participant O as Origin Server
    C->>P: METHOD /resource HTTP/1.1
    P->>P: Evaluate safe / idempotent / cacheable
    alt Safe and fresh copy in cache
        P-->>C: 200 OK from cache
    else
        P->>O: Forward METHOD /resource
        O->>O: Resolve method handler
        O-->>P: Status + headers (+ body unless HEAD)
        P->>P: Store or invalidate per method rules
        P-->>C: Response
    end
```

## Key terms
**`:method` pseudo-header** — the HTTP/2 and HTTP/3 header field that carries the request method.
**Target URI** — the resource identifier supplied in the request line or `:path` pseudo-header against which the method operates.
**Partial modification** — `PATCH` semantics in which the request body describes a set of changes rather than a complete replacement.
**Freshness** — the cacheability lifetime assigned to a response via `Cache-Control` or `Expires`.
**Intermediary** — a proxy or cache that sits between client and origin and applies method-specific forwarding rules.
**ALPN** — Application-Layer Protocol Negotiation used to select HTTP/2 or HTTP/3 over the same default port.

## Example
```bash
curl -i GET https://api.example.com/users/123
curl -i -X PUT -H "Content-Type: application/json" -d '{"name":"a"}' https://api.example.com/users/123
curl -i -X PATCH -H "Content-Type: application/json-patch+json" -d '[{"op":"replace","path":"/name","value":"b"}]' https://api.example.com/users/123
curl -i -X DELETE https://api.example.com/users/123
curl -i -X HEAD https://api.example.com/users/123
curl -i -X OPTIONS https://api.example.com/users/123
```
Demonstrates method dispatch and the distinction between full replacement (`PUT`) and partial modification (`PATCH`).

## Common mistakes
- Assuming `POST` is idempotent and enabling automatic retries, which causes duplicate resource creation after network failures.
- Using `PATCH` to send a complete resource representation instead of a set of operations, violating partial-modification semantics and risking unintended field loss.
- Assuming a `HEAD` response includes a message body and parsing it as a `GET` response.
- Interpreting a `204 No Content` response to `DELETE` as proof the resource never existed, when it only indicates successful processing with no body to return.

## Lesser-known internals
- `OPTIONS` responses used for CORS preflight are stored by the browser separately from HTTP caching and are only reused if `Access-Control-Max-Age` is present.
- `TRACE` reflects the entire request back to the client, including headers added by intermediaries, which can expose internal headers and is frequently disabled to mitigate Cross-Site Tracing.
- RFC 9110 permits a body on `GET` but defines no semantics for it; most servers and proxies ignore or reject such requests, and they must not be treated as cacheable.

## Topics to explore further
- Content negotiation — server selection of representations based on `Accept` and related headers.
- CORS preflight — how `OPTIONS` interacts with `Access-Control-Allow-Methods` for cross-origin requests.
- HTTP caching semantics — freshness, validation, and method-specific storage rules in RFC 9111.
- WebDAV extensions — additional methods such as `MKCOL`, `COPY`, and `MOVE` for distributed authoring.

## Learn next
- HTTP status codes — method response semantics are inseparable from status code categories.
- REST architectural constraints — uniform interface depends on method semantics.
- HTTP/2 and HTTP/3 framing — `:method` pseudo-header transmission and header compression with HPACK or QPACK.