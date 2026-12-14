# Architecture map template

Output of `architecture` mode and the persistent `architecture-map.md`. The four layers stay in separate sections.

```markdown
# Architecture map: <scope>

- Repository id: <id> | Commit: <short sha> | Date: <YYYY-MM-DD>
- Scope: <paths> | Versions: <language, framework, DB, broker versions from build files> [OBS]
- Not inspected: <areas, environment configs, production settings>

## 1. As-is architecture

### 1.1 Components
| Component | Deploy unit | Responsibility (observed) | Evidence |
|---|---|---|---|

### 1.2 Dependency direction
```mermaid
flowchart LR
  %% only edges seen in imports, module deps or bean wiring
```
Cycles: <none / list with paths>

### 1.3 Data ownership
| Table / topic / key space | Writers | Readers | Owner rule | Evidence |
|---|---|---|---|---|

### 1.4 Request lifecycle (main flows)
```mermaid
sequenceDiagram
```

### 1.5 Transaction lifecycle
| Flow | Begins at | Ends at | Propagation / isolation | Side effects inside | Evidence |
|---|---|---|---|---|---|

### 1.6 Event lifecycle
| Event | Produced after | Delivery guarantee | Consumer dedup | Ordering key | Evidence |
|---|---|---|---|---|---|

### 1.7 External dependencies and failure propagation
| Dependency | Timeout | Retry | Breaker/bulkhead | Effect of outage | Evidence |
|---|---|---|---|---|---|

### 1.8 Scaling characteristics
<stateful parts, schedulers, locks, what changes at 2 and N replicas>

## 2. Inferred architectural intent [INF]
<intent, evidence, or "의도 불명">

## 3. Verified architectural defects
<findings in technical-finding format, or a table of finding IDs (usually ARCH-*) recorded in improvements/>

## 4. Possible to-be
| Option | Problem it solves | Cost and new failure modes | Migration path |
|---|---|---|---|
| Keep current, fix locally | | | |
```
