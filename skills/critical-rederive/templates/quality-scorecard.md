# Quality scorecard

Output of `scorecard` and the persistent `quality-scorecard.md`. Scores are ordinal judgments of code quality (품질 점수), not measurements, and unrelated to learner mastery. Rubric and rules: references/quality-assessment.md §3.

```markdown
# 기술 품질 평가: <scope> (<YYYY-MM-DD>, commit <sha>)

📌 참고: 점수는 근거에 기반한 순서형 판단입니다. 객관적 측정값이 아닙니다.

## 1. 요약
<2 lines: strongest and weakest dimensions with evidence; whether an overall score is given>

## 2. 차원별 평가
| Dimension | Score | Confidence | Evidence | Coverage | Findings | To reach next level |
|---|---|---|---|---|---|---|
| Functional correctness | 3 | MEDIUM | <one line> | <flows read> | CORR-001 | <criterion> |
| Data consistency | | | | | | |
| Concurrency safety | | | | | | |
| Architecture | | | | | | |
| Performance | UNKNOWN | - | 측정 없음 | - | - | <measurement to run> |
| Security | | | | | | |
| Reliability | | | | | | |
| Maintainability | | | | | | |
| Testability | | | | | | |
| Observability | | | | | | |

## 3. 종합 점수
<"종합 점수 산정 안 함: <reason>" unless every dimension has MEDIUM+ confidence and comparable coverage>

## 4. 이전 평가와 비교
| Dimension | Before (date, sha) | After | Change basis (evidence / coverage) |
|---|---|---|---|

## 5. 검토 범위와 한계
- 읽은 범위:
- 읽지 않은 범위:
- 확인하지 못한 설정·런타임 근거:
```

Persistent file: keep the latest scorecard on top and append a history row per assessment: date, commit, scope, scores.
