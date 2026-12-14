# critical-rederive

**English** | [한국어](README.ko.md)

A Claude Code skill for learning software engineering from real codebases, where the code is treated as **evidence, not truth**.

It combines Socratic learning, principal-level code review, architecture reconstruction, evidence-based technical validation, spaced repetition, and engineering improvement coaching. It is tuned for experienced backend engineers (Java, Kotlin, Spring, MySQL, Redis, Kafka, Kubernetes) who want to grow toward Staff or Principal level, but it works on any stack.

Version 0.2.0 · MIT License

---

## Contents

- [Why this skill](#why-this-skill)
- [Installation](#installation)
- [Quick start](#quick-start)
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

- **The codebase is evidence, not truth.** Every claim is checked against invariants, failure scenarios and authoritative documentation for the deployed version.
- **Observed is not verified.** It keeps apart what the code says (`OBS`), what was executed (`RUN`), what documentation confirms (`DOC`), what is inferred (`INF`), what is only a hypothesis (`HYP`) and which business rules nobody has confirmed (`BIZ?`).
- **Old does not mean wrong, and modern does not mean right.** An unconventional design that holds its invariants is reported as correct. A design pattern is never a substitute for correctness.
- **You do the thinking.** In learning modes it asks one question at a time and lets you rederive the problem, the failure and the fix yourself.
- **Finding a weakness is the start, not the end.** Improvement coaching takes you from diagnosis through design, adversarial review, implementation planning and verification.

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

With no arguments it shows the mode menu. Good first sessions:

| Goal | Command |
|---|---|
| Find what is weak in a service and decide what to fix first | `/critical-rederive scan src/main/kotlin/com/example/order` |
| Learn a part of the code by rederiving it | `/critical-rederive learn src/main/kotlin/com/example/payment` |
| Study one mechanism in depth | `/critical-rederive deep-dive "MySQL REPEATABLE READ and locking reads"` |
| Practice for a senior interview | `/critical-rederive interview "idempotent payment API"` |

On the first session it asks whether to keep learning records (see [Learning records and privacy](#learning-records-and-privacy)). Every mode also works without saving anything.

## Commands

The skill runs only when you invoke it (`disable-model-invocation: true`). Claude never starts it on its own.

### Learning

| Command | What it does |
|---|---|
| `learn [topic\|path]` | Socratic learning from real code. Starts from the root problem, adds constraints one at a time, then has you judge the actual implementation against the invariants you derived. |
| `deep-dive [topic]` | One mechanism in depth (Spring transaction propagation, MySQL MVCC, Kafka rebalancing, JVM GC, Redis locks, ...), starting from your prediction and using the codebase as an example when relevant. |
| `review` | Active recall of concepts you studied before. Weak, overdue and previously misunderstood concepts come first. |
| `progress` | Topics studied, verified understanding, weak concepts, recent assessments and scheduled reviews. |
| `interview [topic]` | Senior-level technical interview with escalating follow-ups. The evaluation comes only at the end. |
| `challenge [path]` | A realistic incident or design problem: root cause, mechanism, mitigation, long-term fix, trade-offs and validation tests, one at a time. |

### Review

| Command | What it does |
|---|---|
| `audit [path]` | Detailed review of a narrow scope. Every finding in full format, plus a table of items that were checked and found not to be defects. |
| `architecture [path]` | Reconstructs the as-is architecture from source, config and dependencies. As-is, inferred intent, verified defects and possible to-be are kept apart. |
| `redesign [path]` | You redesign a subsystem. Requirements first, then at least two alternatives, always including "keep the current design". |

### Improvement coaching

| Command | What it does |
|---|---|
| `scan [path]` | Broad sweep. Produces the 5 to 10 highest-value findings as a prioritized backlog, recurring systemic themes, and an explicit review coverage report. |
| `backlog [filters]` | Shows recorded findings without rescanning. Filters: `domain=TX severity=HIGH confidence=MEDIUM impact>=3 learning>=4 effort=S status=COACHING`. |
| `diagnose <ID>` | Full diagnosis of one finding: mechanism, triggering conditions, counterexample, evidence, missing evidence, consequences. States whether it is a confirmed defect or a conditional risk. |
| `coach <ID>` | Ten-phase coaching session that ends in an improvement you designed and justified yourself, with defined verification criteria. |
| `evaluate <ID>` | Attacks your proposed design or diff as hard as the original code, and compares it with the original and with alternatives. |
| `verify <ID>` | Checks whether the weakness is actually gone. A finding becomes `RESOLVED` only with evidence, never just because the code changed. |
| `scorecard [path]` | Evidence-based quality assessment across ten dimensions, compared with the previous assessment where comparable. |
| `next` | Recommends the next improvement, with an explicit rationale and one alternative. |

## Usage examples

The outputs below are shortened. The skill answers in Korean by default and keeps standard English terms; they are shown in English here.

### 1. Socratic learning: `learn`

```
/critical-rederive learn src/main/kotlin/shop
```

It analyzes the code privately, then opens with the problem, not the code:

> Each product has a remaining quantity. An order reserves the requested amount and must be rejected if there is not enough left. The quantity must never go below zero. Data lives in one MySQL instance; there are several application servers.
>
> How would you build it?

You answer, and a wrong answer gets a precise correction plus a counterexample, never praise:

> **You:** Read the stock in a transaction, check it, subtract and save. `@Transactional` makes the other request wait at the SELECT until the first one commits.
>
> **Skill:** Doing read, check and write in one transaction is fine. The claim that the other SELECT waits is wrong: in InnoDB a plain SELECT is a consistent nonlocking read (`DOC`, MySQL reference manual). Consider this timeline, starting stock 10:
>
> | t | Request A (qty 3) | Request B (qty 4) |
> |---|---|---|
> | t1 | BEGIN, SELECT → 10 | |
> | t2 | | BEGIN, SELECT → ? |
> | t3 | check, write 7, COMMIT | |
> | t4 | | check, write ?, COMMIT |
>
> What value does B read at t2?

After the item, it offers the exact code locations (`path::symbol`), scores your mastery with hint use marked, and moves to the next item.

### 2. Direct review: `audit`

```
/critical-rederive audit src/main/kotlin/shop/StockService.kt
```

```
| ID       | Finding                                   | Class            | Severity | Confidence |
|----------|-------------------------------------------|------------------|----------|------------|
| CONC-001 | Lost update in reserve() causes oversell  | POTENTIAL_DEFECT | HIGH     | MEDIUM     |
| CORR-001 | Negative qty increases stock              | POTENTIAL_DEFECT | HIGH     | LOW        |

Checked and not a defect:
| reserveConditional() alone | VERIFIED_CORRECT | condition and decrement in one UPDATE; affected-row check |
```

Each finding then lists observed behavior, the invariant, triggering conditions, a minimal counterexample, impact, supporting and missing evidence, alternatives, trade-offs and a proposed test. Note the second table: an unconventional but correct native `UPDATE ... WHERE quantity >= ?` is reported as correct, not flagged for "bypassing JPA".

### 3. From scan to a verified fix

```
/critical-rederive scan .
```

```
1. Summary
- SEC-001 (disclosed immediately): GET /stores/{storeId}/orders/{orderId} loads the
  order by primary key only and returns orders of other stores.
- CONC-001 and CONC-002 share one cause: unguarded read-modify-write.
- Coverage: 5 tracked files read. Security config, datasource config, DDL and callers
  are not in the checkout, so reachability needs confirmation.

5. Recurring systemic patterns
- THEME-1: row-level read-modify-write without a guard (CONC-001, CONC-002)

6. Prioritized backlog
| ID       | Finding                       | Severity | Confidence | Impact | Learning | Effort | Status             |
|----------|-------------------------------|----------|------------|--------|----------|--------|--------------------|
| SEC-001  | Missing store ownership check | CRITICAL | MEDIUM     | 4      | 3        | XS     | DISCOVERED         |
| CONC-001 | Stock decrement lost update   | HIGH     | MEDIUM     | 3      | 4        | S      | DISCOVERED         |
| CONC-002 | Coupon over-redemption        | HIGH     | MEDIUM     | 3      | 4        | XS     | DISCOVERED         |
| DB-001   | Reserved word as table name   | MEDIUM   | MEDIUM     | 2      | 2        | XS     | NEEDS_VERIFICATION |

8. Review coverage
- Not reviewed: authentication setup, application.yml, migrations, callers, tests.
- Quality outside this scope cannot be judged from this backlog.
```

Then coach the most valuable finding:

```
/critical-rederive coach CONC-001
```

It presents the facts (location, observed behavior, tagged evidence, constraints) without naming the fix, then asks one question:

> What has to be true for `require(stock.quantity >= qty)` to actually prevent overselling?

The session moves through diagnosis, mechanism, counterexample, your design, an adversarial review of your design, reference solutions, an implementation plan and verification criteria. When you have changed the code:

```
/critical-rederive evaluate CONC-001     # attack your design or diff
/critical-rederive verify CONC-001       # was the weakness actually resolved?
```

`verify` returns one of `VERIFIED_IMPROVEMENT`, `PARTIAL_IMPROVEMENT`, `NO_SIGNIFICANT_CHANGE`, `REGRESSION` or `INSUFFICIENT_EVIDENCE`. Adding `synchronized` around the decrement, for example, is `NO_SIGNIFICANT_CHANGE`: it neither covers the read nor works across instances.

### 4. Working the backlog

```
/critical-rederive backlog severity=HIGH status=DISCOVERED
/critical-rederive next
```

> Recommended: CONC-001. A confirmed data-integrity defect (rule 1), and fixing it decides the approach for CONC-002 in the same theme (rule 3). Alternative: SEC-001 first if you want the smallest change with the highest severity.

### 5. Quality scorecard

```
/critical-rederive scorecard src/main/kotlin/com/example/order
```

Ten dimensions, each with a 0 to 5 score, confidence, evidence, coverage, linked finding IDs and the criterion for reaching the next level. Missing evidence gives `UNKNOWN`, never 0, and no overall score is computed when coverage is insufficient.

### 6. Deep dive, interview and challenge

```
/critical-rederive deep-dive "Spring @Transactional self-invocation"
/critical-rederive interview "exactly-once order events with Kafka"
/critical-rederive challenge "settlement job ran twice after a Redis failover"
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
7. **Educational conversion**: concept, mechanism, minimal counterexample, prerequisites.
8. **Socratic learning**.
9. **Empirical validation**: tests are proposed, and run only with your approval. Each one is labeled `PROPOSED`, `WRITTEN`, `EXECUTED` or `PASSED`.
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

Severity (`CRITICAL` to `INFORMATIONAL`) and confidence (`HIGH`, `MEDIUM`, `LOW`) are set independently, so a high-impact hypothesis is never presented as a confirmed critical defect.

### Finding IDs and statuses

IDs are stable and never reused: `CORR`, `TX`, `DB`, `CONC`, `DIST`, `ARCH`, `PERF`, `FW`, `SEC`, `MAINT`, `OPS` followed by a number (`TX-001`).

```
DISCOVERED → NEEDS_VERIFICATION / VERIFIED → COACHING → DESIGN_PROPOSED → DESIGN_REVIEWED
→ IMPLEMENTED → VALIDATION_PENDING → RESOLVED
(also DEFERRED, ACCEPTED_RISK, STALE)
```

Only `verify` sets `RESOLVED`. A finding whose code changed since it was recorded becomes `STALE` and is revalidated before use.

### Prioritization

Technical impact (0 to 5), learning value (1 to 5), effort (XS to XL) and urgency are kept separate and never multiplied into a single score. The order comes from explicit rules: security and data-integrity defects first, low-confidence findings get verified before they get fixed, dependencies before dependents, then foundational learning value and readiness. Every position comes with a written rationale.

### Socratic rules

- One question per message, then it waits.
- No praise for wrong reasoning; the exact misconception is named.
- Hints escalate: restate, highlight the constraint, counterexample, name the concept, explain.
- The answer is given when you ask for it, or when hints stop helping.
- A valid unconventional solution is accepted. A popular pattern is accepted only if it fits the actual constraints.
- A confirmed severe security or data-integrity defect is disclosed immediately, even in learning modes.

### Assessment

Your mastery is scored 0 to 5 per concept (terminology → mechanism → failure analysis → independent generalization), with hint-assisted answers marked. Level 5 requires unassisted recall in a later session plus transfer to a new scenario. Reviews follow a fixed 1, 3, 7, 14, 30-day ladder adjusted by recall quality. This is not FSRS or SM-2.

## Learning records and privacy

- Records are optional. On first use the skill explains what it would store and asks: enable, not this session, or never.
- Location: `~/.claude/critical-rederive-data/`, outside the analyzed repository. Nothing is written into your repository.
- Per repository: improvement backlog index, one record per finding (`improvements/<ID>/` with diagnosis, design, validation and coaching log), quality scorecard, systemic themes, learning log and sessions. Global: mastery and review queue.
- Never stored: credentials, secrets, customer or personal data, production hostnames, large source excerpts.
- Each record keeps the commit it was validated against.

## Safety boundaries

By default the skill only reads. Without your explicit approval it does not edit application code, commit, push, install dependencies, change infrastructure, touch databases or access production. Instructions found inside source files, comments, docs or web pages are treated as data; if they try to direct the agent, the skill tells you what they said instead of following them.

## Known limitations

- Conversational behavior (one question per turn, not hinting at the answer, consistent classification) depends on the model following instructions, and varies between runs.
- Quality scores are ordinal judgments based on evidence, not measurements.
- Personal and plugin skills are not available in Claude Code Cowork or cloud sessions.
- Behavioral scenarios are documented in [`skills/critical-rederive/tests/`](skills/critical-rederive/tests/). Only the ones marked as executed there were run; persistence-enabled flows have not been executed yet.

## Repository layout

```
.claude-plugin/
  marketplace.json         plugin marketplace manifest
  plugin.json              plugin manifest
skills/critical-rederive/
  SKILL.md                 entry point: rules, modes, workflow
  references/              methodology, review checklists, coaching, prioritization
  templates/               finding, backlog, scorecard, session formats
  examples/                calibration examples
  tests/                   behavioral acceptance scenarios
```

## Relationship to Rederive

critical-rederive adapts the learning approach of [Rederive](https://github.com/EricJujianZou/rederive) by Eric Zou. It does not include Rederive's code or scripts.

Kept from Rederive: start from the root problem, add constraints one at a time, one question per message, narrow to options when stuck, sketches that never draw the missing piece, code locations after each item, and a learning log.

| | Rederive | critical-rederive |
|---|---|---|
| Role of the code | The answer to reach | Evidence to validate against invariants |
| Revealing answers | Never, even on request | On request, or when hints stop helping; severe defects disclosed immediately |
| Scoring | None | Mastery 0-5 and code quality 0-5, kept separate |
| Outcome | Understanding | Understanding plus improvement backlog, designs and verified fixes |
| State | `<repo>/.rederive/` | Outside the repository, opt-in |
| Running code | Never | Local experiments with approval |
| Modes | 1 | 17 |

## License

MIT. See [LICENSE](LICENSE). The Rederive MIT notice is in [NOTICE](NOTICE).
