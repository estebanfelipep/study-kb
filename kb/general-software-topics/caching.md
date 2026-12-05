# HTTP caching

This file covers how a web response is cached by a CDN and a browser: the flow, the cache key, the caching headers, and a worked example where a cached copy reaches the wrong request.

## The flow

```
Browser ──req──▶ CDN (e.g. CloudFront) ──req (Miss only)──▶ Origin
   ▲                 │                                      │
   │                 │   ◀──── response + Cache-Control ────┘
   │                 │   reads it: store or not?
   │                 │   and for how long?
   └──response───────┘
     the browser reads the header too, for its own cache
```

1. The request reaches the CDN. It builds a **cache key** from the path plus whichever headers, cookies and query strings its cache policy includes, then looks for a stored copy under that key.
2. **Hit:** the CDN returns the stored copy and the origin never sees the request. The Cache-Control that matters was read earlier, when that copy was stored.
3. **Miss:** the CDN forwards the request to the origin. The origin's response comes back with a Cache-Control header.
4. The CDN reads that header:
   - `public, s-maxage=900`: store it under that cache key for 15 minutes.
   - `private, no-store`: pass it through and store nothing.
5. The browser gets the response and applies the same header to its own cache.
6. Once a stored copy expires, the next matching request is a Miss again, and the new response's Cache-Control decides the next round.

**Key idea:** Cache-Control is on the response and decides what gets **written** to a cache. The cache key decides what gets **read**. A request is "the same" as an earlier one only if its cache key matches. Two requests that differ by a header that isn't in the key get the same cached copy.

## The headers

| Header | Standard? | What it does |
| --- | --- | --- |
| `Cache-Control` | Yes (RFC 9111) | The server tells caches how they may store the response. |
| `Age` | Yes (RFC 9111) | Seconds the response has been sitting in a shared cache. Appears on Hits and counts up toward `s-maxage`. A large Age means you got a copy stored earlier, possibly from someone else's request. |
| `Vary` | Yes | The standard way for a server to say "cache separate copies per value of header X". |
| `X-Cache` | No (the `X-` prefix marks a vendor header) | Reports how the CDN served the request. CloudFront's values are in [cloudfront.md](../aws/aws-services/aws-networking/cloudfront.md). Other CDNs have their own, such as Cloudflare's `CF-Cache-Status`. |

### Cache-Control directives

| Directive | Meaning |
| --- | --- |
| `public` | Any cache may store it, including shared ones like CDNs. |
| `private` | Only the end user's browser may store it. |
| `no-store` | Nobody stores it. |
| `max-age=N` | Freshness lifetime in seconds, for browsers, and for CDNs when there's no `s-maxage`. |
| `s-maxage=N` | Freshness lifetime for shared caches (CDNs). Overrides `max-age` for them. |
| `stale-while-revalidate=N` | A cache may serve the stale copy while it re-fetches in the background. |
| `immutable` | The response will never change while fresh, so a browser doesn't revalidate it. Pairs with a long `max-age` on versioned assets. |

Browsers can also send Cache-Control on the **request** (such as `no-cache` on a hard reload). That mostly affects the browser's own cache; a CDN may ignore it.

### What `public` means

`public` means **any cache may store the response, including shared ones**: CDNs like CloudFront, corporate proxies and ISP caches. A shared cache serves many users, so a public response is effectively one copy handed to everyone whose request has the same cache key.

| | Logo image | A user's profile page |
| --- | --- | --- |
| Request | `GET /assets/logo.png` | `GET /account/profile` (shows "Hi, Ana" and her email) |
| Header | `Cache-Control: public, max-age=31536000, immutable` | `Cache-Control: private, no-store` |
| Why | Identical for every user, so sharing one copy is safe | Different per user. If it were `public`, the CDN could store Ana's page and serve it to the next person: the classic caching data leak |
| Effect | The first Miss goes to the origin. For a year, users near that edge get the CDN's copy and the origin stays idle. Each browser also keeps its own copy, so repeat visits don't reach the CDN | Nothing is stored by the CDN or the browser |

- `public` says the response **may** be stored, not for how long. Pair it with `max-age` or `s-maxage`; without them, caches guess a lifetime themselves.
- It also allows shared caching in cases that are normally off-limits, such as responses to requests that carry an `Authorization` header. Use it carefully there.
- Many responses are cacheable without it (a 200 with `max-age` already is), so it is mostly an explicit statement of intent.
- `public, s-maxage=900` on a page means "CDN, serve one copy to everyone for 15 minutes." That holds while the page is identical for all users. It breaks when a variant lands under the same cache key, as in the worked example below, which is why the origin marks the variant `private, no-store`.

### Combining directives

Cache-Control takes a **comma-separated list of directives**, and each one adds a rule:

```
Cache-Control: public, s-maxage=900, stale-while-revalidate=60
```

| Directive | Effect here |
| --- | --- |
| `public` | Shared caches may store it. |
| `s-maxage=900` | They keep it fresh for 15 minutes. |
| `stale-while-revalidate=60` | For a minute after that, they may serve the stale copy while fetching a new one in the background. |

- **Order doesn't matter.** `s-maxage=900, public` means the same thing.
- **Names are case-insensitive,** and lowercase by convention.
- **Flags vs valued directives:** `public`, `private` and `no-store` are flags. `max-age=N` and `s-maxage=N` take a value.
- **The stricter directive wins on conflicts.** `public, no-store` means nothing gets stored, because `no-store` overrides any permission to cache.
- **Multiple header lines are combined** into one list. That is legal but confusing, so servers usually send a single line.
- **`private, no-store` is two directives working together.** `private` alone would still let the browser keep a copy; `no-store` removes that too. No shared cache stores it, and neither does the browser.

## Worked example: the cache-key gap

A web app serves a page that changes when a special test request header is present. On test-header requests the origin correctly responds `private, no-store`. On normal ones it responds `public, s-maxage=900`. The CDN's cache key for that path does **not** include the test header.

| Step | Request | Cache key | CDN result | What the client gets |
| --- | --- | --- | --- | --- |
| 1 | Normal | path | Miss. Origin returns the normal page with `public, s-maxage=900`; the CDN stores it | Normal page |
| 2 | Test header | path (same key) | **Hit**, non-zero Age. The origin never sees the request | The **normal** stored page |
| 3 | Test header, after the copy expires | path | Miss. Origin returns its `no-store` response | Test page. It isn't stored, so it can't leak to later users |

- The app-side `no-store` fixes the **write** side. The **read** side needs the CDN's cache policy to include the test header in the cache key.
- **To diagnose:** look at the response headers. A test request showing `X-Cache: Hit` with a non-zero `Age` and a public Cache-Control means it got someone else's cached copy.

## Related

- [cloudfront.md](../aws/aws-services/aws-networking/cloudfront.md): CloudFront is the CDN in the flow above. Its cache policy decides the cache key, its min and max TTLs bound what the origin's Cache-Control can do, and it sets `X-Cache`.
