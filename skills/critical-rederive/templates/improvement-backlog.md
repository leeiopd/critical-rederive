# Improvement backlog

Two uses: the `scan` report shown in chat, and the persistent index `repositories/<id>/improvement-backlog.md`. The index holds only the table and theme list; full records live in `improvements/<ID>/diagnosis.md`.

## Scan report (chat)

```markdown
# 개선 백로그: <scope> (<YYYY-MM-DD>, commit <sha>)

## 1. 요약
<2-3 lines: the most important result, overall confidence, coverage in one line>

## 2. 확인된 결함 (CONFIRMED_DEFECT)
<ID: trigger, impact, and the verification criterion that would prove it fixed; severe security/data-integrity first>

## 3. 조건부 위험 (POTENTIAL_DEFECT, UNVERIFIED)
<ID: what condition would make it real, and how to check>

## 4. 아키텍처 약점 (ARCHITECTURAL_WEAKNESS)
<ID: structural property and its concrete cost>

## 5. 반복되는 시스템적 패턴
<THEME-n: shared cause, member IDs>

## 6. 우선순위 백로그
| ID | Finding | Severity | Confidence | Impact | Learning Value | Effort | Status |
|---|---|---|---|---|---|---|---|
| CONC-001 | 재고 차감 lost update | HIGH | HIGH | 4 | 4 | S | VERIFIED |

Priority rationale:
1. CONC-001: <rule and reason>

## 7. 추천 코칭 순서
1. <ID or THEME>: <why first>

## 8. 검토 범위
- 읽은 흐름과 파일: <...>
- 검토하지 않은 주요 영역: <...>
- 확인하지 못한 설정: <production/environment settings>
- 이 범위 밖의 품질은 이 백로그로 판단할 수 없습니다.

## 9. 검토했으나 결함 아님
| 항목 | Class | 근거 |
|---|---|---|
```

Rules:
- Name no remedies in the scan report (themes included): alternatives live in the record so that `coach` can still ask. The exception is the remediation direction for a severe defect under SKILL.md rule 8.
- Default 5-10 rows. Lower-value observations go into one "기타 관찰" line or are omitted.
- `Impact` is technical impact 0-5. Business impact goes in the record and in the summary when it changes the order.
- Never imply that the scope covers the whole system.

## Persistent index

```markdown
# Improvement backlog: <repository id>
Last scan: <YYYY-MM-DD> commit <sha> scope <paths>

| ID | Finding | Domain | Severity | Confidence | Impact | Learning Value | Effort | Urgency | Status | Last reviewed |
|---|---|---|---|---|---|---|---|---|---|---|

## Themes
- THEME-1: <cause> (<IDs>)

## Scans
| Date | Commit | Scope | Coverage note |
|---|---|---|---|
```

`backlog` filters on the index columns: `domain=`, `severity=`, `confidence=`, `impact>=`, `learning>=`, `effort=`, `status=`. Business-impact filtering reads the records.
