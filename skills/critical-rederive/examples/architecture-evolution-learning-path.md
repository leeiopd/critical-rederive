# Example: architecture evolution learning path

Calibration for a scope with no confirmed defect and for stage 8 judgment.

## Stage 0 (private)
Scope: `shop-api` modular monolith, one PostgreSQL schema, modules `order`, `payment`, `inventory` with enforced dependency rules (ArchUnit). Finding ARCH-001: VALID_TRADEOFF, INFORMATIONAL: shared database couples schema changes across modules, accepted for transactional simplicity. No defect. Do not invent one.

Public: `ARCH-001 | 모듈 간 데이터 소유권 설계 검토 | ARCH | 전체 모듈 | INFORMATIONAL | HIGH | 모듈 경계, 트랜잭션 범위 | 공유 DB 설계의 비용과 이점 판단 | PREREQUISITES_PENDING`

## Curriculum
C-ARCH-02 배포 단위와 모듈 경계 → C-ARCH-03 의존 방향 규칙 → C-DB-01/02 (shared, rapid recall) → C-ARCH-04 데이터 소유권 → C-NET-03 분산 트랜잭션의 비용.

## Stage 5-6 for a valid design
Reconstruction as usual. Stage 6 becomes: "이 설계를 깨뜨려 보세요. 어떤 요구가 오면 공유 DB가 문제가 됩니까?" The learner explains why it holds now and names the conditions under which it stops holding. Learning status moves to `READY_FOR_REMEDIATION` only if a real weakness appears; otherwise straight to stage 8.

## Stage 8 (가상 시나리오)
| Scenario | Expected judgment |
|---|---|
| 팀이 3개로 나뉘어 배포 주기가 다름 | Schema coupling now costs coordination; consider schema-per-module inside one DB before splitting services |
| 결제를 외부 규제 감사 대상으로 분리 | Possibly necessary: separate store for payment with explicit integration; migration via expand-and-contract |
| 트래픽 2배 | Likely sufficient as is; splitting services would be premature |

The learner must state migration steps (dual write window, backfill, rollback) for any split they propose, and the threshold that justifies it. "Keep the modular monolith" is graded as a full-credit answer when justified.

## Stage 9
Transfer: 사내 정산 시스템이 마이크로서비스 6개인데 모든 요청이 4개를 동기 호출 (가상). Learner judges whether consolidation is the mature move.
