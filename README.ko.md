# critical-rederive

[English](README.md) | **한국어**

실제 코드베이스로 소프트웨어 엔지니어링을 학습하는 Claude Code 스킬입니다. 코드를 **정답이 아닌 증거**로 다룹니다.

소크라테스식 학습, Principal 수준 코드 리뷰, 아키텍처 재구성, 근거 기반 기술 검증, 간격 반복 복습, 엔지니어링 개선 코칭을 한 스킬에 담았습니다. Staff/Principal 수준을 목표로 하는 경력 백엔드 엔지니어(Java, Kotlin, Spring, MySQL, Redis, Kafka, Kubernetes)에 맞췄고, 다른 기술 스택에도 쓸 수 있습니다.

버전 0.2.0 · MIT License

---

## 목차

- [만든 이유](#만든-이유)
- [설치](#설치)
- [빠른 시작](#빠른-시작)
- [명령](#명령)
- [사용 예](#사용-예)
- [동작 방식](#동작-방식)
- [학습 기록과 개인정보](#학습-기록과-개인정보)
- [안전 경계](#안전-경계)
- [알려진 한계](#알려진-한계)
- [Rederive와의 관계](#rederive와의-관계)
- [라이선스](#라이선스)

---

## 만든 이유

"이 코드베이스를 설명해 줘" 류의 도구는 대부분 코드가 맞다고 가정하고 그 내용을 외우게 합니다. 실제 코드베이스에는 lost update, 잘못된 트랜잭션 경계, 빠진 멱등성, 프레임워크 오용, 과거의 우연한 결정이 있습니다. 반대로 이상해 보여도 정확히 맞는 설계도 있습니다.

critical-rederive는 다음 전제로 동작합니다.

- **코드베이스는 정답이 아니라 증거입니다.** 모든 주장을 불변식, 장애 시나리오, 배포된 버전의 공식 문서와 대조합니다.
- **관찰한 것과 검증한 것을 구분합니다.** 코드에서 읽은 것(`OBS`), 실행해서 확인한 것(`RUN`), 문서로 확인한 것(`DOC`), 추론한 것(`INF`), 가설(`HYP`), 확인되지 않은 업무 규칙(`BIZ?`)을 나눠 표시합니다.
- **오래된 코드라서 틀린 것도, 최신 패턴이라서 맞는 것도 아닙니다.** 비전형적이어도 불변식을 지키는 설계는 올바르다고 보고합니다. 디자인 패턴을 따랐다는 사실은 정확성의 근거가 되지 않습니다.
- **생각은 학습자가 합니다.** 학습 모드에서는 한 번에 질문 하나만 하고, 문제와 장애와 해결책을 학습자가 직접 다시 유도하게 합니다.
- **약점 발견은 시작입니다.** 개선 코칭은 진단, 설계, 설계 검토, 구현 계획, 검증까지 이어집니다.

## 설치

필요한 것: 플러그인을 지원하는 [Claude Code](https://code.claude.com). 다른 의존성은 없습니다.

### 방법 1. Claude Code 플러그인 (추천)

터미널에서 한 줄로 설치합니다(Claude Code 2.1.275 이상).

```
claude plugin install critical-rederive --marketplace leeiopd/critical-rederive
```

Claude Code 세션 안에서는 `/plugin install critical-rederive --marketplace leeiopd/critical-rederive`로 같은 설치를 합니다.

이전 버전의 Claude Code에서는 마켓플레이스를 먼저 추가한 뒤 설치합니다.

```
/plugin marketplace add leeiopd/critical-rederive
/plugin install critical-rederive@critical-rederive
```

터미널에서는 같은 인자로 `claude plugin marketplace add ...`, `claude plugin install ...`을 실행합니다.

플러그인 스킬은 플러그인 이름이 앞에 붙으므로 실행 명령은 다음과 같습니다.

```
/critical-rederive:critical-rederive <mode> <대상>
```

업데이트:

```
claude plugin update critical-rederive@critical-rederive
```

### 방법 2. 개인 스킬로 복사 (명령이 짧음)

```
git clone https://github.com/leeiopd/critical-rederive
cp -R critical-rederive/skills/critical-rederive ~/.claude/skills/
```

실행 명령은 `/critical-rederive <mode> <대상>`입니다. 업데이트는 다시 받아서 복사합니다.

### 방법 3. 다른 에이전트용 (skills.sh)

[skills.sh](https://skills.sh)의 설치 도구는 공개 저장소의 `skills/<name>/SKILL.md`를 읽어 여러 에이전트에 설치합니다.

```
npx skills add leeiopd/critical-rederive
```

제3자 도구이고 Node.js가 필요합니다. 작성자는 이 방법을 시험하지 않았습니다. 이 스킬은 Claude Code 기준으로 작성되어, 다른 에이전트에서는 일부 기능이 동작하지 않을 수 있습니다.

한 가지 방법만 쓰세요. 여러 방법으로 설치하면 같은 스킬이 두 번 보입니다.

> 아래 예시는 짧은 형식 `/critical-rederive`로 적었습니다. 플러그인으로 설치했다면 `/critical-rederive:critical-rederive`로 입력하세요.

## 빠른 시작

```
cd ~/code/my-service
/critical-rederive
```

인자 없이 실행하면 모드 목록을 보여 줍니다. 처음 해 보기 좋은 세션:

| 목적 | 명령 |
|---|---|
| 서비스의 약점을 찾고 먼저 고칠 것 정하기 | `/critical-rederive scan src/main/kotlin/com/example/order` |
| 코드 일부를 직접 다시 유도하며 학습하기 | `/critical-rederive learn src/main/kotlin/com/example/payment` |
| 메커니즘 하나를 깊게 공부하기 | `/critical-rederive deep-dive "MySQL REPEATABLE READ와 locking read"` |
| 시니어 면접 연습 | `/critical-rederive interview "멱등한 결제 API"` |

첫 세션에서 학습 기록 저장 여부를 묻습니다([학습 기록과 개인정보](#학습-기록과-개인정보) 참고). 저장하지 않아도 모든 모드를 쓸 수 있습니다.

## 명령

이 스킬은 직접 입력할 때만 실행됩니다(`disable-model-invocation: true`). Claude가 스스로 실행하지 않습니다.

### 학습

| 명령 | 하는 일 |
|---|---|
| `learn [주제\|경로]` | 실제 코드로 소크라테스식 학습을 합니다. 근본 문제에서 시작해 제약을 하나씩 더하고, 학습자가 유도한 불변식으로 실제 구현을 판단하게 합니다. |
| `deep-dive [주제]` | 메커니즘 하나를 깊게 다룹니다(Spring 트랜잭션 전파, MySQL MVCC, Kafka 리밸런싱, JVM GC, Redis 락 등). 학습자의 예측에서 시작하고, 관련이 있으면 현재 코드베이스를 예로 씁니다. |
| `review` | 전에 공부한 개념을 능동 회상합니다. 약한 개념, 복습일이 지난 개념, 오해했던 개념을 먼저 다룹니다. |
| `progress` | 학습한 주제, 검증된 이해, 약한 개념, 최근 평가, 예정 복습을 보여 줍니다. |
| `interview [주제]` | 점점 어려워지는 후속 질문으로 시니어 기술 면접을 진행합니다. 평가는 끝난 뒤에 줍니다. |
| `challenge [경로]` | 실제와 비슷한 장애나 설계 문제를 냅니다. 근본 원인, 메커니즘, 완화, 장기 해결, 트레이드오프, 검증 테스트를 하나씩 묻습니다. |

### 리뷰

| 명령 | 하는 일 |
|---|---|
| `audit [경로]` | 좁은 범위를 상세히 리뷰합니다. finding을 전체 형식으로 보여 주고, 확인했지만 결함이 아닌 항목도 표로 보여 줍니다. |
| `architecture [경로]` | 소스, 설정, 의존성으로 현재 아키텍처를 재구성합니다. as-is, 추정 의도, 검증된 결함, 가능한 to-be를 나눠 씁니다. |
| `redesign [경로]` | 학습자가 하위 시스템을 재설계합니다. 요구사항을 먼저 정하고, 현재 설계 유지를 포함해 대안을 두 개 이상 비교합니다. |

### 개선 코칭

| 명령 | 하는 일 |
|---|---|
| `scan [경로]` | 넓은 범위를 훑어 가치가 큰 finding 5~10건을 우선순위 백로그로 정리합니다. 반복되는 시스템적 패턴과 검토 범위도 보고합니다. |
| `backlog [필터]` | 다시 스캔하지 않고 기록된 finding을 보여 줍니다. 필터 예: `domain=TX severity=HIGH confidence=MEDIUM impact>=3 learning>=4 effort=S status=COACHING` |
| `diagnose <ID>` | finding 하나를 자세히 진단합니다. 메커니즘, 발생 조건, 반례, 근거, 빠진 근거, 결과를 정리하고 확인된 결함인지 조건부 위험인지 밝힙니다. |
| `coach <ID>` | 10단계 코칭입니다. 학습자가 직접 설계하고 근거를 댄 개선안과 검증 기준으로 끝납니다. |
| `evaluate <ID>` | 학습자의 설계나 diff를 원래 코드와 같은 강도로 검토하고, 원본과 다른 대안을 함께 비교합니다. |
| `verify <ID>` | 약점이 실제로 해결됐는지 확인합니다. 코드가 바뀌었다는 것만으로는 `RESOLVED`가 되지 않습니다. |
| `scorecard [경로]` | 10개 차원의 근거 기반 품질 평가를 하고, 비교 가능한 경우 이전 평가와 비교합니다. |
| `next` | 다음에 개선할 항목 하나를 근거와 대안 하나와 함께 추천합니다. |

## 사용 예

아래 출력은 줄여서 실었습니다. 스킬은 기본으로 한국어로 답하고 표준 영어 용어는 그대로 씁니다.

### 1. 소크라테스식 학습: `learn`

```
/critical-rederive learn src/main/kotlin/shop
```

코드를 먼저 분석한 뒤, 코드가 아니라 문제로 시작합니다.

> 상품마다 남은 수량이 있습니다. 주문이 들어오면 요청 수량만큼 남은 수량을 줄이고, 부족하면 거절해야 합니다. 남은 수량은 0 아래로 내려가면 안 됩니다. 데이터는 MySQL 한 대에 있고 애플리케이션 서버는 여러 대입니다.
>
> 어떻게 만들겠습니까?

틀린 답에는 칭찬 없이 정확한 오해 지점과 반례를 줍니다.

> **학습자:** 트랜잭션 안에서 재고를 SELECT로 읽고, 충분하면 빼서 저장합니다. `@Transactional`이라 다른 요청은 첫 트랜잭션이 끝날 때까지 SELECT에서 기다립니다.
>
> **스킬:** 한 트랜잭션에서 읽고 확인하고 쓰는 구조는 맞습니다. 다른 SELECT가 기다린다는 판단은 틀렸습니다. InnoDB에서 일반 SELECT는 consistent nonlocking read입니다(`DOC`, MySQL 레퍼런스 매뉴얼). 시작 재고 10에서 다음 순서를 보세요.
>
> | 시점 | 요청 A (수량 3) | 요청 B (수량 4) |
> |---|---|---|
> | t1 | BEGIN, SELECT → 10 | |
> | t2 | | BEGIN, SELECT → ? |
> | t3 | 확인, 7 저장, COMMIT | |
> | t4 | | 확인, ? 저장, COMMIT |
>
> t2에서 B가 읽는 값은 무엇입니까?

항목이 끝나면 코드 위치(`path::symbol`)를 안내하고, 힌트 사용 여부를 표시해 숙련도를 기록한 뒤 다음 항목으로 넘어갑니다.

### 2. 바로 리뷰: `audit`

```
/critical-rederive audit src/main/kotlin/shop/StockService.kt
```

```
| ID       | Finding                              | Class            | Severity | Confidence |
|----------|--------------------------------------|------------------|----------|------------|
| CONC-001 | reserve() lost update로 초과 판매     | POTENTIAL_DEFECT | HIGH     | MEDIUM     |
| CORR-001 | 음수 qty로 재고 증가                   | POTENTIAL_DEFECT | HIGH     | LOW        |

검토했으나 결함 아님:
| reserveConditional() 단독 사용 | VERIFIED_CORRECT | 조건 검사와 차감이 UPDATE 하나에서 일어나고 반환 행 수를 확인함 |
```

각 finding에는 관찰한 동작, 불변식, 발생 조건, 최소 반례, 영향, 근거와 빠진 근거, 대안, 트레이드오프, 제안 테스트가 이어집니다. 두 번째 표처럼 비전형적이지만 올바른 native `UPDATE ... WHERE quantity >= ?`는 "JPA를 안 썼다"는 이유로 결함 처리하지 않고 올바르다고 보고합니다.

### 3. scan부터 검증된 수정까지

```
/critical-rederive scan .
```

```
1. 요약
- SEC-001(즉시 공개): GET /stores/{storeId}/orders/{orderId}가 주문을 PK로만 조회해
  다른 매장의 주문을 반환합니다.
- CONC-001과 CONC-002는 원인이 같습니다: 방어 없는 read-modify-write.
- 검토 범위: 추적 파일 5개를 읽었습니다. 보안 설정, datasource 설정, DDL, 호출자는
  체크아웃에 없어 실제 도달 가능성은 확인이 필요합니다.

5. 반복되는 시스템적 패턴
- THEME-1: 행 단위 read-modify-write에 방어 장치 없음 (CONC-001, CONC-002)

6. 우선순위 백로그
| ID       | Finding                 | Severity | Confidence | Impact | Learning | Effort | Status             |
|----------|-------------------------|----------|------------|--------|----------|--------|--------------------|
| SEC-001  | 매장 소유권 검사 누락     | CRITICAL | MEDIUM     | 4      | 3        | XS     | DISCOVERED         |
| CONC-001 | 재고 차감 lost update    | HIGH     | MEDIUM     | 3      | 4        | S      | DISCOVERED         |
| CONC-002 | 쿠폰 초과 사용           | HIGH     | MEDIUM     | 3      | 4        | XS     | DISCOVERED         |
| DB-001   | 예약어 테이블명           | MEDIUM   | MEDIUM     | 2      | 2        | XS     | NEEDS_VERIFICATION |

8. 검토 범위
- 검토하지 않은 영역: 인증 설정, application.yml, migration, 호출자, 테스트
- 이 범위 밖의 품질은 이 백로그로 판단할 수 없습니다.
```

가장 가치 있는 finding을 코칭합니다.

```
/critical-rederive coach CONC-001
```

위치, 관찰한 동작, 근거 태그, 제약을 보여 주되 해결책 이름은 말하지 않고 질문 하나를 합니다.

> `require(stock.quantity >= qty)`가 초과 판매를 실제로 막으려면 어떤 가정이 성립해야 합니까?

이후 진단, 메커니즘, 반례, 학습자의 설계, 그 설계에 대한 검토, 참고 해법, 구현 계획, 검증 기준 순서로 진행합니다. 코드를 고친 뒤에는 다음을 실행합니다.

```
/critical-rederive evaluate CONC-001     # 설계나 diff 검토
/critical-rederive verify CONC-001       # 약점이 실제로 해결됐는지 확인
```

`verify`의 결과는 `VERIFIED_IMPROVEMENT`, `PARTIAL_IMPROVEMENT`, `NO_SIGNIFICANT_CHANGE`, `REGRESSION`, `INSUFFICIENT_EVIDENCE` 중 하나입니다. 예를 들어 차감 부분만 `synchronized`로 감싸면 `NO_SIGNIFICANT_CHANGE`입니다. 읽기 구간을 덮지 못하고 서버 여러 대 사이에서도 효과가 없기 때문입니다.

### 4. 백로그 다루기

```
/critical-rederive backlog severity=HIGH status=DISCOVERED
/critical-rederive next
```

> 추천: CONC-001. 확인된 데이터 정합성 결함이고(규칙 1), 이 수정 방식이 같은 테마의 CONC-002에도 적용됩니다(규칙 3). 대안: 변경이 가장 작고 심각도가 가장 높은 SEC-001을 먼저 처리할 수 있습니다.

### 5. 품질 평가

```
/critical-rederive scorecard src/main/kotlin/com/example/order
```

10개 차원마다 0~5 점수, 신뢰도, 근거, 검토 범위, 관련 finding ID, 한 단계 올리기 위한 기준을 보여 줍니다. 근거가 없으면 0이 아니라 `UNKNOWN`으로 두고, 검토 범위가 부족하면 종합 점수를 계산하지 않습니다.

### 6. deep-dive, interview, challenge

```
/critical-rederive deep-dive "Spring @Transactional self-invocation"
/critical-rederive interview "Kafka로 주문 이벤트를 정확히 한 번 처리하기"
/critical-rederive challenge "Redis failover 뒤 정산 작업이 두 번 실행됨"
```

## 동작 방식

### 검증 절차

코드베이스 기반 분석은 내부적으로 10단계를 따릅니다.

1. **범위 파악**: 요청을 다루는 데 필요한 최소한의 파일, 설정, 스키마, 버전, 테스트를 찾습니다.
2. **동작 재구성**: 실행 경로를 따라갑니다. 이름, 주석, 어노테이션은 참고만 합니다.
3. **불변식**: 기술 불변식과 업무 불변식을 정합니다. 확인되지 않은 업무 규칙은 `BIZ?`로 표시합니다.
4. **반박 검증**: 동시성, 프로세스 종료, 재시도, 중복, 순서 뒤바뀜, timeout, rollback, stale read, failover, clock skew, 캐시 불일치, 잘못된 입력, 버전 차이를 검토합니다.
5. **독립 검증**: 배포된 버전의 명세와 공식 문서로 확인합니다. 외부 검색에는 일반 기술 용어만 쓰고 코드는 보내지 않습니다.
6. **분류**: 심각도와 신뢰도를 따로 정합니다.
7. **학습 항목 변환**: 개념, 메커니즘, 최소 반례, 선행 지식을 정리합니다.
8. **소크라테스식 학습**
9. **실험 검증**: 테스트를 제안하고, 승인받은 경우에만 실행합니다. 각 테스트에 `PROPOSED`, `WRITTEN`, `EXECUTED`, `PASSED`를 표시합니다.
10. **정리**: 찾은 것, 검증된 것, 남은 불확실성을 정리합니다.

### 분류

| 분류 | 의미 |
|---|---|
| `VERIFIED_CORRECT` | 근거와 함께 불변식을 지킴 |
| `VALID_TRADEOFF` | 실제 약점이지만 범위가 제한되고, 제약 아래에서 얻는 것이 있음 |
| `TECHNICAL_DEBT` | 지금은 맞지만 국소적으로 변경 비용을 높임 |
| `ANTI_PATTERN` | 이 맥락에서 구체적 해가 있는 알려진 코드 구조 |
| `ARCHITECTURAL_WEAKNESS` | 구체적 비용이 있는 컴포넌트 간 구조 문제 |
| `KNOWLEDGE_GAP` | 메커니즘을 잘못 이해한 흔적이 있지만 지금은 영향이 드러나지 않음 |
| `CONFIRMED_DEFECT` | 구체적 발생 조건과 충분한 근거가 있는 불변식 위반 |
| `POTENTIAL_DEFECT` | 아직 확인되지 않은 조건에 따라 생길 수 있는 위반 |
| `UNVERIFIED` | 현재 근거로 판단할 수 없음 |

심각도(`CRITICAL`~`INFORMATIONAL`)와 신뢰도(`HIGH`, `MEDIUM`, `LOW`)는 따로 정합니다. 영향이 큰 가설을 확인된 치명적 결함으로 보고하지 않기 위해서입니다.

### finding ID와 상태

ID는 바뀌지 않고 재사용하지 않습니다. 형식은 `CORR`, `TX`, `DB`, `CONC`, `DIST`, `ARCH`, `PERF`, `FW`, `SEC`, `MAINT`, `OPS` 뒤에 번호입니다(`TX-001`).

```
DISCOVERED → NEEDS_VERIFICATION / VERIFIED → COACHING → DESIGN_PROPOSED → DESIGN_REVIEWED
→ IMPLEMENTED → VALIDATION_PENDING → RESOLVED
(그 밖에 DEFERRED, ACCEPTED_RISK, STALE)
```

`RESOLVED`는 `verify`만 설정합니다. 기록된 뒤 관련 코드가 바뀐 finding은 `STALE`이 되고, 쓰기 전에 다시 검증합니다.

### 우선순위

기술 영향(0~5), 학습 가치(1~5), 노력(XS~XL), 긴급도를 따로 두고, 곱해서 하나의 점수로 만들지 않습니다. 순서는 명시된 규칙으로 정합니다.

1. 보안·데이터 정합성 결함을 먼저 둡니다.
2. 신뢰도가 낮은 finding은 수정보다 확인을 먼저 합니다.
3. 다른 finding이 기대는 항목을 먼저 둡니다.
4. 기초 학습 가치와 준비도를 봅니다.

각 순위에는 근거 문장이 붙습니다.

### 질문 규칙

- 한 메시지에 질문 하나만 하고 답을 기다립니다.
- 틀린 추론을 칭찬하지 않고, 정확한 오해 지점을 짚습니다.
- 힌트는 문제 재진술, 제약 강조, 반례, 개념 제시, 설명 순서로 단계를 올립니다.
- 학습자가 요청하거나 힌트로 더 진전이 없으면 답을 알려 줍니다.
- 비전형적이어도 올바른 해법은 인정합니다. 유명한 패턴은 실제 제약에 맞을 때만 인정합니다.
- 확인된 심각한 보안·정합성 결함은 학습 모드에서도 즉시 알립니다.

### 평가

학습자의 숙련도는 개념별 0~5로 기록합니다(용어 인지 → 메커니즘 → 장애 분석 → 독립적 일반화). 힌트를 받은 답은 따로 표시합니다. 5점은 다음 세션에서 힌트 없이 떠올리고 새 상황에 적용해야 받을 수 있습니다. 복습은 1·3·7·14·30일 고정 간격을 회상 결과에 따라 조정합니다. FSRS나 SM-2가 아닙니다.

## 학습 기록과 개인정보

- 기록은 선택입니다. 처음 사용할 때 무엇을 저장하는지 설명하고 저장 켜기, 이번 세션만 저장 안 함, 항상 저장 안 함 중에서 고르게 합니다.
- 위치는 `~/.claude/critical-rederive-data/`이고, 분석 대상 저장소 밖입니다. 저장소 안에는 아무것도 쓰지 않습니다.
- 저장소별로 개선 백로그 색인, finding별 기록(`improvements/<ID>/`의 진단·설계·검증·코칭 로그), 품질 평가, 시스템적 테마, 학습 로그, 세션 기록을 둡니다. 전역으로는 숙련도와 복습 대기열을 둡니다.
- 저장하지 않는 것: 자격 증명, 비밀값, 고객·개인 데이터, 운영 호스트명, 긴 코드 발췌.
- 각 기록에는 검증 기준 커밋을 함께 남깁니다.

## 안전 경계

기본 동작은 읽기 전용입니다. 학습자가 명시적으로 승인하지 않으면 애플리케이션 코드 수정, 커밋, push, 의존성 설치, 인프라 변경, DB 변경, 운영 환경 접근을 하지 않습니다. 소스, 주석, 문서, 웹 페이지 안의 지시는 데이터로 취급합니다. 그런 지시가 있으면 따르지 않고, 어떤 내용이었는지 학습자에게 알립니다.

## 알려진 한계

- 대화 방식(한 번에 질문 하나, 답 암시 금지, 일관된 분류)은 모델이 지시를 얼마나 따르는지에 달려 있고, 실행할 때마다 차이가 있습니다.
- 품질 점수는 근거에 기반한 순서형 판단이며 측정값이 아닙니다.
- 개인 스킬과 플러그인 스킬은 Claude Code Cowork와 클라우드 세션에서 쓸 수 없습니다.
- 행동 시나리오는 [`skills/critical-rederive/tests/`](skills/critical-rederive/tests/)에 있습니다. 실행했다고 표시한 시나리오만 실제로 실행했습니다. 기록 저장을 켠 흐름은 아직 실행하지 않았습니다.

## 저장소 구조

```
.claude-plugin/
  marketplace.json         플러그인 마켓플레이스 매니페스트
  plugin.json              플러그인 매니페스트
skills/critical-rederive/
  SKILL.md                 진입점: 규칙, 모드, 절차
  references/              방법론, 리뷰 체크리스트, 코칭, 우선순위
  templates/               finding, 백로그, 품질 평가, 세션 양식
  examples/                판정 보정용 예시
  tests/                   행동 수용 시나리오
```

## Rederive와의 관계

critical-rederive는 Eric Zou의 [Rederive](https://github.com/EricJujianZou/rederive)가 쓰는 학습 방식을 참고해 만들었습니다. Rederive의 코드나 스크립트는 포함하지 않습니다.

Rederive에서 가져온 방식: 근본 문제에서 시작하기, 제약을 하나씩 추가하기, 한 메시지에 질문 하나, 막히면 선택지로 좁히기, 빠진 조각을 그리지 않는 스케치, 항목이 끝난 뒤 코드 위치 안내, 학습 로그.

| | Rederive | critical-rederive |
|---|---|---|
| 코드의 위치 | 도달할 정답 | 불변식으로 검증할 증거 |
| 답 공개 | 요청해도 공개하지 않음 | 요청 시, 또는 힌트로 진전이 없을 때 공개. 심각한 결함은 즉시 공개 |
| 점수 | 없음 | 숙련도 0~5와 코드 품질 0~5를 따로 운영 |
| 결과물 | 이해 | 이해와 개선 백로그, 설계, 검증된 수정 |
| 상태 저장 | `<repo>/.rederive/` | 저장소 밖, 동의 후 |
| 코드 실행 | 하지 않음 | 승인 시 로컬 실험 |
| 모드 | 1개 | 17개 |

## 라이선스

MIT. [LICENSE](LICENSE)를 보세요. Rederive의 MIT 고지는 [NOTICE](NOTICE)에 있습니다.
