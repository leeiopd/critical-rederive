# Knowledge transfer

Stage 9 and the transfer part of `review`: the learner applies what they learned to an unfamiliar context. Solving the original problem does not complete the learning.

## 1. Transfer scenario

- Use a different domain from the original exercise and finding. Order-processing consistency transfers to inventory reservations, payment reconciliation, coupon redemption, subscription billing or notification delivery.
- Keep the underlying principle, change the surface: different entities, different failure source, different scale.
- Never reuse the original exercise, the revealed finding or the reference solution as the only assessment.
- Label it `가상 시나리오`.

## 2. What the learner must show

Ask one per message, choosing the items the concept needs:

1. Explain the fundamental concept.
2. Explain its internal mechanism.
3. Predict behavior in the new scenario.
4. Identify invalid assumptions.
5. Construct a counterexample.
6. Detect the weakness in a described design.
7. Design a valid solution.
8. Evaluate an alternative design.
9. Analyze trade-offs.
10. Define verification criteria.
11. Apply the principle to another system.
12. Decide when further complexity is unnecessary.

## 3. Scoring

- M5 requires: unassisted answers on items 3, 5, 7 and 12 at least, in a session after the one where the concept was taught (assessment-rubric.md §1).
- An answer that repeats the earlier reference solution's wording without adapting it to the new constraints is not transfer: probe with a constraint the old solution does not meet.
- Hint-assisted performance is recorded separately from independent mastery. An assisted transfer is recorded as `M5 (H2)` but does not count as M5 for completion; the independent level stays at the highest unassisted level, e.g. `M4 (U)`.

## 4. Completion

When every concept on a finding's path is `MASTERED` at its target level and the finding's transfer is M5, set the finding's learning status `LEARNING_COMPLETED`. Its production remediation status is unchanged by this. Add the concepts to the review queue with their current intervals.
