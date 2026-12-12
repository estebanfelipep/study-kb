# general-software-topics — index

Software development topics that hold regardless of language, framework or vendor, such as how caching works on the web.

## How to read this folder

- **Before:** nothing required.
- **After:** [cloudfront.md](../aws/aws-services/aws-networking/cloudfront.md), for how AWS implements a CDN.

## Files

- [caching.md](caching.md): how HTTP caching works across a browser, a CDN and an origin: the cache key, Cache-Control, Age, Vary, and a worked example of the cache-key gap. Read when: you need to know why a CDN served a page the origin didn't intend, or what a caching header means.
- [debugging-and-performance.md](debugging-and-performance.md): the incident and performance debugging framework (impact, scope, correlate, drill down, hypothesize, fix, prevent) and a worked example of an N+1 regression. Read when: you need to work through a production incident or a latency regression in order, or answer a debugging scenario question.
- [apache-kafka.md](apache-kafka.md): what Kafka is for, its building blocks (broker, topic, partition, offset, producer, consumer group), how data flows through it, what it guarantees (order, durability, replay, delivery), Kafka vs a queue, and a worked order-event example. Read when: you need what Kafka is, how a topic, partition or consumer group works, or how services share events.
