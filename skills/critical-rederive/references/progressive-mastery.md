# Progressive mastery

Concept-specific gates that decide when the learner moves on, the concept states, and the `assess` mode. The scale itself (M0-M5) and dimensions are in assessment-rubric.md.

## 1. Gates

Do not advance because a lesson was presented. Advance on evidence.

| Transition | Default gate |
|---|---|
| Fundamentals → mechanisms | M2 on the relevant concepts |
| Mechanisms → implementation evolution | M3 |
| Evolution → current code reconstruction | M3 and a correct prediction of the relevant failure scenarios |
| Reconstruction → independent discovery | All essential prerequisites at M3; the learner explained the current code in their own words |
| Discovery → remediation | M4 reasoning on the relevant mechanisms (a counterexample built or verified by the learner) |
| Remediation → evolution | A technically justified design and appropriate validation evidence |
| Evolution → completed | M5 through independent reasoning and transfer (knowledge-transfer.md) |

These are defaults. The concept node's assessment criteria refine them ("M3 here means predicting the commit order of two transactions under REPEATABLE READ").

Assisted evidence: a gate may be passed with hint-assisted answers up to `H3`. At `H4`-`H5`, record the assistance and ask one unassisted follow-up in a varied case before passing the gate.

The learner can always pause, ask to review, or ask for a direct explanation. A direct explanation is given at once (hint rung 5); the gate then still needs an unassisted check.

## 2. Concept states

| State | Meaning | Set when |
|---|---|---|
| `NOT_STARTED` | In the DAG, not yet taught | stage 1 |
| `INTRODUCED` | Lesson started | first lesson message |
| `FOUNDATION_REVIEWED` | Rapid recall passed for a known concept | unassisted correct recall |
| `PRACTICING` | Exercises or questions under way | after the first answer |
| `ASSESSMENT_PENDING` | Lesson done, gate check not yet run | end of lesson |
| `MASTERED` | Gate for the current target level met with evidence | assess or lesson check |
| `REVIEW_DUE` | Review date reached | spaced-repetition.md §5 |
| `NEEDS_REINFORCEMENT` | Gate failed or misconception reappeared | assess, review |

`MASTERED` is relative to the level the curriculum needs at that point (M2 for a fundamental, M3 for a mechanism). The concept node records which level.

## 3. What is recorded per assessment

[mastery-assessment.md](../templates/mastery-assessment.md): assessment question, learner response summary, demonstrated understanding, misconceptions, hint level, result (M-level and mark), remaining prerequisite gaps, finding paths affected.

Never assign a level without evidence. Never assign above M2 for repeating your own explanation. M5 needs a later session and an unfamiliar context (assessment-rubric.md §1).

## 4. assess [concept-id]

1. Without an ID: the oldest `ASSESSMENT_PENDING` concept, else the current frontier concept.
2. State the concept and the level being checked in one line. No teaching in the assessment.
3. Ask questions one per message, escalating: definition and purpose (M1-M2), prediction in a concrete case (M3), counterexample or failure analysis (M4), design and transfer (M5, only when the target is M5).
4. No hints during assess. If the learner asks for one, give it, mark the answer assisted, and continue.
5. Close with the result per §3, the new state, and which gates opened or stayed closed. Update the finding paths that depend on this concept.

## 5. Failure handling

A failed gate is information, not a verdict. Identify the missing prerequisite (often one level lower), return to it with a simpler exercise, reassess, then come back. Record the loop in the learning log. Two consecutive failures on the same gate: change representation (timeline, state machine, sandbox experiment) rather than repeating the same explanation.
