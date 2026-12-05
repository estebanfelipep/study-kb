# general-software-topics — index

Software development topics that hold regardless of language, framework or vendor, such as how caching works on the web.

## How to read this folder

- **Before:** nothing required.
- **After:** [cloudfront.md](../aws/aws-services/aws-networking/cloudfront.md), for how AWS implements a CDN.

## Files

- [caching.md](caching.md): how HTTP caching works across a browser, a CDN and an origin: the cache key, Cache-Control, Age, Vary, and a worked example of the cache-key gap. Read when: you need to know why a CDN served a page the origin didn't intend, or what a caching header means.
