# Example: verifying a concurrency fix that introduces a regression

Calibration example with hypothetical code. Shows `evaluate` and `verify` rejecting a change that looks like a fix, and a learner's correct alternative being accepted.

## Finding

| Field | Value |
|---|---|
| ID | CONC-001 |
| Title | 재고 차감 read-modify-write에서 lost update |
| Classification | CONFIRMED_DEFECT (two-thread test reproduced it: RUN) |
| Severity / Confidence | HIGH / HIGH |
| Status | VALIDATION_PENDING |
| Verification criteria | (1) 동시 N요청에서 성공 수량 합 = 차감 수량 (2) 재고는 음수가 되지 않음 (3) 재고 부족 요청은 명확한 실패로 응답 |

Original: plain `findById`, `require(stock.quantity >= qty)`, `stock.quantity -= qty` (concurrency.md Variant A).

## Change 1 (learner's first implementation)

```kotlin
@Transactional
fun reserve(productId: Long, qty: Int) {
    val stock = stockRepository.findById(productId).orElseThrow()
    require(stock.quantity >= qty)
    synchronized(this) { stock.quantity -= qty }
}
```

`evaluate CONC-001` result:
- [OBS] The lock covers only the in-memory decrement; the read and the commit are outside it.
- [INF] The JVM monitor is per process; with two replicas it excludes nothing across instances.
- [INF] Even in one process, two transactions read the same snapshot before entering the block, so the lost update remains.
- Outcome: `NO_SIGNIFICANT_CHANGE` for the invariant. The extra serialization adds contention and protects nothing.

Socratic follow-up (one ask):
> `synchronized` 블록에 들어가기 전에 두 스레드가 각각 읽은 재고 값은 무엇입니까?

## Change 2

```kotlin
@Lock(LockModeType.PESSIMISTIC_WRITE)
fun findByProductId(id: Long): Stock?
```
used in `reserve`, plus a new `reserveBundle(items)` that locks products in request order.

`verify CONC-001` result:
- Original counterexample: two concurrent reservations on one product now serialize on the row lock (`SELECT ... FOR UPDATE`) [DOC to be checked for the deployed version; test EXECUTED and PASSED with output].
- New failure scenario from step 4: `reserveBundle([A, B])` and `reserveBundle([B, A])` concurrently acquire locks in opposite order → deadlock. One transaction is rolled back by InnoDB deadlock detection [INF, verify], and the caller has no retry, so a valid order fails.
- Outcome: `PARTIAL_IMPROVEMENT`. CONC-001's single-product trigger is closed. A new finding **CONC-003** "번들 예약 락 순서 불일치로 deadlock" is raised (MEDIUM / MEDIUM, `POTENTIAL_DEFECT` until a test reproduces it). CONC-001 is not `RESOLVED`; status stays `VALIDATION_PENDING`, with criterion (1) met for single items only.

## Learner's alternative

The learner proposes dropping entity locks and using a conditional atomic update per item (`UPDATE ... SET quantity = quantity - ? WHERE product_id = ? AND quantity >= ?`), ordered by product ID, with affected-row checks and rollback of the whole bundle on any zero.

Evaluation: it satisfies criteria (1)-(3) under the same assumptions, holds row locks only for the statement duration, and the sorted order removes the deadlock path from CONC-003. It differs from the reference (pessimistic lock + sorted order) and is accepted. The trade-off is that the business rule now lives partly in SQL, so a test must pin it.

Final `verify`: concurrency tests for single and bundle reservations EXECUTED and PASSED with output → CONC-001 `VERIFIED_IMPROVEMENT` → `RESOLVED`. CONC-003 is verified the same way and is also `RESOLVED`.

Principle: a lock helps only if it covers the whole read-decide-write span on every path that writes the row, and if every path acquires locks in one order.
