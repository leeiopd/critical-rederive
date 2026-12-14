# Progress template

Rendered by `progress` from `global/mastery.md`, `global/review-queue.md`, the curriculum files and the public backlog. Also the format of `repositories/<id>/progress.md`. Public fields only. Show only sections with data; say "기록 없음" for empty ones. No completion percentages.

```markdown
# 학습 현황 (<YYYY-MM-DD> 기준)

## 1. 커리큘럼 위치
- 커리큘럼: <id> | 현재 개념: <ID name> | 단계: <n>
- 기초 개념: <mastered>/<total relevant> MASTERED (근거는 아래 표)

## 2. 개념별 숙련도
| Concept | 목표 | 현재 | Mark | 상태 | 근거 (한 줄) | Last seen |
|---|---|---|---|---|---|---|

## 3. 대기 중인 평가
- <concept>: <gate>

## 4. finding별 진행
| ID | 제목 | Learning | Remediation | 다음 게이트 |
|---|---|---|---|---|

## 5. 샌드박스 실습
| Exercise | Concept | 상태 | 결과 라벨 |
|---|---|---|---|

## 6. 진화·전이 실습
| Scenario | Finding | 판정 | 평가 |
|---|---|---|---|

## 7. 예정 복습
| Due | Concept | Interval | Reason |
|---|---|---|---|

## 8. 다음 단계
`/critical-rederive <command>`: <reason, neutral>
```
