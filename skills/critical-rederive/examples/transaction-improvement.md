# Example: coaching an improvement for an event sent inside a transaction

Calibration example with hypothetical code. Shows a full `coach` arc from a conditional risk, including a learner who first over-engineers and then picks a simpler design that meets the invariant.

## Finding (abridged record)

| Field | Value |
|---|---|
| ID | TX-002 |
| Title | 주문 완료 이벤트를 커밋 전에 발행 |
| Classification | POTENTIAL_DEFECT |
| Severity / Confidence | HIGH / MEDIUM |
| Technical impact / Learning value / Effort | 4 / 4 / M |
| Status | VERIFIED |
| Invariant | 커밋된 주문 완료는 정산 consumer에 최소 한 번 전달된다 (BIZ? 정산이 이 이벤트에만 의존하는지 확인 필요) |
| Trigger | 커밋 실패 시 이벤트만 남음 / 커밋 후 broker ack 전 프로세스 종료 시 이벤트 유실 |
| Verification criteria | (1) 커밋 실패 시 이벤트가 발행되지 않는다 (2) 커밋 후 프로세스 종료를 주입해도 재기동 뒤 이벤트가 발행된다 (3) consumer가 중복 이벤트에 멱등이다 |

Code: `@Transactional fun completeOrder()` updates the order and calls `kafkaTemplate.send(...)` before the method returns (distributed-system.md Part 1).

## Coaching arc (Korean output, one ask per message)

**Phase 1.** Facts shown: send happens before commit [OBS]; Kafka and MySQL are separate resources [INF, verify against docs for deployed versions]; settlement consumes the event [OBS consumer exists; whether it is the only input is BIZ?].

**Phase 2-4.** The learner states the assumption ("send and commit both succeed or both fail") and builds both counterexamples as timelines. Phase 4 is done when the learner shows, step by step, the crash after commit and before the ack.

**Phase 5, first proposal.** "Saga orchestrator와 이벤트 소싱으로 바꾸겠습니다."

**Phase 6 response.**
> 이 제안이 지키는 불변식은 "커밋된 완료는 최소 한 번 전달된다" 하나입니다. 이 불변식만 지키려면 이벤트 저장소와 orchestrator가 꼭 필요합니까?

The learner compares and switches to a transactional outbox: insert an outbox row in the same transaction, relay publishes and marks it sent. Further attack, one weakness per message:
- The relay crashes after publish and before marking the row → duplicate publish. The learner adds consumer dedup by event ID. This is satisfied by criterion (3).
- Relay with two replicas: both pick the same row. The learner proposes `SELECT ... FOR UPDATE SKIP LOCKED` and asks you to verify it for the deployed MySQL version. That claim stays `UNVERIFIED` until checked.
- Outbox table growth → retention job.

**Phase 7.** Reference solutions:

| Option | Guarantees | Does not guarantee | When not to use |
|---|---|---|---|
| Keep current + reconciliation job comparing orders and settlement daily | Eventual repair | Timeliness; needs a reliable diff | When settlement latency matters |
| `@TransactionalEventListener(AFTER_COMMIT)` + send | No event without commit | Delivery after a crash post-commit | When loss is unacceptable |
| Transactional outbox + relay + idempotent consumer | At-least-once after commit | Ordering across aggregates without a key; exactly-once | When a CDC pipeline already exists |
| CDC from binlog | At-least-once, no relay code | Operational simplicity (connector ops) | Small team without CDC infra |

The learner's outbox design is equivalent to the reference option 3. Their dedup design is better than the first sketch because it keys on event ID, not on order ID, which would also drop legitimate re-completions if the business allows them (`BIZ?`).

**Phase 8.** Plan: (1) outbox table migration (expand only); (2) write outbox row in `completeOrder`, keep the direct send behind a flag for one release; (3) relay; (4) consumer dedup table; (5) remove the direct send. The learner implements steps 2 and 4; hints given as test skeletons.

**Phase 9.** Tests: commit failure → no outbox row (PROPOSED); kill relay between publish and mark → duplicate delivered, consumer applies once (PROPOSED); two relays → no double publish (PROPOSED, depends on the SKIP LOCKED verification). Untested assumption: broker retention exceeds the relay's maximum outage. Status → `VALIDATION_PENDING`.

**Phase 10.** Principle: when two resources cannot commit atomically, make one of them the source of truth and derive the other with at-least-once delivery plus idempotent consumption. Mastery: transactional outbox 4 (H1), failure analysis 4 (U).

Later `verify TX-002`: tests executed and passed with output, criteria (1)-(3) met → `VERIFIED_IMPROVEMENT`, status `RESOLVED`.
