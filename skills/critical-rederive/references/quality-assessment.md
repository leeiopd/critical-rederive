# Quality assessment

How `scan` finds weaknesses across a codebase and how `scorecard` rates quality. The per-domain evidence questions for transactions, database, concurrency, distributed systems, architecture, security and reliability live in backend-review-checklist.md; this file adds the domains it lacks and the scan and scoring method.

## 1. Scan method

1. **Bound the scope.** List modules, entry points, data stores and integrations. Decide what this scan covers and say what it does not.
2. **Sample by risk, not by file order.** Read first: write paths touching money, inventory, identity, permissions; integrations (PG, POS, external APIs, brokers); scheduled jobs; authentication and authorization; migrations. Read everything else only as time allows.
3. **Trace, do not grep for smells.** Names, comments and layer labels are hints. A class named `*Validator` may validate nothing; a `@Transactional` may never apply.
4. **Validate each candidate** with steps 2-6 at scan depth: an `OBS` path, a trigger, an impact. A candidate without a trigger is dropped or recorded as `UNVERIFIED`, never padded into a finding.
5. **Look for repetition** across candidates (systemic-analysis.md).
6. **Rank and cut** to the 5-10 highest-value findings (prioritization.md). Everything else is a one-line "기타 관찰" list or omitted.
7. **Report coverage**: files and flows read, flows skipped, configuration not available (production settings, environment overrides), and what that means for confidence.

Every finding must rest on evidence from this checkout. A checklist line with no evidence is not a finding.

## 2. Additional discovery domains

Use only the domains the scope touches.

### Correctness (`CORR`)
- Business logic that disagrees with the stated or `BIZ?` rule; trace with concrete values.
- Missing boundary conditions: zero, negative, max, empty collection, null, time-zone and date boundaries, rounding of money.
- Invalid state transitions: can an entity move from any state to any state? Is the transition check atomic with the write?
- Unhandled exceptional states: partial results, external "pending/unknown" responses, enum values added later.
- Broken invariants and incorrect assumptions (ordering, uniqueness, single caller).
- Missing validation at the trust boundary vs. deep inside.

### Data integrity
Covered by the Transactions, Database and Distributed sections of backend-review-checklist.md: lost updates, duplicate processing, missing constraints, transaction boundary violations, cross-system inconsistency, unsafe retries, missing idempotency, wrong isolation assumptions.

### Performance (`PERF`)
- Inefficient queries, N+1, missing or unusable indexes: confirm with the query and `EXPLAIN` on realistic data shape, or mark as a hypothesis.
- Unbounded result sets (no `LIMIT`, `findAll`, collections loaded into memory), missing pagination.
- Excessive round trips, chatty remote calls in loops, unnecessary serialization.
- Blocking calls on event-loop or small pools; connection or thread pool exhaustion paths.
- Resource leaks: streams, connections, clients not closed; unbounded caches.
- Without a measurement, a performance concern is `POTENTIAL_DEFECT` or `UNVERIFIED` with a proposed measurement, never a confirmed regression.

### Framework and language usage (`FW`)
- Spring lifecycle: bean scope vs. state, `@PostConstruct` ordering, event listener phases.
- Spring proxies: self-invocation, private or final methods, `@Async`/`@Transactional`/`@Cacheable` interplay, transaction propagation misuse.
- Kotlin nullability: platform types from Java APIs, `!!` on external data, `lateinit` on paths that may run before init, data classes as JPA entities (equals/hashCode, no-arg constructor).
- Coroutines: cancellation not propagated, blocking calls in non-IO dispatchers, `GlobalScope`, transaction or MDC context lost across suspension.
- Exception handling: swallowed exceptions, catch-all that converts failures into success, exceptions that cross transaction boundaries unexpectedly.
- Resource lifecycle misuse, wrong DI (field injection in tests only), version-specific API misuse (check the build file's version).

### Maintainability (`MAINT`)
Raise only with a concrete cost:
- Change amplification: one business rule edited in N places (show the N places).
- Hidden side effects: getters or mappers that write, query or call out.
- Unclear contracts and error semantics: same error code for different failures, nullable returns with undocumented meaning.
- Duplicated business rules that already diverge.
- Poor testability: logic reachable only through the full context, time and randomness not injectable.
- Cognitive complexity matters only where it hides a bug or blocks a needed change.

### Operational reliability (`OPS`)
Covered by Reliability and observability in backend-review-checklist.md, plus: insufficient error context in logs, missing metrics for the invariant at risk, unsafe deployment assumptions (single instance, ordering of migrations), missing resource boundaries.

## 3. Quality scorecard

Dimensions: functional correctness, data consistency, concurrency safety, architecture, performance, security, reliability, maintainability, testability, observability.

This is the **quality score** for code. It is unrelated to the learner's **mastery level** in assessment-rubric.md. Always write "품질 점수" or "숙련도" explicitly.

| Score | Meaning |
|---|---|
| 0 | Confirmed fundamental deficiencies |
| 1 | Significant weaknesses |
| 2 | Multiple meaningful weaknesses |
| 3 | Adequate for observed requirements |
| 4 | Strong implementation with supporting evidence |
| 5 | Robust, validated against relevant requirements and failure scenarios (needs tests or runtime evidence, not reading alone) |
| N/A | Dimension does not apply to the scope |
| UNKNOWN | Evidence insufficient |

Rules:
- Missing information gives `UNKNOWN`, never 0. A 0 or 1 needs at least one `CONFIRMED_DEFECT` or `ARCHITECTURAL_WEAKNESS` cited by ID.
- Each dimension carries: score, confidence, evidence summary, review coverage (what was read), supporting finding IDs, improvement criteria (what would raise it one level).
- Scores are ordinal judgments. No decimals and no weighted averages. Do not call the scores objective measurements.
- Overall score: only when every dimension is scored with at least MEDIUM confidence and coverage is comparable across them. Otherwise write "종합 점수 산정 안 함" and the reason.
- Comparison with a previous scorecard: only for dimensions with the same scope and comparable evidence. Mark each change as evidence-backed (finding resolved, regression found) or coverage-driven (more was read).
