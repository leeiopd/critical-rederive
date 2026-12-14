# Example: an architectural weakness where the best improvement is small

Calibration example with a hypothetical system. Shows systemic grouping, prioritization that does not follow severity alone, and a coaching outcome that rejects a large redesign.

## Scan result (abridged)

Three modules (`order`, `payment`, `settlement`) deploy as one Spring Boot application with one MySQL schema.

| ID | Finding | Class | Severity | Confidence | Impact | Learning Value | Effort | Status |
|---|---|---|---|---|---|---|---|---|
| ARCH-001 | `settlement`이 `order` 테이블을 직접 갱신 (테이블 쓰기 주체 둘) | ARCHITECTURAL_WEAKNESS | MEDIUM | HIGH | 3 | 4 | S | VERIFIED |
| DB-002 | `orders.status` 전이를 두 모듈이 서로 다른 규칙으로 검사 | POTENTIAL_DEFECT | HIGH | MEDIUM | 4 | 3 | S | NEEDS_VERIFICATION |
| MAINT-003 | 주문 상태 enum 해석 로직이 3곳에 중복 | TECHNICAL_DEBT | LOW | HIGH | 2 | 2 | XS | DISCOVERED |
| ARCH-004 | 모듈 간 순환 의존 (`order` ↔ `payment`) | ARCHITECTURAL_WEAKNESS | LOW | HIGH | 2 | 3 | M | DISCOVERED |

Systemic theme: **THEME-1 "주문 상태의 소유자가 없음"**. ARCH-001, DB-002 and MAINT-003 share one cause: no module owns the order state transitions. ARCH-004 is related but has a separate cause (a shared DTO package) and stays local.

Coverage note: the scan read the write paths of the three modules and the schema. It did not read the batch jobs or the admin API, so it cannot say whether other writers exist.

## Prioritization

1. **DB-002 first, as a verification task.** High severity and data-integrity relevant, but MEDIUM confidence (rule 2). The next action is a cheap check: can both rules accept a transition the other rejects? Coaching does not start before this check.
2. **ARCH-001 as the coaching target.** It is the root of THEME-1 (rule 3) and has learning value 4. Fixing it removes the conditions for DB-002 and MAINT-003.
3. MAINT-003 folds into ARCH-001's improvement; ARCH-004 is ranked LOW/NORMAL with a separate, small fix (move the shared DTOs).

Severity alone would have ranked DB-002, then ARCH-001, then everything else equally. The theme changes the work: one ownership fix instead of three local patches.

## Coaching ARCH-001 (abridged)

Phase 5, learner's first proposal: "settlement를 별도 마이크로서비스로 분리하고 이벤트로 주문 상태를 바꾸게 하겠습니다."

Phase 6 asks, one per message: which invariant the split protects; what the current deployment and team size require (`BIZ?`: independent deployment is not a stated need); what new failure modes appear (network partition between services, eventual state, event ordering). The learner concludes the split adds distributed-consistency problems to solve an ownership problem that a module boundary can solve.

Revised design: `order` owns all transitions through one `OrderStateTransition` API with the transition table in one place; `settlement` calls it in-process; a DB-level guard (`UPDATE ... WHERE status = :expected`) makes concurrent transitions fail loudly; an ArchUnit-style test forbids other modules from writing `orders`.

Phase 7 options presented: keep as is with documentation (cheapest, does not prevent drift); module-owned transitions (chosen); separate service (when independent deployment or scaling is actually required). The learner's design matches the second option.

Outcome after `verify`: transition tests and the architecture test EXECUTED and PASSED → ARCH-001 `VERIFIED_IMPROVEMENT`. DB-002 rechecked: the duplicate rule is gone → `RESOLVED`. MAINT-003 `RESOLVED` by the same change. The scorecard's architecture dimension rises from 2 to 3 with the reason "evidence-backed: THEME-1 resolved". It does not go higher: batch jobs remain unreviewed.

Principle: assign each piece of state exactly one owner before choosing a deployment topology. Distribution is not a substitute for ownership.
