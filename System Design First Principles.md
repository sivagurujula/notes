# System Design First Principles - One Page Cheat Sheet

## Core Mental Model

```text
Traffic ↑ → Resource Exhaustion → Bottleneck → Queue → Latency ↑
→ Failures → Scale/Cache/Partition → Trade-offs
```

---

## The 10 First Principles

| Principle | Remember |
|-----------|----------|
| Resources Are Finite | Every performance issue is a CPU, Memory, Disk, or Network issue. |
| Everything Is a Queue | Arrival Rate > Processing Rate = Waiting. |
| Communication Is Expensive | Network calls are slow; reduce chattiness. |
| Data Grows Forever | Plan for partitioning, sharding, archiving. |
| Reads ≠ Writes | Read-heavy and write-heavy systems scale differently. |
| Failures Are Normal | Assume every component eventually fails. |
| Copies Improve Speed | Cache = Memory traded for speed. |
| Work Can Be Divided | Horizontal scaling beats vertical scaling long term. |
| Consistency vs Availability | During failures, something must give. |
| Trade-offs Are Everywhere | Every solution introduces a new problem. |

---

## Essential Jargon

```text
Latency       = How fast?
Throughput    = How many?
Bottleneck    = Limiting component
Queue         = Waiting work
Backpressure  = Slow producers
Cache         = Fast copy
Replication   = Copy data
Partitioning  = Logical split
Sharding      = Physical split
Availability  = System responds
Reliability   = System is correct
Consistency   = Same data everywhere
```

---

## Component Comparison Table

| Component | Solves | Removes Bottleneck | Trade-off |
|------------|---------|---------|---------|
| Redis/Cache | Slow reads | Database read bottleneck | Stale data |
| Kafka/Queue | Traffic spikes | Processing bottleneck | Complexity |
| Load Balancer | Uneven traffic | Compute bottleneck | Extra infrastructure |
| CDN | Global latency | Geographic bottleneck | Cache sync |
| API Gateway | Client-service sprawl | Routing complexity | Extra hop |
| Replication | Availability & reads | Read bottleneck / SPOF | Replication lag |
| Sharding | Database growth | Storage & write bottleneck | Cross-shard complexity |
| Microservices | Large monoliths | Independent scaling bottleneck | Distributed complexity |

---

## Golden Formula For Every Component

For Redis, Kafka, CDN, Load Balancer, API Gateway, Sharding, Replication, Microservices, etc.

```text
1. What problem does it solve?

2. What bottleneck does it remove?

3. What breaks without it?

4. What trade-off does it introduce?
```

**Senior Engineer Thinking**

```text
Constraint
    ↓
Bottleneck
    ↓
Technology Choice
    ↓
Trade-off
```

Never start with technology.
Always start with the bottleneck.

---

## The 7 Interview Questions

```text
1. What is the bottleneck?
2. What breaks at 10× scale?
3. Is it read-heavy or write-heavy?
4. Where is work waiting?
5. What happens if this component fails?
6. Can stale data be tolerated?
7. What trade-off am I making?
```

---

## Ultimate System Design Formula

```text
Requirements
    ↓
Traffic Estimation
    ↓
Find Bottleneck
    ↓
Cache / Queue / Scale
    ↓
Handle Failures
    ↓
Accept Trade-offs
```

## Senior Engineer Mindset

```text
Resource
    ↓
Bottleneck
    ↓
Queue
    ↓
Failure
    ↓
Trade-off
```

> Technologies change. Constraints, bottlenecks, queues, failures, and trade-offs do not.
