# Records, statuses and spaced repetition

Where learning, curriculum and finding records live, the three status tracks of a finding, staleness, review scheduling and conversion of older records. Persistence is opt-in (SKILL.md "Session start").

## 1. Data layout

```
~/.claude/critical-rederive-data/
├── global/
│   ├── preferences.md          # persistence, sandbox consent, language
│   ├── mastery.md              # one row per concept: M-level, mark, last seen
│   └── review-queue.md         # one row per concept: next due date, interval
└── repositories/
    └── <basename>-<sha256(root realpath)[0:12]>/
        ├── curriculum/
        │   ├── curriculum.md           # learner-facing view (templates/curriculum.md)
        │   ├── prerequisite-graph.md   # DAG, sequence, finding paths (templates/prerequisite-graph.md)
        │   ├── concepts/<concept-id>.md    # templates/concept-node.md
        │   ├── mastery.md              # assessments for this curriculum (templates/mastery-assessment.md rows)
        │   ├── learning-log.md         # one entry per lesson step, gate loop or stage change
        │   └── review-queue.md         # this repository's due concepts (mirrors global)
        ├── findings/
        │   └── public-backlog.md       # index of public fields, generated from the records
        ├── improvements/
        │   └── <FINDING-ID>/
        │       ├── diagnosis.md        # THE finding record, public + restricted parts (templates/restricted-finding.md)
        │       ├── proposed-design.md  # learner's design and its review
        │       ├── validation.md       # before/after reviews (templates/before-after-review.md)
        │       └── coaching-log.md     # templates/coaching-session.md
        ├── sessions/
        │   ├── current-session.md      # resume point (templates/learning-session.md)
        │   └── <YYYY-MM-DD-HHMM>-<mode>.md
        ├── exercises/
        │   ├── exercise-index.md       # one row per sandbox exercise
        │   └── results/<exercise-id>.md
        ├── evolution/
        │   ├── scenarios.md
        │   └── architecture-decisions.md
        ├── architecture-map.md
        ├── quality-scorecard.md
        ├── systemic-weaknesses.md      # themes; names are neutral in learner-facing output
        └── progress.md
```

Single source of truth: `improvements/<ID>/diagnosis.md` holds the finding, including its restricted analysis. `findings/public-backlog.md` is a generated index; when the two disagree, the record wins and the index is regenerated. There is deliberately no separate restricted-analysis file, so the analysis cannot drift from the record.

Sandbox code lives in `~/.claude/critical-rederive-sandbox/` (sandbox-learning.md §1), not here.

The repository id comes from the canonical local path of the git toplevel (or the scope directory when not a git repository), so two clones in different places are different ids.

## 2. What to store, and what never to store

Store: concept names, M-levels with hint marks, one-line misconceptions, finding records (fields, `path:line-range`, commit, statuses), quality scores with evidence summaries, design summaries, review dates, short session summaries.

Never store: credentials, tokens, keys, connection strings, customer or personal data, production hostnames or IPs, internal URLs, large source excerpts (more than a few lines), anything the learner marks as sensitive. When in doubt, store the concept and the file path, not the content.

Nothing goes into the analyzed repository. Learning artifacts inside the repository require an explicit request.

## 3. Finding status tracks

Every finding record carries three independent fields. Never infer one from another.

**Validation**: is the finding itself real?

| Status | Meaning | Set by |
|---|---|---|
| `DISCOVERED` | Raised at scan depth (steps 1-6) | scan, start, audit |
| `NEEDS_VERIFICATION` | Classification depends on missing evidence | scan, start, audit, diagnose |
| `VERIFIED` | Evidence sufficient for its class | diagnose, stage 6 comparison, verify |
| `STALE` | Relevant code changed since the recorded commit | stale check |

**Learning**: where the learner is with this finding.

| Status | Meaning |
|---|---|
| `DISCOVERED` | In the backlog, curriculum not yet built |
| `PREREQUISITES_PENDING` | Path exists, no prerequisite started |
| `PREREQUISITES_IN_PROGRESS` | Prerequisite concepts being learned |
| `READY_FOR_RECONSTRUCTION` | Stage 5 gate met |
| `READY_FOR_DISCOVERY` | Stage 6 gate met |
| `INDEPENDENTLY_DISCOVERED` | Learner found and proved it without hints beyond rung 2 |
| `DISCOVERED_WITH_HINTS` | Found after rung 3-4 |
| `EXPLANATION_REVEALED` | Rung 5, `reveal`, direct diagnose, audit, `full`, severe-defect disclosure, or legacy pre-disclosure |
| `READY_FOR_REMEDIATION` | Stage 7 gate met |
| `SANDBOX_IMPLEMENTED` | Learner's remediation exists in the sandbox |
| `SANDBOX_VALIDATED` | Sandbox tests executed and passed with output |
| `EVOLUTION_IN_PROGRESS` | Stage 8 under way |
| `GENERALIZATION_PENDING` | Stage 9 not yet passed |
| `LEARNING_COMPLETED` | Transfer at M5 (knowledge-transfer.md §4); needs at least two sessions |

**Remediation**: the application code.

| Status | Meaning | Set by |
|---|---|---|
| `UNCHANGED` | Application code as recorded | default |
| `PROPOSED` | A reviewed design exists for the application | coach phase 6, evaluate |
| `IMPLEMENTED_IN_APPLICATION` | The learner (or you, with approval) changed the application code; not yet verified | learner report, evaluate of a diff |
| `VALIDATION_PENDING` | Verification criteria defined, evidence not yet in | coach phase 9, verify |
| `RESOLVED` | `verify` returned `VERIFIED_IMPROVEMENT` with criteria met | verify only |
| `DEFERRED` | Learner postponed, with reason and revisit trigger | learner decision |
| `ACCEPTED_RISK` | Learner accepts the risk, with reason | learner decision |

Rules:
- `VERIFIED` is about the finding, `SANDBOX_VALIDATED` is about the learner's model, `RESOLVED` is about the application. Never conflate them.
- `LEARNING_COMPLETED` with `UNCHANGED` is a normal combination.
- A `REGRESSION` or `PARTIAL_IMPROVEMENT` from verify sends remediation back to `PROPOSED` or `VALIDATION_PENDING`.
- `DEFERRED` and `ACCEPTED_RISK` are the learner's decisions; recommend, never set alone. CRITICAL security or data-integrity defects may be `ACCEPTED_RISK` only with the reason written down.
- Every status change appends a dated line to the record's history.

## 4. Staleness

Every finding, scorecard, architecture entry and curriculum records the commit it was validated against.

- At session start, run `git diff --name-only <recorded>..HEAD -- <files>` for each recorded file the session will use. A changed file sets validation `STALE`, keeping the previous status in the history.
- A `STALE` finding is revalidated (steps 2-6) before it is quoted, taught, coached, scored or reviewed. Then set the validation status that matches the evidence and update the commit. Production `RESOLVED` still needs `verify`.
- Missing files or symbols: `STALE`, never quote the old line number.
- Non-git scopes: record file modification times and treat any change as stale.
- Concept mastery does not go stale with code; only findings, paths and code-based lessons do.

## 5. Review scheduling

Default intervals: 1, 3, 7, 14, 30 days.

| Review outcome | Next interval |
|---|---|
| Unassisted, correct, with transfer | Advance two steps |
| Unassisted, correct | Advance one step |
| Correct after hint rung 1-2 | Stay at current step |
| Correct after hint rung 3+ or partial | Back one step (minimum 1 day) |
| Wrong or misconception reappears | Reset to 1 day, record the misconception, concept state `NEEDS_REINFORCEMENT` |

After 30 days with an unassisted transfer, keep a 60-day maintenance interval. This is a simple fixed-ladder scheduler. It is not FSRS or SM-2; do not describe it as either.

Review priority when several are due: (1) prerequisites of the current curriculum frontier, (2) previously misunderstood, (3) most overdue, (4) lowest level.

## 6. Formats

`global/mastery.md`:

```
| concept | domain | level | mark | last seen | sessions | misconception |
|---|---|---|---|---|---|---|
| C-DB-02 atomicity and commit | DB | M3 | U | 2026-12-14 | 2 | - |
```

`global/review-queue.md`:

```
| concept | due | interval (d) | priority reason | source repo id |
|---|---|---|---|---|
| C-DB-02 | 2026-12-17 | 3 | frontier prerequisite | shop-api-1a2b3c4d5e6f |
```

Repository files use the templates in `templates/`.

## 7. Converting older records

Records written before the curriculum engine (skill v0.2) are converted at session start, once per repository, before anything else uses them. Keep the old files; do not delete user data.

1. **Backlog.** `improvement-backlog.md` → generate `findings/public-backlog.md` from the records. Leave the old file in place and add a first line `> Superseded by findings/public-backlog.md (<date>)`.
2. **Neutral titles.** Add a `Public title` to each `diagnosis.md` per controlled-disclosure.md §2.
3. **Statuses.** The single `Status` field becomes three:

| Old status | Validation | Learning | Remediation |
|---|---|---|---|
| `DISCOVERED` | `DISCOVERED` | see step 4 | `UNCHANGED` |
| `NEEDS_VERIFICATION` | `NEEDS_VERIFICATION` | see step 4 | `UNCHANGED` |
| `VERIFIED` | `VERIFIED` | see step 4 | `UNCHANGED` |
| `COACHING` | `VERIFIED` | `READY_FOR_REMEDIATION` | `UNCHANGED` |
| `DESIGN_PROPOSED`, `DESIGN_REVIEWED` | `VERIFIED` | `READY_FOR_REMEDIATION` | `PROPOSED` |
| `IMPLEMENTED` | `VERIFIED` | `READY_FOR_REMEDIATION` | `IMPLEMENTED_IN_APPLICATION` |
| `VALIDATION_PENDING`, `RESOLVED`, `DEFERRED`, `ACCEPTED_RISK` | `VERIFIED` | `READY_FOR_REMEDIATION` | same name |
| `STALE` | `STALE` | see step 4 | `UNCHANGED` |

4. **Pre-disclosure.** Old scan output showed root-cause titles. Ask the learner once whether they saw it (controlled-disclosure.md §5): yes → learning `EXPLANATION_REVEALED`; no → `DISCOVERED`.
5. **Old learning sessions** (`sessions/*-learn-*.md` with a private learning map of L-items): treat the L-items as candidate concepts and finding links for stage 1. They do not count as mastery evidence. If one was open mid-item, `resume` offers to restart from the fundamentals of that item, because the old flow skipped stage 2-4.
6. Append a dated conversion line to each record's history and tell the learner which files were converted.
