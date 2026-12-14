# Public finding

The learner-facing view of one finding before its restricted fields are released (controlled-disclosure.md). Used in `start`, `scan`, `backlog`, `progress`, `curriculum`.

Table row:

```markdown
| ID | 제목 | 영역 | 범위 | 심각도 | 신뢰도 | 선수 지식 | 학습 목표 | 준비 상태 |
|---|---|---|---|---|---|---|---|---|
| TX-001 | 주문 처리 정합성 약점 | TX | 주문 생성 흐름 | MEDIUM | HIGH | 트랜잭션, 부분 실패 | 커밋 경계와 외부 통지 판단 | PREREQUISITES_PENDING (C-DB-01 M0) |
```

Rules:
- No mechanism, trigger, counterexample, `path:line`, pattern name or remedy (controlled-disclosure.md §1-3).
- Readiness = learning status (`PREREQUISITES_PENDING`, not concept states like `NOT_STARTED`) + the nearest unmet gate.
- No classification column and no reason for the classification.
- A severe defect (SKILL.md rule 9) is shown in a separate block above the table with: what can happen, where (module), urgency, immediate mitigation.
