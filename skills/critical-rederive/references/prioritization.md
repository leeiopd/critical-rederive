# Prioritization

How scan and backlog order findings, and what operational urgency means. Dimensions stay separate; the order comes from explicit reasoning, not from a computed score.

This order is operational. The learning order is a different dimension: `next` and the curriculum sequence follow prerequisite-graph.md §3 and curriculum-engine.md §6, and never rank by severity alone. Only the safety floor (rule 1 below) interrupts the learning order, as a disclosure, not as a lesson.

## 1. Dimensions

**Severity** and **confidence** come from evidence-validation.md §3 (impact if triggered, certainty of the finding).

**Technical impact** is the demonstrated or expected effect on the system, given what is known about reachability and load:

| Level | Meaning |
|---|---|
| 0 | No demonstrated impact |
| 1 | Minor localized impact |
| 2 | Maintainability or operational impact |
| 3 | Significant performance or reliability impact |
| 4 | Major business or data integrity impact |
| 5 | Critical system or security impact |

Severity asks "how bad if it happens"; technical impact asks "how much does it matter in this system as observed". A CRITICAL-severity finding with an unreachable trigger can have technical impact 1.

**Business impact** is described in words (who is affected, money, customer trust, operations load), tagged `BIZ?` when unconfirmed. Do not convert it into a number.

**Learning value**:

| Level | Meaning |
|---|---|
| 1 | Local implementation detail |
| 2 | Useful language or framework knowledge |
| 3 | Reusable engineering principle |
| 4 | Cross-system architectural knowledge |
| 5 | Foundational senior/staff-level engineering competency |

Learning value is relative to this learner: a concept already at M4-M5 in `global/mastery.md` has lower learning value for them.

**Estimated effort**: `XS` localized change, `S` component-level, `M` multiple components or meaningful testing, `L` significant architectural or migration work, `XL` cross-system or organizational change, `UNKNOWN` insufficient evidence.

**Urgency**: `IMMEDIATE`, `HIGH`, `NORMAL`, `LOW`, `DEFERRED`.

## 2. Ordering rules

Apply in order. Write the rule that decided each position in the rationale.

1. **Safety floor.** `CONFIRMED_DEFECT` in security, tenant isolation, money or data integrity with severity CRITICAL/HIGH goes first with urgency `IMMEDIATE` or `HIGH`, whatever its learning value or effort.
2. **Confidence gate.** A high-impact finding with LOW confidence is ranked by the value of verifying it: the next action is a cheap verification, not a fix.
3. **Dependencies.** A finding that blocks or changes others (a shared root cause, a missing constraint several findings rely on) comes before them.
4. **Foundational value.** Among the remaining, prefer higher technical impact combined with learning value 3-5, so the learner builds judgment that transfers.
5. **Readiness.** Prefer findings whose prerequisites the learner has, whose effort fits the time available, and whose verification is feasible locally.
6. **Ties**: smaller effort first, so improvements land and can be verified.

Do not multiply or add ordinal levels and present the result as a score. Do not rank by severity alone.

## 3. Rationale format

Each backlog row carries one or two sentences. In learner-facing output the rationale follows controlled-disclosure.md §3: it names the rule and the dependency, not the mechanism.

> CONC-002가 첫 번째입니다. 데이터 정합성 영역의 확인된 결함이라 규칙 1에 해당합니다. DB-004와 선행 개념을 공유하므로 규칙 3에도 해당합니다.

The full rationale with the mechanism goes into the restricted record.
