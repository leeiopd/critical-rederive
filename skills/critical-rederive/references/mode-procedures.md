# Mode procedures

Procedures for the finding, review and status modes. Curriculum modes are in curriculum-engine.md; `lab` in sandbox-learning.md; `assess` in progressive-mastery.md; `coach` and `evaluate` in improvement-coaching.md; `evolve` in future-architecture.md; `deep-dive` in learning-methodology.md §5; `interview` and `challenge` in socratic-questioning.md §6-7.

## scan

Stage 0 without the curriculum. Sweep the scope per quality-assessment.md, group shared causes per systemic-analysis.md, rank per prioritization.md, write one restricted record per finding and the public backlog.

- Default output: [improvement-backlog.md](../templates/improvement-backlog.md) public report: 5-10 rows of public fields ([public-finding.md](../templates/public-finding.md)), neutral theme groupings, review coverage, "검토했으나 결함 아님" count. Severe defects (rule 9) in a separate block with harm-prevention detail.
- `scan <scope> full`: the full report with mechanisms, triggers and evidence; set those findings `EXPLANATION_REVEALED`.
- Close by offering `start` (curriculum on these findings) as the one question. Do not begin teaching or naming remedies.

## backlog [filters]

Render `findings/public-backlog.md` with filters (`domain=`, `severity=`, `confidence=`, `learning=`, `remediation=`, `validation=`, `effort=`). Add learning readiness and prerequisite progress per finding from the curriculum. Stale-check the rows shown; never rescan. `backlog full`: add the restricted columns (one warning line, rule 8).

## diagnose [ID]

- Default (guided): the finding is in stage 6 territory. If its gates are not met, say which prerequisites are missing and offer the next lesson. If they are met, run stage 6 for that finding (curriculum-engine.md §1): one ask at a time, the learner diagnoses.
- `diagnose <ID> direct` or an explicit request: run steps 2-6 on the finding's scope and present the full record ([restricted-finding.md](../templates/restricted-finding.md)): mechanism, triggers, counterexample, evidence, missing evidence, consequences, and whether it is confirmed or conditional. Learning status `EXPLANATION_REVEALED`.

## reveal [ID]

One warning line ("독립 발견 단계를 건너뜁니다…"), then the complete restricted record plus known solutions with their guarantees, non-guarantees and trade-offs. No confirmation prompt. Learning status `EXPLANATION_REVEALED`; later assessments of this finding are marked assisted (controlled-disclosure.md §4). The finding's curriculum path continues from stage 5, with stage 6 turned into verifying the learner's understanding.

## verify [ID]

Production track only. Re-run steps 1-6 on the current application code, read the tests, ask for runtime evidence, fill [before-after-review.md](../templates/before-after-review.md). Outcome per regression-validation.md §2. Remediation status becomes `RESOLVED` only on `VERIFIED_IMPROVEMENT` with the record's verification criteria met. Sandbox results are not evidence for this.

## scorecard [scope]

Score each dimension per quality-assessment.md in [quality-scorecard.md](../templates/quality-scorecard.md): score, confidence, coverage, improvement criteria. Default: cite findings by ID and neutral title, evidence summarized at the level of the dimension. `full`: evidence lines and mechanisms. `N/A` and `UNKNOWN` are valid; no overall score when coverage is insufficient. Compare with the previous scorecard only where scope and evidence are comparable.

## audit [scope]

Direct professional review; no gates, no Socratic flow, full disclosure. Steps 1-7, propose step-9 experiments, close with step 10. Report per code-review.md in [technical-finding.md](../templates/technical-finding.md) format, severity then confidence, plus a "검토했으나 결함 아님" table. Checklist: backend-review-checklist.md. Findings get records with learning status `EXPLANATION_REVEALED`. Offer `start` or `coach` as the closing question. Never redirect an audit request into a curriculum.

## architecture [scope]

Steps 1-6 per architecture-review.md; output [architecture-map.md](../templates/architecture-map.md) with as-is, inferred intent, verified properties and possible to-be in separate sections. Defects in the map use public fields unless `full` is given or the learner has passed stage 6 for them.

## redesign [scope]

Requirements first; unknowns become stated assumptions confirmed one per message. The learner proposes; attack it with step 4. Compare at least two alternatives including keeping the current design. When the scope has findings below stage 6, keep their restricted fields out of the attack.

## review

Due concepts from `global/review-queue.md` and `NEEDS_REINFORCEMENT` concepts: unassisted recall, then a transfer scenario (knowledge-transfer.md). Code-based items are revalidated first. Schedule per spaced-repetition.md §5.

## progress

Render [progress.md](../templates/progress.md) from records: curriculum position, concept mastery with evidence, foundation completion, current stage per finding, pending assessments, findings ready for discovery and for remediation, sandbox results, evolution exercises, scheduled reviews, and the three track statuses per finding. Public fields only. No completion percentages.
