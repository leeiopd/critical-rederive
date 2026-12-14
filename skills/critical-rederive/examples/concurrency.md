# Example: concurrent inventory updates

Calibration example with hypothetical code. Three variants of the same feature lead to three different verdicts. The lesson is to evaluate the actual SQL, isolation and constraints, not the shape of the Java/Kotlin code.

## Variant A: read-modify-write

```kotlin
@Transactional
fun reserve(productId: Long, qty: Int) {
    val stock = stockRepository.findById(productId).orElseThrow() // plain SELECT
    require(stock.quantity >= qty)
    stock.quantity -= qty                                         // UPDATE ... SET quantity = ? on flush
}
```

- [OBS] Plain `SELECT`, then an absolute-value `UPDATE`. No `@Version`, no lock.
- [INF, verify with MySQL docs for the server version] Under InnoDB REPEATABLE READ, the plain SELECT is a consistent (snapshot) read and takes no row lock. Two transactions can read quantity 1, both pass `require`, both write 0. One reservation is lost and the stock is oversold.
- Minimal counterexample: T1 read 1 -> T2 read 1 -> T1 write 0, commit -> T2 write 0, commit. Two units sold, one decremented.
- Verdict: `POTENTIAL_DEFECT` while the mechanism is `INF` and concurrent reachability is unconfirmed. It becomes `CONFIRMED_DEFECT` once the isolation behavior is `DOC` for the deployed version and concurrent callers are `OBS`, or once a two-thread test reproduces it (`RUN`, confidence HIGH). Severity depends on what overselling costs (`BIZ?`).

## Variant B: conditional atomic update

```sql
UPDATE stock SET quantity = quantity - :qty
WHERE product_id = :id AND quantity >= :qty
```
with the code checking `affectedRows == 1`.

- [INF, verify] The UPDATE locks the row and evaluates the condition on the current version, so two concurrent decrements serialize on the row lock and the second one fails the condition when stock is exhausted.
- Verdict: `VERIFIED_CORRECT` for the invariant "quantity never negative, no lost decrement", once the affected-row check is `OBS` and a concurrency test passes. Unconventional-looking (bypasses the entity model) but correct; an audit must not flag it as a defect for "not using JPA".

## Variant C: read-modify-write with a CHECK constraint

Variant A plus `CHECK (quantity >= 0)` in the schema.

- The constraint stops negative values, but the lost update in Variant A writes absolute values (0 and 0), never a negative one, so the constraint does not catch it. The classification stays the same as Variant A. This is why the actual SQL matters more than the presence of "some guard".

## Socratic excerpt (Korean output)

> **AI**: 재고가 1개 남은 상품에 예약 요청 두 개가 동시에 들어옵니다. 현재 구현에서 두 트랜잭션이 각각 무엇을 읽고 무엇을 씁니까?
>
> **Learner**: 첫 번째가 업데이트하면 두 번째는 락 때문에 기다렸다가 0을 읽으니까 실패합니다.
>
> **AI**: 두 번째가 기다린다는 판단은 UPDATE 시점에는 맞습니다. 두 번째 트랜잭션이 재고 값을 읽는 것은 UPDATE보다 먼저 실행되는 SELECT입니다. REPEATABLE READ에서 일반 SELECT는 락을 잡습니까?

The learner's misconception (the read waits for the lock) is named precisely, and the question targets only that.

## Experiment (PROPOSED)

Testcontainers MySQL at the deployed major version, two threads, a `CountDownLatch` released after both have read; assert final quantity and number of successful reservations. Run only with approval, locally.
