# Amazon CloudFront

This file covers Amazon CloudFront: AWS's CDN, which caches responses at edge locations in front of an origin.

## What it is

CloudFront is a **content delivery network (CDN)**. A request reaches an edge location first. On a hit it returns its stored copy and the origin never runs; on a miss it fetches from the origin, stores the response if the headers allow, and returns it. The general mechanism is in [caching.md](../../../general-software-topics/caching.md).

## Characteristics

- **Cache key:** the path plus the headers, cookies and query strings the **cache policy** includes. A request header that isn't in the policy doesn't change which stored copy a request gets.
- **TTLs:** CloudFront applies the origin's Cache-Control TTL **within the minimum and maximum TTLs** set in the cache policy. A minimum TTL above 0 can make it cache a response the origin marked `no-store`.
- **Request Cache-Control:** CloudFront typically ignores a Cache-Control header sent on the request, such as a browser's hard-reload `no-cache`.
- **Vary:** CloudFront mostly ignores it and uses the cache policy instead.
- **`X-Cache` response header:**

| Value                        | Meaning                                                                 |
| ---------------------------- | ----------------------------------------------------------------------- |
| `Hit from cloudfront`        | Served from the edge cache. The origin never ran.                       |
| `Miss from cloudfront`       | Fetched from the origin.                                                |
| `RefreshHit from cloudfront` | The stored copy was stale, and the origin confirmed it was still valid. |
| `Error from cloudfront`      | The request failed.                                                     |

## Example

A page changes when a test request header is present, and the origin answers those requests `private, no-store`. A CloudFront cache policy that doesn't include the header in the cache key still returns the normal stored page to test requests (`X-Cache: Hit`, non-zero `Age`). Adding the header to the cache policy's key fixes the read side. The full walkthrough is in [caching.md](../../../general-software-topics/caching.md#worked-example-the-cache-key-gap).

## Related

- [caching.md](../../../general-software-topics/caching.md): the CDN flow, Cache-Control directives and the cache-key gap that CloudFront's cache policy and TTLs implement.
- [waf.md](../aws-security/waf.md): WAF attaches to CloudFront to filter HTTP/HTTPS requests at layer 7 before they reach the cache or origin.
