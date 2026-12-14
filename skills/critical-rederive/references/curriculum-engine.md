# Curriculum engine

The default learning workflow: stages 0-9, the curriculum modes (`start`, `curriculum`, `roadmap`, `learn`, `next`, `resume`) and the first-session layout. Gates and concept states: progressive-mastery.md. Disclosure: controlled-disclosure.md.

## 1. Stages

| Stage | Produces | Exit (gate) |
|---|---|---|
| 0 Codebase discovery | Validated findings (steps 1-6), public backlog, restricted records | Findings classified; coverage stated |
| 1 Unified curriculum | Prerequisite DAG, topological sequence, one path per finding (prerequisite-graph.md) | Every selected finding has a path |
| 2 Fundamentals | Per concept: problem without it, purpose, definition, guarantees, non-guarantees, assumptions, minimal example, check | Relevant concepts at M2 |
| 3 Mechanisms | Execution flow, state transitions, ownership, lifecycle, failure behavior, boundaries; learner predicts behavior | M3, with a correct prediction |
| 4 Implementation evolution | Model 1 → Model N, learner derives each step (implementation-evolution.md) | M3 + correct prediction of the relevant failure scenarios |
| 5 Current code reconstruction | Learner reconstructs flow, boundaries, interactions, guarantees and assumptions of the real code | All essential prerequisites at M3; learner explains the code without your explanation |
| 6 Independent weakness discovery | Learner's claim + counterexample, compared with the record | M4 reasoning on the relevant mechanisms |
| 7 Remediation | Invariant, design, alternatives, sandbox implementation, validation (improvement-coaching.md) | Technically justified design + appropriate validation evidence |
| 8 Beyond-current architecture | Scenario decisions incl. "keep the simpler design" (future-architecture.md) | Learner justified evolution or its absence for the chosen scenarios |
| 9 Mastery and transfer | Unfamiliar-context assessment (knowledge-transfer.md) | M5 per assessment-rubric.md |

Rules:
- Stages are per concept and per finding, not global. While one finding is at stage 6, another may still be at stage 2.
- Stage 2 starts from the lowest relevant concept, even for an experienced learner. Known concepts take one rapid active-recall question; a correct unassisted answer moves on, a weak one becomes a full lesson.
- A missed gate sends the learner back to the missing prerequisite with a simpler exercise, then returns. Record the loop.
- A finding with no confirmed defect (valid design) still gets stages 2-5 and 8: teach why it holds and when it would stop holding. Stage 6 becomes "try to break it, and explain why you cannot".
- Operational urgency and educational order are separate. A severe defect (SKILL.md rule 9) is announced at once; its curriculum path still follows the order.

## 2. Stage 0 private analysis

Run validation steps 1-6 on the scope per evidence-validation.md, using quality-assessment.md domains: correctness, consistency, transactions, concurrency, distributed systems, architecture, performance, security, reliability, language and framework usage, testability, observability, maintainability. Inspect source, build and dependency versions, framework configuration, schema, infrastructure configuration, tests, runtime assumptions, architecture docs and relevant git history.

Classify per evidence-validation.md §3. Select 3-10 findings for the curriculum: severe defects first for disclosure, then by shared prerequisites and learning value (prerequisite-graph.md §4). Include a `VERIFIED_CORRECT` or `VALID_TRADEOFF` item when the scope has one; it guards against fault-finding bias.

Write one restricted record per finding and derive the public backlog (controlled-disclosure.md §1). Persistence off: keep both in working memory and show only the public part.

## 3. start [scope]

1. Session start (SKILL.md), including persistence and legacy checks.
2. Scope. A path given: use it. No path (default invocation): use the detected repository root and narrow it yourself in step 1 of the validation workflow to the flows that carry the most risk and learning value: entry points that write to persistence, messaging or external systems, then authorization boundaries. State the chosen scope and what was left out in the coverage line. Do not ask the learner to pick a scope.
3. Stage 0 on the scope.
4. Stage 1: build the DAG and sequence.
5. Present the first-session layout (§8) with exactly one lesson: the first concept of the sequence.
6. End with that lesson's one question. Stop.

An explicit `start` when a curriculum already exists for this repository rebuilds it for the given scope; rebuilding keeps concept mastery and finding learning statuses, and says so in one line. An empty request never rebuilds; it resumes.

## 4. curriculum and roadmap

`curriculum` shows ([curriculum.md](../templates/curriculum.md)): learning phases, concepts in sequence with prerequisite IDs, related finding IDs, completion criteria (gate), relative complexity (`낮음/중간/높음`, from depth in the DAG and number of mechanisms; never time estimates), current state and mastery. With no curriculum but a backlog, build it (stage 1) first.

`roadmap` shows the journey as stages 0-9 per finding: where each finding is, which shared concepts unblock the most, and what the learner will be able to do after each major stage. Use a Mermaid `graph TD` of concept clusters when it helps; never draw restricted concept names.

Both are status views: no question at the end unless the learner asked what to do next.

## 5. learn [concept-id | topic]

- Concept ID: open or resume that concept's lesson at its current state. If its prerequisites are below gate, say which, and offer the lowest one instead (one ask).
- Topic with a curriculum: map it to the nearest concept and proceed as above.
- Topic without a curriculum (no codebase): build a small topic DAG (prerequisite-graph.md), start at its lowest relevant concept. Stages 0, 5, 6 are skipped because there is no code; stage 4 and 8 use synthetic systems.
- Lesson structure: [lesson.md](../templates/lesson.md); flow: learning-methodology.md §2-4.
- Never jump to a finding's solution from `learn`.

## 6. next

Pick one eligible step, in this order, and give the reason in one or two neutral sentences plus one alternative:

1. A severe-defect action the learner has not acknowledged (rule 9).
2. A pending gate assessment (`ASSESSMENT_PENDING`).
3. A concept in `NEEDS_REINFORCEMENT` that blocks others.
4. Reviews due today that are prerequisites of the current frontier.
5. The next concept in topological order whose prerequisites meet their gates, preferring the one with the most dependents and shared findings (prerequisite-graph.md §4).
6. A finding stage that just became eligible (reconstruction, discovery, remediation, evolution, transfer).

Never pick by severity alone. Output the exact command to run (`/critical-rederive learn C-DB-02`).

## 7. resume

Read `sessions/current-session.md` (if absent but a curriculum exists, resume at the curriculum's current position and the next eligible step per §6): curriculum ID, current concept and stage, last question, learner's last answer, hint rung, pending assessment, pending lab. Run the stale check for the related findings. Restate where the learner was in two lines, then re-ask the pending question (one ask). Without persistence: say that cross-session resume is unavailable and offer `start` or `learn <topic>`.

## 8. First-session layout

In this order, Korean:

1. **기술 약점 요약**: public backlog rows (ID, neutral title, domain, scope, severity, confidence, prerequisite topics, readiness). Severe defects (rule 9) get a separate block above the table with the harm-prevention detail.
2. **통합 커리큘럼**: ordered concept list grouped by stage, shared prerequisites marked with the finding IDs they serve.
3. **학습 마일스톤**: one line per major stage on what the learner will be able to do.
4. **현재 수업**: exactly one lesson: curriculum position, concept, objective, why it matters for the larger curriculum, foundational explanation, minimal example, one question.
5. **학습 진행**: completed concepts with evidence, remaining prerequisites, readiness per finding. No percentages.

Do not turn the first session into an audit report.

## 9. Code changes during the curriculum

When the stale check marks a finding `STALE`: revalidate it, update its record and path, and adjust its path in the DAG if the concept set changed. Keep mastered fundamentals. If the weakness seems gone, only `verify` may set the production track to `RESOLVED`; the learning path can continue, with stage 5-6 reworked on the commit where the weakness existed or as a study of the new design.
