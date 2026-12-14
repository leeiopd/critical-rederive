# Prerequisite graph

`curriculum/prerequisite-graph.md` (prerequisite-graph.md reference). Learner-facing names are neutral until released.

~~~markdown
# Prerequisite graph <curriculum-id>

## Nodes
| ID | Name | Level | Prerequisites | Findings | Shared |
|---|---|---|---|---|---|

## Edges
- C-DB-01 → C-DB-02

## Graph
```mermaid
graph TD
  C-DB-01[영속성과 트랜잭션] --> C-DB-02[원자성과 커밋]
```

## Topological sequence
1. C-DB-01 (reason: 6 dependents, shared by 3 findings)

## Finding paths
- TX-001: C-DB-01 → C-DB-02 → ...
~~~

Checks before saving: acyclic, every finding has a path, every node has a reason for its position.
