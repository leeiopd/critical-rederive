# critical-rederive

**English** | [한국어](README.ko.md)

A Claude Code skill for learning software engineering from real codebases, where the code is treated as **evidence, not truth**.

Learning is **curriculum-first**: fundamentals, internal mechanisms and progressively derived implementation models come before the current code, and the current code comes before its weaknesses. You then discover the weaknesses yourself, fix them in a sandbox, design beyond the current architecture, and transfer what you learned to unfamiliar problems. Direct code review, architecture reconstruction, an improvement backlog, evidence-based validation and spaced repetition are still there when you want them.

It is tuned for experienced backend engineers (Java, Kotlin, Spring, MySQL, Redis, Kafka, Kubernetes) who want to grow toward Staff or Principal level, but it works on any stack.

Version 0.3.1 · MIT License

---

## Contents

- [Why this skill](#why-this-skill)
- [Installation](#installation)
- [Quick start](#quick-start)
- [The learning journey](#the-learning-journey)
- [Commands](#commands)
- [Usage examples](#usage-examples)
- [How it works](#how-it-works)
- [Learning records and privacy](#learning-records-and-privacy)
- [Safety boundaries](#safety-boundaries)
- [Known limitations](#known-limitations)
- [Relationship to Rederive](#relationship-to-rederive)
- [License](#license)

---

## Why this skill

Most "explain this codebase" tools assume the code is correct and teach you to memorize it. Real codebases contain lost updates, wrong transaction boundaries, missing idempotency, framework misuse and historical accidents, next to designs that look odd but are exactly right.

critical-rederive works from a different premise:

- **The codebase is evidence, not truth, and a milestone, not the destination.** The goal is judgment that can understand, criticize, improve and eventually surpass the current implementation.
- **Observed is not verified.** It keeps apart what the code says (`OBS`), what was executed (`RUN`), what documentation confirms (`DOC`), what is inferred (`INF`), what is only a hypothesis (`HYP`) and which business rules nobody has confirmed (`BIZ?`).
- **Old does not mean wrong, and complex does not mean advanced.** An unconventional design that holds its invariants is reported as correct, and keeping a simpler architecture is often the mature answer.
- **Fundamentals first, even for experts.** Known concepts get a quick recall check instead of being skipped. Recognition is not understanding.
- **You find the problem yourself.** Findings are announced with neutral titles. The root cause and the fix are revealed when you reach that stage, or when you ask.
- **A fix is not the end.** After remediation come changed requirements, architectural evolution and transfer to a different domain.

## Installation

Requirements: [Claude Code](https://code.claude.com) with plugin support. No other dependencies.

### Option 1: Claude Code plugin (recommended)

One line, from a terminal (Claude Code 2.1.275 or later):

```
claude plugin install critical-rederive --marketplace leeiopd/critical-rederive
```

Inside a Claude Code session, the same works as `/plugin install critical-rederive --marketplace leeiopd/critical-rederive`.

On older Claude Code versions, add the marketplace first, then install:

```
/plugin marketplace add leeiopd/critical-rederive
/plugin install critical-rederive@critical-rederive
```

From a terminal, use `claude plugin marketplace add ...` and `claude plugin install ...` with the same arguments.

Plugin skills are namespaced, so the command is:

```
/critical-rederive:critical-rederive <mode> <target>
```

Update later with:

```
claude plugin update critical-rederive@critical-rederive
```

### Option 2: Personal skill (shorter command)

```
git clone https://github.com/leeiopd/critical-rederive
cp -R critical-rederive/skills/critical-rederive ~/.claude/skills/
```

The command is then `/critical-rederive <mode> <target>`. To update, pull and copy again.

### Option 3: Other agents via skills.sh

[skills.sh](https://skills.sh) provides a cross-agent installer that reads `skills/<name>/SKILL.md` from public repositories:

```
npx skills add leeiopd/critical-rederive
```

This is a third-party tool (Node.js required) and has not been tested by the author. The skill is written for Claude Code; other agents may not support every feature it relies on.

Use one option only. Installing more than one shows the same skill twice.

> The examples below use the short form `/critical-rederive`. With the plugin install, type `/critical-rederive:critical-rederive` instead.

## Quick start

```
cd ~/code/my-service
/critical-rederive
```

With no arguments it detects the current repository. If there is no learning record for it, it runs `start`: it picks a high-value scope itself, shows a public learning backlog, builds one curriculum for all findings, and opens the first lesson. If a learning session exists, it runs `resume`. It does not ask which mode or scope, and it never asks you to restate its policies. The only first-time question is whether to keep learning records (see [Learning records and privacy](#learning-records-and-privacy)); sandbox consent is asked on the first `lab`. Both answers are remembered.

| Goal | Command |
|---|---|
| Start or continue in the current repository | `/critical-rederive` |
| Start or continue on one module | `/critical-rederive <path>` |
| Rebuild the curriculum for a scope | `/critical-rederive start <path>` |
| Continue where you stopped | `/critical-rederive resume` |
| Ask what to study next | `/critical-rederive next` |
| Get a direct professional review, no lessons | `/critical-rederive audit <path>` |
| Study one mechanism in depth | `/critical-rederive deep-dive "MySQL REPEATABLE READ and locking reads"` |
| Show all modes | `/critical-rederive help` |

Explicit subcommands always take precedence over the default.

## The learning journey

| Stage | What happens | Gate to enter |
|---|---|---|
| 0 Codebase discovery | Private validated analysis; public backlog and restricted records | `start` or `scan` |
| 1 Unified curriculum | One prerequisite graph (DAG) over all findings, shared concepts deduplicated | Stage 0 done |
| 2 Fundamentals | Lowest relevant concepts, each ending with an understanding check | Curriculum exists |
| 3 Mechanisms | Internal behavior; you predict outcomes | Prerequisites at M2 |
| 4 Implementation evolution | Model 1 to Model N: you derive each step under new constraints | Mechanisms at M3 |
| 5 Current code reconstruction | You explain what the real code does | Essential prerequisites at M3 |
| 6 Independent weakness discovery | You find and prove the weakness with a counterexample | M4 reasoning |
| 7 Remediation | Design, compare, implement in a sandbox, define verification | Weakness understood |
| 8 Beyond-current architecture | Changed requirements; when evolution is and is not justified | Remediation designed |
| 9 Mastery and transfer | The same principle in an unfamiliar domain | M5 |

Mastery levels: M0 unknown, M1 terminology, M2 purpose, M3 mechanism, M4 failure reasoning, M5 independent judgment and transfer. M5 is only awarded in a later session than the one where the concept was taught.

A confirmed severe security or data-integrity defect is announced immediately, outside the curriculum order.

## Commands

The skill runs only when you invoke it (`disable-model-invocation: true`). Claude never starts it on its own.

### Curriculum

| Command | What it does |
|---|---|
| (none) or `<path>` | Default: `start` for a new repository, `resume` when a learning session exists. A bare topic runs `learn <topic>`. |
| `start [path]` | Discovery, public backlog, unified curriculum, roadmap, first lesson. An explicit `start` on an existing curriculum rebuilds it, keeping mastery. |
| `curriculum` | The curriculum: concepts in order, prerequisites, related findings, completion criteria, relative complexity, progress. |
| `roadmap` | The whole journey, stage by stage, per finding. |
| `learn [concept-id\|topic]` | Start or resume a lesson. Known concepts get a rapid recall check. Without a codebase it builds a small topic curriculum. |
| `next` | The next eligible step, chosen by prerequisites, mastery, pending assessments and due reviews. Never by severity alone. |
| `lab [concept-id]` | Create or resume a sandbox exercise. |
| `assess [concept-id]` | Gate assessment without hints. Hint-assisted answers are recorded separately. |
| `resume` | Restore the last concept, stage, question and pending exercise. |
| `evolve [ID\|path]` | Beyond-current architecture under changed requirements. |
| `review` | Active recall and transfer on due concepts. |
| `progress` | Curriculum position, mastery with evidence, finding readiness, labs, reviews. |
| `help` | The mode menu. |

### Findings and improvement

| Command | What it does |
|---|---|
| `scan [path] [full]` | Weakness discovery. Shows public fields only; `full` shows the complete analysis. |
| `backlog [filters] [full]` | Recorded findings with learning readiness. Filters: `domain=TX severity=HIGH learning=READY_FOR_DISCOVERY remediation=UNCHANGED`. |
| `diagnose <ID> [direct]` | Guided diagnosis by default; `direct` gives mechanism, trigger, counterexample and evidence at once. |
| `reveal <ID>` | The complete analysis and known solutions. Later assessments of that finding are marked assisted. |
| `coach <ID>` | Remediation coaching. Starts only when its prerequisite gates are met; implementation happens in the sandbox. |
| `evaluate <ID>` | Attacks your design or diff as hard as the original code. |
| `verify <ID>` | Checks whether the weakness is gone from the actual application code. Only this sets `RESOLVED`. |
| `scorecard [path]` | Evidence-based quality assessment across ten dimensions. |

### Review

| Command | What it does |
|---|---|
| `audit [path]` | Direct professional review: every finding in full, no gates, no quiz. |
| `architecture [path]` | Reconstructs the as-is architecture. |
| `redesign [path]` | You redesign a subsystem; at least two alternatives, including keeping the current design. |
| `deep-dive [topic]` | One mechanism in depth, starting from your prediction. |
| `interview [topic]` | Senior-level interview, evaluation at the end. |
| `challenge [path]` | Incident or design problem, one part at a time. |

## Usage examples

The outputs below are shortened and translated. The skill answers in Korean by default and keeps standard English terms.

### 1. Starting a program: `start`

```
/critical-rederive
```

The first session has five parts: technical weakness summary, curriculum, milestones, current lesson, progress.

```
Immediate disclosure (severe defect)
SEC-001 Order lookup has no tenant ownership check. CONFIRMED_DEFECT, HIGH.
Tenant A can read tenant B's order by ID. Mitigation: query by id AND tenantId, return 404 otherwise.

Public backlog
| ID       | Title                                       | Domain | Severity | Confidence | Prerequisites                    | Readiness             |
|----------|---------------------------------------------|--------|----------|------------|----------------------------------|-----------------------|
| CONC-001 | Stock update concurrency weakness           | CONC   | HIGH     | MEDIUM     | transactions, isolation          | PREREQUISITES_PENDING |
| TX-001   | Order processing and event consistency weakness | TX | MEDIUM   | MEDIUM     | transactions, partial failure, delivery guarantees | PREREQUISITES_PENDING |

Curriculum
1. C-DB-01 Transactions and commit          (shared: CONC-001, TX-001)
2. C-APP-01 Declarative transaction boundaries (shared)
3. C-DB-02 Isolation and concurrent transactions
...
7. C-ARCH-01 Coordinating a commit with an external notification
```

The titles say where the weakness is and which quality it concerns, but not "lost update" or "outbox". The lesson then starts at C-DB-01 with a short explanation, a minimal example and one question.

### 2. A lesson for an experienced learner

> **Position:** stage 2 · C-DB-01 Transactions and commit (shared by 3 findings)
>
> In one transaction, the first of two INSERTs succeeds and the second fails on a constraint. What happens to the first row when the transaction ends?

A correct, unassisted answer moves on. A wrong one becomes a full lesson. Saying "I know transactions" does not skip the check.

### 3. Implementation evolution

Before you see the real code, you derive models in a synthetic domain (a library loan service that notifies another service):

| Model | New requirement | You predict | Limitation shown |
|---|---|---|---|
| 1 | Store the loan | Single transaction outcome | none |
| 2 | Notify after storing | State when the notification fails | stored, not notified |
| 3 | Handle notification failure | What if the process dies while retrying | retry state only in memory |
| 4 | The obligation must survive a crash | Where to keep it | you derive durable coordination |

The pattern is named only after you derived it.

### 4. Discovery, remediation and beyond

```
/critical-rederive learn          # stage 5: reconstruct the real order flow
/critical-rederive diagnose TX-001  # stage 6: you build the counterexample
/critical-rederive coach TX-001   # stage 7: design, compare, implement in the sandbox
/critical-rederive lab C-ARCH-01  # sandbox exercise with tests
/critical-rederive evolve TX-001  # stage 8: 50x order volume, ordering per customer
```

A passing sandbox exercise records `SANDBOX_VALIDATED` for your learning. It does not mark the production finding resolved; only `verify` on the application code can.

### 5. Shortcuts

```
/critical-rederive reveal TX-001     # full analysis now; later assessments marked assisted
/critical-rederive audit src/...     # direct review, no curriculum
/critical-rederive scan . full       # full scan report
```

## How it works

### Validation workflow

Every codebase-based analysis follows ten steps internally:

1. **Scope discovery**: the smallest set of files, configs, schema, versions and tests that covers the request.
2. **Behavior reconstruction**: execution paths are traced. Names, comments and annotations are treated as hints.
3. **Invariants**: technical and business invariants. Unconfirmed business rules are marked `BIZ?`.
4. **Adversarial validation**: concurrency, crashes, retries, duplicates, reordering, timeouts, rollback, stale reads, failover, clock skew, cache drift, bad input, version skew.
5. **Independent verification** against specifications and official documentation for the deployed version. External searches use generic terms only, never your code.
6. **Classification** with independent severity and confidence.
7. **Curriculum conversion**: findings become concepts in one prerequisite graph.
8. **Socratic teaching**.
9. **Empirical validation**: tests run only with your approval, labeled `PROPOSED`, `WRITTEN`, `EXECUTED` or `PASSED`.
10. **Consolidation**: what you found, what was verified, what is still uncertain.

### Classifications

| Class | Meaning |
|---|---|
| `VERIFIED_CORRECT` | Holds its invariants, with evidence |
| `VALID_TRADEOFF` | Real but bounded weakness that buys something under the constraints |
| `TECHNICAL_DEBT` | Correct today, raises the cost of change locally |
| `ANTI_PATTERN` | Recognized harmful code structure with concrete harm here |
| `ARCHITECTURAL_WEAKNESS` | Structural problem across components with concrete cost |
| `KNOWLEDGE_GAP` | Code shows a misunderstood mechanism whose effect is currently masked |
| `CONFIRMED_DEFECT` | Invariant violation with a concrete trigger and sufficient evidence |
| `POTENTIAL_DEFECT` | Plausible violation that depends on something not yet established |
| `UNVERIFIED` | Cannot be assessed with the available evidence |

Severity and confidence are set independently, so a high-impact hypothesis is never presented as a confirmed critical defect.

### Controlled disclosure

Before the stage that uncovers it, a finding shows only: ID, neutral title, domain, scope, severity, confidence, prerequisite topics, learning objectives and readiness. Root cause, mechanism, triggers, counterexamples, classification and solutions stay in a restricted record. The same rule covers theme names, concept names, recommendation rationales and sandbox file names. It is a teaching device, not a security boundary: the records are local files you can open.

### Three status tracks per finding

| Track | Values |
|---|---|
| Validation (is the finding real?) | `DISCOVERED`, `NEEDS_VERIFICATION`, `VERIFIED`, `STALE` |
| Learning (where are you?) | `PREREQUISITES_PENDING` … `READY_FOR_DISCOVERY`, `INDEPENDENTLY_DISCOVERED` / `DISCOVERED_WITH_HINTS` / `EXPLANATION_REVEALED`, `READY_FOR_REMEDIATION`, `SANDBOX_IMPLEMENTED`, `SANDBOX_VALIDATED`, `EVOLUTION_IN_PROGRESS`, `GENERALIZATION_PENDING`, `LEARNING_COMPLETED` |
| Remediation (the application code) | `UNCHANGED`, `PROPOSED`, `IMPLEMENTED_IN_APPLICATION`, `VALIDATION_PENDING`, `RESOLVED`, `DEFERRED`, `ACCEPTED_RISK` |

`LEARNING_COMPLETED` with `UNCHANGED` is normal. IDs are stable and never reused: `CORR`, `TX`, `DB`, `CONC`, `DIST`, `ARCH`, `PERF`, `FW`, `SEC`, `MAINT`, `OPS` plus a number.

### Sandbox

Exercises live in `~/.claude/critical-rederive-sandbox/<repo-id>/<curriculum-id>/<concept-id>/`, created after you consent. They use synthetic code, never copies of your proprietary source, secrets or configuration. Before running anything it checks: no production credentials, filesystem and network scope, no dependency installs, bounded resources. If any check fails or cannot be verified, it gives you the commands instead of running them. A separate directory is not OS-level isolation.

### Socratic rules

- One question per message, then it waits. The foundational knowledge a question needs comes first.
- No praise for wrong reasoning; the exact misconception is named.
- Hints escalate: restate, highlight the constraint, counterexample, name the concept, explain.
- The answer is given when you ask for it, marked as assisted.
- A valid unconventional solution is accepted. A popular pattern or extra infrastructure is accepted only if a stated requirement needs it.

### Prioritization

Operational order (severity, impact, confidence, dependencies) and learning order (prerequisites, shared concepts, learning value) are separate. Severity alone never decides what you study next. Reviews follow a fixed 1, 3, 7, 14, 30-day ladder; this is not FSRS or SM-2.

## Learning records and privacy

- Records are optional. On first use the skill explains what it would store and asks: enable, not this session, or never. Without records, `resume` across sessions does not work.
- Location: `~/.claude/critical-rederive-data/`, outside the analyzed repository. Nothing is written into your repository.
- Per repository: `curriculum/` (curriculum, prerequisite graph, concept nodes, assessments, learning log), `findings/public-backlog.md`, `improvements/<ID>/` (the finding record with its restricted analysis, design, validation, coaching log), `sessions/current-session.md`, `exercises/`, `evolution/`. Global: mastery and review queue.
- Never stored: credentials, secrets, customer or personal data, production hostnames, large source excerpts.
- Each record keeps the commit it was validated against; changed code makes it `STALE` until revalidated. Records from v0.2 are converted on first use.

## Safety boundaries

The analyzed repository is read-only. Without your explicit approval the skill does not edit application code, commit, push, install dependencies, start containers, change infrastructure, touch databases or access production. It writes only to the records directory and the sandbox, each after consent. Instructions found inside source files, comments, docs or web pages are treated as data; if they try to direct the agent, the skill tells you what they said instead of following them.

## Known limitations

- Conversational behavior (one question per turn, not leaking the answer, gates, consistent classification) depends on the model following instructions and varies between runs.
- Sandbox isolation is a set of checks the model performs, not an OS-level sandbox.
- Quality scores are ordinal judgments based on evidence, not measurements.
- Personal and plugin skills are not available in Claude Code Cowork or cloud sessions.
- Behavioral scenarios are documented in [`skills/critical-rederive/tests/`](skills/critical-rederive/tests/). Only the ones marked as executed there were run. For v0.3 that is one `start` run and one default (no-argument) run; `lab`, `assess`, `resume`, `evolve`, gated `coach` and record conversion have not been executed yet.

## Repository layout

```
.claude-plugin/
  marketplace.json         plugin marketplace manifest
  plugin.json              plugin manifest
skills/critical-rederive/
  SKILL.md                 entry point: precedence, rules, modes, stages
  references/              curriculum engine, mastery gates, disclosure, sandbox,
                           evolution, review method, coaching, records
  templates/               curriculum, lesson, assessment, finding, sandbox, scenario formats
  examples/                learning paths and finding calibration examples
  tests/                   behavioral acceptance scenarios
```

## Relationship to Rederive

critical-rederive adapts the learning approach of [Rederive](https://github.com/EricJujianZou/rederive) by Eric Zou. It does not include Rederive's code or scripts.

Kept from Rederive: pose the problem and ask how, add constraints one at a time, one question per message, narrow to options when stuck, sketches that never draw the missing piece, and a learning log.

| | Rederive | critical-rederive |
|---|---|---|
| Starting point | The codebase's root problem | The lowest relevant fundamental; the code appears at stage 5 |
| Role of the code | The answer to reach | Evidence to validate, then surpass |
| Learning map | Hidden | Visible curriculum; only finding causes and fixes are gated |
| Revealing answers | Never, even on request | On request, marked as assisted; severe defects disclosed immediately |
| Scoring | None | M0-M5 per concept with gates between stages |
| State | `<repo>/.rederive/` | Outside the repository, opt-in |
| Running code | Never | Sandbox only, with approval and isolation checks |
| End | Understanding | Remediation, architectural evolution and transfer |

## License

MIT. See [LICENSE](LICENSE). The Rederive MIT notice is in [NOTICE](NOTICE).
