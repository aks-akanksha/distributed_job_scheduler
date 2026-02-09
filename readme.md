# Distributed Job Scheduler — Roadmap (3 Stages)

A fault-tolerant, priority-aware distributed job scheduling system with retries, timeouts, leasing, and crash recovery.

This roadmap is staged so the system is usable early, then progressively hardened.

---

## Stage 1 — Basic Working Scheduler (MVP)

Goal: A complete working system that reliably runs jobs with at-least-once delivery semantics.

### Job ingestion & core execution
- Accept jobs via API (payload, job_type, optional idempotency_key)
- Persist jobs in the database with a clear job state model
- Worker process that continuously pulls runnable jobs and executes them
- Basic job status query APIs (get by id, list with filters)

### Reliability essentials
- Leasing for job claims (prevents indefinite “stuck RUNNING”)
- Worker heartbeats (extend lease while running)
- Automatic recovery of expired leases (re-queue)
- Retry policy (max attempts + exponential backoff)
- Dead-letter handling after max retries

### Observability & ops
- Structured logs with trace/job identifiers
- Minimal metrics endpoint (queue depth, running, succeeded, failed, dlq count)
- Docker Compose for local dev (database + services)
- OpenAPI/Swagger for API documentation

### Deliverables
- Job lifecycle diagram (high-level states)
- Basic README: setup, run, and a demo flow

---

## Stage 2 — Advanced Features (Scheduler-grade)

Goal: Add scheduling “quality” features and production-like integrations.

### Scheduling intelligence
- Priority scheduling (priority-aware selection)
- Delayed jobs / scheduled execution (run_at / scheduled_at)
- Deadlines (deadline_at) + behavior on missed deadlines
- Fairness (e.g., prevent starvation; optional priority aging)

### Integrations
- Webhooks on job completion/failure with retry-safe delivery
- Namespaces/tenants (optional) + per-tenant quotas or limits
- Worker registry (optional): track worker identity, last_seen, capabilities

### Operator experience
- Admin endpoints (pause/resume queue processing, drain workers)
- Metrics expansion (latency, retry counts, attempt histograms)
- Basic load test script & benchmarking notes

### Deliverables
- Failure matrix (what can fail + how system recovers)
- API examples (curl / Postman collection)
- Updated lifecycle diagram with expanded states

---

## Stage 3 — Edge Cases, Hardening, and “Real Distributed” Guarantees

Goal: Make the system resilient under failures, concurrency, and scale.

### Concurrency & correctness hardening
- Fencing tokens / lease tokens (prevent stale workers from committing results)
- Strong invariants documented + validated (state transitions, monotonic attempt counters)
- Cancellation semantics (what happens if cancel during RUNNING)
- Handling long-running jobs (timeouts, heartbeat expiry behaviors)

### Delivery guarantees exploration
- At-least-once vs “effectively-once” execution write-up
- Optional transactional outbox (for webhook/event delivery)
- Idempotency story strengthened (dedup constraints + replays)

### Failure & chaos validation
- Crash simulation tests (kill worker mid-job, verify recovery)
- Network/DB transient failure behaviors (retry policy for infrastructure failures)
- Clock-skew considerations and time-based logic hardening
- Performance tuning: indexes, query plans, contention reduction

### Deliverables
- Detailed state machine spec + sequence diagrams (claim/heartbeat/complete)
- Invariants document (DB constraints + app guarantees)
- Chaos test report + observed outcomes
