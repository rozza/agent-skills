---
name: connection-pool-sizing
description: >
  Diagnose and resolve MongoDB connection pool issues including sizing, timeouts, and resource usage.
  Use this skill whenever the user mentions maxPoolSize, minPoolSize, maxIdleTimeMS, waitQueueTimeoutMS,
  connectTimeoutMS, connection pool, connection limits, too many connections, or MongoClient configuration.
  Also applies when users describe symptoms like connection checkout timeouts, unexpected connection counts,
  connection leaks, memory overhead from idle connections, hitting Atlas connection limits, or need to
  calculate total connections across application instances and replica set members.
  Covers pool sizing formulas, driver-specific defaults and quirks for all 13 official MongoDB drivers
  (C, C++, C#, Go, Java, Kotlin, Node.js, PHP, Python, Ruby, Rust, Scala, TypeScript), monitoring
  connections (+2 per topology member), the MongoClient singleton pattern, and multi-process framework
  considerations (gunicorn, Puma, PHP-FPM). Use even when "connection pool" isn't mentioned explicitly
  — timeout errors, surprising connection counts, or connection-related memory issues all qualify.
---

# MongoDB Connection Pool Sizing

Connection pool sizing depends on many factors, so there is no single "right" answer. Your job is to ask targeted questions, understand the user's situation, and walk them through a sizing approach with clear explanations of the reasoning.

## Diagnostic Questions

Start by understanding the user's environment. Ask these questions conversationally — not all at once. Adapt based on their answers and skip questions they've already addressed.

### Essential context to gather

1. **What problem are they experiencing?** Are they seeing connection errors, slow queries, high memory usage, or are they proactively tuning? This shapes the entire conversation.

2. **What driver and language are they using?** This matters because default pool sizes differ across drivers. The official MongoDB drivers are: C, C++, C#, Go, Java, Kotlin, Node.js, PHP, Python, Ruby, Rust, Scala, and TypeScript. Most default to `maxPoolSize` of 100, but Node.js defaults to 5. The driver determines what advice is relevant.

3. **What does their deployment look like?** How many application instances (MongoClient instances) connect to the cluster? What is the cluster topology (standalone, replica set, sharded)? Pools are created per server in the topology, so a pool size of 10 against a 3-node replica set means up to 30 connections from that client.

4. **Do they know their operations rate and average latency?** If they have these numbers (or can get them from Atlas/Cloud Manager/Ops Manager metrics), you can calculate an optimal pool size directly using the formula below.

5. **What is their cluster's connection limit?** Atlas tiers and self-managed deployments have different connection limits. This sets the upper bound for pool sizing across all clients.

## Sizing Approaches

### Approach 1: Calculate from ops rate and latency

When the user knows (or can measure) their throughput and latency, use this formula:

```
Pool Size = (Operations per second) x (Average operation latency in seconds) + small buffer
```

**Example:** An application doing 10,000 ops/sec with an average latency of 10ms needs about 100 connections (10,000 x 0.01 = 100). A small buffer (10-20%) accounts for latency spikes.

Explain to the user that MongoDB records average latency metrics visible in Atlas and Cloud/Ops Manager charts, so they may already have these numbers available.

Use the formula to help users understand their actual concurrency needs, but do not recommend lowering `maxPoolSize` below the driver default unless there is a specific problem (like hitting cluster connection limits at scale). The default of 100 works well for most deployments and provides built-in headroom for traffic spikes. Only recommend reducing it when the total connection footprint across all clients is actually causing issues.

### Approach 2: Iterative testing

When the user doesn't have precise metrics, recommend an iterative approach:

1. Start with the driver's default pool size
2. Run performance tests under realistic load
3. Monitor these key metrics during testing:
   - **Application-side:** Request queue depth (are requests waiting for a connection?)
   - **Server-side:** CPU utilization, disk utilization percentage, available read/write tickets, and server-side operation queues
4. Only increase pool size if the application queue grows while the MongoDB server shows low utilization — that gap means the bottleneck is connection availability, not server capacity
5. If the server is already under heavy load, adding more connections will make things worse

## Important Background to Share

Weave these points into your responses where they're relevant — don't dump them all at once.

### Why connection pooling matters
Without pooling, every database operation requires establishing a new connection from scratch: network handshake, topology discovery (contacting all replica set members or mongos routers), TLS handshake, and user authentication (which is CPU-expensive due to brute-force-resistant hashing). This overhead can dominate short operations. Connection pools solve this by keeping connections open for reuse, so subsequent operations skip all of that setup.

If a user is creating a new MongoClient per request or per function call, flag this as a critical anti-pattern. A single MongoClient should be created once at application startup and shared across all requests. Creating clients per request defeats pooling entirely and can lead to connection exhaustion.

### Key configuration options

These can be set via the MongoDB URI or programmatically on the MongoClient. Default values are generally appropriate starting points — only recommend changing them when there's a specific reason.

**Pool sizing:**
- **`maxPoolSize`** (default: 100, Node.js: 5): Maximum connections per pool, per server in topology. When the pool is full, new operations wait up to `waitQueueTimeoutMS`.
- **`minPoolSize`** (default: 0): Minimum connections kept open per pool. Must be less than `maxPoolSize`. Connections below this threshold are maintained even when idle.
- **`maxConnecting`** (default: 2): Maximum connections a pool may establish concurrently. Raising this speeds up pool ramp-up but increases the risk of connection storms. Too low can cause throttling and tail latency.

**Timeouts:**
- **`maxIdleTimeMS`**: How long a connection can sit idle before being closed (down to `minPoolSize`). Useful for cleaning up after traffic spikes.
- **`connectTimeoutMS`** (default: 0 for most drivers): Time to wait for initial connection establishment. Some Java driver versions default to 10ms.
- **`socketTimeoutMS`** (default: 0, meaning no timeout): Time to wait on a TCP connection for a response. Warn users not to use this as a mechanism to prevent long-running operations — setting it too low causes errors before the server can respond.
- **`waitQueueTimeoutMS`** (default: 0, meaning no limit): How long a thread waits for a connection to become available from the pool. If users see timeout errors here, the pool is undersized for their concurrency.

### How MongoClient connections actually work
Each MongoClient opens two types of connections to every member of the topology:

1. **Monitoring connections** (2 per member) — used to track cluster topology changes and measure round-trip time. These are not used for application requests and are managed automatically by the driver.
2. **Connection pool connections** — used for actual client requests, controlled by `minPoolSize` and `maxPoolSize`.

The baseline connection count per MongoClient is:

```
(minPoolSize + 2 monitoring connections) x number of servers in topology
```

**Example:** With a `minPoolSize` of 5 and a 3-member replica set, a single MongoClient opens at minimum (5 + 2) x 3 = 21 connections. Users are often surprised by this — they set a pool size of 5 and expect 5 connections, not 21.

The pool grows dynamically up to `maxPoolSize` under load. When helping users calculate their total connection footprint, make sure to account for both the monitoring overhead and the pool connections.

### Resource impact of connections
Each open connection uses approximately 1 MB of RAM and a file descriptor on the MongoDB server, even when idle. A pool size of 200 across 5 application instances against a 3-node replica set could mean 3,000 connections consuming ~3 GB of server memory.

At extreme scale this becomes critical. For example, 5,000 microservices with a default `maxPoolSize` of 100 against a 3-member replica set means each member could face up to 500,000 connections — enough to exhaust file descriptors and memory on any server. In these cases, lowering `maxPoolSize` aggressively (to 5-10) and setting `maxIdleTimeMS` to clean up idle connections is essential.

Encourage users to avoid idle connections and not increase pool size beyond what's needed.

### Pool size and query efficiency are linked
Slow queries hold connections longer, which increases the number of connections needed. Improving query performance through better indexes, schema design, or using bulk operations directly reduces the required pool size. If a user is hitting connection limits, the root cause may be query efficiency rather than pool configuration.

### Total cluster connections
Help users calculate their total connection footprint, including monitoring connections:

```
Total connections = (Number of MongoClient instances) x (Pool size + 2 monitoring) x (Number of servers in topology)
```

**Example:** 10 app instances each with a single MongoClient, `maxPoolSize` of 20, against a 3-node replica set: 10 x (20 + 2) x 3 = 660 connections at peak. This total must stay within the cluster's connection limit. Make sure users understand the multiplication effect — it's common to underestimate by forgetting monitoring connections or the per-server multiplier.

### Driver-specific guidance

MongoDB has official drivers for C, C++, C#, Go, Java, Kotlin, Node.js, PHP, Python, Ruby, Rust, Scala, and TypeScript. Most share the same pool configuration options (`maxPoolSize`, `minPoolSize`, `maxIdleTimeMS`, etc.) and default to `maxPoolSize` of 100, but there are important differences:

- **Node.js / TypeScript**: Default `maxPoolSize` is 5, much lower than other drivers. This is intentional — Node's single-threaded event loop can cause connection timeout issues when the driver's connection management thread gets starved by busy operations. If a Node.js user needs more concurrency, suggest spawning multiple MongoClient instances in separate workers, or consider whether a multi-threaded runtime (Python, Java, Go) better suits their needs.
- **Java / Kotlin / Scala** (JVM drivers): Default `maxPoolSize` is 100. These drivers use thread pools and can handle high concurrency well. The `waitQueueTimeoutMS` default is 120 seconds in some versions, which can cause requests to queue for a long time before failing.
- **Python (PyMongo)**: Default `maxPoolSize` is 100, `minPoolSize` is 0. Be aware that Python web frameworks using multiple worker processes (e.g., gunicorn, uWSGI) create a separate MongoClient per worker, multiplying the connection count.
- **Go**: Default `maxPoolSize` is 100. Go's goroutine model handles concurrency efficiently, but each MongoClient still creates pools per topology member.
- **C# (.NET)**: Default `maxPoolSize` is 100. Similar connection pool model to other drivers.
- **Ruby**: Default `maxPoolSize` is 5. Like Node.js, Ruby has a lower default suited to its concurrency model.
- **PHP**: Connection pooling behavior depends on whether you're using the standalone driver or the legacy driver, and whether persistent connections are enabled. PHP's request-based lifecycle means connections are typically short-lived unless persistence is configured.
- **Rust**: Default `maxPoolSize` is 10. Note that `maxConnecting` is not supported in the Rust driver.
- **C / C++**: These drivers (libmongoc / mongocxx) use the C driver's connection pool under the hood. Default `maxPoolSize` is 100.

### When NOT to increase pool size
Increasing pool size is not always the answer. Advise against it when:
- The MongoDB server is already showing high CPU or disk utilization
- The application queue growth correlates with increased server-side workload (the server is the bottleneck, not the pool)
- There are many idle connections already (the pool is oversized)
