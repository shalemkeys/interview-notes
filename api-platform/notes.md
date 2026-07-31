# Interview Notes — Atlas API Platform

## The One-Line Answer
"I built an API gateway with three rate limiting algorithms from scratch, ML anomaly detection, canary routing, and a full analytics pipeline. 76 tests passing."

---

## Why This Architecture?

**Why three rate limiting algorithms?**
Each solves a different problem. Token bucket allows bursts up to capacity — good for APIs where occasional spikes are acceptable. Sliding window is strict — exactly N requests per window, no bursts. Leaky bucket smooths traffic — requests drain at a fixed rate regardless of arrival pattern. Benchmarking all three shows sliding window is fastest (878k ops/sec) and leaky bucket has a known off-by-one.

**Why Z-score anomaly detection?**
Simple, online, no training data required. Welford's algorithm updates mean and variance incrementally — O(1) per record, no batch needed. The threshold (3 standard deviations) is configurable. The limitation is the warm-up period — the detector needs 50+ samples before it's reliable.

**Why canary routing?**
Safe deployments. Route 10% of traffic to the new version, monitor error rates, then gradually increase. If the new version has higher error rates, roll back. This is how Google, Netflix, and Amazon deploy. The implementation supports random and sticky modes (sticky = same client always goes to same version).

---

## Biggest Mistake Made
The leaky bucket allows 11 requests when capacity is 10. Off-by-one in the drain timing — the bucket drains based on elapsed time, and at the boundary a request slips through before the drain fires. Documented in the benchmark results and security review. The fix is strict integer accounting.

---

## Honest Limitation
The gateway uses a stub backend — it returns 200 OK without actually proxying to a real service. The 79k requests/sec throughput is for the gateway logic only. Real throughput would be limited by the backend service latency.

---

## What Would You Change With 10 Engineers?
1. Fix the leaky bucket off-by-one
2. Implement distributed rate limiting via Redis — current state is lost on restart
3. Replace stub backend with real HTTP proxying
4. Add RS256 JWT support and token revocation
5. Implement circuit breaker per backend
6. Add request/response transformation
7. Implement service discovery
8. Add distributed tracing (OpenTelemetry)
9. Build proper Grafana dashboards for the Prometheus metrics
10. Rewrite the gateway core in Go for 10x throughput

---

## Staff Engineer Questions

**"Walk me through exactly how your token bucket algorithm works under concurrent requests."**

Each client has a bucket with `capacity` tokens. Tokens refill at `rate` per second based on elapsed time since last check. On each request: calculate tokens to add based on elapsed time, cap at capacity, check if ≥1 token available, if yes consume one and allow, if no deny with retry_after. Thread safety via a per-client lock. Under high concurrency, lock contention becomes the bottleneck.

**"Your rate limiter state is in memory and the gateway crashes — what happens?"**

All counters reset. A client that was at their limit can immediately make requests again after the restart. For a single gateway instance this is acceptable. For distributed rate limiting across multiple gateway instances, you need shared state — Redis with atomic increment operations is the standard approach.

**"How do you implement distributed rate limiting across 50 gateway instances?"**

Redis with INCR and EXPIRE. Each request does `INCR key` and checks if the result exceeds the limit. `EXPIRE` sets the window. This is atomic at the Redis level. The trade-off is Redis becomes a bottleneck and a single point of failure. Lua scripts can combine the INCR and check atomically. Token bucket in Redis requires a different approach — store the last refill timestamp and token count, update atomically with a Lua script.
