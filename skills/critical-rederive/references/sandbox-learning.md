# Sandbox learning

`lab` and every implementation exercise. The original repository is a read-only reference; practice happens in a separate workspace with synthetic code. A separate directory is not a security sandbox, and you never describe it as container-level or OS-level isolation.

## 1. Location and consent

Root: `~/.claude/critical-rederive-sandbox/`

```
critical-rederive-sandbox/
  <repository-id>/            # same id as the records; "topics" for codebase-free learning
    <curriculum-id>/
      <concept-id>/
        README.md             # exercise statement (templates/sandbox-exercise.md)
        starter/
        exercises/
        tests/
        results/              # run outputs the learner or you produced
        reference/            # created only when a reference solution is released
```

- First `lab` ever: say the path and what will be written (synthetic exercise files, no proprietary code, no secrets), and ask for consent. That is the message's one ask. Record `sandbox: on` in `global/preferences.md` when persistence is on; otherwise ask again next session.
- Never use the application's source directory, a git worktree of it, or any path inside it.
- Names follow controlled-disclosure.md §3: concept IDs and neutral names only.

## 2. Content rules

- Prefer minimal synthetic examples that isolate one mechanism. Do not copy the proprietary codebase. A few renamed lines of structure are acceptable only when the exercise needs that shape, with identifiers, hostnames and business data removed.
- Never copy secrets, credentials, customer data, production configuration or internal URLs.
- Use in-memory implementations and local fixtures first. A test container is an option only with explicit approval (§3).
- Starter material and reference solutions are separate. `reference/` is written only after the learner's attempt, at the stage that releases it, or on explicit request.
- The learner implements the critical part. You may write boilerplate (build file, test harness, fixtures) with approval, and hints, signatures or failing tests at the hint rung reached.

## 3. Isolation check before running anything

Run code only when the learner approved this run and every item holds:

| Check | Pass condition |
|---|---|
| No production credentials | The command runs without env vars, profiles or files that grant access to real systems |
| Filesystem | Reads and writes stay under the exercise directory (plus the language runtime) |
| Network | No outbound connections needed; no real hosts in code or config |
| Dependencies | Standard library or dependencies already present locally; no install |
| Resources | Bounded: in-process timeouts, small data, no unbounded loops or thread pools |
| Commands | Only the exercise's build or test command, through Claude Code's normal permission prompts |

- Never bypass Claude Code's permission system or ask the learner to disable it.
- Installing dependencies, starting containers, pulling images or opening network access needs a separate explicit approval naming exactly what will be installed or started.
- Any check fails or cannot be verified: do not run. Give the exercise and the exact commands for the learner to run themselves, or offer a simpler in-memory variant.
- Report results with their labels (`EXECUTED`, `PASSED`) and the real output, saved under `results/`.

## 4. lab [concept-id]

1. Without an ID: the current concept, else the most recent concept with a pending exercise.
2. Check that the concept's stage supports the exercise type (§5); an exercise must not reveal a later stage.
3. Existing exercise: restate its status and continue. New: write `README.md` per [sandbox-exercise.md](../templates/sandbox-exercise.md) plus `starter/` and `tests/`, then ask the learner to start (one ask).
4. When the learner reports done: read their code, run the tests only after §3, give precise feedback, climb the hint ladder when tests fail.
5. Record in `exercises/exercise-index.md` and `exercises/results/` (records directory).

## 5. Exercise types and the stage that uses them

| Type | Task | Stage |
|---|---|---|
| Prediction | Predict output or state before running | 2-4 |
| Mechanism | Minimal code showing one mechanism | 3 |
| Failure reproduction | Reproduce a controlled failure with synthetic data | 4, 6 |
| Counterexample | Build an input or interleaving that violates an assumption | 4, 6 |
| Implementation | Implement a simple solution independently | 4, 7 |
| Improvement | Improve after a new requirement or failure | 4, 7 |
| Architecture | Compare designs under explicit constraints | 8 |
| Validation | Define and run tests that show whether a guarantee holds | 7 |
| Transfer | Apply the principle to an unfamiliar problem | 9 |

## 6. What a sandbox result means

A passing sandbox exercise shows that the learner's design works in the synthetic model. It does not show that the application is fixed. Record it as the finding's learning status `SANDBOX_VALIDATED`; the production track stays where it was (spaced-repetition.md §3).
