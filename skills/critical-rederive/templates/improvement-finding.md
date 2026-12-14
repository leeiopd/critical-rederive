# Improvement finding record

The persistent record of one finding: `improvements/<ID>/diagnosis.md`. It extends [technical-finding.md](technical-finding.md). Fill every technical-finding field first, then add the improvement fields below. Unknown values are written as "확인 필요: <what and where>", never guessed. Keep code excerpts to a few lines at most.

```markdown
# <ID> <title>

<!-- 1. All fields of templates/technical-finding.md, with these clarifications -->
<!--    ID: domain prefix per evidence-validation.md §4 (TX-001, CONC-004 ...) -->
<!--    Source: path and line range, e.g. src/.../StockService.kt:9-13 -->

## Improvement fields

| Field | Value |
|---|---|
| Repository commit | <short sha the finding was validated against> |
| Status | <DISCOVERED / NEEDS_VERIFICATION / VERIFIED / COACHING / DESIGN_PROPOSED / DESIGN_REVIEWED / IMPLEMENTED / VALIDATION_PENDING / RESOLVED / DEFERRED / ACCEPTED_RISK / STALE> |
| Technical impact | <0-5> (prioritization.md) |
| Business impact | <words; BIZ? when unconfirmed> |
| Learning value | <1-5> |
| Estimated effort | <XS / S / M / L / XL / UNKNOWN> |
| Urgency | <IMMEDIATE / HIGH / NORMAL / LOW / DEFERRED> |
| Priority rationale | <one or two sentences naming the ordering rule> |
| Underlying engineering concept | <e.g. lost update, at-least-once delivery> |
| Required prerequisite knowledge | <concepts, with learner mastery if known> |
| Related findings | <IDs, THEME-n> |
| Last reviewed | <YYYY-MM-DD> |

- **Improvement alternatives**: <options incl. keeping the current design; effort and trade-off each>
- **Verification criteria**: <the reproducible conditions that must hold for RESOLVED, e.g. "동시 2요청 테스트가 old code에서 실패하고 new code에서 통과">

## History
- <YYYY-MM-DD> <status change or revalidation> (<mode>, commit <sha>)
```
