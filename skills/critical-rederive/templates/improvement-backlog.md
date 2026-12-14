# Improvement backlog

Two uses: the `scan` report shown in chat, and the persistent index `repositories/<id>/findings/public-backlog.md`. Both show public fields only (controlled-disclosure.md). Full records live in `improvements/<ID>/diagnosis.md`.

## Scan report (chat, default)

```markdown
# 학습 백로그: <scope> (<YYYY-MM-DD>, commit <sha>)

## 1. 요약
<2-3 lines: number of findings by domain and severity, overall confidence, coverage in one line. No mechanisms.>

## 2. 즉시 조치가 필요한 결함
<only SKILL.md rule 9 defects: what can happen, where (module), urgency, immediate mitigation. Omit the section when none.>

## 3. 백로그
| ID | 제목 | 영역 | 범위 | 심각도 | 신뢰도 | 선수 지식 | 학습 목표 | 준비 상태 |
|---|---|---|---|---|---|---|---|---|

## 4. 묶음
- 묶음 A: <neutral grouping, e.g. "주문 처리 흐름 약점 3건"> (<IDs>)

## 5. 검토 범위
- 읽은 흐름: <...>
- 검토하지 않은 주요 영역: <...>
- 확인하지 못한 설정: <...>
- 이 범위 밖의 품질은 이 백로그로 판단할 수 없습니다.
- 검토했으나 결함 아님: <count>건 (`scan <scope> full` 또는 `audit`에서 근거 확인)

다음: `/critical-rederive start <scope>`로 이 finding들의 통합 커리큘럼을 시작합니다.
```

`scan <scope> full` uses the v0.2 full layout instead: confirmed defects with triggers, conditional risks, architectural weaknesses, themes with causes, prioritized table with rationale, coverage, "검토했으나 결함 아님" table. Remedies are still not named except for rule-9 defects.

Rules:
- Default 5-10 rows. Lower-value observations go into one "기타 관찰" count or are omitted.
- Never imply that the scope covers the whole system.

## Persistent index (`findings/public-backlog.md`)

```markdown
# Public backlog: <repository id>
Last scan: <YYYY-MM-DD> commit <sha> scope <paths>

| ID | Public title | Domain | Scope | Severity | Confidence | Validation | Learning | Remediation | Prerequisites | Last reviewed |
|---|---|---|---|---|---|---|---|---|---|---|

## Groupings
- 묶음 A: <neutral> (<IDs>)  → cause in systemic-weaknesses.md

## Scans
| Date | Commit | Scope | Coverage note |
|---|---|---|---|
```

`backlog` filters: `domain=`, `severity=`, `confidence=`, `validation=`, `learning=`, `remediation=`, `effort=` (effort, impact and learning value read the records).
