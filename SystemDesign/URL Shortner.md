# URL Shortener System Design: Jargon & Concepts Guide

## 1. Scale, Traffic & Latency Metrics
- **Read-to-Write Ratio (100:1)**: Indicates that read operations (redirects) occur roughly 100 times more frequently than write operations (creating short URLs). This skew heavily favors read-optimized architectures such as aggressive caching and read replicas.
- **RPS (Requests Per Second)**: Measures how many requests a system handles each second. Average RPS gives baseline capacity, while peak/spike RPS (e.g., 20k–50k RPS during viral events) dictates autoscaling, connection pooling, and rate-limiting thresholds.
- **p99 Latency**: The 99th percentile response time—meaning 99% of requests complete faster than this value, while 1% are slower. Monitoring p99 (rather than just average latency) captures tail latency experienced by users during garbage collection pauses, cache misses, or network hiccups.

## 2. Distributed Consistency & Availability
- **CAP Theorem (AP-leaning vs. Consistency)**: In a distributed system experiencing a network partition (`P`), you must choose between Availability (`A`, every non-failing node returns a non-error response) and Consistency (`C`, every read receives the most recent write or an error). An **AP-leaning** URL shortener prioritizes keeping redirects fast and available even if a newly created link takes a few hundred milliseconds to replicate globally, while still enforcing strict uniqueness on generated short codes.

## 3. HTTP Redirect Semantics
- **HTTP 301 (Moved Permanently)**: Tells clients and intermediate proxies that the mapping is permanent. Browsers typically cache a 301 response for a long time, sending subsequent visits straight to the destination URL. This lowers backend traffic and latency for repeat clicks, but reduces analytics visibility and makes updating or expiring links difficult.
- **HTTP 302 (Found / Temporary Redirect)**: Tells clients the redirection is temporary. Clients generally re-query the shortener on future visits (unless explicitly cached otherwise), preserving click telemetry, supporting link edits/expirations, and keeping control in your service at the cost of higher redirect traffic.

## 4. Short Code Generation & Collision Handling
- **Base62**: A positional numeral system using 62 alphanumeric characters (`0-9`, `a-z`, `A-Z`, avoiding special URL-unsafe characters). A 7-character Base62 string yields $62^7 \approx 3.52 \times 10^{12}$ possible codes, offering compact URLs with massive capacity.
- **Key Generation Service (KGS) / Snowflake IDs**:
  - **KGS**: A dedicated service or component that hands out unique IDs or pre-generated keys so application servers do not have to coordinate ID uniqueness on every write.
  - **Snowflake IDs**: 64-bit distributed unique IDs typically composed of a timestamp, worker/machine ID, and per-millisecond sequence number—enabling decentralized, roughly time-ordered ID generation without a central write bottleneck.
- **Hash Truncation and Collisions**: Hashing a long URL with MD5 or SHA-256 produces a long digest; truncating it to, say, 7 characters shrinks the output space and introduces **collisions** (two different long URLs mapping to the same truncated short code). Handling collisions requires checking existence in storage and retrying with salting or another slice, adding latency and complexity under load.
- **Atomic Key Range Leasing**: Instead of hitting the database for every single ID, a node atomically leases a contiguous block/range of IDs (e.g., `1,000,000` to `1,001,000`) via a conditional update or atomic transaction. If the node crashes before exhausting its leased range, remaining IDs in that block are abandoned/discarded rather than reused, preventing duplicate assignments.

## 5. Caching Patterns & Bottleneck Mitigations
- **Cache-Aside (Lazy Loading)**: The application first checks the distributed cache (e.g., Redis or Memcached) for a `short_code`. On a cache miss, it queries the primary database, populates the cache with the result, and returns the long URL to the caller.
- **Hot Key Bottleneck**: Occurs when a single key (such as a viral link) receives a disproportionate share of traffic, overloading the specific cache shard or replica holding that key even when overall cluster utilization looks normal.
- **L1 Cache**: A local, in-process or node-local cache (e.g., in application memory) sitting in front of a shared distributed L2 cache (Redis). L1 cuts network hops and p99 latency for ultra-hot keys, at the cost of extra memory per instance and brief staleness windows.
- **TTL (Time-To-Live)**: An expiration duration attached to a cached entry after which it is evicted or treated as stale. Short TTLs bound how long stale mappings or hot-key workarounds linger, while longer TTLs improve hit rates.
- **Jitter**: Adding a small random offset to expiration intervals, retry backoffs, or replication/refresh schedules. Jitter prevents **thundering herds**—such as thousands of cache entries or hot-key replicas expiring at the exact same second and slamming the database simultaneously.
```eof

http://googleusercontent.com/immersive_entry_chip/0

I have created a jargon reference guide (`url_shortener_jargon_guide.md`) and a 10-question quiz (`url_shortener_quiz.json`) covering the core URL Shortener system design terms and trade-offs. Dive into the quiz and see how sharp your system design instincts are—you've got this!
