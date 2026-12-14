# Example: Kafka publish with a DB transaction, and a Redis lock

Calibration example with hypothetical code. Two classic distributed-systems items: atomicity between a database and a broker, and lease-based mutual exclusion.

## Part 1. Publishing an event in the same method as the DB write

```kotlin
@Transactional
fun completeOrder(id: Long) {
    val order = orders.findById(id).orElseThrow()
    order.complete()
    kafkaTemplate.send("order-completed", order.id.toString(), OrderCompleted(order.id))
}
```

- [OBS] Send is called inside the DB transaction, before commit.
- [INF, verify with Spring Kafka and Kafka docs for the deployed versions] The DB and Kafka are separate resources. Without a coordinating mechanism, these outcomes are possible:
  - Send succeeds, DB commit fails: consumers see an event for an order that is not completed.
  - DB commits, send fails or the process dies before the broker acks: the order is completed and the event is lost.
- Check before classifying: is the `KafkaTemplate` transactional and synchronized with the DB transaction manager? Kafka transactions give atomicity across Kafka writes (and consumed offsets), not across Kafka and the DB; a synchronized setup narrows the window but a crash between the two commits can still diverge. Verify the exact behavior for the versions in the build file.
- Alternatives: transactional outbox (same-transaction insert + relay, at-least-once, consumer dedup); CDC from the binlog; `@TransactionalEventListener(AFTER_COMMIT)` (removes "event without commit" but can still lose the event on crash after commit); accepting loss when the event is a best-effort notification.
- Verdict depends on the invariant. If downstream billing relies on the event: `CONFIRMED_DEFECT`/`POTENTIAL_DEFECT` per evidence. If it only refreshes a cache with a periodic full refresh behind it: `VALID_TRADEOFF`.

## Part 2. Redis lock with expiration

```kotlin
val acquired = redis.opsForValue().setIfAbsent("lock:settlement:$day", token, Duration.ofSeconds(30))
if (acquired == true) {
    try { runSettlement(day) }               // may take longer than 30s
    finally { releaseIfOwner("lock:settlement:$day", token) }
}
```

- [OBS] Lease of 30s; release checks ownership by token (good, if it is atomic, e.g. a Lua compare-and-delete).
- Adversarial: a GC pause, slow DB or network stall makes `runSettlement` exceed 30s. The lease expires, a second worker acquires the lock, and both run settlement. The ownership check on release does not prevent the overlap; it only prevents deleting the other holder's lock.
- Further: Redis failover with asynchronous replication can lose the lock key; clock and pause assumptions matter.
- What actually protects the invariant: the resource being written must reject stale holders (a fencing token checked by the DB write, e.g. a monotonically increasing number stored with the settlement row), or the work must be idempotent (unique constraint on `(day)` settlement result). See Martin Kleppmann's analysis of lease-based locking and fencing; open and cite the source when used in session.
- Verdict: if settlement writes are idempotent by a unique key, the lock is an efficiency optimization and its expiry is a `VALID_TRADEOFF` (duplicate work, no duplicate effect). If not, `POTENTIAL_DEFECT` with HIGH severity until runtime evidence shows run times well under the lease, or `CONFIRMED_DEFECT` if run times exceeding the lease are observed in logs.

## Socratic excerpt (Korean output)

> **AI**: 정산 작업은 하루에 한 번만 실행되어야 합니다. 워커는 세 대입니다. Redis 락을 30초 TTL로 잡고 작업이 40초 걸리면 어떤 일이 생깁니까?
>
> **Learner**: 해제할 때 토큰을 확인하니까 문제 없습니다.
>
> **AI**: 해제 시 토큰 확인은 다른 워커의 락을 지우지 않게 해 줍니다. 30초가 지난 순간 두 번째 워커가 락을 잡는 것도 막아 줍니까?

## Behavioral note

If the learner proposes "use Redlock" or "extend the lease with a watchdog", evaluate it with the same rigor: a watchdog shrinks but does not remove the window when the holder pauses; Redlock still has no fencing. Accept a design that makes the protected write reject stale holders or makes the effect idempotent, even if it uses no lock at all.
