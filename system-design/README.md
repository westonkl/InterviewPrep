# System Design :building_construction:

[← Back to main Interview Prep guide](../README.md)

> :building_construction: High-level distributed system design (HLD) and low-level object-oriented design (LLD) concepts for technical interviews.  
> [System Design Primer](https://github.com/donnemartin/system-design-primer)

## Table of Contents
- [Interview Framework (5-Step Playbook)](#interview-framework-5-step-playbook)
- [Core Distributed Building Blocks](#core-distributed-building-blocks)
	- [Networking & Traffic](#networking--traffic)
	- [Caching](#caching)
	- [Scaling Databases](#scaling-databases)
	- [Consistency & Transactions](#consistency--transactions)
		- [ACID :alembic:](#acid-alembic)
		- [CAP Theorem & PACELC](#cap-theorem--pacelc)
	- [Async Processing & Messaging](#async-processing--messaging)
	- [Reliability & Traffic Protection](#reliability--traffic-protection)
	- [Observability](#observability)
- [Canonical Walkthroughs](#canonical-walkthroughs)
	- [URL Shortener](#url-shortener)
	- [Distributed Rate Limiter](#distributed-rate-limiter)
	- [Social News Feed](#social-news-feed)
- [Low-Level Design (LLD) & OOP Principles](#low-level-design-lld--oop-principles)
	- [SOLID](#solid)
	- [DRY](#dry-dont-repeat-yourself)
	- [Code Reusability](#code-reusability)
	- [Common Design Patterns](#common-design-patterns)

-----------------------------------------------------

![system design overview](https://i.imgur.com/jj3A5N8.png)

## Interview Framework (5-Step Playbook)

1. **Clarify Requirements (3–5 min):** Separate **functional** (core user flows, APIs) from **non-functional** (latency targets, consistency vs. availability, read/write ratio, expected scale, durability). Ask clarifying questions before drawing boxes.
2. **Back-of-the-Envelope Estimation (3–5 min):** Estimate QPS, peak QPS (~2–3× average), storage growth (1–5 years), and bandwidth to justify design choices (e.g., whether a single DB suffices or sharding/caching is needed).
3. **High-Level Design (10–15 min):** Define core APIs, data model, and end-to-end architecture (client → load balancer → services → caches/queues/databases). Walk through the main read and write paths.
4. **Deep Dive (15–20 min):** Zoom into the hardest bottlenecks (hot keys, fan-out, sharding key, concurrency/race conditions, replication lag, storage engine choice).
5. **Tradeoffs & Failure Modes (5 min):** Call out single points of failure, graceful degradation, monitoring/alerting, and what you'd change at 10× scale.

**Quick Latency & Scale Reference:**

| Operation / Metric | Approximate Value |
| --- | --- |
| L1 cache reference | ~1 ns |
| Main memory (RAM) reference | ~100 ns |
| SSD random read | ~100 µs |
| Round trip within same datacenter | ~0.5 ms |
| Cross-region network round trip (US ↔ EU) | ~100–150 ms |
| Seconds in a day | ~86,400 (~10⁵) |
| 1M requests/day | ~12 QPS |

-----------------------------------------------------

## Core Distributed Building Blocks

### Networking & Traffic
- **DNS:** Resolves domain names to IP addresses; supports geo-routing and DNS-based failover (subject to TTL caching).
- **CDN (Content Delivery Network):** Caches static assets (and edge-computed responses) geographically close to users to cut latency and offload origin servers.
- **Reverse Proxy:** Sits in front of backend servers to handle TLS termination, compression, caching, and routing.
- **Load Balancers (L4 vs. L7):**
  - **L4 (Transport — TCP/UDP):** Routes based on IP/port without inspecting payloads; very fast, low overhead.
  - **L7 (Application — HTTP/gRPC):** Inspects headers, paths, cookies; enables path-based routing, auth, and sticky sessions.
  - **Common algorithms:** Round-robin, weighted round-robin, least connections, IP/consistent hash.
- **API Gateway:** Single entry point for microservices handling authentication, rate limiting, request routing, protocol translation, and telemetry.

### Caching
Stores frequently accessed data in fast in-memory stores (e.g., Redis, Memcached) to reduce latency and database load.

- **Patterns:**
  - **Cache-Aside (Lazy Loading):** App checks cache → on miss, reads DB and populates cache. Resilient to cache failures; first read pays a miss penalty and data can go stale until TTL/invalidation.
  - **Write-Through:** Writes go to cache and DB synchronously. Keeps cache fresh, adds write latency, and caches rarely read data.
  - **Write-Back (Write-Behind):** Writes go to cache first and flush to DB asynchronously. Very fast writes, but risks data loss if the cache crashes before flushing.
- **Eviction & Expiry:** **LRU** (Least Recently Used), **LFU** (Least Frequently Used), and **TTL** (Time-To-Live).
- **Common Failure Modes:**
  - **Cache Stampede (Thundering Herd):** A popular key expires and thousands of concurrent requests hammer the DB at once. *Mitigations:* request coalescing/locking, jittered TTLs, background refresh.
  - **Cache Penetration:** Queries for non-existent keys bypass the cache repeatedly. *Mitigations:* cache negative/empty results briefly or use a Bloom filter.
  - **Hot Keys:** A single key overwhelms one cache shard. *Mitigations:* local in-process caching, key replication across shards.

### Scaling Databases
- **Vertical Scaling (Scale Up):** Bigger CPU/RAM/disk. Simplest path early on, but hits hardware limits and creates a single point of failure.
- **Read Replicas:** Primary handles writes and replicates asynchronously (or semi-synchronously) to read replicas. Scales read-heavy workloads, but introduces **replication lag** (a user might not immediately read their own write).
- **Sharding / Horizontal Partitioning:** Splits data across multiple independent nodes by a **shard key**.
  - **Hash-based sharding:** Distributes load evenly, but makes range queries expensive (scatter-gather).
  - **Range-based sharding:** Fast range scans, but risks **hot shards** (e.g., sharding by timestamp puts all writes on the newest shard).
  - **Tradeoffs:** Cross-shard joins, distributed transactions, and resharding are hard.
- **Consistent Hashing:** Maps nodes and keys onto a hash ring (with virtual nodes for balance) so adding/removing a node only remaps ~`1/N` of keys instead of rehashing everything.

### Consistency & Transactions

#### ACID :alembic:
- **Atomicity** - each transaction is a single unit (fails or succeeds completely)
- **Consistency** - a transaction can only bring the database from one valid state to another
- **Isolation** - concurrent transactions execute independently without interfering with each other (preventing anomalies like dirty, non-repeatable, or phantom reads, depending on the isolation level)
- **Durability** - once a transaction has been committed it will remain so

#### CAP Theorem & PACELC
**CAP Theorem** states that a distributed system cannot simultaneously provide all three of the following guarantees:
- **Consistency** (every read receives the most recent write or an error)
- **Availability** (every request to a non-failing node receives a non-error response)
- **Partition tolerance** (the system continues operating despite network partitions/message loss)

Because network partitions are unavoidable in distributed systems, the real tradeoff during a partition is **CP** (preserve consistency, reject/block requests) vs. **AP** (stay available, allow temporary stale/divergent reads).

**PACELC** extends CAP to normal operation: if there is a **P**artition, choose **A**vailability or **C**onsistency; **E**lse (normal operation), choose **L**atency or **C**onsistency.

### Async Processing & Messaging
Decouples producers from consumers, absorbs traffic spikes, and enables background work.

| Pattern / Tool | Examples | Best For |
| --- | --- | --- |
| **Message Queue** | Amazon SQS, RabbitMQ | Point-to-point task queues, competing workers, per-message ack/retry |
| **Distributed Event Log** | Apache Kafka, Redpanda, AWS Kinesis | High-throughput event streaming, multiple independent consumer groups, replayable history |
| **In-Memory Pub/Sub & Streams** | Redis Pub/Sub, Redis Streams | Low-latency fan-out, lightweight messaging, ephemeral notifications |

- **Delivery Semantics:**
  - **At-most-once:** Fire and forget (fast, may drop messages).
  - **At-least-once:** Retries until acknowledged (most common; duplicates are possible).
  - **Effectively-once:** At-least-once delivery combined with **idempotent consumers** (using unique idempotency keys / deduplication).
- **Backpressure & Resilience:** Use bounded queues, consumer rate limits, and **Dead-Letter Queues (DLQs)** to isolate poison messages after repeated failures.

### Reliability & Traffic Protection
- **Rate Limiting:** Protects services from abuse and cascading overload.
  - **Token Bucket:** Smooths traffic while allowing controlled bursts.
  - **Leaky Bucket:** Enforces a strict constant outflow rate.
  - **Sliding Window Log / Counter:** Avoids fixed-window boundary spikes with low memory overhead.
- **Retries with Exponential Backoff + Jitter:** Prevents synchronized retry storms against a struggling downstream service.
- **Circuit Breaker:** Stops calling an unhealthy dependency after a failure threshold (Closed → Open → Half-Open) so it can recover.
- **Graceful Degradation:** Serve cached/stale data or disable non-critical features (e.g., recommendations) instead of failing the entire request.
- **Heartbeats & Leader Election:** Nodes send periodic heartbeats to detect failures; consensus protocols (Raft, Paxos) or coordination services (ZooKeeper, etcd) elect leaders and avoid split-brain.

### Observability
- **Three Pillars:** **Logs** (discrete event records), **Metrics** (aggregated time-series like QPS, error rate, CPU), and **Distributed Tracing** (end-to-end request spans across microservices).
- **SLIs / SLOs / SLAs:**
  - **SLI (Indicator):** Measurable metric (e.g., `% of requests < 200ms`).
  - **SLO (Objective):** Internal target (e.g., `99.9%` over 30 days → ~43 min/month error budget).
  - **SLA (Agreement):** External contract with consequences if violated.
- **Percentiles over Averages:** Track **p50, p95, p99** latency—averages hide slow tail requests that affect power users.

-----------------------------------------------------

## Canonical Walkthroughs

### URL Shortener
*Workload:* Extremely read-heavy (~100:1), short unique keys, low redirect latency.

```mermaid
flowchart LR
    Client["Client"] --> LB["Load Balancer"]
    LB --> API["URL Service"]
    API --> Cache["Redis Cache"]
    API --> DB["Primary DB + Read Replicas"]
    API --> KeyGen["ID / Key Generator (Base62)"]
```

- **Key Generation:** Auto-incrementing distributed IDs (e.g., Snowflake / DB range allocator) encoded in **Base62** (`[a-zA-Z0-9]` → 7 chars ≈ 3.5 trillion URLs), or hash + collision check.
- **Read Path:** Check Redis (`short_code -> long_url`); on miss, query read replica and populate cache.
- **301 vs. 302 Redirect:** `301` (Permanent) is cached by browsers (reduces server load, loses click analytics); `302` (Temporary) hits your server every time (enables analytics/A-B routing, higher load).

### Distributed Rate Limiter
*Workload:* Ultra-low latency check on every incoming API request across multiple gateway instances.

```mermaid
flowchart LR
    Client["Client"] --> GW["API Gateway / Rate Limiter Middleware"]
    GW -->|"Atomic check (Lua script)"| Redis["Redis Cluster"]
    GW -->|"Allowed"| Backend["Backend Services"]
    GW -->|"429 Too Many Requests"| Client
```

- **State & Atomicity:** Store per-user/IP counters or token buckets in **Redis** using an atomic **Lua script** (so read-modify-write doesn't suffer race conditions under concurrency).
- **Failure Mode Tradeoff:** **Fail-open** (allow traffic if Redis is down—prioritizes availability) vs. **Fail-closed** (block traffic—prioritizes backend protection/security).

### Social News Feed
*Workload:* Millions of reads per second; users follow hundreds of accounts, including celebrities with millions of followers.

```mermaid
flowchart LR
    Author["Author Posts"] --> PostSvc["Post Service"]
    PostSvc --> PostDB["Post DB"]
    PostSvc --> Queue["Kafka / SQS"]
    Queue --> Fanout["Fan-out Workers"]
    Fanout --> FeedCache["Redis Feed Caches"]
    Reader["Reader Requests Feed"] --> FeedSvc["Feed Service"]
    FeedSvc --> FeedCache
    FeedSvc -->|"Merge celebrity posts"| PostDB
```

- **Fan-out on Write (Push):** Pre-compute followers' feeds asynchronously via a message queue when a post is created. Fast reads, but slow/expensive for celebrities with millions of followers.
- **Fan-out on Read (Pull):** Fetch and merge recent posts from followed accounts at read time. Fast writes, heavier reads.
- **Hybrid Approach (Industry Standard):** Push for normal users; pull and merge at read time for high-follower accounts.

-----------------------------------------------------

## Low-Level Design (LLD) & OOP Principles

### SOLID
> Five design principles intended to make software designs more understandable, flexible, and maintainable.

#### Single Responsibility Principle (SRP)
This principle states that there should never be more than one reason for a class to change. This means that you should design your classes in such a way that each class should have a single purpose.
- Ex: An Account class is responsible for managing Current and Saving Account but a CurAccount and a SavingAccount classes are specialized. Hence both are responsible for a single purpose only.

#### Open/Closed Principle (OCP)
This principle states that software entities **(classes, modules, functions, etc.) should be open for extension but closed for modification.** The "closed" part of the rule states that once a module has been developed and tested, the code should only be changed to correct bugs. The "open" part says that you should be able to extend existing code in order to introduce new functionality.
- Ex: A PaymentGateway base class contains all basic payment related properties and methods. This class can be extended by different PaymentGateway classes for different payment gateway vendors to achieve their functionalities. Hence it is open for extension but closed for modification.

#### Liskov Substitution Principle (LSP)
This principle states that functions that use pointers or references to base classes must be able to use objects of derived classes without knowing it.
- Ex: Assume that you have an inheritance hierarchy with Person and Student. Wherever you can use Person, you should also be able to use a Student, because Student is a subclass of Person.

#### Interface Segregation Principle (ISP)
This principle states that Clients should not be forced to depend upon interfaces that they don’t use. This means the number of members in the interface that is visible to the dependent class should be minimized.

#### Dependency Inversion Principle (DIP)
- High level modules should not depend upon low level modules. Both should depend upon abstractions.
- Abstractions should not depend upon details. Details should depend upon abstractions.
- It helps us to develop loosely coupled code by ensuring that high-level modules depend on abstractions rather than concrete implementations of lower-level modules. The Dependency Injection pattern is an implementation of this principle.

### DRY (Don’t Repeat Yourself)
This principle states that each small piece of knowledge (code) may only occur exactly once in the entire system. This helps us to write scalable, maintainable and reusable code.

### Code Reusability
Candidate design features for software reuse include:
- [Adaptable](https://en.wikipedia.org/wiki/Adaptability)
- Brief: small size
- [Consistency](https://en.wikipedia.org/wiki/Consistency)
- [Correctness](https://en.wikipedia.org/wiki/Correctness_(computer_science))
- [Extensibility](https://en.wikipedia.org/wiki/Extensibility)
- Fast
- Flexible
- Generic
- Localization of volatile (changeable) design assumptions (David Parnas)
- [Modularity](https://en.wikipedia.org/wiki/Modularity_(programming))
- [Orthogonality](https://en.wikipedia.org/wiki/Orthogonality)
- Parameterization
- Simple: low complexity
- Stability under changing requirements

### Common Design Patterns

| Pattern | Category | Purpose |
| --- | --- | --- |
| **Factory** | Creational | Encapsulates object creation logic without exposing concrete classes to callers |
| **Singleton** | Creational | Ensures a class has only one shared instance (e.g., config, connection pool) |
| **Strategy** | Behavioral | Swaps interchangeable algorithms/behaviors at runtime via a common interface |
| **Observer** | Behavioral | Notifies subscribed listeners automatically when a subject's state changes |
| **Decorator** | Structural | Dynamically attaches extra behavior to an object without modifying its class |

-------------------------------------------

[Link to top](#table-of-contents) | [← Back to main guide](../README.md)
