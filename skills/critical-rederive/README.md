# critical-rederive

작성일: 2026-12-14 · 버전: 0.2.0 (엔지니어링 개선 코칭 추가)

코드베이스를 정답이 아닌 증거로 보고 학습하는 Claude Code 개인 스킬입니다. Rederive의 소크라테스식 재유도 학습에 Principal 수준 코드 리뷰, 아키텍처 검증, 근거 기반 판정, 간격 반복 복습, 개선 코칭(약점 발견 → 우선순위 → 설계 → 검증)을 더했습니다.

## 1. 설치

| 방법 | 명령 | 실행 이름 |
|---|---|---|
| Claude Code 플러그인 | `/plugin marketplace add leeiopd/critical-rederive` 다음 `/plugin install critical-rederive@critical-rederive` | `/critical-rederive:critical-rederive` |
| 개인 스킬로 복사 | 저장소를 받은 뒤 `cp -R skills/critical-rederive ~/.claude/skills/` | `/critical-rederive` |

두 방법을 함께 쓰면 같은 스킬이 두 번 보입니다. 하나만 쓰세요. 비공개 저장소이면 `gh auth login`으로 저장소 접근 권한이 있는 계정이 필요합니다.

## 2. 사용법

`disable-model-invocation: true`라서 Claude가 스스로 실행하지 않습니다. 직접 입력해야 실행됩니다. 인자 없이 실행하면 모드 목록을 보여 줍니다.

| 구분 | 명령 | 용도 |
|---|---|---|
| 학습 | `learn [주제/범위]` | 실제 코드로 소크라테스식 학습 |
| 학습 | `deep-dive [기술 주제]` | 메커니즘 하나를 깊게 다룸 |
| 학습 | `review` | 지난 개념 능동 회상 |
| 학습 | `progress` | 학습 현황 |
| 학습 | `interview [주제]` | 시니어 기술 면접, 종료 후 평가 |
| 학습 | `challenge [범위]` | 장애·설계 문제 풀이 |
| 리뷰 | `audit [범위]` | 좁은 범위 상세 리뷰, finding 전체 형식 |
| 리뷰 | `architecture [범위]` | as-is 아키텍처 재구성 |
| 리뷰 | `redesign [범위]` | 하위 시스템 재설계 훈련 |
| 개선 | `scan [범위]` NEW | 넓은 범위 약점 탐색, 상위 5~10건 개선 백로그, 반복 패턴, 검토 범위 |
| 개선 | `backlog [필터]` NEW | 기록된 백로그 조회(재스캔 안 함). `domain=TX severity=HIGH status=COACHING` 형식 필터 |
| 개선 | `diagnose <ID>` NEW | finding 하나의 메커니즘·조건·반례·근거 진단 |
| 개선 | `coach <ID>` NEW | 10단계 개선 코칭 |
| 개선 | `evaluate <ID>` NEW | 학습자 설계·구현 검토, 원본·대안과 비교 |
| 개선 | `verify <ID>` NEW | 실제 해결 여부 검증. 코드 변경만으로 RESOLVED 처리 안 함 |
| 개선 | `scorecard [범위]` NEW | 10개 차원 품질 점수(0~5, N/A, UNKNOWN), 이전 평가와 비교 |
| 개선 | `next` NEW | 다음 개선 대상 추천(근거 포함) |

모든 명령은 `/critical-rederive`로 시작합니다.

## 3. 구성

| 경로 | 내용 |
|---|---|
| `SKILL.md` | 필수 규칙 10개, 명령 해석, 모드 표, 세션 시작, 검증 10단계 요약, 모드별 절차 |
| `references/evidence-validation.md` | 근거 태그, 10단계 상세, 분류 9종과 경계, finding ID 접두어, 출처 우선순위 |
| `references/quality-assessment.md` NEW | scan 방법, 추가 탐색 영역(정확성·성능·프레임워크·유지보수성), 품질 점수 기준 |
| `references/prioritization.md` NEW | 기술 영향·학습 가치·노력·긴급도, 정렬 규칙, 근거 작성 형식 |
| `references/systemic-analysis.md` NEW | 지역 결함과 시스템적 약점 구분, 학습 테마 기록 |
| `references/improvement-coaching.md` NEW | 코칭 10단계별 산출물과 완료 조건, 상태 전이, evaluate |
| `references/regression-validation.md` NEW | 전후 비교 축, 결과 5종, 테스트 상태 표기 |
| `references/learning-methodology.md` | 학습 지도, 항목 진행 |
| `references/socratic-questioning.md` | 질문 단계, 힌트 사다리, 답변 처리 |
| `references/code-review.md` | 리뷰 우선순위, 오탐 방지, 심각도, audit 보고 형식 |
| `references/backend-review-checklist.md` | 도메인별 점검 질문 |
| `references/architecture-review.md` | 아키텍처 재구성과 재설계 |
| `references/assessment-rubric.md` | 학습자 숙련도 0~5 |
| `references/spaced-repetition.md` | 저장 구조, finding 상태 12종, stale 처리, 복습 간격 |
| `templates/` | technical-finding, improvement-finding NEW, improvement-backlog NEW, coaching-session NEW, quality-scorecard NEW, before-after-review NEW, architecture-map, learning-session, progress |
| `examples/` | 기존 3개 + transaction-improvement NEW, concurrency-improvement NEW, architecture-improvement NEW |
| `tests/` | behavioral-scenarios(15개), improvement-coaching-scenarios NEW(15개) |

## 4. 개선 백로그 형식

- ID는 `<접두어>-<세 자리 번호>`입니다. 접두어는 `CORR` `TX` `DB` `CONC` `DIST` `ARCH` `PERF` `FW` `SEC` `MAINT` `OPS` 중 하나입니다. 번호는 재사용하지 않습니다.
- 분류는 9종입니다: `VERIFIED_CORRECT`(백로그 제외), `VALID_TRADEOFF`, `TECHNICAL_DEBT`, `ANTI_PATTERN`, `ARCHITECTURAL_WEAKNESS`, `KNOWLEDGE_GAP`, `CONFIRMED_DEFECT`, `POTENTIAL_DEFECT`, `UNVERIFIED`.
- 상태는 12종입니다: `DISCOVERED` → `NEEDS_VERIFICATION`/`VERIFIED` → `COACHING` → `DESIGN_PROPOSED` → `DESIGN_REVIEWED` → `IMPLEMENTED` → `VALIDATION_PENDING` → `RESOLVED`, 그리고 `DEFERRED`, `ACCEPTED_RISK`, `STALE`. `RESOLVED`는 `verify`만 설정합니다.
- 표 열: ID, Finding, Severity, Confidence, Impact, Learning Value, Effort, Status.
- 우선순위는 점수를 곱해 계산하지 않습니다. 규칙(보안·정합성 우선, 신뢰도, 의존 관계, 학습 가치, 준비도)과 근거 문장으로 정합니다.

## 5. 학습 기록

- 기본 위치는 `~/.claude/critical-rederive-data/`입니다. 분석 대상 저장소에는 아무것도 쓰지 않습니다.
- 첫 세션에서 저장 여부를 묻고, 동의한 뒤에만 디렉터리를 만듭니다. 저장하지 않아도 모든 명령을 쓸 수 있습니다. 다만 `backlog`, `next`, ID 기반 명령은 같은 세션 안의 결과만 다룹니다.
- 저장소별로 `improvement-backlog.md`(색인), `improvements/<ID>/`(진단·설계·검증·코칭 로그), `quality-scorecard.md`, `systemic-weaknesses.md`를 둡니다. finding 원본은 `improvements/<ID>/diagnosis.md` 하나입니다.
- 저장소 ID는 `<폴더명>-<git toplevel 실제 경로의 sha256 앞 12자리>`입니다.
- 비밀값·고객 데이터·운영 호스트·긴 코드 발췌는 저장하지 않습니다.
- 복습 간격은 1·3·7·14·30일 고정 사다리입니다. FSRS나 SM-2가 아닙니다.

## 6. 원본 Rederive와 다른 점

| 항목 | Rederive | critical-rederive |
|---|---|---|
| 코드의 위치 | 학습자가 도달할 정답 | 불변식으로 검증할 증거 |
| 학습 지도 | 설계 결정 목록 | 검증된 finding에 연결된 학습 항목 |
| 답 공개 | 요청해도 공개 안 함 | 명시 요청 시, 또는 힌트 4단계 뒤에도 진전이 없을 때 공개. 심각한 보안·정합성 결함은 즉시 공개 |
| 평가 | 점수 없음 | 학습자 숙련도 0~5, 코드 품질 점수 0~5를 따로 운영 |
| 결과물 | 이해 | 이해 + 개선 백로그, 개선 설계, 전후 검증 |
| 상태 저장 | `<repo>/.rederive/` | 저장소 밖, 동의 후 |
| 코드 실행 | 금지 | 승인 시 로컬 실험 허용, 테스트 상태 4단계 구분 |
| 모드 | 1개 | 17개 |
| 보조 스크립트 | `history.sh`, `structure.py`(Java/Kotlin 미지원) | 없음. 읽기 전용 `git`·`grep` 명령만 안내 |
| 마무리 | 결과 카드, X 공유 링크 | 지식 정리, 상태 갱신, 복습 일정 |

## 7. 출처와 라이선스

이 스킬은 Rederive를 참고해 새로 작성했습니다. 원본 코드나 스크립트는 포함하지 않았고, 학습 방식(근본 문제에서 시작, 제약을 하나씩 추가, 한 메시지 한 질문, 막힐 때 선택지 제시, 빠진 조각을 그리지 않는 스케치, 항목 뒤 코드 위치 안내, 학습 로그)을 차용했습니다.

- 원본: https://github.com/EricJujianZou/rederive
- 참고한 커밋: `f8f4629de73a04ba23f40fe4659b629364fa47e9` (2026-11-19, plugin.json 버전 0.1.0, 태그 없음)
- 원본 라이선스 전문:

```
MIT License

Copyright (c) 2026 Eric Zou

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

공개 범위: 개인 저장소(https://github.com/leeiopd/critical-rederive)
