# Interview Notes — Atlas IDP

## The One-Line Answer
"I built an internal developer platform with a deployment state machine, observability pipeline with full-text search, service catalog with TF-IDF, RAG-based AI incident analysis, and JWT/RBAC auth. 88 tests passing."

---

## Why This Architecture?

**Why a state machine for deployments?**
Deployments have explicit states with valid transitions. A state machine makes invalid transitions impossible — you can't go from PENDING to HEALTHY without going through BUILDING, TESTING, DEPLOYING. This prevents bugs where a deployment appears healthy without actually being tested. The history of transitions is the audit trail.

**Why RAG for incident analysis?**
Rule-based incident analysis breaks when the rules don't cover the situation. RAG retrieves relevant context (error logs, deployment history, metrics) and passes it to an LLM. The LLM can reason over the context without needing pre-written rules. The limitation is the LLM can hallucinate — the context grounding reduces this but doesn't eliminate it.

**Why TF-IDF for service catalog search?**
No external dependencies. TF-IDF is simple, fast, and interpretable. For a service catalog with hundreds of services, it's sufficient. The limitation is it doesn't understand semantics — "authentication" and "login" are different tokens even though they mean the same thing. A vector embedding approach would handle this better.

**Why in-memory ring buffer for observability?**
Simplicity and speed. The ring buffer holds the most recent N log events. Older events are evicted automatically. The inverted index enables full-text search. For production, this would be replaced with a proper log storage system (Elasticsearch, Loki).

---

## Biggest Mistake Made
The AI incident analysis engine originally searched logs using the query text as a keyword filter. If the query was "why did payment fail?" and the logs said "connection refused", the search returned nothing because "payment" and "fail" weren't in the log messages. Fixed by searching all error-level logs within the lookback window, not filtering by query keywords.

---

## Honest Limitation
The deployment engine runs a simulated pipeline — build, test, and deploy stages are stubs that return True. The health checker hits real Atlas Shop endpoints when they're running, but the build and test stages don't actually build or test anything. This is documented in `services/deployment/real_pipeline.py` which was written but reverted because it over-complicated the demo.

---

## Staff Engineer Questions

**"Your deployment engine crashes mid-deployment — walk me through the state."**

The deployment object is in memory. If the process crashes, the deployment state is lost. On restart, there's no record of the in-progress deployment. A production system would persist deployment state to a database before each transition, so recovery can resume from the last known state. This is the same principle as WAL in databases.

**"How does your RAG pipeline stay current as logs change in real time?"**

The observability pipeline ingests logs in real time. The AI engine queries the pipeline at analysis time — it doesn't cache the context. So every analysis call gets the latest logs. The limitation is the lookback window (default 1 hour) — events older than that are not included.

**"Your AI analysis gives a wrong root cause — how do you detect this?"**

Currently there's no feedback loop. The system doesn't know if its analysis was correct. A production system would: (1) let engineers mark analyses as correct/incorrect, (2) track accuracy over time, (3) alert when accuracy drops below a threshold. This is a known gap.
