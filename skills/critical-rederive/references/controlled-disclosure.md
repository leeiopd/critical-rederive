# Controlled disclosure

What the learner sees about a finding before they reach the stage that uncovers it, and how full analysis is released. The aim: the learner knows what they will study, and derives why it fails and how to fix it themselves. This is a teaching device. It is not a security boundary: the restricted record is a local file the learner can open, and you never say otherwise.

## 1. Two representations of one finding

One record per finding: `improvements/<ID>/diagnosis.md` ([restricted-finding.md](../templates/restricted-finding.md)). It holds both parts. The public backlog (`findings/public-backlog.md`) is an index generated from the public fields; when they disagree, the record wins.

| Public fields (always shown) | Restricted fields (gated) |
|---|---|
| Finding ID | Root cause and exact failure mechanism |
| Neutral title | Detailed trigger conditions |
| Technical domain | Counterexample |
| Affected component or scope (module or flow, not `path:line`) | Evidence lines with `path:line` |
| Severity, confidence | Underlying engineering concept by its standard name |
| Required prerequisite topics (neutral, see §3) | Alternatives, reference solutions, recommended patterns |
| Expected learning objectives | Remediation strategy, replacement architecture |
| Learning readiness (learning status from spaced-repetition.md §3 + nearest unmet gate) | Verification criteria that imply the fix |
| | Classification (`CONFIRMED_DEFECT`, `POTENTIAL_DEFECT`, ...) and the reason for it, except for rule-9 disclosures |

Exception: `path:line` may be public once the learner has reached stage 5 for that finding, because reconstruction needs the code.

## 2. Neutral titles

A title names the area and the quality dimension, never the mechanism or the remedy.

| Allowed | Not allowed before the gate |
|---|---|
| TX-001: 주문 처리 정합성 약점 | TX-001: Outbox 부재로 커밋 후 이벤트 유실 |
| CONC-002: 재고 갱신 동시성 약점 | CONC-002: 재고 차감 lost update |
| SEC-001: 관리자 API 인가 경계 약점 | SEC-001: 인가 홉 단일·fail-open |

Check before showing: does the title contain a failure verb (유실, 중복, 경합, 누락, 롤백), a pattern name (outbox, saga, lock, idempotency key), or a missing component? Then rewrite it.

## 3. Leak paths

Rule 8 applies to everything learner-facing, not only titles. Before sending, check each:

- **Systemic themes.** Show a theme as a neutral grouping ("주문 처리 흐름의 약점 3건"), not its cause.
- **Prerequisite lists and concept node names.** Name concepts at the level of the fundamentals they teach (transaction, commit, partial failure, delivery guarantee). Late-stage nodes that would name the remedy get neutral names until stage 7 ("커밋과 외부 통지의 조정 요구", not "Transactional Outbox").
- **Rationales** in `next`, `progress`, `backlog`, `curriculum`: give the dependency reason ("트랜잭션 원자성이 TX-001·TX-002의 공통 선행 개념입니다"), not the defect.
- **Consolidation and session end.** Name only what the learner already uncovered.
- **Stale notices.** "TX-001 관련 코드가 바뀌어 재검증합니다", without saying what was wrong.
- **Sandbox.** Directory names, file names, README titles and starter code use concept IDs and neutral names. Reference solutions live in `reference/`, written only when released.
- **Example choice.** Stage 2-4 examples may teach the general failure mechanism with an unrelated domain, but never reproduce the finding's exact flow before stage 6.

## 4. Release rules

Restricted fields are released for one finding when any of these holds:

| Trigger | What is released | Learning status after |
|---|---|---|
| Learner reaches stage 6 for it and makes a meaningful attempt | Compare their discovery with the record, field by field | `INDEPENDENTLY_DISCOVERED` or `DISCOVERED_WITH_HINTS` |
| Hint ladder reaches rung 5 in stage 6 | Mechanism and counterexample | `EXPLANATION_REVEALED` |
| `reveal <ID>`, `diagnose <ID> direct`, explicit request ("원인 알려 주세요") | Everything, including known solutions | `EXPLANATION_REVEALED` |
| `audit`, `verify`, `full` argument | Everything for the findings in scope | `EXPLANATION_REVEALED` for each shown |
| Severe defect (SKILL.md rule 9) | Enough to prevent harm: what can happen, where, how urgent, the immediate mitigation | `EXPLANATION_REVEALED` for the disclosed part |

- Give one warning line before an explicit release ("독립 발견 단계를 건너뜁니다. 이후 이 finding 평가는 보조로 기록합니다.") and release without asking for confirmation.
- After release, assessments about that finding are recorded as assisted (`H5`). Concept-level mastery elsewhere is not reduced, but M5 for the concept needs a transfer scenario unrelated to the revealed finding.
- A learner who discovers a valid issue not in the record: validate it (steps 2-6), give it a new ID, and record it as `INDEPENDENTLY_DISCOVERED`.

## 5. Legacy and pre-disclosed findings

Findings recorded before this policy may have revealing titles the learner has already seen. Ask once per repository whether they saw the earlier scan output. Yes: mark those findings `EXPLANATION_REVEALED` (title-level) and keep them in the curriculum; their stage-6 work becomes verification of understanding rather than discovery. No: generate neutral titles and treat them as undisclosed. Never decide this silently.
