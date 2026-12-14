# Technical finding template

One block per significant finding. Write field values in Korean; keep field names, classification, severity and confidence values in English. Unknown values are written as "확인 필요: <what and where>", never guessed.

```markdown
### <ID, e.g. TX-003 (prefixes: evidence-validation.md §4)> <title>

| Field | Value |
|---|---|
| Technical domain | <transactions / database / concurrency / distributed / architecture / security / reliability> |
| Classification | <VERIFIED_CORRECT / VALID_TRADEOFF / TECHNICAL_DEBT / ANTI_PATTERN / CONFIRMED_DEFECT / POTENTIAL_DEFECT / UNVERIFIED> |
| Severity | <CRITICAL / HIGH / MEDIUM / LOW / INFORMATIONAL> |
| Confidence | <HIGH / MEDIUM / LOW> |
| Source | `<path>:<line-range>` (commit <short sha>, checked with grep -n) |

- **Observed behavior** [OBS]: <what the code does, traced through the execution path>
- **Relevant invariant**: <statement> [technical | BIZ? if unconfirmed]
- **Triggering conditions**: <exact conditions: concurrency, crash point, retry config, input>
- **Minimal counterexample**: <smallest interleaving or input; a numbered timeline for races>
- **Impact**: <what goes wrong, for whom, how detectable, how recoverable>
- **Supporting evidence**: <OBS paths, DOC links actually opened, RUN outputs>
- **Missing evidence**: <what would raise or lower confidence: config, traffic, PG contract>
- **Alternative approaches**: <2-4 options incl. keeping current design>
- **Trade-offs**: <cost and new failure modes of each>
- **Verification method**: <test or experiment> [PROPOSED | WRITTEN | EXECUTED | PASSED: command + result]
- **Learning opportunity**: <concept, prerequisite, M3-level question to ask>
```

Rules:
- Severity is impact if triggered; confidence is certainty. Set them independently.
- `CONFIRMED_DEFECT` needs a concrete trigger plus `DOC` mechanism or `RUN` reproduction. Otherwise use `POTENTIAL_DEFECT`.
- This is the in-chat format for audit and diagnose. The persistent record adds the public and restricted fields in [restricted-finding.md](restricted-finding.md) and lives in `improvements/<ID>/diagnosis.md`; no code excerpts beyond a few lines.
