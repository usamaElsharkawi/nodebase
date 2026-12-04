# Server-Side Prefetching — Raw Concept

## Overview

This document captures the framework-agnostic concept of **server-side prefetching**: fetching data on the server before sending HTML to the client, so the client can read it from cache without making its own authenticated request.

This is not specific to tRPC, Next.js, or TanStack Query. It is a general web architecture pattern.

---

## 1. The Fundamental Asymmetry

There are two distinct ways a browser talks to a server:

| Type | Example | Cookie behavior |
|------|---------|-----------------|
| **Navigation request** | Typing a URL, clicking a link | Browser automatically attaches cookies |
| **Programmatic request** | `fetch()` from JavaScript | Cookies **not** sent by default |

### Navigation Request
```
GET /workflows/abc-123 HTTP/1.1
Host: example.com
Cookie: session=xyz123
```

The browser attaches the session cookie because it knows this is a direct request to the same domain.

### Programmatic Request (`fetch`)
```
GET /api/data HTTP/1.1
Host: example.com
```

By default, the browser does **not** attach cookies to `fetch()` or `XMLHttpRequest` requests. The developer must explicitly opt in.

---

## 2. Why Cookies Are "Lost" on Client-Side Requests

Three reasons a client-side `fetch()` may arrive at the server without a session cookie:

### Reason 1: Default `fetch()` behavior
`fetch()` omits cookies unless `credentials: 'include'` is set. Most developers forget this, so the request arrives cookie-less.

### Reason 2: `SameSite` attribute
Cookies have a `SameSite` attribute set by the server:
- **Strict**: Cookie sent only on same-site navigations. Not sent on `fetch`.
- **Lax**: Cookie sent on top-level navigation. Not sent on `fetch`.
- **None**: Cookie sent on all requests, but requires `Secure` (HTTPS).

Most session cookies are `Lax` or `Strict`. A `fetch()` from JavaScript often arrives cookie-less.

### Reason 3: Cross-origin
If the API lives on a different domain than the page, browsers block cookies unless:
- The request sets `credentials: 'include'`
- The server responds with `Access-Control-Allow-Credentials: true`
- The cookie has `SameSite=None; Secure`

---

## 3. The Asymmetry

| Who makes the request | Sees incoming request cookies? | Can read `Cookie` header? |
|----------------------|-------------------------------|---------------------------|
| Server (page load) | Yes | Yes |
| Browser JavaScript (`fetch`) | No | No |

The server receives the original browser request with cookies intact. Client-side JavaScript cannot peek into the server's incoming request headers; it can only make its own new requests, which start cookie-less by default.

---

## 4. The Core Concept: Prefetching

Instead of making the client call the server for authenticated data after the page loads, **fetch the data on the server while rendering the page**, then embed it in the HTML.

Think of a building with a security guard:

- **Client-side fetch**: You are inside the building and call a room on the phone. The room does not see your ID badge. It asks for a password. You may not have it handy. Access denied.
- **Server-side prefetch**: The guard at the front door checks your badge, walks to the room, gets the file, and hands it to you as you enter. You never make the phone call yourself.

The server has the credentials (session cookie from the incoming request). The client does not reliably have them. Move the fetch to where the credentials are.

---

## 5. Embedding Data in HTML (Dehydration)

After the server fetches the data, it does not throw it away. It serializes the data and embeds it into the HTML sent to the browser.

```
Server:
  1. Receive request with session cookie
  2. Query database for user's data
  3. Store result in server-side cache
  4. Serialize cache (dehydrate)
  5. Send HTML + serialized data to browser

Browser:
  1. Receive HTML
  2. Deserialize data into client-side cache (hydrate)
  3. Read data from cache — no new network request
```

**Serialization challenge:** Standard `JSON.stringify` converts `Date` objects to strings. When parsed back, they are still strings, not `Date` objects. Solutions like SuperJSON preserve `Date`, `Map`, `Set`, `undefined`, etc. across the boundary.

---

## 6. The Shared Cache Concept

Think of a cache bucket that exists in two places:

- **Server bucket**: Temporary. Created per request. Holds the fetched data during rendering.
- **Client bucket**: Persistent during the page session. Receives a copy of the server bucket's contents via HTML.

The server puts data in its bucket. The HTML carries a photocopy of that bucket to the browser. The client reads from its own bucket. Both see the same data.

---

## 7. Complete Raw Flow

```
1. Visitor arrives at gate (/workflows/abc-123)
2. Gatekeeper checks visitor's credentials (session cookie in headers)
3. Gatekeeper retrieves data using those credentials (database query)
4. Gatekeeper packs data into welcome packet (dehydrate into HTML)
5. Visitor receives packet with data already inside
6. Visitor opens packet and uses data (hydrate into client cache)
7. No new calls are made by the visitor
```

---

## 8. Why This Matters for Authenticated Data

If an endpoint requires authentication:

- **Client fetches alone**: The client calls `/api/data`. The server checks for a session cookie. The `fetch()` did not include one. The server rejects with `401 Unauthorized`.
- **Server prefetches**: The server already has the session cookie from the page request. It fetches the data legally. The client receives it already cleared.

Prefetching moves the authentication check to the server, where credentials are guaranteed to be present.

---

## 9. When to Use Prefetching

### ✅ Use when:
- Data requires authentication
- Data changes infrequently
- You want the first screen to appear instantly
- You want shareable URLs that show the correct data immediately on load
- You want to avoid client-side loading states on initial load

### ❌ Do NOT use when:
- Data is public (no authentication needed) — client can fetch directly
- Data changes every second — prefetched data may be stale
- The dataset is enormous — embedding it in HTML bloats the page
- The data depends on client-only state (e.g., scroll position, window size)

---

## 10. Framework-Agnostic Implementation Steps

Regardless of technology, implement prefetching in this order:

1. **Server detects authentication** — Read session from incoming request headers.
2. **Server fetches data** — Query database/API using authenticated context.
3. **Server serializes data** — Convert to a format safe for HTML embedding (handle Dates, etc.).
4. **Server embeds data** — Inject serialized data into HTML payload.
5. **Client deserializes data** — Read from HTML into client-side state/cache.
6. **Client consumes data** — Read from local state; no network request for initial load.

---

## 11. Technologies That Implement This Pattern

| Technology | Mechanism |
|------------|-----------|
| Next.js App Router | `dehydrate()` / `HydrationBoundary`, Server Components |
| Remix | `loader()` on server, `useLoaderData()` on client |
| Nuxt | `useFetch` with `server: true`, payload serialization |
| React Server Components | Server components fetch, client components read props |
| Inertia.js | Server renders pages with data as props |

tRPC, TanStack Query, SuperJSON, etc. are implementation details. The concept is universal.

---

*Documented as part of the build → learn → discuss → document approach.*
