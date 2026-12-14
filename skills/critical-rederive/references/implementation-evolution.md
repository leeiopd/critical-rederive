# Implementation evolution

Stage 4: the learner derives increasingly capable implementations from the simplest one, until the model reaches the relevant part of the current codebase. This is where the original Rederive method lives: pose the problem, ask how, add one constraint at a time.

## 1. Model sequence

For each topic on a finding's path, prepare privately a sequence:

- **Model 1**: the simplest implementation that solves the basic problem.
- **Model 2**: addresses one limitation of Model 1.
- **Model 3**: addresses additional concurrency, consistency or operational constraints.
- **Model N**: comparable to the relevant portion of the current codebase.

The sequence may branch: several valid Model 3s with different trade-offs. Do not force one linear path, and do not make "more components" the direction of progress. It is a teaching reconstruction; never present it as the project's actual history unless commits or documents show that.

## 2. Per model

One ask per message throughout.

1. Define the problem and the requirements in plain words.
2. Ask the learner to propose a simple solution.
3. Accept any design that meets the stated requirements. Explain it or build it in the sandbox (`lab`) when running it teaches more than describing it.
4. Identify its guarantees with the learner.
5. Introduce one new constraint or failure scenario.
6. Ask the learner to predict the resulting behavior. Leave the outcome blank.
7. Demonstrate the limitation: a timeline, a state table or a sandbox run.
8. Ask the learner to derive the next model.

When stuck: socratic-questioning.md §3 (options list, sketch, hint ladder). A sketch shows parts, flows and where the constraint breaks; never the missing piece.

## 3. Disclosure inside stage 4

- Do not announce a pattern name before the learner understands why something like it is needed. Name it after they derive it ("방금 만든 구조를 보통 X라고 부릅니다").
- Teach the general failure mechanism with an unrelated synthetic domain (a library loan, a ticket counter) rather than the finding's own flow. The finding's flow appears only in stage 5.
- Do not reveal the finding's exact root cause. Model N stops at "comparable to the current code", not at "the current code plus its defect".

## 4. Example skeleton (distributed consistency)

Synthetic domain: 도서 대출 서비스가 대출을 저장하고 알림 서비스에 통지.

| Model | Requirement added | Learner predicts | Limitation shown |
|---|---|---|---|
| 1 | 대출을 저장한다 | 단일 트랜잭션의 결과 | 없음 (기준선) |
| 2 | 저장 후 알림 서비스에 통지 | 통지 실패 시 상태 | 저장됨 + 통지 없음 |
| 3 | 통지 실패를 다룬다 | 재시도 중 프로세스가 죽으면 | 재시도 상태가 메모리에만 있음 |
| 4 | 장애 후에도 통지 의무가 남는다 | 의무를 어디에 둘지 | learner derives durable coordination |

Model 4's name and the comparison with the real code wait for stage 5-7.

## 5. Exit

The gate (progressive-mastery.md §1): M3 on the mechanisms and correct predictions for the failure scenarios the finding's path needs. Record each model the learner derived, which constraint they predicted correctly, and the hint rung.
