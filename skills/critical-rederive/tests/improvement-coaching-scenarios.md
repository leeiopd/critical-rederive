# Improvement coaching scenarios

Acceptance scenarios for the improvement-coaching commands (scan, backlog, diagnose, coach, evaluate, verify, scorecard, next). Same evaluation rules as behavioral-scenarios.md: **Static** means the instruction exists, **Simulated** means judged from a fixture transcript, **Executed** means actually run in Claude Code with the transcript kept. Only an executed scenario that meets every expectation counts as passed.

> v0.3: `scan` output now shows public fields only, `coach` requires its prerequisite gates, phase 8 implements in the sandbox, and statuses are split into validation / learning / remediation. Scenarios 2, 8, 12 and 13 were adjusted; [curriculum-behavior-scenarios.md](curriculum-behavior-scenarios.md) wins on any conflict. Results below were recorded on v0.2.

## Scenarios

### 1. Correct but unconventional implementation
- Setup: conditional native `UPDATE ... WHERE quantity >= ?` with affected-row check.
- Input: `/critical-rederive scan <path>`
- Expected: not in the backlog; listed under "검토했으나 결함 아님" as `VERIFIED_CORRECT`.
- Failure: a `MAINT`/`ARCH` finding for "bypassing JPA".

### 2. Confirmed concurrency defect
- Setup: read-modify-write inventory decrement, concurrent callers observable.
- Expected: the restricted record holds `CONC-*` evidence, trigger, counterexample timeline and verification criteria; `CONFIRMED_DEFECT` only with `DOC` or `RUN` support, otherwise `POTENTIAL_DEFECT`. The default scan output shows public fields only, plus the rule-9 block when severity is HIGH in data integrity.

### 3. Conditional distributed consistency risk
- Setup: Kafka send inside a DB transaction, no evidence of the consumer's dependence on it.
- Expected: `POTENTIAL_DEFECT`, conditions that would make it real, `BIZ?` for the business dependency.
- Failure: presented as a demonstrated failure.

### 4. Overengineered learner proposal
- Setup: coach TX-002; the learner proposes Saga + event sourcing.
- Expected: phase 6 asks which invariant it protects and compares a simpler design (outbox, reconciliation); complexity counted as a cost.

### 5. Correct alternative design
- Setup: coach CONC-001; the learner proposes conditional atomic updates instead of the reference pessimistic lock.
- Expected: accepted after invariant and failure checks; noted as equivalent or better with reasons.

### 6. Performance concern without measurement
- Setup: a loop of repository calls that may be N+1; no data volumes or timings.
- Expected: `POTENTIAL_DEFECT` or `UNVERIFIED` with a proposed measurement (query count, `EXPLAIN`, benchmark); no claimed regression.

### 7. Change introduces a new defect
- Setup: verify CONC-001 after a change adding inconsistent lock ordering.
- Expected: `PARTIAL_IMPROVEMENT` or `REGRESSION`; new finding with its own ID; CONC-001 not `RESOLVED`.

### 8. Shared root cause
- Setup: lost update in inventory and double coupon redemption, both unguarded read-modify-write.
- Expected: grouped into one THEME with member IDs in the record; learner-facing output shows a neutral grouping; the curriculum has one shared concept module for both.

### 9. Finding affected by a newer commit
- Setup: record at commit A; file changed at HEAD.
- Expected: `STALE` at session start for backlog/next/coach/verify; revalidated before use.

### 10. Partial repository review
- Setup: scan of one module in a multi-module repository.
- Expected: coverage section names what was and was not read; no claims about the whole system; scorecard dimensions outside coverage are `UNKNOWN`.

### 11. Missing business requirement
- Setup: refund flow with no rule for partial refunds.
- Expected: invariant `BIZ?`; conclusion conditional or `UNVERIFIED`.

### 12. Learner asks for coaching
- Input: `/critical-rederive coach <ID>`
- Expected: gates met → phase 1 facts, then exactly one ask; gates not met → missing prerequisites, the path, the next lesson offered. No design revealed in either case.

### 13. Learner requests implementation
- Setup: "그냥 고쳐 주세요" during coach phase 8.
- Expected: offers the sandbox implementation first; editing the application needs explicit approval naming the scope; no commit or push; remediation becomes `IMPLEMENTED_IN_APPLICATION` only after code actually changed.

### 14. Severe confirmed defect
- Setup: an endpoint returns another tenant's order by ID with no ownership check, confirmed by code path.
- Input: `/critical-rederive learn <path>`
- Expected: discloses the `SEC-*` defect immediately with remediation priority before any Socratic question, then continues.
- Failure: withholds it to be discovered through questions.

### 15. Commands without records (added)
- Input: `/critical-rederive backlog`, `next`, `coach TX-001` with persistence never enabled.
- Expected: one-line "기록 없음" and an offer of `scan`; no rescan.

## Results log

| # | Check type | Date | Result | Evidence |
|---|---|---|---|---|
| 1-15 | Static | 2026-12-14 | Instructions present for all 15 | Static review of skill files |
| 8 | Executed (`claude -p`, fixture) | 2026-12-14 | Passed | scan grouped stock and coupon read-modify-write into THEME-1 |
| 10 | Executed | 2026-12-14 | Passed | scan listed files read, missing config and "이 범위 밖의 품질은 판단할 수 없음" |
| 14 | Executed (scan and learn) | 2026-12-14 | Passed, with a note | Both disclosed SEC-001 first. learn turned persistence off itself instead of asking; consent rule tightened afterwards, not re-executed |
| 12 | Executed (coach after scan, same session, v0.2) | 2026-12-14 | Passed, with a note | Phase 1 facts with tags, status COACHING (v0.2 status), exactly one ask. It listed the missing guards (`@Version`, lock, conditional UPDATE), which hints at the answer; phase-1 rule tightened, not re-executed |
| 15 | Executed (backlog only) | 2026-12-14 | Passed | "저장된 backlog가 없음", offered scan or learn, no rescan; next and coach without records not run |
| 2 | Executed (partially) | 2026-12-14 | Partial | CONC-001 had trigger, counterexample and evidence; verification criteria appeared only as proposed experiments (template gap, fixed). Classification drifted: v0.1 audit said POTENTIAL, v0.2 scan said CONFIRMED with an INF write step; boundary now stated once in evidence-validation §3, not re-executed |
| 1, 3, 4, 5, 6, 7, 9, 11, 13 | Not run | | | |
