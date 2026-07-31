# Interview Notes — Atlas Database Engine

## The One-Line Answer
"I built a relational database from scratch — storage, transactions, SQL, and an ML query optimizer — in Python. 150 tests, one real bug caught by tests."

---

## Why This Architecture?

**Why B+ Tree over LSM Tree?**
B+ Tree gives predictable read latency — critical for OLTP. LSM Tree is better for write-heavy workloads (logging, time series) but reads require checking multiple SSTables. For a general-purpose database, B+ Tree is the right default. PostgreSQL, MySQL, SQLite all use it.

**Why MVCC over locking?**
MVCC lets readers and writers proceed without blocking each other. Under concurrent workloads, locking creates contention — every read blocks writes and vice versa. MVCC keeps old versions of rows so readers always see a consistent snapshot. The cost is storage overhead for old versions, which vacuum reclaims.

**Why implement both cost-based and ML optimizer?**
Honesty. If I only built the ML optimizer, I couldn't tell whether it was actually better. Building both and benchmarking honestly showed that on synthetic data, the cost model wins (100% vs 66.5%). The ML optimizer earns its value on real skewed workloads — but I can't claim that without the comparison.

---

## Biggest Mistake Made
The WAL reader doesn't handle truncated trailing records. If the process crashes mid-write, the WAL file has a partial record at the end. On restart, `_read_all()` raises `struct.error` instead of stopping gracefully. The database can't restart after a power loss during a write.

The fix is one try/except in `_read_all()`. SQLite and PostgreSQL both do this. I found it via the chaos experiment in `chaos/wal_corruption.py` and documented it honestly rather than hiding it.

---

## Hardest Bug Debugged
`allocate_page()` originally didn't write a zeroed page to disk immediately. It just incremented the page counter. On restart, `num_pages` was 0 because the file size was 0 — the pages were never actually written. The test `test_opens_existing_database_file` caught this. Fix: write a zeroed page to disk immediately on allocation so the file size reflects the allocated pages.

---

## Biggest Trade-off
Python. The GIL means concurrent transactions are serialised at the Python level despite MVCC. True parallelism requires a compiled language. I chose Python because it's my strongest language and the goal was to understand the algorithms, not to build the fastest database. A C++ implementation would be 10-100x faster.

---

## What Would You Change With 10 Engineers?
1. Fix the WAL truncation bug first — it's a correctness issue
2. Rewrite the storage layer in C++ or Rust for real performance
3. Add parameterised queries to prevent SQL injection
4. Implement proper vacuum for MVCC garbage collection
5. Add TPC-H benchmarks against SQLite and DuckDB for honest comparison
6. Add authentication and privilege model
7. Implement join algorithms (hash join, sort-merge join)
8. Add query result caching
9. Implement proper statistics collection for better cost estimates
10. Add distributed replication (Raft-based)

---

## What Did Benchmarking Reveal?
The ML optimizer doesn't beat the cost model on synthetic data. This was the most important finding. It would have been easy to design the benchmark so the ML optimizer wins — just make the synthetic data complex enough that the cost model struggles. I didn't do that. The honest result is more valuable than a flattering one.

---

## What Assumptions Were Wrong?
I assumed the ML optimizer would show improvement after 500 training examples. It didn't — the cost model was already perfect on the synthetic data. This taught me that ML doesn't automatically beat hand-written heuristics, especially when the heuristics are well-designed for the workload.

---

## Staff Engineer Questions

**"Walk me through exactly what happens when two transactions update the same row simultaneously."**

T1 and T2 both call `write(txn, key, value)`. MVCC creates a new version at the head of the version chain for each. T1's version has `created_by=T1.txn_id`, T2's has `created_by=T2.txn_id`. When T3 reads the key later, it walks the version chain and returns the first version where `creator.status == COMMITTED and creator.start_ts <= T3.start_ts`. If both T1 and T2 committed before T3 started, T3 sees T2's version (the newer one). If T1 committed but T2 didn't, T3 sees T1's version.

**"Your WAL grows unbounded — how do you handle log compaction?"**

Checkpoint: periodically write all dirty pages to disk, then truncate the WAL up to the checkpoint LSN. Any recovery only needs to replay from the last checkpoint. This is how PostgreSQL handles it. I haven't implemented checkpointing — it's documented as future work.

**"Why B+ Tree over LSM Tree? Show me the benchmark."**

I don't have a direct comparison benchmark — that's honest. The ADR explains the reasoning: B+ Tree for predictable read latency, LSM Tree for write throughput. For a general-purpose OLTP database, B+ Tree is the standard choice. RocksDB (LSM) is better for write-heavy workloads like logging.
