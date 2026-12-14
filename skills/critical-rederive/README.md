# critical-rederive

작성일: 2026-12-14 · 버전: 0.3.1 (기본 실행: start/resume 자동 판단)

코드베이스를 정답이 아닌 증거로 보고 학습하는 Claude Code 개인 스킬입니다. 기본 학습 흐름은 커리큘럼 우선입니다. 기초 개념, 내부 메커니즘, 단계별 구현 모델을 먼저 익히고, 그다음 현재 코드를 재구성합니다. 이어서 약점을 직접 찾고, 샌드박스에서 개선하고, 현재 구조 너머의 설계와 다른 영역으로의 전이까지 진행합니다. 직접 코드 리뷰(`audit`), 아키텍처 검증, 개선 백로그, 근거 기반 판정, 간격 반복 복습은 그대로 있습니다.

## 1. 설치

| 방법 | 명령 | 실행 이름 |
|---|---|---|
| Claude Code 플러그인 | `claude plugin install critical-rederive --marketplace leeiopd/critical-rederive` (2.1.275 이상) | `/critical-rederive:critical-rederive` |
| 개인 스킬로 복사 | 저장소를 받은 뒤 `cp -R skills/critical-rederive ~/.claude/skills/` | `/critical-rederive` |

두 방법을 함께 쓰면 같은 스킬이 두 번 보입니다. 하나만 쓰세요.

## 2. 사용법

`disable-model-invocation: true`라서 Claude가 스스로 실행하지 않습니다. 직접 입력해야 실행됩니다. 인자 없이 `/critical-rederive`만 입력하면 현재 저장소를 감지해, 기록이 없으면 `start`, 학습 기록이 있으면 `resume`을 실행합니다. 경로만 주면 그 범위로 같은 동작을 합니다. 모드 목록은 `help`로 봅니다.

| 구분 | 명령 | 용도 |
|---|---|---|
| 커리큘럼 | `start [범위]` NEW | 코드 분석, 공개 백로그, 통합 커리큘럼, 로드맵, 첫 수업 |
| 커리큘럼 | `curriculum` NEW | 통합 커리큘럼(선수 관계, 관련 finding, 완료 기준, 상대 복잡도, 진행) |
| 커리큘럼 | `roadmap` NEW | 단계 0~9 전체 여정 |
| 커리큘럼 | `learn [개념 ID/주제]` 변경 | 커리큘럼 수업 시작·재개. 아는 개념도 빠른 회상 확인 |
| 커리큘럼 | `next` 변경 | 선수 관계·숙련도·대기 평가·복습 기준 다음 단계 추천. 심각도만으로 고르지 않음 |
| 커리큘럼 | `lab [개념 ID]` NEW | 샌드박스 실습 생성·재개 |
| 커리큘럼 | `assess [개념 ID]` NEW | 게이트 평가. 힌트 사용은 따로 기록 |
| 커리큘럼 | `resume` NEW | 마지막 수업 위치 복원 |
| 커리큘럼 | `evolve [ID/범위]` NEW | 바뀐 요구 아래 현재 구조 너머의 설계 |
| 커리큘럼 | `progress`, `review` | 학습 현황, 능동 회상과 전이 |
| 결함·개선 | `scan [범위] [full]` 변경 | 약점 탐색. 기본은 공개 항목만 |
| 결함·개선 | `backlog [필터] [full]` 변경 | 공개 백로그와 학습 준비 상태 |
| 결함·개선 | `diagnose <ID> [direct]` 변경 | 기본은 안내형 진단. `direct`면 바로 전체 진단 |
| 결함·개선 | `reveal <ID>` NEW | 전체 분석과 알려진 해법 공개. 이후 평가는 보조로 기록 |
| 결함·개선 | `coach <ID>` 변경 | 개선 코칭. 선수 게이트를 통과해야 시작, 구현은 샌드박스 |
| 결함·개선 | `evaluate <ID>`, `verify <ID>`, `scorecard [범위]` | 설계 검토, 실제 코드 해결 검증, 품질 점수 |
| 리뷰 | `audit [범위]` | 직접 리뷰. 게이트와 질문 없이 전체 공개 |
| 리뷰 | `architecture`, `redesign`, `deep-dive`, `interview`, `challenge` | 기존과 같음 |

모든 명령은 `/critical-rederive`로 시작합니다.

## 3. 학습 단계

| 단계 | 내용 | 진입 게이트 |
|---|---|---|
| 0 | 코드 분석(비공개), 공개 백로그와 제한 기록 | `start`/`scan` |
| 1 | 모든 finding을 묶은 선수 지식 DAG | 단계 0 완료 |
| 2 | 기초 개념 | 커리큘럼 생성 |
| 3 | 내부 메커니즘, 동작 예측 | 선수 개념 M2 |
| 4 | 단순 모델부터 단계별 구현 진화 | 메커니즘 M3 |
| 5 | 현재 코드 재구성 | 필수 선수 개념 M3 |
| 6 | 약점 독립 발견 | 관련 메커니즘 M4 추론 |
| 7 | 개선 설계와 샌드박스 구현 | 약점 이해 |
| 8 | 현재 구조 너머의 설계 | 개선 설계 완료 |
| 9 | 낯선 맥락으로의 전이 | 단계 8 완료, M5 판정 |

숙련도는 M0(모름), M1(용어), M2(목적), M3(메커니즘), M4(장애 추론), M5(독립 판단·전이)입니다. M5는 처음 배운 세션 다음 세션에서, 새 맥락의 전이로만 인정합니다.

## 4. 공개 범위 규칙

- 학습 모드에서는 finding의 ID, 중립 제목, 영역, 범위, 심각도, 신뢰도, 선수 지식, 학습 목표, 준비 상태만 보입니다.
- 원인, 실패 메커니즘, 발생 조건, 반례, 해법 패턴은 해당 단계에 도달하거나 `reveal`, `audit`, `diagnose <ID> direct`, `full`로 요청할 때 공개합니다.
- 테마 이름, 개념 이름, 추천 근거, 샌드박스 파일 이름도 같은 규칙을 따릅니다.
- 심각한 보안·데이터 정합성 결함은 학습 순서와 관계없이 즉시 알립니다.
- 이 구분은 학습 장치입니다. 기록 파일은 로컬에 있어 직접 열어 볼 수 있습니다.

## 5. 샌드박스

- 위치: `~/.claude/critical-rederive-sandbox/<저장소 ID>/<커리큘럼 ID>/<개념 ID>/`. 처음 `lab`에서 동의를 받습니다.
- 회사 코드를 복사하지 않고 합성 예제를 씁니다. 비밀값·운영 설정·고객 데이터는 넣지 않습니다.
- 실행 전에 격리 조건(운영 자격 증명 없음, 파일·네트워크 범위, 의존성 설치 없음, 자원 제한)을 확인합니다. 하나라도 확인하지 못하면 실행하지 않고 명령만 안내합니다.
- 디렉터리를 나눈 것은 보안 격리가 아닙니다.
- 샌드박스 테스트 통과는 학습 상태(`SANDBOX_VALIDATED`)만 바꿉니다. 실제 코드의 `RESOLVED`는 `verify`만 설정합니다.

## 6. 상태와 기록

- finding 상태는 세 가지를 따로 기록합니다.
  - 검증: `DISCOVERED`, `NEEDS_VERIFICATION`, `VERIFIED`, `STALE`
  - 학습: `PREREQUISITES_PENDING`부터 `LEARNING_COMPLETED`까지 14종
  - 실제 코드 개선: `UNCHANGED`, `PROPOSED`, `IMPLEMENTED_IN_APPLICATION`, `VALIDATION_PENDING`, `RESOLVED`, `DEFERRED`, `ACCEPTED_RISK`
- 개념 상태는 `NOT_STARTED`부터 `NEEDS_REINFORCEMENT`까지 8종입니다.
- 기록 위치는 `~/.claude/critical-rederive-data/`입니다. 저장소별로 `curriculum/`, `findings/public-backlog.md`, `improvements/<ID>/`, `sessions/current-session.md`, `exercises/`, `evolution/`을 둡니다. finding 원본은 `improvements/<ID>/diagnosis.md` 하나입니다.
- v0.2 기록(`improvement-backlog.md`, 단일 `Status`)은 첫 세션에서 변환합니다. 원본 파일은 지우지 않습니다.
- 첫 세션에서 저장 여부를 묻고, 동의한 뒤에만 디렉터리를 만듭니다. 저장하지 않으면 `resume`을 쓸 수 없습니다.
- 비밀값·고객 데이터·운영 호스트·긴 코드 발췌는 저장하지 않습니다. 복습 간격은 1·3·7·14·30일 고정 사다리입니다.

## 6.1 원본 Rederive와 다른 점

| 항목 | Rederive | critical-rederive |
|---|---|---|
| 시작점 | 코드베이스의 근본 문제 | 가장 낮은 관련 기초 개념. 코드는 단계 5에서 등장 |
| 코드의 위치 | 학습자가 도달할 정답 | 불변식으로 검증하고 넘어설 대상 |
| 학습 지도 | 숨긴 설계 결정 목록 | 공개된 커리큘럼. finding의 원인과 해법만 단계별 공개 |
| 답 공개 | 요청해도 공개 안 함 | 명시 요청 시 즉시, 이후 평가는 보조로 기록 |
| 평가 | 점수 없음 | 개념별 M0~M5, 단계 사이 게이트 |
| 상태 저장 | `<repo>/.rederive/` | 저장소 밖, 동의 후 |
| 코드 실행 | 금지 | 승인과 격리 확인 뒤 샌드박스에서만 |
| 마무리 | 결과 카드 | 개선 뒤에도 진화 설계와 전이 평가로 이어짐 |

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
