# Prioritization

How scan, backlog and next order improvement opportunities. Dimensions stay separate; the order comes from explicit reasoning, not from a computed score.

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

Learning value is relative to this learner: a concept already at mastery 4-5 in `global/mastery.md` has lower learning value for them.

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

Each backlog row or `next` recommendation carries one or two sentences:

> CONC-002를 먼저 권합니다. 재고 차감의 lost update로 확인된 데이터 정합성 결함이라 규칙 1에 해당합니다. 같은 원인을 가진 DB-004의 개선 방향도 함께 정해지므로 규칙 3에도 해당합니다.

`next` gives one recommendation and one alternative with the trade-off between them ("더 기초적인 개념을 먼저 다지려면 TX-001").
