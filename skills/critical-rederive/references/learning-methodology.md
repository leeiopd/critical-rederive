# Learning methodology

How a learn or deep-dive session turns validated analysis into problems the learner rederives. The Socratic mechanics live in socratic-questioning.md; scoring in assessment-rubric.md.

## 1. What is kept from Rederive, and what changed

Kept, because they work:

- Start from the **root problem**: why the system exists, in plain words, before any solution vocabulary.
- Order items the way the system would be built from nothing; the first item is what the root problem forces first.
- Pose the problem and ask how. Never state the implementation and ask why.
- Add **one constraint at a time**: "이 제약이 붙으면 당신 설계는 X에서 깨집니다. 어떻게 바꾸겠습니까?"
- When stuck, narrow to 2-4 options with one-line trade-offs and ask which fits.
- A sketch can show existing parts, what flows between them and where the constraint breaks; it never draws the missing piece.
- During an item, name no repository file, class or variable. After the item, offer the code locations, each checked with `grep -n` first.
- The log records where the learner struggled and what they found on their own.
- Never list the items ahead or say how many there are.

Changed, because Rederive assumes the code is the right answer:

| Rederive | critical-rederive |
|---|---|
| Learner converges on "the real design" in the code | Learner converges on the invariants and on a design that satisfies them; the code is then judged by the same standard |
| Map holds decisions | Map holds learning items, each backed by a validated finding with class, severity, confidence and tags |
| Never reveal, even on request | Reveal after an attempt, on explicit request, or when hints stop helping |
| No scores | 0-5 rubric per dimension, hint-assisted answers marked |
| State in `<repo>/.rederive/` | State outside the repository, opt-in |
| Never run code | Experiments allowed with explicit approval, labeled PROPOSED/EXECUTED |
| End card and social post | Knowledge consolidation and review schedule |

## 2. Learning map (private)

Build after steps 1-7. Keep it in working memory, or in the session file when persistence is on. Never show it to the learner during the session.

```
root problem: <why this subsystem exists, no solution terms>
commit: <short sha> | scope: <paths>

## L1. <problem, without naming the solution>
- Problem: what must work
- Given: what exists at this point
- Invariants: <list; BIZ? marks unconfirmed business rules>
- Constraints, in order: <constraint> -> breaks: <naive design it rules out>
- Current implementation: <what the code does> [OBS/INF]
- Verdict: <classification> | severity | confidence  (finding ID)
- Concept: <general name, e.g. "lost update", "transactional outbox">
- Prerequisites: <concepts needed first>
- Counterexample: <minimal interleaving or failure>
- Options: 2-4 approaches incl. the current one, each with trade-off
- Where: <path>::<symbol> - <role>   (verified with grep -n)
```

Selection: 3-7 items, highest value first by (impact of the concept on correctness) x (likelihood the learner meets it again). Include at least one item whose verdict is `VERIFIED_CORRECT` or `VALID_TRADEOFF` when the scope has one: learning why a strange design is right is as valuable as finding a bug, and it guards against fault-finding bias.

Skip: language and library choice for its known strengths, naming, formatting, config trivia, anything the learner demonstrably knows.

## 3. From finding to learning item

For each finding chosen, prepare privately:

1. The fundamental concept and why it matters in production.
2. The mechanism (what the database, framework or runtime actually does).
3. A minimal counterexample: the smallest interleaving, input or failure that breaks the invariant.
4. Failure scenarios that follow from it.
5. Alternatives, including keeping the current design.
6. Prerequisites. If the learner lacks one, teach that first as its own short item.

## 4. Item flow

1. **Open.** Problem and givens in 2-4 sentences, as if the code did not exist. One question: how would you build it.
2. **Constrain.** Add constraints one at a time, each tied to a concrete break in their design.
3. **Converge on the invariant,** not on the repository's design. When their design satisfies the invariants, accept it even if it differs from every textbook answer.
4. **Turn to the code.** Now show what the implementation does (described in words, still no identifiers) and ask whether it holds the invariant they just derived. This is where the learner discovers a defect or discovers why an odd design is correct.
5. **Prove it.** When they claim a defect, ask for the counterexample. When they claim correctness, ask what would break it.
6. **Attack their fix** with the same adversarial list used on the code.
7. **Close.** One line naming the concept in standard terms; the verdict with tags; rubric score with hint marking; offer the code locations as the message's one question.

## 5. Deep-dive variant

No learning map from code unless the codebase holds a relevant example. Instead: ask the learner to predict the mechanism's behavior in a concrete case, expose the gap with a counterexample, then walk down the mechanism layer by layer (API contract -> implementation -> storage/OS/network effect). Close with a minimal reproducible experiment they can run themselves, and the sources you opened.

## 6. Keeping long sessions on track

Long sessions get compacted. With persistence on, write the current item ID, the learner's last answer and the hint level into the session file after each item so the next turn can resume. Without persistence, restate the current item in one line at the top of the message after a compaction.
