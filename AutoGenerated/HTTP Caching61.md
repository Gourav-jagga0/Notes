# HTTP Caching

## What it is
HTTP caching is the mechanism by which HTTP responses are stored and reused for subsequent requests, reducing origin server load and latency. It operates at the application layer using response headers and request conditional headers defined in RFC 9111. Caches are classified as private (single user, e.g. browser), shared (e.g. CDN or proxy), or intermediary.

## Why it matters
Developers encounter it when users receive stale content after deployments, origin servers are overwhelmed by repeat requests for static assets, or conditional requests return `304 Not Modified` instead of `200 OK` with full response bodies.

## How it actually works

HTTP caching is governed by RFC 9111 (HTTP Caching), part of the HTTP/1.1 specification suite, with semantics in RFC 9110. It uses two complementary models: expiration (freshness) and validation.

### Freshness / expiration model
A response is fresh if its age is less than its freshness lifetime. Fresh responses can be reused without contacting the origin.

- `max-age=N` — freshness lifetime in delta seconds from the time the origin generated the response.
- `s-maxage=N` — overrides `max-age` for shared caches only.
- `Expires` — absolute expiration using an HTTP-date timestamp. If `max-age` is present, it takes precedence over `Expires`.
- `Age` — header indicating the estimated age of the response in seconds since origination. Each cache along the path adds its own residence time to `Age` before forwarding, so age accumulates across hops.
- A response is fresh when `age < freshness_lifetime`.

### Cache-Control directives
- `no-store` — the response must not be stored in any cache.
- `no-cache` — the response may be stored but must be revalidated with the origin before every reuse. It does **not** mean "do not cache."
- `public` — the response may be stored by shared caches.
- `private` — the response is intended for a single user and must not be stored by shared caches.
- `must-revalidate` — a cache must not use a stale response without successful revalidation.
- `proxy-revalidate` — same as `must-revalidate`, but applies only to shared caches.
- `no-transform` — intermediaries must not alter the media type or content encoding of the representation.
- `immutable` — the client will not revalidate the response until it expires (RFC 8246 extension).

### Validation model
When a cached response is stale, the cache sends a conditional request to the origin using validators from the original response.

- `ETag` — an opaque validator for a specific representation. Strong validators change on any byte change. Weak validators are prefixed with `W/` and change only when the representation changes semantically.
- `Last-Modified` — an HTTP-date timestamp indicating when the origin believes the resource was last modified. Resolution is typically one second.
- `If-None-Match` — carries the cached `ETag`; origin returns `304 Not Modified` if it still matches, or `200 OK` with a full body if it changed.
- `If-Modified-Since` — carries the cached `Last-Modified`; origin returns `304 Not Modified` if the resource has not changed since that date.

A `304 Not Modified` response has no body. The cache updates its metadata and reuses the stored body.

### Cache key and request matching
A cache key is typically constructed from the request method and target URI, plus any request header fields listed in the `Vary` response header.

- `Vary` — tells caches to store separate variants based on request header values (e.g. `Vary: Accept-Encoding`).
- `Vary: *` — signals that the response varies on factors not representable in request headers, effectively preventing shared caching.

### Methods, status codes, and authorization
- `GET` and `HEAD` are cacheable by default.
- Cacheable status codes when freshness headers are present include `200`, `203`, `204`, `206`, `300`, `301`, `404`, `405`, `410`, `414`, and `501`.
- Responses to requests containing an `Authorization` header are not cacheable by shared caches unless `Cache-Control` explicitly permits it (e.g. `public`, `must-revalidate`, or `s-maxage`).
- If no explicit freshness information is present, a cache may calculate heuristic freshness; the exact formula is implementation-defined and not mandated by RFC 9111.

## Architecture / flow

```mermaid
sequenceDiagram
    participant C as Client
    participant BC as Browser Cache
    participant CDN as CDN / Shared Cache
    participant O as Origin Server
    C->>BC: GET /resource
    alt fresh
        BC-->>C: 200 OK (cached)
    else stale or absent
        BC->>CDN: GET /resource + conditional headers
        alt CDN has fresh
            CDN-->>BC: 200 OK (cached)
        else
            CDN->>O: GET /resource + If-None-Match / If-Modified-Since
            alt validator matches
                O-->>CDN: 304 Not Modified
            else
                O-->>CDN: 200 OK + body + validators
            end
            CDN-->>BC: 200 OK or 304
        end
        BC-->>C: response
    end
```

## Key terms
- **Freshness** — the period during which a cached response may be reused without contacting the origin.
- **Validation** — the conditional request mechanism used to determine whether a stale cached response can still be reused.
- **Strong validator** — an `ETag` that changes whenever the representation changes in any way.
- **Weak validator** — an `ETag` prefixed with `W/` that changes only when the representation changes semantically.
- **Vary** — a response header listing request headers that must be included in the cache key to differentiate stored variants.
- **Age** — a response header indicating the estimated age of the response in seconds since it was generated by the origin.

## Example

```javascript
res.set('ETag', `"${sha256(body)}"`);
res.set('Cache-Control', 'public, max-age=31536000, immutable');
if (req.get('If-None-Match') === res.get('ETag')) {
  res.status(304).end();
}
```

Demonstrates strong ETag validation with an immutable, long-lived cache policy.

## Common mistakes
- Assuming `Cache-Control: no-cache` prevents storage; it permits storage but requires revalidation before every reuse.
- Relying on `Last-Modified` alone when sub-second changes occur; its resolution is one second and clock skew between client and origin causes missed or unnecessary revalidations.
- Applying `public` to responses generated after `Authorization` processing, allowing shared caches to store user-specific data.
- Using `Vary: *` or high-cardinality headers like `Vary: User-Agent`, which fragments the cache or makes shared caching ineffective.

## Lesser-known internals
- `Age` accumulates across hops: each cache adds its own residence time to the header before forwarding, so total age includes transit and storage time at every intermediary.
- Weak validators (`W/`) are never used with `If-Range` because they cannot guarantee a byte-identical representation for range assembly.
- Shared caches must not store responses to requests with an `Authorization` header unless `Cache-Control` explicitly permits it (`public`, `must-revalidate`, or `s-maxage`).

## Topics to explore further
- Cache partitioning — browsers separate cached responses by top-level site to prevent cross-site tracking.
- Service Worker Cache API — script-controlled, programmatic cache storage independent of HTTP freshness headers.
- CDN purge and surrogate keys — out-of-band invalidation of edge-cached responses beyond standard expiry.

## Learn next
- Content negotiation — `Vary` determines which request headers create separate cache entries.
- Conditional requests — `ETag` and `Last-Modified` validation is the mechanism behind empty-body `304` responses.
- CDN edge architecture — shared caches extend HTTP caching semantics to distributed points of presence.