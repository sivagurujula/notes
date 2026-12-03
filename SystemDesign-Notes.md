SYSTEM DESIGN FIRST PRINCIPLES
One-Page Interview & Architecture Handout
The 10 Laws of Scalable Systems
1. Resources Are Finite

Mental Model: Every performance issue is a resource issue.

CPU
Memory
Disk
Network


Ask: What is the bottleneck?

Levers:

Scale Up
Scale Out

Trade-off: Cost vs Complexity

2. Everything Is a Queue

Mental Model: If work arrives faster than it can be processed, waiting begins.

Arrival Rate > Processing Rate


Symptoms:

Latency grows
Timeouts
Backlogs

Levers:

Add Consumers
Introduce Queues
Apply Backpressure

Examples: Kafka, RabbitMQ, SQS

3. Communication Is Expensive

Mental Model: The fastest network call is no network call.

CPU Cache
↓
RAM
↓
Disk
↓
Database
↓
Network
↓
Internet


Symptoms:

Slow APIs
Microservice latency
Cascading failures

Levers:

Cache
Aggregate
Batch

Rule: Reduce chattiness.

4. Data Grows Forever

Mental Model: Storage problems eventually become architecture problems.

Symptoms:

Slow queries
Expensive backups
Large tables

Levers:

Partitioning
Sharding
Archiving

Rule: Plan for 100× data growth.

5. Reads and Writes Behave Differently

Mental Model: Read scaling ≠ Write scaling.

Instagram
Reads >>> Writes

Trading
Writes >>> Reads


Read Levers

Cache
Read Replicas
CDN

Write Levers

Batching
Partitioning
Event Streaming

First Question: What's the Read/Write ratio?

6. Failures Are Normal

Mental Model: Assume everything eventually breaks.

Look For:

SPOF
Network Failure
DB Failure
Server Failure

Levers:

Redundancy
Replication
Failover

Rule: Design for failure first.

7. Copies Improve Speed

Mental Model: Use memory to avoid expensive work.

Jargon

Cache Hit
Cache Miss
Eviction
TTL


Levers

Redis
CDN
Local Cache

Trade-off Freshness vs Speed

8. Work Can Be Divided

Mental Model: One machine eventually becomes too small.

Vertical Scaling

1 Bigger Machine


Horizontal Scaling

Many Machines


Rule: Internet-scale systems scale horizontally.

9. Consistency vs Availability

Mental Model: During failures, something must give.

Choose:

Strong Consistency
OR
High Availability


Examples

Bank Transfer
→ Consistency

Instagram Like Count
→ Availability


Rule: Not all data requires strong consistency.

10. Trade-offs Are Everywhere

Mental Model: Every solution creates a new problem.

Gain	CostCache	Stale Data
Replicas	Replication Lag
Sharding	Complexity
Microservices	Network Overhead
Consistency	Latency
Availability	Potentially Stale Data

Golden Rule

Always ask:

What am I gaining?
What am I sacrificing?

Performance Cheat Sheet
Throughput
How Many?


Examples:

10,000 Requests/sec

Latency
How Fast?


Examples:

100 ms

Bottleneck
Slowest Component

Reliability Cheat Sheet
Availability
System Responds

Reliability
System Is Correct

Fault Tolerance
Works Despite Failures

Redundancy
Extra Copies

Scaling Cheat Sheet
Vertical Scaling
Bigger Server


Pros:

Simple

Cons:

Hardware limit
Horizontal Scaling
More Servers


Pros:

Massive scale

Cons:

Complexity
Database Cheat Sheet
Replication
Copy Data


Used For:

High Availability
Read Scaling
Partitioning
Split Data Logically

Sharding
Split Data Physically
Across Multiple Machines

Distributed Systems Cheat Sheet
Queue
Stores Waiting Work

Backpressure
Slow Producers Down

Eventual Consistency
Correct Eventually

Network Partition
Machines Cannot Communicate

The 7 Interview Questions

Before designing anything, ask:

1. What is the bottleneck?

2. What breaks at 10× scale?

3. Is it read-heavy or write-heavy?

4. Where is work waiting?

5. What happens if this component fails?

6. Can stale data be tolerated?

7. What trade-off am I making?

Ultimate System Design Formula
Traffic ↑
    ↓
Find Bottleneck
    ↓
Identify Resource
    ↓
Scale / Cache / Queue
    ↓
Handle Failures
    ↓
Accept Trade-offs

Senior Engineer Mindset

Every architecture can be explained using only five concepts:

Resource → Bottleneck → Queue → Failure → Trade-off

Master these five, and technologies like Load Balancer, CDN, Redis, Kafka, Sharding, Replication, Microservices, CAP Theorem, API Gateway, and Service Mesh become implementation details rather than isolated topics.****
