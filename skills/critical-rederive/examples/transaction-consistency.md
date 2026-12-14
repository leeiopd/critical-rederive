# Example: external payment call inside a DB transaction

Calibration example. The code is hypothetical and generic. It shows how the same shape can end in different verdicts depending on evidence; it is not an answer key.

## Code under study (hypothetical)

```kotlin
@Service
class OrderPaymentService(
    private val orders: OrderRepository,
    private val pg: PaymentGatewayClient,
) {
    @Transactional
    fun pay(orderId: Long, idempotencyKey: String) {
        val order = orders.findById(orderId).orElseThrow()
        check(order.status == OrderStatus.CREATED)
        val approval = pg.approve(order.amount, idempotencyKey) // HTTP, timeout 3s
        order.markPaid(approval.transactionId)
    } // commit here
}
```

## Validation walk-through

1. **Behavior** [OBS]: the PG approval happens inside the transaction; the order row is updated after approval; commit follows.
2. **Invariants**: (a) a paid order corresponds to exactly one PG approval; (b) a PG approval is never left without a matching paid order (`BIZ?`: confirm with the learner whether orphan approvals are auto-cancelled by the PG or by ops).
3. **Adversarial**:
   - PG approves, then commit fails (DB failover, constraint violation, process killed): approval exists, order still `CREATED`. Breaks (b).
   - Client times out and retries while the first call is still in flight: two `pay` calls. Whether this double-charges depends on whether `idempotencyKey` is honored by the PG and generated once per order attempt.
   - The `check(status == CREATED)` read is a consistent read; two concurrent calls can both pass it. Breaks (a) unless the PG dedups or the row is locked.
   - The DB connection is held for up to the PG timeout; under PG slowness the pool can exhaust and unrelated requests fail.
4. **Verification** (step 5): PG idempotency behavior comes from the PG contract (`UNVERIFIED` until the learner provides it). Spring commit timing and pool behavior are checked against the Spring reference and HikariCP docs for the deployed versions.

## Possible verdicts

| Evidence found | Verdict |
|---|---|
| PG honors the idempotency key; a reconciliation job cancels approvals without a paid order; traffic low; timeout small vs. pool | `VALID_TRADEOFF`, LOW: simple flow, divergence bounded and repaired |
| No idempotency at PG, no reconciliation, client retries enabled | `CONFIRMED_DEFECT`, CRITICAL, confidence depends on whether the retry config is `OBS` |
| Idempotency unknown, reconciliation unknown | `POTENTIAL_DEFECT`, HIGH severity, LOW confidence; missing evidence listed |

The point: "external call inside a transaction" is not automatically wrong. It moves the consistency question to the PG contract and to recovery.

## Socratic excerpt (Korean output)

> **AI**: 주문 결제를 처리해야 합니다. 우리 DB의 주문 상태와 외부 PG의 승인이 있습니다. 두 시스템에 걸친 이 작업을 어떻게 설계하겠습니까?
>
> **Learner**: 하나의 트랜잭션으로 묶어서 PG 실패하면 롤백하면 됩니다.
>
> **AI**: PG 실패 시 롤백은 맞습니다. PG가 승인한 직후 DB 커밋이 실패하면 어떤 상태가 남습니까?
>
> **Learner**: 아, PG에는 승인이 남고 주문은 CREATED네요.
>
> **AI**: 맞습니다. 그 상태를 막거나 복구하려면 무엇이 필요합니까?

Note: each message holds one question. The AI does not say "outbox" or "saga"; the learner should reach "the PG side is not rolled back, so I need dedup plus reconciliation" first. If the learner proposes a Saga, the next question asks which invariant the compensation protects and what happens if the cancel call itself fails.

## Finding record (abridged)

| Field | Value |
|---|---|
| ID | TX-001 |
| Classification | POTENTIAL_DEFECT |
| Severity / Confidence | HIGH / LOW |
| Invariant | PG 승인과 결제 완료 주문은 1:1 (BIZ? 확인 필요) |
| Trigger | PG 승인 후 커밋 실패, 또는 PG가 idempotency key를 무시하는 상태에서 재시도 |
| Missing evidence | PG idempotency 계약, 대사(reconciliation) 작업 존재 여부, 클라이언트 재시도 설정 |
| Verification | PROPOSED: PG fake가 승인 후 DB 예외를 던지는 통합 테스트 |
