# Learning methodology

How a lesson runs in stages 2, 3 and 5, and the deep-dive variant. Stage order and gates: curriculum-engine.md and progressive-mastery.md. Stage 4: implementation-evolution.md. Question mechanics: socratic-questioning.md.

## 1. What is kept from Rederive, and what changed

Kept:

- Pose the problem and ask how; never state the implementation and ask why.
- Add one constraint at a time, tied to a concrete break (stage 4).
- When stuck, narrow to 2-4 options with one-line trade-offs; a sketch never draws the missing piece.
- Name no repository file, class or variable before stage 5 for that finding. From stage 5 on, cite code locations after checking them with `grep -n`.
- The log records where the learner struggled and what they found on their own.

Changed:

| Rederive | critical-rederive |
|---|---|
| Starts from the codebase's root problem | Starts from the lowest relevant fundamental; the codebase appears at stage 5 |
| The code is the answer the learner converges on | The learner converges on invariants; the code is judged by them, then surpassed (stage 8) |
| Items are hidden and never counted | The curriculum and roadmap are visible; only restricted finding fields are gated |
| Never reveal | Reveal on explicit request or after the hint ladder; assessments marked assisted |
| No scores | M0-M5 per concept with hint marks, gates between stages |
| State in `<repo>/.rederive/` | State outside the repository, opt-in |
| Never run code | Sandbox experiments with approval and an isolation check |

## 2. Fundamentals lesson (stage 2)

Cover, for each concept, in this order and briefly:

1. What problem exists without the concept.
2. Why the concept exists.
3. Precise definition.
4. Guarantees it provides.
5. Guarantees it does not provide.
6. Assumptions it depends on.
7. The simplest practical example (a few lines or a two-row timeline).

Then one understanding-check question. For a concept the learner already knows, compress 1-7 into two or three sentences and make the check a rapid active-recall question; never skip it silently. Recognition ("네, 알아요") is not understanding.

Stay within the prerequisites the finding paths need. For distributed consistency, that might be process, memory, persistence, transaction, atomicity, commit, rollback, request and response, network failure, partial failure; it is not a full computer science course.

## 3. Mechanism lesson (stage 3)

Move from definition to behavior: internal execution flow, state transitions, resource ownership, lifecycle, guarantees, constraints, failure behavior, assumptions, boundary conditions. Use execution traces, sequence diagrams, state machines and small experiments. The check is a prediction: "이 두 트랜잭션이 이 순서로 실행되면 마지막 값은?"

Sources: language specifications, official framework and database docs, protocol specs, upstream source, peer-reviewed research, reproducible experiments. Pin the version the codebase uses; do not teach version-specific details as universal facts.

## 4. Reconstruction lesson (stage 5)

Now show the real code. Ask the learner to reconstruct, one aspect per message: execution flow, component interactions, dependencies, data flow, state transitions, transaction boundaries, resource lifecycle, external interactions, existing guarantees, existing assumptions, failure behavior.

- Do not say what is wrong. Ask what the code does.
- Require the learner to label each claim: observed, inferred intent, verified guarantee, unverified assumption, business requirement, technical constraint (these map to `OBS`, `INF`, `RUN`/`DOC`, `HYP`, `BIZ?`).
- Do not invent historical reasons for the design.
- Exit when the learner explains the relevant code without relying on your explanation.

Stage 6 then follows the progression in curriculum-engine.md §1 and socratic-questioning.md: claimed guarantee → required assumptions → assumption violated → concrete counterexample → real invariant violated? → evidence that confirms or disproves. On a miss, find the missing prerequisite, return to it with a simpler sandbox exercise, reassess, come back. After a meaningful attempt, compare with the restricted record and classify each point: discovered alone, discovered with hints, explained by you, disproved during verification, still needing evidence.

## 5. Deep-dive variant

One mechanism, no codebase stages unless the code holds a relevant example. Start from a fundamentals check of the mechanism's prerequisites (rapid recall), then ask the learner to predict the mechanism's behavior in a concrete case, expose the gap with a counterexample, and walk down the layers (API contract → implementation → storage/OS/network effect). Close with a minimal reproducible experiment (sandbox rules) and the sources you opened.

## 6. Keeping long sessions on track

After each lesson step, with persistence on, update `sessions/current-session.md`: concept, stage, last question, learner's last answer, hint rung. Without persistence, restate the current concept and stage in one line at the top of the message after a compaction.
