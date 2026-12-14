# Example: distributed consistency learning path

Calibration. Mirrors the reference curriculum in the extension spec. Synthetic `shop-api`: order placed, then `OrderPlaced` published to a broker.

## Stage 0 (private)
- TX-001 (restricted): event published inside the DB transaction via a direct broker call; publish succeeds then commit fails → phantom event; commit succeeds then process dies before publish → lost event. CONFIRMED_DEFECT, HIGH, MEDIUM: the whole path is `OBS` and only the crash frequency is unknown, so it stays confirmed with lower confidence (evidence-validation.md §3).
- Public: `TX-001 | 주문 처리 정합성 약점 | TX | 주문 생성 흐름 | HIGH | MEDIUM | 트랜잭션, 부분 실패, 메시지 전달 보장 | 커밋과 외부 통지의 정합성 판단 | PREREQUISITES_PENDING`

## Stage 1 levels
1. Database foundations: persistence, transaction, atomicity, commit, rollback, ACID.
2. Application transaction mechanisms: JDBC connection, transaction manager, thread-bound resources, proxy-based transactions, propagation, rollback semantics.
3. Network and distribution: process boundary, remote call, request/response, timeout, partial failure, retry, ambiguous outcome.
4. Messaging: producer, broker, consumer, acknowledgment, delivery guarantees, duplicates, ordering.
5. Evolution (neutral names): 단일 로컬 트랜잭션 → 외부 통신이 낀 로컬 트랜잭션 → 실패를 인지하는 통신 → 장애 후에도 남는 통지 의무 (`C-ARCH-01 커밋과 외부 통지의 조정 요구`).

The name "Transactional Outbox" does not appear in the curriculum, lessons or sandbox file names before stage 7.

## Stage 4 (synthetic: 도서 대출 + 알림)
See implementation-evolution.md §4. The learner derives "통지 의무를 같은 트랜잭션에 기록한다" in Model 4; then you name it.

## Stage 5-7
Reconstruction: learner traces `placeOrder` → publish call position relative to commit. Discovery: they construct both windows (phantom, lost). Remediation candidates depend on actual requirements: outbox + polling publisher, idempotent consumer, reconciliation job, or accepting loss for non-critical notifications. Each with guarantees, non-guarantees, operational cost. Sandbox: in-memory "DB" and "broker" with injectable crash points.

## Stage 8 (가상 시나리오)
- 주문 이벤트 처리량 50배 → polling cost; is CDC (e.g. Debezium) justified, or is a tuned poller enough?
- 고객별 순서 보장 요구 → partition key choice, ordering vs parallelism.
- RPO 강화 → replay and recovery, monitoring of relay lag.
At least one scenario where the polling design stays sufficient.

## Stage 9
Transfer: 결제 승인 후 정산 시스템 통지 (different entities, failure at a payment gateway). The learner must adapt, not copy: the PG call is itself ambiguous on timeout, which the order-event case did not have.
