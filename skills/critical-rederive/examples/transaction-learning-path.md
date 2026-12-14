# Example: transaction learning path

Calibration, not an answer key. Synthetic repository `shop-api` (Spring Boot 3, Kotlin, PostgreSQL). Shows how a curriculum reaches a transaction finding without revealing it early.

## Stage 0 (private)
- TX-003 (restricted): `OrderService.cancel` calls `refundService.refund()` (also `@Transactional`, default `REQUIRED`) inside `try/catch`; a refund exception marks the shared transaction rollback-only, the catch swallows it, and the outer commit throws `UnexpectedRollbackException` after the user saw a success log. CONFIRMED_DEFECT, MEDIUM, HIGH.
- Public row: `TX-003 | 주문 취소 트랜잭션 처리 약점 | TX | 주문 취소 흐름 | MEDIUM | HIGH | 트랜잭션, Spring 트랜잭션 전파 | 전파와 롤백 규칙으로 결과 예측 | PREREQUISITES_PENDING`

Leak check: the title says neither "rollback-only" nor "swallowed exception"; the prerequisite says "트랜잭션 전파", not "REQUIRES_NEW".

## Stage 1 (DAG excerpt)
```
C-DB-01 영속성과 트랜잭션 → C-DB-02 원자성·커밋·롤백
C-DB-02 → C-APP-01 JDBC Connection과 트랜잭션 매니저 → C-APP-02 스레드 바인딩 자원
C-APP-02 → C-APP-03 프록시 기반 트랜잭션(AOP) → C-APP-04 전파 → C-APP-05 롤백 규칙
```
C-DB-02 is shared with TX-001 and CONC-002, so it comes first even though TX-003 is not the most severe finding.

## Stage 2 (experienced learner, rapid recall)
Lesson for C-DB-02: two sentences of context, then "한 트랜잭션에서 INSERT 두 개 중 두 번째가 제약 위반으로 실패하면, 커밋을 시도할 때 첫 번째 INSERT는 어떻게 됩니까?" Correct and unassisted → `FOUNDATION_REVIEWED`, next concept. Not skipped because the learner said "알아요".

## Stage 3 (mechanism)
C-APP-05 prediction: "내부 메서드가 RuntimeException을 던지고 바깥이 잡아서 삼키면, 바깥 메서드가 끝날 때 무슨 일이 생깁니까?" Learner predicts "커밋됨" → misconception named (rollback-only 표시는 예외를 잡아도 남는다), explained after the prediction, re-checked with a varied case. Recorded `M3 (H3)`.

## Stage 4 (evolution, synthetic domain: 도서 반납 + 연체료 정산)
Model 1 one method one transaction → Model 2 정산을 다른 서비스 메서드로 분리 → Model 3 정산 실패를 반납과 분리하고 싶다 → learner derives that the inner work needs its own transaction boundary, and what that costs (커넥션 두 개, 부분 커밋).

## Stage 5-6
Learner traces `cancel` → `refund` and labels claims (OBS: 두 메서드 모두 기본 전파; INF: 취소는 환불 실패와 무관하게 성공해야 한다는 의도 → BIZ?). Discovery question: "환불이 실패하면 취소 요청의 최종 결과는?" Learner builds the counterexample alone → `INDEPENDENTLY_DISCOVERED`.

## Stage 7-9
Remediation compares: separate transaction for refund, refund after commit with retry record, or failing the cancel. Sandbox: synthetic return/settlement model with an H2 in-memory DB only if already available locally, otherwise a fake transaction manager. Evolution: 환불 외부 PG 연동 추가 (가상 시나리오). Transfer: 쿠폰 사용 취소 in a batch job.
