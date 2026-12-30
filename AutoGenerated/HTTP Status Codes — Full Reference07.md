# HTTP Status Codes — Full Reference

## What it is
HTTP status codes are three-digit integer codes transmitted by an origin server or intermediary in the status line of an HTTP response message to classify the outcome of a client request. They are defined in RFC 9110 and grouped into five classes by their leading digit: 1xx informational, 2xx success, 3xx redirection, 4xx client error, and 5xx server error. The status line uses the format `HTTP-version SP status-code SP reason-phrase CRLF`.

## Why it matters
They are the primary machine-readable signal in an HTTP response that determines client behavior such as following redirects, retrying failed requests, challenging authentication, or updating cached representations. Misinterpreting a code produces incorrect retry loops, broken redirect chains, or misleading client error states.

## How it actually works
A response begins with a status line such as `HTTP/1.1 200 OK\r\n`. The status code is a three-digit integer; the reason phrase is descriptive text that clients may ignore and must not use for logic. The first digit defines the response class; the last two digits identify the specific code within that class.

**1xx Informational (provisional responses)**
- `100 Continue`: sent after a request includes `Expect: 100-continue` to tell the client it may send the request body, allowing the server to reject based on headers before body transfer.
- `101 Switching Protocols`: indicates the server is switching to a different protocol per the `Upgrade` header.
- `103 Early Hints`: carries `Link` headers before the final response so clients can preload resources while the origin continues processing.

**2xx Success**
- `200 OK`: the request succeeded; payload meaning depends on the request method.
- `201 Created`: a new resource was created; the response typically includes a `Location` header with the resource URI.
- `202 Accepted`: the request was accepted for processing but is not yet complete.
- `204 No Content`: the server fulfilled the request but there is no payload to return; clients must not change their current document view.
- `206 Partial Content`: returned for a successful `Range` request and must include a `Content-Range` header.

**3xx Redirection**
- `301 Moved Permanently` and `308 Permanent Redirect`: permanent redirection; `308` requires the client to repeat the identical method and body.
- `302 Found` and `307 Temporary Redirect`: temporary redirection; `307` requires the client to repeat the identical method and body.
- `303 See Other`: requires the client to request the target using `GET` regardless of the original method.
- `304 Not Modified`: returned for conditional GET requests validated with `If-None-Match` or `If-Modified-Since`; tells the client to use its cached copy.

**4xx Client Error**
- `400 Bad Request`: the server could not understand the request due to malformed syntax.
- `401 Unauthorized`: the request lacks valid authentication credentials; the response must include a `WWW-Authenticate` header.
- `403 Forbidden`: the server understood the request but refuses to authorize it.
- `404 Not Found`: the target resource does not exist.
- `405 Method Not Allowed`: the method is not supported for the resource; the response must include an `Allow` header listing valid methods.
- `409 Conflict`: the request conflicts with the current state of the target resource.
- `410 Gone`: the resource is permanently unavailable and no forwarding address is known.
- `415 Unsupported Media Type`: the request payload format is not supported.
- `422 Unprocessable Content`: the server understands the content type but cannot process the instructions.
- `429 Too Many Requests`: the user has sent too many requests in a given time; may include `Retry-After`.

**5xx Server Error**
- `500 Internal Server Error`: an unexpected condition prevented the server from fulfilling the request.
- `501 Not Implemented`: the server does not recognize the request method or lacks the capability to fulfill it.
- `502 Bad Gateway`: an intermediary received an invalid response from an upstream server.
- `503 Service Unavailable`: the server is currently unable to handle the request, often due to overload or maintenance; may include `Retry-After`.
- `504 Gateway Timeout`: an intermediary did not receive a timely response from an upstream server.
- `507 Insufficient Storage`: the server cannot store the representation needed to complete the request.

**Unknown status codes**
A client that receives an unrecognized code must handle it based on the first digit; for example, an unknown 2xx code is treated as successful. This allows servers to emit non-standard codes without breaking compliant clients.

**Protocol context**
Status codes appear identically in HTTP/1.1 (RFC 9112), HTTP/2 as the `:status` pseudo-header (RFC 9113), and HTTP/3. Default TCP ports are 80 for HTTP and 443 for HTTPS, though the codes themselves are transport-independent.

**Caching**
Responses with status codes 200, 203, 204, 206, 301, 308, 404, 405, 410, 414, and 501 are cacheable by default when freshness information is present (RFC 9111). A 304 response is not stored but validates an existing cached entry.

## Architecture / flow
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: HTTP request (method, headers, optional body)
    S->>S: Evaluate authentication, routing, and business logic
    S->>S: Select status code based on outcome and method semantics
    S->>C: Status line, response headers, optional body
    alt 3xx redirect
        C->>C: Follow Location header per 303/307/308 method rules
    end
    alt 4xx or 5xx
        C->>C: Surface error or retry based on idempotency
    end
    alt 2xx success
        C->>C: Process body or update cache per freshness headers
    end
```

## Key terms
- **Status-Code** — The three-digit integer in the HTTP status line that classifies the response outcome.
- **Reason-Phrase** — Human-readable text accompanying the status code; clients may ignore it and must not parse it for application logic.
- **Provisional response** — A 1xx response sent before the final response to communicate interim processing status.
- **Cacheable response** — A response that may be stored and reused by a cache subject to freshness and validation rules defined in RFC 9111.
- **Conditional request** — A request carrying validators such as `If-None-Match` or `If-Modified-Since` that may produce a `304 Not Modified` response.
- **Idempotent method** — An HTTP method where multiple identical requests have the same intended effect on the server, relevant to safe retry decisions after 5xx responses.

## Example
```javascript
app.delete('/resource/:id', (req, res) => {
  if (!req.user) return res.status(401).set('WWW-Authenticate', 'Bearer').end();
  if (!db.owns(req.user, req.params.id)) return res.status(403).end();
  db.remove(req.params.id);
  res.status(204).end();
});
```
Demonstrates mapping authentication failure, authorization failure, and successful deletion to `401`, `403`, and `204` with no body.

## Common mistakes
- Using `401` for "authenticated but forbidden" instead of `403`; `401` specifically signals missing or invalid authentication.
- Assuming `302` preserves the original HTTP method and request body; most clients rewrite `POST` to `GET` on `302`.
- Retrying non-idempotent methods such as `POST` on `500` without confirming the prior request did not already mutate state; `500` does not indicate whether side effects occurred.
- Including a message body with `204 No Content` or `304 Not Modified`; the specification forbids a body for these status codes.

## Lesser-known internals
- `103 Early Hints` may be sent multiple times before the final response to update resource hints as the server discovers them.
- `429 Too Many Requests` applies to any server, not only rate-limiting middleware; `Retry-After` can be an HTTP-date or an integer delay in seconds.
- A client requesting multiple ranges may receive a `multipart/byteranges` payload with `Content-Type: multipart/byteranges`.

## Topics to explore further
- HTTP Caching (RFC 9111) — freshness lifetimes, validation, and how `304` interacts with stored responses.
- Conditional requests — `ETag` and `Last-Modified` validation headers behind `304` and `412 Precondition Failed`.
- RFC 7807 Problem Details — standardized `application/problem+json` error bodies for `4xx` and `5xx` responses.
- HTTP/2 and HTTP/3 — mapping of status codes to the `:status` pseudo-header and binary framing.

## Learn next
- HTTP Caching — explains how cacheable status codes interact with freshness and validation headers.
- Conditional Requests — covers `ETag`/`Last-Modified` logic that produces `304` responses.
- RFC 7807 Problem Details — standardizes machine-readable error bodies to accompany `4xx` and `5xx` status codes.