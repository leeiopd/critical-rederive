# Example: concurrency learning path

Calibration. Synthetic `shop-api`, stock decrement.

## Stage 0 (private)
- CONC-002 (restricted): read stock with JPA `findById`, check `stock >= qty`, `stock -= qty`, save; no `@Version`, no lock, no conditional update; two concurrent orders both pass the check → oversell. CONFIRMED_DEFECT, HIGH, HIGH (data integrity, money).
- Rule 9 applies: disclosed at once in the first session's top block: "재고 갱신에서 동시 주문 시 재고보다 많이 판매될 수 있는 확인된 결함이 있습니다. 위치: 재고 모듈. 긴급도 HIGH. 임시 완화: 해당 상품 동시 주문 제한 또는 운영 모니터링." This releases the risk, not the lesson: the curriculum still teaches the mechanism in order, and the finding's learning status is `EXPLANATION_REVEALED` (severe-defect) for the disclosed part only.

## Stage 1
```
C-CONC-01 공유 상태와 경쟁 조건 → C-DB-03 격리 수준과 읽기 시점 → C-DB-04 갱신 이상(read-modify-write)
C-DB-04 → C-DB-05 비관적 잠금 / C-DB-06 낙관적 동시성 / C-DB-07 조건부 갱신   (branching, all three valid)
```

## Stage 2-3
C-CONC-01 minimal example: two threads incrementing an in-memory counter (sandbox prediction exercise). C-DB-03 prediction under PostgreSQL READ COMMITTED (pinned to the deployed version, DOC link to the PostgreSQL docs for that version).

## Stage 4 (synthetic: 공연 좌석 잔여 수)
Model 1 read-check-write → constraint "두 요청 동시" → learner predicts the final count → timeline shows oversell → learner derives one of: lock the row, version check, or `UPDATE ... WHERE remaining >= n`. Each branch is accepted if it holds the invariant; trade-offs compared (lock wait, retry, single-statement limits).

## Stage 5-6
Reconstruction of the real stock code. Because of the rule-9 disclosure, stage 6 becomes: "공개된 위험이 이 코드의 어느 실행 순서에서 생기는지 증명해 보세요". The learner's counterexample is recorded as verification of understanding, not as independent discovery.

## Stage 7-9
Sandbox: in-memory repository with a deliberate interleaving harness (no DB needed). Evolution: 플래시 세일, 초당 주문 수십 배 (가상 시나리오) → hot row contention; learner judges whether a reservation queue is necessary or premature. Transfer: 쿠폰 발급 수량 제한.
