# Backend review checklist

What evidence to look for, per domain. Consult only the sections the scope touches, and raise an item only when the evidence shows a trigger and an impact. Each line is a question to answer from the code, not a defect to assert. Version-specific behavior must be checked against the deployed version's documentation.

## Transactions

- **Boundaries**: where does each transaction start and end? Which side effects (HTTP, message send, file, cache write) happen inside it, and which are irreversible on rollback?
- **Propagation**: `REQUIRED` joins, `REQUIRES_NEW` suspends and opens a second connection (pool pressure, inner commit survives outer rollback), `NESTED` needs savepoint support. Is the chosen mode intended for the failure case?
- **Isolation**: the effective level is the DB default unless set. What does the code assume about what concurrent transactions can see?
- **Rollback rules**: Spring rolls back on unchecked exceptions by default; checked exceptions commit unless `rollbackFor` says otherwise. Kotlin has no checked exceptions at the language level, but Spring still classifies by Java exception type; check what the code throws. Is an exception swallowed inside the transaction?
- **Proxy behavior and self-invocation**: proxy-based `@Transactional` applies only to calls through the proxy. Check proxy mode (JDK/CGLIB vs. AspectJ weaving), method visibility, `final` methods/classes (Kotlin classes are final unless opened by the all-open/spring plugin), and whether the call is `this.method()`.
- **External calls inside a transaction**: connection held during network latency, lock hold time extended, remote side effect not rolled back. Risk depends on timeout, call volume, pool size and whether the remote call is idempotent or reconcilable.
- **Distributed consistency**: two resources (DB + broker, DB + PG) without a coordinating mechanism can diverge on crash. Look for outbox, `TransactionalEventListener(AFTER_COMMIT)` (fires after commit but is not durable on crash), reconciliation jobs, idempotency keys.
- **Transactional outbox**: same-transaction insert, relay with at-least-once delivery, consumer dedup, cleanup.
- **Saga and compensation**: are compensations idempotent, ordered, and able to fail themselves?
- **Idempotency**: key source (client vs. server), storage with uniqueness, behavior on concurrent duplicates, retention window.

## Database

- **MVCC and consistent reads**: does a plain `SELECT` read a snapshot while the code then writes based on it?
- **Locking reads**: `SELECT ... FOR UPDATE`/`FOR SHARE`, gap and next-key locks in InnoDB under REPEATABLE READ, lock scope when no suitable index exists.
- **Lost update**: read-modify-write without a version column, conditional update or lock.
- **Write skew**: two transactions each check a condition on overlapping data and write disjoint rows.
- **Deadlocks**: lock order across code paths; retry handling for deadlock errors.
- **Phantom reads**: range checks followed by inserts.
- **Index selectivity and composite indexes**: leftmost-prefix use, range column placement, covering indexes; verify with `EXPLAIN` on realistic data, not by eye.
- **Query plans**: full scans on hot paths; plan changes with data growth.
- **N+1**: lazy associations in loops, serialization triggering loads.
- **Connection pool**: size vs. thread count; transactions held across remote calls; `REQUIRES_NEW` doubling demand.
- **Schema constraints**: `UNIQUE`, `NOT NULL`, `FOREIGN KEY`, `CHECK`. A constraint can be the real correctness guard behind code that looks racy.
- **Data ownership**: more than one service or module writing the same table.
- **Migration safety**: lock-taking DDL on large tables, backward compatibility with old code during rolling deploy, irreversible steps.

## Concurrency

- **Race conditions and atomicity**: check-then-act across statements or calls.
- **Visibility**: shared fields without `volatile`/locks/atomics; double-checked locking; publication of mutable objects.
- **Thread safety**: singleton beans with mutable state, non-thread-safe classes shared (e.g. `SimpleDateFormat`, `HashMap` under concurrent writes).
- **Optimistic locking**: version column present, conflict exception handled (retry or surface), retry bounded.
- **Pessimistic locking**: lock order, timeout, hold time.
- **Deadlock and starvation** in application locks.
- **Thread pool saturation**: blocking calls in event-loop or small pools; unbounded queues; `@Async` default executor configuration.
- **Coroutines**: cancellation propagation, blocking calls inside non-IO dispatchers, `runBlocking` on request threads, structured concurrency leaks, transaction context not following coroutine switches.
- **Shared mutable state** across requests, caches and static fields.

## Distributed systems

- **Partial failure**: request succeeded remotely, response lost.
- **Delivery semantics**: at-most-once vs. at-least-once vs. effectively-once; where offsets or acks are committed relative to processing.
- **Ordering**: per-partition only; key choice; retries reordering messages (producer idempotence and in-flight settings).
- **Idempotent consumers**: dedup key and store, side effects outside the dedup boundary.
- **Retry and backoff**: jitter, max attempts, retry of non-idempotent operations, retry storms across layers.
- **Dead-letter queues**: who reads them, replay procedure, poison-message detection.
- **Timeout budgets**: each hop's timeout smaller than its caller's.
- **Circuit breakers and bulkheads**: isolation of slow dependencies; fallback correctness.
- **Distributed locking, leases, fencing tokens**: what happens when the holder pauses past the lease; does the protected resource reject stale holders?
- **Eventual consistency**: bound on staleness; user-visible effects; read-your-writes needs.
- **Backpressure**: producer faster than consumer; queue growth limits.
- **Failure recovery**: replay, reconciliation, manual repair tooling.

## Architecture

- Coupling and cohesion; dependency direction; abstraction boundaries that leak; domain boundaries crossed by direct data access; data ownership; dependency cycles; abstractions with one implementation and no test seam need; accidental complexity; deployment independence; migration cost; operational complexity. Raise only with a concrete cost (see architecture-review.md).

## Security

- **Authentication**: token validation (signature, expiry, audience, issuer), session fixation, credential storage.
- **Authorization**: check on every resource access, not only at the controller; method security coverage.
- **Tenant isolation**: tenant ID from the token vs. from the request; queries scoped by tenant.
- **IDOR**: resource IDs from the path or body used without ownership checks.
- **Injection**: string-built SQL/JPQL, native queries, shell commands, LDAP, template injection, log injection.
- **Secret management**: secrets in code, config committed, logs.
- **Input validation**: size limits, enum and range checks, deserialization of untrusted types.
- **Sensitive data exposure**: personal data or tokens in logs, error messages, traces.
- **Token lifecycle**: refresh, revocation, rotation, replay.
- **Trust boundaries**: internal endpoints reachable externally; headers trusted from clients.

## Reliability and observability

- Structured logging with correlation IDs; metrics for the invariant at risk (duplicate charges, lag, retries); distributed tracing across async hops; SLO/SLA alignment; graceful shutdown (in-flight requests, consumer offset commit); health checks vs. readiness probes (readiness should not depend on a dependency whose outage would then cascade); recovery behavior after restarts; resource limits (JVM heap vs. container memory, GC settings); capacity planning evidence.
