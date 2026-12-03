# System Design First Principles - One Page Cheat Sheet

## Core Mental Model

```text
Traffic ↑
   ↓
Resource Exhaustion
   ↓
Bottleneck
   ↓
Queue/Waiting
   ↓
Latency ↑
   ↓
Failures
   ↓
Scale / Cache / Partition
   ↓
Trade-offs
```

---

## The 10 First Principles

### 1. Resources Are Finite
- Everything consumes CPU, Memory, Disk, Network.
- Every performance problem is a resource problem.
- First question: **What is the bottleneck?**

### 2. Everything Is a Queue
- If Arrival Rate > Processing Rate → work waits.
- Queues absorb traffic spikes.
- Think: Kafka, RabbitMQ, SQS.

### 3. Communication Is Expensive
- Network > Disk > Memory > CPU Cache (slowest → fastest).
- Reduce remote calls.
- The fastest API call is the one you never make.

### 4. Data Grows Forever
- Data growth eventually breaks systems.
- Scale using:
  - Partitioning
  - Sharding
  - Archiving

### 5. Reads & Writes Behave Differently
- Read-heavy → Cache, CDN, Read Replicas.
- Write-heavy → Partitioning, Batching, Event Streams.
- First DB question: **What is the Read/Write ratio?**

### 6. Failures Are Normal
- Servers fail.
- Disks fail.
- Networks fail.
- Design for failure, not perfection.
- Remove SPOFs.

### 7. Copies Improve Speed
- Cache = Trading memory for speed.
- Cache Hit = Fast.
- Cache Miss = Expensive.

### 8. Work Can Be Divided
- Vertical Scaling = Bigger machine.
- Horizontal Scaling = More machines.
- Internet-scale systems scale horizontally.

### 9. Consistency vs Availability
- During failures, choose:
  - Consistency
  - Availability
- Banking → Consistency
- Social Media → Availability

### 10. Trade-offs Are Everywhere
- Every solution creates a new problem.
- No perfect architecture exists.

---

## Most Important Jargon

```text
Latency       = How fast?
Throughput    = How many?
Bottleneck    = Limiting component
Queue         = Waiting work
Backpressure  = Slow producers
Cache         = Fast copy
Replication   = Redundant copy
Partitioning  = Logical split
Sharding      = Physical split
Availability  = System responds
Reliability   = System is correct
Consistency   = Same data everywhere
```

---

## Component → Problem Mapping

| Component | Solves |
|------------|---------|
| Redis | Read Bottleneck |
| Cache | Slow DB Reads |
| CDN | Global Latency |
| Queue | Traffic Bursts |
| Kafka | Async Processing |
| Load Balancer | Traffic Distribution |
| Read Replica | Read Scaling |
| Sharding | Data Growth |
| API Gateway | Request Routing |

---

## The 7 Interview Questions

```text
1. What is the bottleneck?

2. What breaks at 10x scale?

3. Is it read-heavy or write-heavy?

4. Where is work waiting?

5. What happens if this component fails?

6. Can stale data be tolerated?

7. What trade-off am I making?
```

---

## Senior Engineer Mindset

Don't start with:

```text
Redis
Kafka
Microservices
Load Balancer
```

Start with:

```text
What is the constraint?
What is the bottleneck?
```

Then choose the technology that removes it.

---

## Ultimate Formula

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

> Master these five concepts and every system design topic becomes an implementation detail.
Master these five, and technologies like Load Balancer, CDN, Redis, Kafka, Sharding, Replication, Microservices, CAP Theorem, API Gateway, and Service Mesh become implementation details rather than isolated topics.****

1. What problem does it solve?

2. What bottleneck does it remove?

3. What breaks without it?

4. What trade-off does it introduce?
