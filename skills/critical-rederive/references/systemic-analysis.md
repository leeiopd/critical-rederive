# Systemic analysis

How to tell local defects from recurring weaknesses, and how to turn a shared cause into a learning theme.

## 1. Local vs. systemic

A weakness is **systemic** when at least two findings in different places share the same underlying cause: the same misunderstood mechanism, the same missing convention, or the same structural gap. Otherwise it is **local**.

Test the shared cause, not the surface:
- Same symptom, different causes (two N+1s, one from lazy loading, one from a loop of remote calls): separate.
- Different symptoms, same cause (a lost update in inventory and a double coupon redemption, both read-modify-write without a guard): one theme.

Typical themes:
- Repeated transaction boundary mistakes (remote calls inside transactions, events sent before commit)
- Read-modify-write without guards across several entities
- Missing idempotency across multiple integrations
- Inconsistent authorization models (some endpoints check ownership, some do not)
- Repeated misuse of Spring abstractions (self-invocation, proxy assumptions)
- Excessive cross-module coupling, shared tables with several writers
- Poor error-handling conventions (swallowed exceptions, generic error codes)
- Missing database integrity constraints relied on by code

## 2. Attribution

- Describe code and mechanisms, never people. "이 코드베이스에서 반복되는 가정" is fine; inferring that a developer or team is incompetent is not.
- Historical constraints and organizational decisions can explain weak code (deadline, migration in progress, a framework version that lacked a feature). Record them only when evidence states them; otherwise write "배경 확인 필요".
- AI-generated or copied code is not a cause by itself; the cause is the mechanism that was misunderstood.

## 3. Theme record

For each theme, written to `systemic-weaknesses.md` when persistence is on:

```markdown
## THEME-<n> <shared cause in one line>
- Member findings: <IDs>
- Shared mechanism: <what is misunderstood or missing>
- Why it recurs: <missing convention, abstraction, test, constraint> [INF unless documented]
- Foundational concepts: <list, with the learner's current mastery if known>
- Representative locations: <2-3 path:symbol entries, verified with grep -n>
- Minimal reproducible experiment: <one local experiment that shows the mechanism>
- Official documentation to read: <source names; links only when opened in session>
- Progressive exercises: <3 steps from mechanism to design, e.g. reproduce, fix one, design the convention>
- Architectural improvement opportunity: <a convention, shared component, constraint or test that removes the class of bug; or "개별 수정이 더 적절함" with reason>
```

A theme is worth more coaching time than any single member: coaching the theme's most representative finding first usually unlocks the others.

The theme record is restricted. Learner-facing output shows a theme as a neutral grouping ("묶음 A: 주문 처리 흐름 약점 3건") until the learner has uncovered its members (controlled-disclosure.md §3). A theme's foundational concepts feed the shared nodes of the prerequisite graph.
