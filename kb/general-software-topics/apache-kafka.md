# Apache Kafka

- Resources
	- https://www.youtube.com/watch?v=QkdkLdMBuL0

This file covers Apache Kafka at a high level: what it is for, its building blocks (broker, topic, partition, offset, producer, consumer group), how data flows through it, what it guarantees, and a worked example of one order event.

## What it is

Kafka is an open-source **distributed event-streaming platform**. It stores streams of records durably, in order, and lets many applications write to and read from them at the same time. It implements the **stream** described in [batch-and-streaming.md](../data-engineering/batch-and-streaming.md): an append-only log that consumers read by position and can replay.

Typical uses:

- **Decoupling services:** an order service publishes events, and billing, shipping and analytics each read them without the producer knowing who they are.
- **Real-time pipelines:** clickstream, IoT or log data flows in continuously and is processed as it arrives.
- **Feeding the lake:** a stream is the source that a delivery or processing job writes into object storage.
- **Change data capture:** database changes are published as events for other systems.

## Building blocks

| Piece | What it is |
| --- | --- |
| **Record (event)** | One message: a key, a value (the payload) and a timestamp |
| **Topic** | A named stream of records, such as `orders`. Like a table name, but append-only |
| **Partition** | A topic is split into partitions. Each one is an ordered, append-only log. Partitions are what let a topic spread across machines and be read in parallel |
| **Offset** | A record's position within its partition. Consumers track their own offset, so they can resume or replay |
| **Broker** | A Kafka server. It stores partitions and serves producers and consumers. A cluster is several brokers |
| **Replication** | Each partition is copied to several brokers. One copy is the **leader** that takes reads and writes; if its broker fails, a replica takes over |
| **Producer** | An application that writes records to a topic. The record's key decides the partition, so one key's records stay in order |
| **Consumer** | An application that reads records from a topic, in order within each partition |
| **Consumer group** | Consumers that share one job. Kafka gives each partition to exactly one consumer in the group, so the group splits the work |

## How data flows

```
 Producers          Topic "orders" (3 partitions)       Consumers
                    ┌───────────────────────────┐
 order service ──►  │ P0: o0 o1 o2 o3 o4  ...   │ ──► ┐
                    │ P1: o0 o1 o2        ...   │ ──► ├ group "billing"
 web checkout  ──►  │ P2: o0 o1 o2 o3     ...   │ ──► ┘ (3 consumers)
                    └───────────────────────────┘
                              │
                              └────────────────────► group "analytics"
                                 (reads the same records independently)
```

- Records are appended at the end of a partition. Nothing is edited in place.
- Each **consumer group** keeps its own offsets, so billing and analytics both read every record without affecting each other.
- Records are kept for a **retention period** (or up to a size limit), not until they're read. A consumer that falls behind, or a new one, can read from an old offset to replay.

## What it guarantees

| Property | How Kafka provides it |
| --- | --- |
| **Order** | Guaranteed **within a partition**, not across the whole topic. Use the same key for records that must stay in order |
| **Durability** | Partitions are replicated across brokers, and records are written to disk |
| **Scale** | More partitions mean more parallel consumers in a group. Throughput grows by adding partitions and brokers |
| **Replay** | Consumers choose their offset, and records stay until retention expires |
| **Delivery** | By default a record is delivered at least once, so consumers should tolerate duplicates. Exactly-once is possible with idempotent producers and transactions |

## The ecosystem

Kafka itself stores and serves streams. Other pieces around it do the rest:

- **Kafka Connect:** ready-made connectors that move data between Kafka and other systems (databases, object storage, search) without custom code.
- **Kafka Streams:** a Java library for processing streams inside an application.
- **Schema registry:** stores the schema of each topic's records so producers and consumers agree on the format.
- Stream processors such as Flink can also read Kafka topics.

## Kafka vs a queue

| | Queue | Kafka topic |
| --- | --- | --- |
| Message after it's read | Deleted | Kept until retention expires |
| Consumers | One consumer gets each message | Many consumer groups each read every record |
| Replay | No | Yes, by resetting the offset |
| Order | Usually per queue or per group | Per partition |

This is the stream-vs-queue difference from [batch-and-streaming.md](../data-engineering/batch-and-streaming.md), applied to Kafka.

## Example: one order event

A shop publishes every order to the `orders` topic, keyed by `customer_id`, with 3 partitions:

| Partition | Offset | Key | Value |
| --- | --- | --- | --- |
| P0 | 0 | `c-17` | `{"order":"o-1","total":40}` |
| P1 | 0 | `c-52` | `{"order":"o-2","total":15}` |
| P0 | 1 | `c-17` | `{"order":"o-3","total":22}` |

- Both orders from customer `c-17` land in P0, in order (offsets 0 then 1), because the same key always maps to the same partition.
- The `billing` group has 3 consumers, one per partition, so it charges orders in parallel.
- The `analytics` group reads the same three records on its own and tracks its own offsets.
- If analytics is down for an hour, it resumes from its last offset and catches up. Nothing was lost, because the records stay until retention expires.

## Related

- [batch-and-streaming.md](../data-engineering/batch-and-streaming.md): defines the stream (records, partition key, offset, retention, replay) that Kafka implements with topics and partitions.
- [orchestration-and-automation.md](../data-engineering/orchestration-and-automation.md): covers queues and pub/sub; a Kafka topic differs from a queue in keeping records for replay and serving many consumer groups.
- [msk.md](../aws/aws-services/aws-analytics/msk.md): Amazon MSK runs managed Kafka clusters on AWS, and MSK Serverless removes broker management.
- [kinesis-data-streams.md](../aws/aws-services/aws-analytics/kinesis-data-streams.md): the AWS-native stream with the same model; shards play the role of Kafka partitions.
- [managed-service-for-apache-flink.md](../aws/aws-services/aws-analytics/managed-service-for-apache-flink.md): Flink reads a Kafka topic (through MSK) and processes it in real time.
