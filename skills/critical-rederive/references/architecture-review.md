# Architecture review

Method for `architecture` (reconstruct what exists) and `redesign` (reason toward something better). Output template: templates/architecture-map.md.

## 1. Reconstruction: as-is from evidence

Build the architecture from what runs, not from package names, diagrams or README claims.

| View | Evidence to read | Question |
|---|---|---|
| Components and boundaries | Build modules, deployable units (Dockerfile, Helm/K8s manifests), Spring contexts | What deploys and scales independently? |
| Dependency direction | Imports, module dependencies, bean wiring | Who depends on whom? Any cycles? Does the domain depend on infrastructure? |
| Data ownership | Schema, migrations, which code writes which tables, shared DB access | Which component is the only writer of each table? Who reads another's data directly? |
| Request lifecycle | Filters, interceptors, controllers, service calls, outbound clients | What happens, in order, for the main requests? Where are auth, validation, transactions? |
| Transaction lifecycle | `@Transactional` placement, propagation, transaction managers, datasources | Where does each transaction begin and end, and what side effects sit inside it? |
| Event lifecycle | Producers, topics, consumers, listener configs, outbox tables | From state change to consumer effect, where can an event be lost, duplicated or reordered? |
| External dependencies | HTTP clients, SDKs, timeouts, retry config, circuit breakers | What does each dependency's failure do to us? |
| Failure propagation | Timeouts vs. caller budgets, thread pools, connection pools | How does a slow dependency spread? What is isolated? |
| Scaling characteristics | Stateful components, locks, singletons, schedulers, partitions | What breaks with two replicas? With ten? |

Tag every element `OBS` or `INF`. Configuration that differs per environment is `UNVERIFIED` for production unless the learner provides it; do not access production to find out.

## 2. Separating the four layers

The architecture map has four separate sections. Never merge them.

1. **As-is architecture**: what the evidence shows runs.
2. **Inferred intent**: what the structure suggests the authors aimed for (layering, module split), tagged `INF`, with the evidence. "의도 불명" is an acceptable entry.
3. **Verified architectural defects**: only items that violate an invariant or impose a concrete, demonstrated cost (dependency cycle that blocks independent deploy, shared table with two writers and no ownership rule causing conflicting updates). Classified per evidence-validation.
4. **Possible to-be**: options, each with the problem it solves and the cost it adds. Keeping as-is is always one option.

Intended architecture vs. runtime behavior: when the code claims a boundary (a "domain" module) that runtime crosses (direct repository access from another module), record both and the crossing point.

## 3. Redesign method

1. **Requirements first.** Functional; non-functional (latency, throughput, availability target, durability); existing business constraints; consistency needs per operation (strong, read-your-writes, eventual with bound); expected traffic and growth; operational capacity of the team; migration constraints (zero-downtime, data backfill, dual-write window). Unknown items become explicit assumptions the learner confirms.
2. **Name the forces.** Which requirement conflicts with which (e.g. availability vs. strong consistency across services).
3. **Generate at least two alternatives** plus "keep current, fix locally". For each: invariants guaranteed, new failure modes, operational cost, migration path, reversibility.
4. **Attack each alternative** with the adversarial catalogue in evidence-validation.
5. **Decide against the requirements,** not against fashion. A modular monolith with one DB transaction can beat a Saga when the services do not need independent deployment.
6. **Define validation:** what tests, load tests or production signals would show the redesign works.

## 4. Pattern sanity checks

Before recommending a pattern, the problem it solves must exist here:

| Pattern | Earns its cost when | Cost it adds |
|---|---|---|
| Microservices | Independent deploy/scale/ownership is a real need | Network failure modes, distributed data, ops load |
| Event-driven | Producers must not know consumers; temporal decoupling needed | Eventual consistency, ordering, replay, debugging |
| Transactional outbox | A DB state change and a message must not diverge | Relay process, duplicate delivery, table growth |
| Saga | A multi-service business transaction needs compensation | Compensation logic, intermediate visible states |
| CQRS | Read and write models diverge in shape or scale | Two models, sync lag |
| DDD aggregates | Complex invariants within a consistency boundary | Modeling effort, rules on cross-aggregate updates |
| Distributed lock | Mutual exclusion across processes with no DB-level alternative | Lease expiry, fencing need, lock-service availability |

If the learner or the code applies a pattern where the left column does not hold, that is a learning item, classified as `TECHNICAL_DEBT` or `ANTI_PATTERN` only when the cost is concrete.
