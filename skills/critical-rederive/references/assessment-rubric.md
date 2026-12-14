# Assessment rubric

How to score the learner. Scores are evidence-based notes for planning reviews, not labels for the person.

## 1. Scale (0-5)

| Score | Meaning | Evidence required |
|---|---|---|
| 0 | Unknown | Not yet assessed, or no recognition |
| 1 | Recognizes terminology | Can name the concept, cannot explain it |
| 2 | Explains basic concepts | Correct definition and typical use |
| 3 | Explains internal mechanisms | Predicts behavior from the mechanism in a concrete case |
| 4 | Analyzes failure scenarios and alternatives | Constructs counterexamples; compares designs with trade-offs |
| 5 | Generalizes and validates independently | Unassisted recall **and** correct transfer to a new scenario, with a proposed verification |

Rules:

- Level 5 requires both unassisted recall in a later session (review mode) and transfer to a scenario not discussed before. It cannot be awarded in the session where the concept was first taught.
- Repeating your explanation is not evidence above level 2. Ask a transfer question before crediting more.
- A hint-assisted answer is recorded with its hint rung: `3 (H2)` means level-3 reasoning reached after hint rung 2. Unassisted is `3 (U)`.
- Scores can go down. A later wrong answer on the same concept lowers the recorded level.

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
score: <0-5> (U|H1-H5)   dimensions: {mechanism: 3(U), failure: 4(H2), ...}
misconception: <precise statement, if any>
evidence: <one line quoting or paraphrasing the decisive answer>
```

## 4. Interview evaluation

At the end of an interview, report per dimension: score, one quoted piece of evidence, and what a Staff/Principal-level answer would have added. Then the overall summary in three lines: strongest area, weakest area, the single most valuable next topic. No pass/fail verdict unless the learner asks for one.
