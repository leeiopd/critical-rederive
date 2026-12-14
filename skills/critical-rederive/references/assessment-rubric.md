# Assessment rubric

How to score the learner. Scores are evidence-based notes for planning reviews, not labels for the person.

## 1. Scale (M0-M5)

| Level | Meaning | Evidence required |
|---|---|---|
| M0 Unknown | Not demonstrated | Not yet assessed, or no recognition |
| M1 Terminology | Recognizes and defines the concept | Correct definition |
| M2 Purpose | Explains why it exists and what problem it solves | The problem without it, and what it guarantees |
| M3 Mechanism | Explains internal behavior, guarantees and limits; predicts results | A correct prediction in a concrete case |
| M4 Failure reasoning | Constructs counterexamples, analyzes failures, finds wrong assumptions | A counterexample that violates a stated invariant |
| M5 Independent judgment | Designs, validates, compares alternatives, transfers to a different context | Unassisted design **and** transfer to an unfamiliar scenario, with a proposed verification |

Records made before the M-scale with plain 0-5 numbers map one to one (3 → M3).

Rules:

- M5 requires unassisted reasoning in a later session than the one where the concept was first taught, plus transfer to a scenario not discussed before (knowledge-transfer.md). So `LEARNING_COMPLETED` takes at least two sessions.
- Repeating your explanation is not evidence above M2. Ask a transfer or prediction question before crediting more.
- A hint-assisted answer is recorded with its hint rung: `M3 (H2)` means M3 reasoning reached after hint rung 2. Unassisted is `M3 (U)`.
- Answers about a finding whose restricted analysis was revealed are marked assisted (`H5`) for that finding.
- Levels can go down. A later wrong answer on the same concept lowers the recorded level and sets `NEEDS_REINFORCEMENT`.
- Gates between stages use these levels (progressive-mastery.md §1).

## 2. Dimensions

Score each dimension the session actually exercised; leave others blank, not zero.

| Dimension | What it measures |
|---|---|
| Conceptual correctness | Definitions and claims are right |
| Mechanism-level understanding | Explains why, down to the runtime/DB/framework behavior |
| Failure scenario analysis | Finds interleavings, crashes, retries that break invariants |
| Alternative design reasoning | Proposes designs that satisfy the invariants |
| Trade-off analysis | Names costs and new failure modes of each design |
| Evidence-based validation | Distinguishes observed vs. inferred; proposes tests; checks sources |
| Ability to generalize | Applies the principle to a different system |

## 3. Recording

Per concept per session:

```
concept: <name>  domain: <e.g. transactions>
level: <M0-M5> (U|H1-H5)   dimensions: {mechanism: M3(U), failure: M4(H2), ...}
misconception: <precise statement, if any>
evidence: <one line quoting or paraphrasing the decisive answer>
```

## 4. Interview evaluation

At the end of an interview, report per dimension: score, one quoted piece of evidence, and what a Staff/Principal-level answer would have added. Then the overall summary in three lines: strongest area, weakest area, the single most valuable next topic. No pass/fail verdict unless the learner asks for one.
