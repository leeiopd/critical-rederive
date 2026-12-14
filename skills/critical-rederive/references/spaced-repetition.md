# Records, statuses and spaced repetition

Where learning and improvement records live, what goes in them, how findings move through statuses, and how reviews are scheduled. Persistence is opt-in (SKILL.md "Session start").

## 1. Data layout

```
~/.claude/critical-rederive-data/
├── global/
│   ├── preferences.md          # persistence choice, language, level overrides
│   ├── mastery.md              # one row per concept: mastery level, hint mark, last seen
│   └── review-queue.md         # one row per concept: next due date, interval
└── repositories/
    └── <basename>-<sha256(root realpath)[0:12]>/
        ├── architecture-map.md     # templates/architecture-map.md
        ├── improvement-backlog.md  # index: one row per finding, priority order (templates/improvement-backlog.md)
        ├── quality-scorecard.md    # latest scorecard + history table (templates/quality-scorecard.md)
        ├── systemic-weaknesses.md  # themes (systemic-analysis.md)
        ├── learning-log.md         # one entry per learn/deep-dive item
        ├── progress.md             # templates/progress.md
        ├── sessions/
        │   └── <YYYY-MM-DD-HHMM>-<mode>.md   # templates/learning-session.md
        └── improvements/
            └── <FINDING-ID>/
                ├── diagnosis.md        # the finding record (templates/improvement-finding.md)
                ├── proposed-design.md  # learner's design and its review (coach phases 5-7, evaluate)
                ├── validation.md       # before/after reviews (templates/before-after-review.md)
                └── coaching-log.md     # templates/coaching-session.md, one section per session
```

Single source of truth: `improvements/<ID>/diagnosis.md` is the finding record. `improvement-backlog.md` is only an index of IDs with the columns needed to sort and filter; when the two disagree, the record wins and the index is regenerated. A `scan` writes a `diagnosis.md` for every finding it lists; `audit` findings are recorded the same way.

The repository id comes from the canonical local path of the git toplevel (or the scope directory when not a git repository), so two clones in different places are different ids.

## 2. What to store, and what never to store

Store: concept names, mastery scores with hint marks, one-line misconceptions, finding records (fields, `path:line-range`, commit, status), quality scores with evidence summaries, design summaries, review dates, short session summaries.

Never store: credentials, tokens, keys, connection strings, customer or personal data, production hostnames or IPs, internal URLs, large source excerpts (more than a few lines), anything the learner marks as sensitive. When in doubt, store the concept and the file path, not the content.

Nothing goes into the analyzed repository. Learning artifacts inside the repository require an explicit request.

## 3. Finding statuses

| Status | Meaning | Set by |
|---|---|---|
| `DISCOVERED` | Raised by scan/audit, steps 1-6 done at scan depth | scan, audit |
| `NEEDS_VERIFICATION` | Classification depends on missing evidence | scan, audit, diagnose |
| `VERIFIED` | The finding itself is validated (diagnose done, evidence sufficient for its class) | diagnose |
| `COACHING` | A coaching session is under way | coach |
| `DESIGN_PROPOSED` | Learner's improvement design recorded | coach phase 5, evaluate |
| `DESIGN_REVIEWED` | Design survived adversarial review (phase 6 / evaluate) | coach, evaluate |
| `IMPLEMENTED` | Code changed by the learner (or by you with approval); not yet verified | learner report, evaluate of a diff |
| `VALIDATION_PENDING` | Verification criteria defined, evidence not yet in | coach phase 9, verify |
| `RESOLVED` | `verify` returned `VERIFIED_IMPROVEMENT` and the verification criteria are met | verify only |
| `DEFERRED` | Learner decided to postpone, with a reason and revisit trigger | learner decision |
| `ACCEPTED_RISK` | Learner accepts the risk, with reason; the record keeps severity and trigger | learner decision |
| `STALE` | Relevant code changed since the recorded commit; must be revalidated before use | stale check |

Rules:
- `VERIFIED` is about the finding; `RESOLVED` is about the fix. Never conflate them.
- A `REGRESSION` or `PARTIAL_IMPROVEMENT` outcome in verify sends the status back to `COACHING` or `VALIDATION_PENDING` and records the outcome.
- `DEFERRED` and `ACCEPTED_RISK` are the learner's decisions; you can recommend them, never set them alone. `CRITICAL` security or data-integrity defects may be recorded as `ACCEPTED_RISK` only with the reason written down.
- Resolved and closed findings stay in the records for learning history; keep their before/after review.
- Every status change appends a dated line to the record's history section.

## 4. Staleness

Every finding, scorecard and architecture entry records the commit it was validated against.

- At session start, run `git diff --name-only <recorded>..HEAD -- <files>` for each recorded file the session will use. If a file changed, set the status to `STALE` and keep the previous status in the history.
- A `STALE` finding is revalidated (steps 2-6 on its scope) before it is quoted, coached, scored or reviewed. Afterwards set the status that matches the evidence. It may now be `RESOLVED`, but only through `verify`. Then update the commit.
- Missing files or symbols (`grep -n` fails): `STALE`, and never quote the old line number.
- Non-git scopes: record file modification times instead and treat any change as stale.
- A scorecard dimension whose supporting findings changed status is marked stale in the comparison.

## 5. Review scheduling

Default intervals: 1, 3, 7, 14, 30 days.

| Review outcome | Next interval |
|---|---|
| Unassisted, correct, with transfer | Advance two steps |
| Unassisted, correct | Advance one step |
| Correct after hint rung 1-2 | Stay at current step |
| Correct after hint rung 3+ or partial | Back one step (minimum 1 day) |
| Wrong or misconception reappears | Reset to 1 day, record the misconception |

After 30 days with an unassisted transfer, keep a 60-day maintenance interval. This is a simple fixed-ladder scheduler. It is not FSRS or SM-2; do not describe it as either.

Review priority when several are due: (1) previously misunderstood, (2) most overdue, (3) lowest level, (4) highest production impact domain. Concepts learned in coaching sessions enter the same queue.

## 6. Formats

`global/mastery.md`:

```
| concept | domain | level | mark | last seen | sessions | misconception |
|---|---|---|---|---|---|---|
| lost update | database | 3 | U | 2026-12-14 | 2 | - |
```

`global/review-queue.md`:

```
| concept | due | interval (d) | priority reason | source repo id |
|---|---|---|---|---|
| lost update | 2026-12-17 | 3 | - | shop-api-1a2b3c4d5e6f |
```

Repository files use the templates in `templates/`.
