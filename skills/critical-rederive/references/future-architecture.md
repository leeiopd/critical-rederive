# Future architecture

Stage 8 and the `evolve` mode: learning beyond the current code and its immediate remediation. Mandatory in the default workflow; the program does not end at a correction.

## 1. Entry

`evolve [ID | scope]` requires, by default, the finding's remediation stage done (a justified design) or, for a scope, the relevant mechanisms at M3. Not ready: name the missing gate, show the path, offer the next lesson. An explicit request to proceed anyway is honored (precedence 2), and the assessments are marked assisted.

## 2. Scenarios

Pick 2-4 scenarios relevant to the actual system, from what the code and docs show about its load, integrations and domain. Every scenario is labeled `가상 시나리오` and states its assumed numbers.

Candidates: increased traffic, data volume, higher availability, stricter consistency, more concurrent operations, new integrations, additional business domains, multi-region, operational incidents, regulatory or security changes, organizational growth.

Include at least one scenario where the improved design remains sufficient.

## 3. Per scenario

One ask per message. Template: [evolution-scenario.md](../templates/evolution-scenario.md).

1. Introduce the changed requirement with concrete numbers.
2. Ask whether the improved design still satisfies it.
3. Identify the new bottleneck or limitation (the learner first).
4. Ask the learner to propose an evolved design.
5. Compare viable alternatives, including keeping the current design and doing less.
6. Discuss the new trade-offs: guarantees, failure modes, operational cost, team cost.
7. Validate important claims by reasoning, a back-of-the-envelope calculation or a sandbox experiment.
8. Identify the threshold at which the evolution becomes justified ("주문 처리량이 초당 N건을 넘고 순서 보장이 요구되면").

## 4. Judgment the stage teaches

The learner distinguishes:

| Kind | Question |
|---|---|
| Technically possible | Can it be built? |
| Technically necessary | Does a stated requirement fail without it? |
| Economically justified | Does the benefit exceed build, run and team cost now? |
| Premature optimization | Is the requirement hypothetical or far away? |
| Overengineering | Does a simpler design satisfy the same invariants? |

More services, abstractions, infrastructure, patterns or distributed components are not more advanced by themselves. Retaining a simpler architecture is a valid, often mature, answer.

## 5. Migration reasoning

Every proposed architectural change states: backward compatibility, data migration, rollback strategy, incremental rollout, operational readiness, observability, failure recovery. A proposal without a migration path is incomplete.

## 6. Recording

`evolution/scenarios.md` (one row per scenario: assumption, decision, threshold, learner's reasoning quality) and `evolution/architecture-decisions.md` (ADR-style: context, options, decision, consequences, revisit trigger). The finding's learning status becomes `EVOLUTION_IN_PROGRESS`, then `GENERALIZATION_PENDING` when the scenarios are done.
