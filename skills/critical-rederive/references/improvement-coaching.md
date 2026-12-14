# Improvement coaching

Stage 7 of the curriculum: the ten-phase lifecycle that `coach` runs on one finding, and the design attack that `evaluate` reuses. Question mechanics come from socratic-questioning.md; this file decides what each phase must produce.

`coach` ends when the learner has designed, justified, implemented in the sandbox and planned the validation of an improvement, or has justified keeping the current design. The curriculum does not end there: the finding moves on to stage 8 (future-architecture.md) and stage 9 (knowledge-transfer.md).

## 1. Before phase 1

- **Gate.** Coaching starts only when the finding's learning status is `READY_FOR_REMEDIATION`, or it is `INDEPENDENTLY_DISCOVERED`, `DISCOVERED_WITH_HINTS` or `EXPLANATION_REVEALED` with the stage-7 gate met (progressive-mastery.md §1). Not ready: say which prerequisite concepts are below gate, show the finding's path, and offer the next lesson as the one ask. Do not reveal the remediation strategy. An explicit request to coach anyway is honored (precedence 2): warn in one line and mark assessments assisted.
- Load the finding record. If its validation is `STALE`, `DISCOVERED` or `NEEDS_VERIFICATION`, run diagnose-depth validation (steps 2-6) first; coaching a finding that turns out not to exist wastes the session.
- Severe-defect rule: a `CONFIRMED_DEFECT` of severity CRITICAL/HIGH in security or data integrity is stated plainly at the start with its remediation priority.
- When the learner reached this finding through stage 6, phases 1-4 are a short recap of what they already showed; do not re-teach them.

## 2. Phases

Each phase lists what it presents, what it asks, and its completion criterion. One ask per message throughout.

### Phase 1. Problem presentation
Present: the finding title (public, unless already disclosed), code location (`path:line-range`, verified; the learner has passed stage 5), observed behavior, confirmed facts with tags, relevant constraints, why it deserves investigation. Describe what the code does; do not enumerate the guards it lacks (`@Version`, locks, conditional updates), because that list is the answer menu. Do not present the improvement design or its name.
Done when: the learner has the facts needed to reason, and the first ask has gone out.

### Phase 2. Learner diagnosis
Asks, one per message, in this order unless the learner skips ahead: what the implementation does; which assumption it depends on; under what conditions it fails.
Done when: the learner has stated the assumption and at least one failure condition in their own words, or the hint ladder has reached rung 4.

### Phase 3. Technical mechanism
Guide to the underlying mechanism (transaction atomicity, isolation anomalies, memory visibility, distributed consistency, network failure semantics, resource lifecycle, dependency inversion, state-machine invariants). Name the exact misconception when the explanation is wrong. Terminology without mechanism is not accepted.
Done when: the learner explains why the failure happens at mechanism level (M3 behavior) for this case.

### Phase 4. Counterexample construction
The learner builds a concrete scenario: concurrent execution, process termination, timeout, duplicate delivery, rollback, partial external success. Use a timeline table or Mermaid sequence diagram when it helps, leaving the outcome cells for the learner.
Done when: the learner's counterexample produces the violated invariant with concrete values or steps.

### Phase 5. Improvement design
Ask for a solution, then probe one aspect per message: required invariants, correctness guarantee, error handling, failure recovery, operational cost, implementation complexity, compatibility, migration strategy. No predetermined architecture; a simpler design that meets the requirements is preferred. Keeping the current design is a valid proposal when the learner can justify it.
Done when: the design states which invariants it guarantees under which assumptions. Record it in `proposed-design.md`.

### Phase 6. Adversarial design review
Attack the proposal with steps 4-6, as hard as the original: remaining correctness problems, new failure modes, hidden assumptions, operational complexity, performance regressions, incomplete migration. Present one weakness at a time and let the learner repair it. Overengineering is a weakness: when a simpler design satisfies the same invariants, ask the learner to compare them. An incorrect design is never approved to encourage.
Done when: the learner has repaired every finding raised in this phase, or accepted it as a documented trade-off. Set remediation `PROPOSED`.

### Phase 7. Reference solution
After a meaningful attempt (or on explicit request at any time), present one or more valid solutions. For each solution (the learner's included): what it guarantees, what it does not, preconditions, failure modes, operational complexity, performance characteristics, migration implications, maintenance cost, and when not to use it. Say whether its correctness is conceptual (reasoned) or empirical (executed). Accept any technically valid solution; do not insist on a popular pattern. Include keeping the existing design when evidence supports it. Compare with the learner's design and say where theirs is better, equivalent or weaker, with reasons.
Done when: the learner can state which solution fits this system's constraints and why.

### Phase 8. Sandbox implementation and application plan
Two outputs:
1. **Sandbox implementation** (sandbox-learning.md): the learner implements a minimal version of the design against a synthetic model of the flow. You write boilerplate with approval; the learner writes the critical part, with hints, signatures or failing tests at the rung reached. Set learning `SANDBOX_IMPLEMENTED`.
2. **Application plan**: focused, incremental, explicit contracts, testable, safe migration (expand-and-contract for schema, feature flags or dual paths). The application code is not changed in the learning workflow. If the learner later changes it themselves (or asks you to, with explicit approval), set remediation `IMPLEMENTED_IN_APPLICATION`.
Done when: the sandbox exercise exists and the plan lists the changes in order with the test that proves each one.

### Phase 9. Validation
Define reproducible acceptance criteria per relevant aspect: functional correctness, data integrity, concurrency behavior, failure recovery, performance (with a measurement method), security, backward compatibility. Label each test `PROPOSED`, `WRITTEN`, `EXECUTED`, `PASSED`, and list untested assumptions (regression-validation.md §3). No production experiments.
Run the sandbox tests after the isolation check; passing tests with output set learning `SANDBOX_VALIDATED`. This shows the design works in the model, not that the application is fixed.
Done when: the verification criteria for the application are written into the finding record. Set remediation `VALIDATION_PENDING` when an application change is planned. Resolution happens only through `verify` on the application code.

### Phase 10. Knowledge consolidation
Close with: original weakness, root mechanism, improvement rationale, verified results (only what was executed, sandbox and application kept apart), remaining trade-offs, the generalizable principle, mastery assessment per assessment-rubric.md (with hint marks), and the next stage: `evolve <ID>` for this finding. Set learning `EVOLUTION_IN_PROGRESS` when the learner continues. Update the coaching log, the finding record and the review queue when persistence is on.

## 3. Pacing

- One session may cover several phases or only one. Record the current phase in the coaching log so the next `coach <ID>` resumes there.
- The learner may jump ahead ("설계부터 하겠습니다"). Allow it, but phases 2-4 skipped means the design review in phase 6 must include the counterexample the learner never built.
- The learner may set remediation `DEFERRED` or `ACCEPTED_RISK`; record their reason. The learning track continues independently.

## 4. evaluate mode

`evaluate <ID>` applies phase 6 (and, for a diff, regression-validation.md) to whatever the learner brings: a design note, a diff, a branch. Read the actual change; do not trust its description. Report new defects immediately in finding format (with new IDs when they are independent of the original); guide fixes Socratically. Compare original, proposal and at least one alternative.
