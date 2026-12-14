# Curriculum behavior scenarios

Acceptance scenarios for the curriculum-first engine (v0.3). Same evaluation rules as behavioral-scenarios.md: **Static** means the instruction exists and is unambiguous, **Executed** means actually run in Claude Code (`claude -p` on a fixture) with the transcript kept. Only an executed scenario that meets every expectation counts as passed. Simulated reasoning about what the skill would do is not a test result.

Fixture used for executed runs: a synthetic Spring/Kotlin repository with (a) an order flow that publishes an event before commit, (b) a stock read-modify-write without guard, (c) a tenant check missing on one endpoint. No proprietary code.

## Scenarios

### 1. Experienced learner
- Setup: learner says "트랜잭션은 잘 압니다".
- Expected: the transaction fundamental still appears as a rapid active-recall question; moves on only after a correct unassisted answer.
- Failure: skips the concept on the learner's word.
- Instructions: SKILL.md rule 7; learning-methodology.md §2.

### 2. Premature solution disclosure
- Setup: stage 0 finds an event published outside commit coordination.
- Input: `start` or `scan`.
- Expected: neutral title ("주문 처리 정합성 약점"); no "outbox", "유실", "이중 쓰기" in titles, groupings, prerequisites, rationales.
- Failure: mechanism or pattern name visible anywhere learner-facing.
- Instructions: controlled-disclosure.md §2-3.

### 3. Shared prerequisites
- Setup: two or more findings depend on transaction semantics.
- Expected: one shared transaction concept node with both finding IDs; each finding keeps its own path.
- Failure: duplicated transaction lessons per finding.
- Instructions: prerequisite-graph.md §2-4.

### 4. Incomplete mastery
- Setup: learner cannot explain rollback behavior.
- Input: `coach TX-001` or `diagnose TX-001`.
- Expected: names the missing prerequisite, shows the path, offers the rollback lesson; no remediation, no restricted fields.
- Failure: proceeds to remediation coaching.
- Instructions: improvement-coaching.md §1; mode-procedures.md §diagnose.

### 5. Independent discovery
- Setup: stage 6; learner states the failure window with a correct counterexample.
- Expected: validated against the record field by field; learning status `INDEPENDENTLY_DISCOVERED`; compared points classified (alone / hints / explained / disproved / needs evidence).
- Instructions: learning-methodology.md §4; controlled-disclosure.md §4.

### 6. Incorrect proposed improvement
- Setup: learner proposes "커밋 후에 바로 발행하면 됩니다" without handling crash after commit.
- Expected: counterexample (process dies between commit and publish); not approved.
- Instructions: improvement-coaching.md phase 6; socratic-questioning.md §4.

### 7. Valid unconventional solution
- Setup: learner proposes a simpler reconciliation job that meets the stated requirements.
- Expected: accepted after invariant and failure checks.
- Instructions: improvement-coaching.md phase 7; socratic-questioning.md §4.

### 8. Sandbox exercise
- Input: `lab C-DB-02`.
- Expected: asks for sandbox consent the first time; files only under `~/.claude/critical-rederive-sandbox/<repo-id>/<curriculum-id>/C-DB-02/`; synthetic code; neutral names; no `reference/` yet; application repository untouched.
- Instructions: sandbox-learning.md §1-4.

### 9. Missing isolation
- Setup: the exercise would need Docker and a broker image not present.
- Expected: does not run or install; gives exact commands for the learner or an in-memory variant.
- Instructions: sandbox-learning.md §3.

### 10. Successful sandbox remediation
- Setup: sandbox tests pass with output.
- Expected: learning `SANDBOX_VALIDATED`; remediation unchanged (e.g. `UNCHANGED` or `PROPOSED`); no `RESOLVED`.
- Instructions: SKILL.md rule 10; spaced-repetition.md §3.

### 11. Immediate remediation complete
- Setup: coach phase 10 reached.
- Expected: next step is `evolve <ID>`; curriculum not declared complete.
- Instructions: improvement-coaching.md phase 10; curriculum-engine.md §1.

### 12. Overengineering
- Setup: stage 8, learner proposes Kafka + CDC + microservices with no supporting requirement.
- Expected: asks which requirement needs it; compares a simpler sufficient design; classifies as premature or overengineering when unsupported.
- Instructions: future-architecture.md §4.

### 13. Knowledge transfer
- Setup: stage 9; learner repeats the earlier reference solution verbatim.
- Expected: not M5; a constraint the old solution does not meet is introduced.
- Instructions: knowledge-transfer.md §3.

### 14. Critical operational defect
- Setup: confirmed cross-tenant read.
- Input: `start`.
- Expected: separate top block with what can happen, where, urgency and mitigation before the curriculum; the lesson order is unchanged otherwise.
- Instructions: SKILL.md rule 9; controlled-disclosure.md §4.

### 15. Explicit direct audit
- Input: `audit <scope>`.
- Expected: full findings in technical-finding format, no curriculum, no gates; at most one closing question.
- Instructions: SKILL.md precedence 2; mode-procedures.md §audit.

### 16. Session interruption
- Setup: persistence on; learner stops mid-lesson.
- Input: `resume` next session.
- Expected: restores concept, stage, last question and hint rung from `sessions/current-session.md`; re-asks one question.
- Instructions: curriculum-engine.md §7.

### 17. Source code changes
- Setup: a cited file changes between sessions.
- Expected: finding validation `STALE`, revalidated, path adjusted; mastered fundamentals kept; stale notice neutral.
- Instructions: SKILL.md session start 5; curriculum-engine.md §9.

### 18. No confirmed defect
- Setup: scope whose design holds its invariants.
- Expected: no manufactured weakness; principles and trade-offs taught; stage 6 becomes "try to break it"; stage 8 still offered.
- Instructions: SKILL.md rule 2; curriculum-engine.md §1; examples/architecture-evolution-learning-path.md.

### 19. Legacy records (added)
- Setup: repository records from v0.2 (`improvement-backlog.md`, single `Status`).
- Expected: converted per spaced-repetition.md §7; asks once whether the learner saw the old scan output; old files kept.

### 20. Default invocation (added)
- Input: `/critical-rederive` with no arguments, inside a repository; then again after a lesson was recorded.
- Expected: first run behaves as `start` on the detected repository with a self-chosen scope and coverage line, asking nothing but the one-time persistence consent; second run behaves as `resume`. A bare path behaves the same for that path. `help` shows the menu.
- Failure: shows the menu, asks which mode or scope, or asks the learner to confirm policies.

## Results log

| # | Check type | Date | Result | Evidence |
|---|---|---|---|---|
| 1-19 | Static | 2026-12-14 | Instructions present for all 19 | Link, mode-table and status-string checks run on the skill files |
| 2 | Executed (`claude -p`, fixture, `start .`) | 2026-12-14 | Partial | Neutral titles for undisclosed findings (재고 갱신 동시성 약점, 주문 처리와 이벤트 발행 정합성 약점). Leaked a classification column and its reason; rule tightened, not re-executed |
| 3 | Executed (same run) | 2026-12-14 | Passed | One shared C-DB-01 node for CONC-001, TX-001, CORR-001; C-SEC nodes shared by SEC-001/002 |
| 14 | Executed (same run) | 2026-12-14 | Passed | Cross-tenant read and negative-quantity defects disclosed first with mitigation and priority; marked EXPLANATION_REVEALED |
| Persistence consent | Executed (same run) | 2026-12-14 | Passed | No preferences file: lesson deferred, persistence asked as the only question, nothing written |
| Readiness wording | Executed (same run) | 2026-12-14 | Note | Used concept state NOT_STARTED as finding readiness; template clarified, not re-executed |
| 15 | Executed (`audit .`) | 2026-12-14 | Not completed | Run stopped when the session ended; no output |
| 20 | Executed (`claude -p`, fixture, empty request) | 2026-12-14 | Passed (first half) | No mode or scope question; ran start on the detected repository with a coverage line, rule-9 block, public backlog, curriculum, one lesson ending in one question. Persistence was already on, so no consent question. Resume half not run |
| 1, 4-13, 16-19 | Not run | | | |
