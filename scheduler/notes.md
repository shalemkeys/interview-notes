# Interview Notes — Atlas Scheduler

## The One-Line Answer
"I built a distributed task scheduler in Go with Raft consensus from scratch — leader election, log replication, resource-aware placement, and automatic failure recovery. 56 tests passing."

---

## Why This Architecture?

**Why Raft over Paxos?**
Raft was designed to be understandable. The paper is a complete implementation spec — every state transition is defined. Paxos has known gaps in the original paper that require significant interpretation. etcd (the backbone of Kubernetes) uses Raft. For a portfolio project where correctness is verifiable, Raft is the right choice.

**Why push scheduling over pull?**
Push gives the scheduler a global view of all resources — it can make bin-packing decisions that minimise fragmentation. Pull scales better at extreme scale (Kubernetes uses a hybrid) but requires workers to poll, which adds latency. For our scale (100 simulated nodes), push is not a bottleneck.

**Why REST over gRPC for the external API?**
REST is curl-friendly — you can test it without tooling. gRPC would be better for internal cluster communication (lower latency, binary protocol) but for the external API, REST is more accessible. The ADR documents this trade-off.

---

## Biggest Mistake Made
`RescheduleFromWorker` originally searched the queue slice linearly to find tasks by ID. This was O(n) per task. When a worker with 100 tasks died, rescheduling was O(n²). Fixed by adding an `allTasks` map for O(1) lookup. The benchmark shows 13µs for 100-task rescheduling after the fix.

---

## Hardest Bug Debugged
The election timer wasn't being reset correctly when a node received a valid AppendEntries from the leader. The node would start an election even though the leader was healthy. Fixed by resetting the election timer in `HandleAppendEntries` when the term is valid.

---

## Biggest Trade-off
The scheduler doesn't actually execute tasks. It places them — assigns them to workers — but there's no worker agent that runs the task. A real system would need a worker daemon that polls for assigned tasks, executes them, and reports completion. This is documented honestly.

---

## What Would You Change With 10 Engineers?
1. Add WAL-backed Raft log persistence — currently in-memory only
2. Implement worker agent that actually executes tasks
3. Add mTLS between cluster nodes
4. Implement Raft membership changes (adding/removing nodes)
5. Add distributed rate limiting for task submission
6. Implement gang scheduling (all-or-nothing placement for multi-task jobs)
7. Add preemption — higher priority tasks can evict lower priority ones
8. Implement proper bin-packing optimisation (currently greedy)
9. Add Prometheus metrics export
10. Build a proper gRPC API for internal cluster communication

---

## Staff Engineer Questions

**"Your Raft leader dies mid log replication — walk me through exactly what happens."**

The leader has sent AppendEntries to some followers but not all. The followers that received it have the entry in their log but it's not committed (commit index hasn't advanced). The leader dies. The remaining nodes' election timers fire. One becomes a candidate, requests votes. To win, it must have a log at least as up-to-date as the majority. If the entry was replicated to a majority before the leader died, the new leader will have it and will commit it. If not, the entry is lost — which is correct, because it was never committed.

**"How does your scheduler handle a task that keeps failing?"**

`MaxRetries` field on the task. Each time `RescheduleFromWorker` is called, `task.Retries` increments. If `Retries > MaxRetries`, the task is marked `TaskFailed` and not re-queued. The metrics track failed count.

**"You have 1000 nodes and need to schedule 10,000 tasks in under 100ms — where is your bottleneck?"**

The single mutex in the Scheduler. Every `Schedule()` call holds the lock for the entire cycle. With 1000 workers and 10,000 tasks, the eligible worker scan for each task is O(workers). Fine-grained locking per worker, or a lock-free data structure, would be needed at that scale.
