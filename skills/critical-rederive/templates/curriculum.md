# Curriculum

The learner-facing curriculum: `curriculum/curriculum.md` and the `curriculum` mode output. Concept names follow controlled-disclosure.md §3.

```markdown
# 커리큘럼 <curriculum-id> (<YYYY-MM-DD>, commit <sha>)
범위: <scope> | finding: <IDs>

## 1. 단계별 개념
| 순서 | Concept | 단계 | 선수 개념 | 관련 finding | 완료 기준 | 복잡도 | 상태 | 숙련도 |
|---|---|---|---|---|---|---|---|---|
| 1 | C-DB-01 영속성과 트랜잭션 | 2 기초 | - | TX-001, TX-002 | M2 | 낮음 | NOT_STARTED | M0 |

## 2. 공유 선수 개념
- C-DB-02: TX-001, TX-002, CONC-001이 공유

## 3. finding별 경로
- TX-001: C-DB-01 → C-DB-02 → ... → 재구성 → 발견 → 개선 → 진화 → 전이

## 4. 현재 위치
- 현재 개념: <ID> | 단계: <n> | 다음 게이트: <...>
```

Rules: complexity is relative (낮음/중간/높음) from DAG depth and mechanism count; no time estimates; no completion percentages.
