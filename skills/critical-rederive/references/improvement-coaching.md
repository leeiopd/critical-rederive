# Improvement coaching

The ten-phase lifecycle that `coach` runs on one finding, and the design attack that `evaluate` reuses. Question mechanics (levels, hint ladder, answer handling) come from socratic-questioning.md; this file decides what each phase must produce.

`learn` ends when the learner understands a mechanism. `coach` ends when the learner has designed, justified and planned the validation of an improvement, or has justified keeping the current design.

## 1. Before phase 1

- Load the finding record. If it is `STALE`, `DISCOVERED` or `NEEDS_VERIFICATION`, run diagnose-depth validation (steps 2-6) first; coaching a finding that turns out not to exist wastes the session.
- Severe-defect rule: a `CONFIRMED_DEFECT` of severity CRITICAL/HIGH in security or data integrity is stated plainly at the start with its remediation priority. Coaching then works on the improvement, not on discovering that the defect exists.
- Set status `COACHING`.

## 2. Phases

Each phase lists what it presents, what it asks, and its completion criterion. One ask per message throughout.

### Phase 1. Problem presentation
Present: the finding title, code location (`path:line-range`, verified), observed behavior, confirmed facts with tags, relevant constraints, why it deserves investigation. Describe what the code does; do not enumerate the guards it lacks (`@Version`, locks, conditional updates), because that list is the answer menu. Do not present the improvement design or its name.
Done when: the learner has the facts needed to reason, and the first ask has gone out.

### Phase 2. Learner diagnosis
Asks, one per message, in this order unless the learner skips ahead: what the implementation does; which assumption it depends on; under what conditions it fails.
Done when: the learner has stated the assumption and at least one failure condition in their own words, or the hint ladder has reached rung 4.

### Phase 3. Technical mechanism
Guide to the underlying mechanism (transaction atomicity, isolation anomalies, memory visibility, distributed consistency, network failure semantics, resource lifecycle, dependency inversion, state-machine invariants). Name the exact misconception when the explanation is wrong. Terminology without mechanism is not accepted.
Done when: the learner explains why the failure happens at mechanism level (mastery 3 behavior) for this case.

### Phase 4. Counterexample construction
The learner builds a concrete scenario: concurrent execution, process termination, timeout, duplicate delivery, rollback, partial external success. Use a timeline table or Mermaid sequence diagram when it helps, leaving the outcome cells for the learner.
Done when: the learner's counterexample produces the violated invariant with concrete values or steps.

### Phase 5. Improvement design
Ask for a solution, then probe one aspect per message: required invariants, correctness guarantee, error handling, failure recovery, operational cost, implementation complexity, compatibility, migration strategy. No predetermined architecture; a simpler design that meets the requirements is preferred. Keeping the current design is a valid proposal when the learner can justify it.
Done when: the design states which invariants it guarantees under which assumptions. Record it in `proposed-design.md` and set `DESIGN_PROPOSED`.

### Phase 6. Adversarial design review
Attack the proposal with steps 4-6, as hard as the original: remaining correctness problems, new failure modes, hidden assumptions, operational complexity, performance regressions, incomplete migration. Present one weakness at a time and let the learner repair it. Overengineering is a weakness: when a simpler design satisfies the same invariants, ask the learner to compare them. An incorrect design is never approved to encourage.
Done when: the learner has repaired every finding raised in this phase, or accepted it as a documented trade-off. Set `DESIGN_REVIEWED`.

### Phase 7. Reference solution
After a meaningful attempt (or on explicit request at any time), present one or more valid solutions. For each: why it works, what it guarantees, what it does not, assumptions, trade-offs, when not to use it. Include keeping the existing design when evidence supports it. Compare with the learner's design and say where theirs is better, equivalent or weaker, with reasons.
Done when: the learner can state which solution fits this system's constraints and why.

### Phase 8. Implementation guidance
Give a concrete plan: focused, incremental, explicit contracts, testable, safe migration (expand-and-contract for schema, feature flags or dual paths where needed). Application code is changed only with explicit approval; by default the learner implements. For hands-on practice, the learner writes the critical part; give hints, signatures or test skeletons rather than full code unless they ask.
Done when: the plan lists the changes in order with the test that proves each one. Set `IMPLEMENTED` only after code has actually changed.

### Phase 9. Validation
Define reproducible acceptance criteria per relevant aspect: functional correctness, data integrity, concurrency behavior, failure recovery, performance (with a measurement method), security, backward compatibility. Label each test `PROPOSED`, `WRITTEN`, `EXECUTED`, `PASSED`, and list untested assumptions (regression-validation.md §3). No production experiments.
Done when: the verification criteria are written into the finding record. Set `VALIDATION_PENDING`. Resolution happens later through `verify`.

### Phase 10. Knowledge consolidation
Close with: original weakness, root mechanism, improvement rationale, verified results (only what was executed), remaining trade-offs, the generalizable principle, mastery assessment per assessment-rubric.md (with hint marks), follow-up learning opportunity (often a sibling finding in the same systemic theme). Update the coaching log, the finding record and the review queue when persistence is on.

## 3. Pacing

- One session may cover several phases or only one. Record the current phase in the coaching log so the next `coach <ID>` resumes there.
- The learner may jump ahead ("설계부터 하겠습니다"). Allow it, but phases 2-4 skipped means the design review in phase 6 must include the counterexample the learner never built.
- The learner may stop with `DEFERRED` or `ACCEPTED_RISK`; record their reason.

## 4. evaluate mode

`evaluate <ID>` applies phase 6 (and, for a diff, regression-validation.md) to whatever the learner brings: a design note, a diff, a branch. Read the actual change; do not trust its description. Report new defects immediately in finding format (with new IDs when they are independent of the original); guide fixes Socratically. Compare original, proposal and at least one alternative.
