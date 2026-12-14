# Prerequisite graph

How stage 1 turns all selected findings into one deduplicated concept DAG and a learning sequence. This is a graph of what the learner must understand first. It is not the application's module or call graph; never mix the two.

## 1. Concept node

Fields ([concept-node.md](../templates/concept-node.md)):

| Field | Content |
|---|---|
| Concept ID | `C-<DOMAIN>-<nn>`; domains: `DB` storage and transactions, `APP` application transaction machinery, `CONC` concurrency, `NET` network and distribution, `MSG` messaging, `ARCH` architecture, `SEC` security, `OPS` operations, `LANG` language and framework |
| Name | Neutral until its stage when it would name a remedy (controlled-disclosure.md §3) |
| Domain, foundation level | Level 1 = foundations (persistence, commit), higher = builds on lower |
| Prerequisites, dependents | Concept IDs |
| Related findings | Finding IDs |
| Learning objectives | What the learner can do after it (verbs: predict, explain, construct a counterexample) |
| Required mechanisms | The internals stage 3 must cover |
| Practical exercise | Exercise type and one-line task (sandbox-learning.md §5) |
| Assessment criteria | What counts as M2 / M3 / M4 evidence for this concept |
| Current mastery, learning status, review schedule | From progressive-mastery.md and spaced-repetition.md |

## 2. Construction

1. For each finding, list the concepts its full understanding and remediation require, from the restricted record: fundamentals → mechanisms → implementation models → the finding's flow → remediation concepts → evolution concepts.
2. Walk each list downward until a concept has no relevant prerequisite. Stop at what the finding actually needs; do not add general computer science to look complete.
3. Merge equal concepts across findings into one node; keep all related finding IDs on it.
4. Add edges `prerequisite → dependent`.
5. Cycles mean two concepts were too coarse ("transaction" needs "isolation" which needs "transaction"). Split them (`atomicity and commit` → `isolation anomalies`) until the graph is acyclic.
6. Mark a node `shared` when two or more findings depend on it.

## 3. Sequence

Produce a topological order. Among nodes whose prerequisites are all placed, choose by:

1. Foundational nodes with many dependents.
2. Shared nodes across several findings.
3. Nodes needed to understand a critical risk.
4. Reusable engineering principles.
5. High practical learning value.

Severity alone never decides position. Already-mastered nodes stay in the sequence as rapid-recall checkpoints.

## 4. Finding paths

Each finding keeps its own path through the shared DAG:

```
TX-001  C-DB-01 → C-DB-02 → C-APP-01 → C-NET-01 → C-NET-02 → [evolution E1-E4] → reconstruction → discovery → remediation → evolution → transfer
TX-002  C-DB-01 → C-DB-02 → C-APP-01 → C-MSG-01 → ...
```

A concept learned for one path is reused by the others, but each path re-checks it in its own context with one transfer question before stage 5 of that finding. Do not assume transfer.

## 5. Output

Persist `curriculum/prerequisite-graph.md` ([prerequisite-graph.md](../templates/prerequisite-graph.md)): node table, edge list, Mermaid `graph TD` with neutral names, topological sequence, finding paths. `curriculum/curriculum.md` holds the learner-facing view. Each node also gets `curriculum/concepts/<concept-id>.md` once it is introduced.

Curriculum ID: `cur-<YYYYMMDD>-<scope-slug>`. Rebuilding creates a new ID and carries concept mastery and finding learning statuses forward.
