# Evidence validation

The full procedure behind the ten workflow steps in SKILL.md, plus the tag, classification and source rules every mode uses.

## 1. The six layers of a claim

Keep these apart in your notes and in what you say. Collapsing two of them is the most common analysis error.

| Layer | Question | Typical evidence | Tag |
|---|---|---|---|
| Observed implementation | What does the code say? | Source, config, schema, build file | `OBS` |
| Actual runtime behavior | What happens when it runs? | Test output, logs, traces, a reproduced experiment | `RUN` |
| Inferred design intent | What was the author probably trying to do? | Naming, commit diffs, surrounding code | `INF` |
| Verified technical correctness | Does it hold its invariants under the conditions that occur? | Mechanism checked against spec/docs + counterexample search | `DOC` + reasoning |
| Historical business constraint | What business reality forced this shape? | A ticket, a doc, a commit that says so, the learner | `BIZ?` until confirmed |
| Alternative engineering decision | What else could satisfy the same invariants? | Design reasoning | `INF` |

Rules:

- Observed is not runtime. `@Transactional` on a method is `OBS`; "this call runs in a transaction" is `INF` until the proxy path, the caller and the transaction manager are traced, and `RUN` only after an executed check.
- Intent is never invented. "The author did this because X" needs a source. Without one, write "의도는 확인되지 않음" and, if useful, list two or three plausible intents as `INF` alternatives.
- Production longevity is weak evidence. "It has run for years" says the failure is rare or unnoticed under past load, not that it cannot happen. Record it as context, never as proof of correctness.
- Modernity is not evidence. Replacing a working design needs an invariant the old design breaks or a cost it imposes.

## 2. Step procedures and completion criteria

### Step 1. Scope discovery
Read, in this order, only what the scope needs: entry points (controllers, consumers, schedulers, `main`), the service path they call, persistence (repositories, SQL, mappers, migrations/DDL), messaging (producers, consumers, listener config), transaction and datasource config, framework and driver versions from the build file (`build.gradle(.kts)`, `pom.xml`, lockfiles), the tests touching the path, and git history (`git log --follow -p` on a file) only when a decision's origin matters.
Done when: entry points, data stores, external calls and framework versions of the scope are named with `path:line`.

### Step 2. Behavior reconstruction
Follow calls through the code: which bean is injected, which proxy wraps it, which overload runs, what the SQL actually is (generated query, native query, mapper XML), which thread or coroutine runs it. Comments and method names are hints, not evidence.
Done when: the main path is a numbered list where each step is `OBS` or explicitly `INF`, with unverified assumptions listed separately.

### Step 3. Invariants
Write each invariant as a checkable statement ("같은 주문은 두 번 결제 승인되지 않는다"). Technical invariants (no lost update, no orphaned row, committed event not lost) can be derived; business invariants come from the learner, docs or tickets, otherwise they are `BIZ?` hypotheses stated as such.
Done when: every finding you intend to raise points at one invariant.

### Step 4. Adversarial validation
For each invariant, try to construct an interleaving or failure that breaks it. Catalogue:

- Concurrency: two requests on the same row/key; read-modify-write; check-then-act.
- Crash: process dies between two side effects (DB commit and message send, payment and DB write).
- Partial failure and network partition: the remote did the work but the response was lost.
- Retry: client, framework (Spring Retry, Feign, Kafka consumer redelivery), gateway, user double-click.
- Duplicate and out-of-order messages; consumer rebalance mid-batch.
- Timeout: caller gives up while callee continues; timeout longer than the caller's budget.
- Rollback: what was already sent externally before the rollback.
- Stale reads: snapshot reads, replicas, caches, read-your-writes gaps.
- Resource exhaustion: connection pool held during a remote call, thread pool saturation, unbounded queues.
- Failover: DB primary switch, broker leader change, Redis failover losing recent writes.
- Clock skew: TTLs, leases, time-ordered IDs, expiry checks across hosts.
- Cache inconsistency: write-then-invalidate races, TTL drift.
- Unexpected input: nulls, empty collections, huge payloads, unicode, negative amounts, IDs of another tenant.
- Version incompatibility: rolling deploy with old and new code, schema migration ordering, serialized format changes.

Done when: each suspected issue has a trigger (the exact conditions), a minimal counterexample, and an impact; or it is dropped with the reason.

### Step 5. Independent verification
Check every mechanism claim the finding depends on (isolation semantics, proxy behavior, delivery guarantees, lock semantics) against sources for the deployed version, in this priority:

1. Language specifications (JLS, Kotlin spec)
2. Protocol specifications (RFCs, Kafka protocol docs)
3. Official framework documentation (Spring reference for the version in the build file)
4. Official database documentation (MySQL reference manual for the server version)
5. Upstream implementation source code at the matching tag
6. Peer-reviewed research
7. Reproducible experiments
8. Reputable engineering publications

Research hygiene:
- Queries are generic: "spring transactional self invocation proxy", never a class name, package, table, host or snippet from the repository.
- Cite only pages you actually opened in this session, with URL. A remembered fact without an opened source is `INF`, not `DOC`.
- Version gaps matter: when the docs found are for another major version, say so and keep the claim `UNVERIFIED` for the deployed version.
- Search unavailable or blocked: state "외부 확인 불가" and tag the dependent conclusions `UNVERIFIED`.

### Step 6. Classification
Assign one class from §3, then severity and confidence independently. Give the finding a stable ID per §4.

### Step 7. Educational conversion
See learning-methodology.md, section "From finding to learning item".

### Step 9. Empirical validation
Propose the cheapest experiment that would change the classification: a unit test with a fake, an integration test with Testcontainers, a two-thread interleaving with latches, a property-based test, a fault-injection test, a local benchmark, a minimal standalone reproduction. Executing anything requires learner approval and must stay local, read-only towards shared systems, and outside the application source tree unless the learner approves edits (a scratch directory is the default). Report each test as `PROPOSED`, `WRITTEN`, `EXECUTED` or `PASSED` (definitions in regression-validation.md §3) with the actual command and output.

### Step 10. Consolidation
See SKILL.md "Session end".

## 3. Classification

The single classification table for every mode. Backlog entries use every class except `VERIFIED_CORRECT`, which goes to the "검토했으나 결함 아님" list.

| Class | Use when | Boundary with its neighbor |
|---|---|---|
| `VERIFIED_CORRECT` | Invariants hold under the realistic failure set, with evidence | Unusual-looking code that holds its invariants belongs here, not in a weakness class |
| `VALID_TRADEOFF` | Weakness is real but bounded, and the accepted cost buys something (simplicity, latency, availability) under the stated constraints | If nobody chose the cost and it buys nothing, it is debt or a weakness |
| `TECHNICAL_DEBT` | Correct today, but raises the cost or risk of change locally (one module or class) | Spans components or ownership: `ARCHITECTURAL_WEAKNESS` |
| `ANTI_PATTERN` | A recognized harmful code-level structure whose harm is concrete here (name the harm, not just the pattern) | Structural property across components: `ARCHITECTURAL_WEAKNESS` |
| `ARCHITECTURAL_WEAKNESS` | A structural property across components (dependency direction, cycles, data ownership, boundaries, coupling) with a concrete cost or risk, but no single invariant violation | A demonstrated invariant violation: a defect class |
| `KNOWLEDGE_GAP` | The code shows a misunderstanding of a mechanism (an annotation that cannot take effect, a wrong isolation or delivery assumption) whose consequence is currently masked or harmless | If the misunderstanding has a reachable harmful trigger: `POTENTIAL_DEFECT` or `CONFIRMED_DEFECT` |
| `CONFIRMED_DEFECT` | Invariant violation with a concrete trigger, supported by an `OBS` code path plus a `DOC` mechanism or a `RUN` reproduction. When the defect is the code itself (a missing ownership check, a missing validation), a complete `OBS` path from input to effect with no guard anywhere on it is enough | Trigger depends on something unestablished: `POTENTIAL_DEFECT` |
| `POTENTIAL_DEFECT` | Plausible violation; the trigger depends on something not yet established (config, traffic, retry policy, deployment topology, business rule) | No way to assess with available evidence: `UNVERIFIED` |
| `UNVERIFIED` | Cannot be assessed with available evidence; list what is missing | |

Confirmed vs. potential, stated once: if any mechanism step the violation depends on is `INF`, the finding is `POTENTIAL_DEFECT`. If the whole path is `OBS`/`DOC` (or `RUN`) and only the callers or traffic are unknown, it stays `CONFIRMED_DEFECT` with lower confidence and the reachability gap listed under missing evidence.

Severity (`CRITICAL`/`HIGH`/`MEDIUM`/`LOW`/`INFORMATIONAL`) measures impact if triggered: money, data integrity, security and tenant isolation, availability, then the rest. Confidence (`HIGH`/`MEDIUM`/`LOW`) measures how sure the finding is. A high-impact hypothesis is `POTENTIAL_DEFECT`, severity HIGH, confidence LOW, never a confirmed critical defect. Prioritization scales (technical impact, learning value, effort, urgency) are separate and live in prioritization.md.

## 4. Finding IDs

Every finding gets `<PREFIX>-<3-digit number>`, numbered per repository and per prefix. IDs are never renumbered or reused, including after `RESOLVED`, `DEFERRED` or `ACCEPTED_RISK`.

| Prefix | Domain |
|---|---|
| `CORR` | Correctness (business logic, boundaries, state transitions, validation) |
| `TX` | Transactions and cross-system consistency |
| `DB` | Database: queries, indexes, constraints, locking, migrations |
| `CONC` | Concurrency within a process or against shared rows |
| `DIST` | Distributed systems: messaging, retries, timeouts, locks, recovery |
| `ARCH` | Architecture and data ownership |
| `PERF` | Performance and resource usage |
| `FW` | Framework and language usage (Spring proxies, Kotlin nullability, coroutines, lifecycle) |
| `SEC` | Security |
| `MAINT` | Maintainability and testability |
| `OPS` | Operational reliability and observability |

A finding that spans domains takes the prefix of the invariant it endangers most and lists the others under related findings.

## 5. Wording rules

- Present tense for `OBS` ("`OrderService.pay`는 트랜잭션 안에서 PG를 호출합니다").
- Conditional for `INF`/`HYP` ("재시도 정책이 켜져 있다면 이중 승인이 생길 수 있습니다. 재시도 설정은 확인 필요").
- Name what would change your mind ("PG가 idempotency key를 지원하면 이 문제는 LOW로 내려갑니다").
