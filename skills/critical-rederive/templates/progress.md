# Progress template

Rendered by `progress` mode from `global/mastery.md`, `global/review-queue.md` and the repository's `progress.md` / `improvement-backlog.md`. Also the format of the persistent `repositories/<id>/progress.md`. Show only sections with data; say "기록 없음" for empty ones.

```markdown
# 학습 현황 (<YYYY-MM-DD> 기준)

## 1. 학습한 주제
| Concept | Domain | Level | Mark | Last seen | Repo |
|---|---|---|---|---|---|

## 2. 검증된 이해 (level 4 이상, unassisted)
- <concept>: <evidence line>

## 3. 약한 개념
| Concept | Level | Misconception | Last seen |
|---|---|---|---|

## 4. 남은 학습 기회
| Finding ID | Class | Severity | Status (from the backlog) |
|---|---|---|---|

## 5. 최근 평가
| Date | Mode | Concept | Score | Mark |
|---|---|---|---|---|

## 6. 추천 다음 주제
1. <topic>: <reason: weak, prerequisite of X, high-impact finding>

## 7. 예정 복습
| Due | Concept | Interval | Reason |
|---|---|---|---|
```

Keep recommendations to three. Base them on records, not on guesses about the learner.
