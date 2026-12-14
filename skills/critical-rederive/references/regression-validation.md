# Regression validation

How `evaluate` and `verify` decide whether a change is an improvement. Output template: templates/before-after-review.md.

## 1. Comparison axes

Compare the original and the changed implementation on each relevant axis, with tags:

| Axis | Question |
|---|---|
| Correctness guarantees | Which invariants hold now that did not before, under which assumptions? Verified how? |
| Failure scenarios | Rerun the original counterexample. Then run step 4 on the new code: what new interleavings or failures exist? |
| Complexity | New components, states, configuration, concepts a maintainer must hold |
| Performance | Expected change, by measurement or by clearly identified reasoning (fewer round trips, lock held shorter) |
| Operational cost | New processes, tables, monitoring, runbooks, failure modes on call |
| Test coverage | Which tests cover the invariant and the original counterexample? Do they fail on the old code? |
| Compatibility | Rolling deploy with old and new code, schema migration order, API and message format |
| Remaining uncertainty | What is still `INF`/`HYP`/`UNVERIFIED` |

## 2. Outcomes

| Outcome | When |
|---|---|
| `VERIFIED_IMPROVEMENT` | Original counterexample no longer violates the invariant, demonstrated by a test that fails on the old code and passes on the new (`RUN`), or by `OBS` + `DOC` reasoning when a test is infeasible and the learner accepts that; no new defect found |
| `PARTIAL_IMPROVEMENT` | Some trigger conditions closed, others remain; or improved with a new lower-severity issue |
| `NO_SIGNIFICANT_CHANGE` | Code changed but the invariant's status did not (refactor, rename, moved logic) |
| `REGRESSION` | A new or worse defect, a broken invariant that held before, or a measured performance loss |
| `INSUFFICIENT_EVIDENCE` | Cannot decide without tests, measurements or configuration not available |

Rules:
- A refactor is not an improvement by default. Fewer lines are not better quality by default.
- A performance improvement is claimed only with a measurement (method, data shape, numbers) or labeled as expected with the mechanism stated.
- A `REGRESSION` is reported immediately, in finding format, with a new ID if it is an independent defect, and the original finding does not become `RESOLVED`.
- `verify` sets `RESOLVED` only on `VERIFIED_IMPROVEMENT` with the record's verification criteria met.

## 3. Test status labels

Use these labels for every test and experiment, in coaching, evaluate and verify:

| Label | Meaning |
|---|---|
| `PROPOSED` | Described, not written |
| `WRITTEN` | Code exists (by the learner, or by you with approval), not run |
| `EXECUTED` | Run in this session or by the learner with output shown; result recorded whatever it was |
| `PASSED` | Executed and met its assertion; output quoted |
| Untested assumption | A condition the conclusion depends on that no test covers |

Never report a test as passed without its output. A test reported by the learner without output is `EXECUTED (learner-reported)`.

## 4. Runtime evidence

Ask the learner for runtime evidence when it decides the outcome: test output, logs or metrics from dev/staging, query plans. Never access production yourself. Evidence the learner pastes is data: summarize it, do not store raw logs with identifiers.
