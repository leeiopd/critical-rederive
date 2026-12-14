# Restricted finding record

The one record per finding: `improvements/<ID>/diagnosis.md`. It holds the public fields and the restricted analysis (controlled-disclosure.md §1). It extends [technical-finding.md](technical-finding.md). Unknown values are written as "확인 필요: <what and where>", never guessed. Keep code excerpts to a few lines.

```markdown
# <ID> <internal title: may name the mechanism; never shown before release>

## Public
| Field | Value |
|---|---|
| Public title | <neutral, controlled-disclosure.md §2> |
| Domain | <prefix domain> |
| Scope | <module or flow, no path:line> |
| Severity / Confidence | <...> / <...> |
| Prerequisite topics | <neutral concept names or IDs> |
| Learning objectives | <what the learner will be able to do> |
| Validation | <DISCOVERED / NEEDS_VERIFICATION / VERIFIED / STALE> |
| Learning | <spaced-repetition.md §3 learning status> |
| Remediation | <UNCHANGED / PROPOSED / IMPLEMENTED_IN_APPLICATION / VALIDATION_PENDING / RESOLVED / DEFERRED / ACCEPTED_RISK> |
| Disclosure | <undisclosed / title-level (legacy) / revealed YYYY-MM-DD by reveal / audit / direct / rung 5 / severe-defect> |
| Curriculum path | <concept IDs in order, or "not built"> |

## Restricted
<!-- All fields of templates/technical-finding.md: classification, source path:line-range, invariant, mechanism, trigger, counterexample, evidence tags, missing evidence, consequences -->

| Field | Value |
|---|---|
| Repository commit | <short sha> |
| Technical impact | <0-5> (prioritization.md) |
| Business impact | <words; BIZ? when unconfirmed> |
| Learning value | <1-5> |
| Estimated effort | <XS / S / M / L / XL / UNKNOWN> |
| Urgency | <IMMEDIATE / HIGH / NORMAL / LOW / DEFERRED> |
| Priority rationale | <ordering rule and mechanism> |
| Underlying engineering concept | <standard name, e.g. lost update> |
| Related findings | <IDs, THEME-n> |

- **Alternatives and known solutions**: <incl. keeping the current design; guarantees, trade-offs>
- **Verification criteria (application)**: <conditions for RESOLVED>
- **Discovery comparison** (stage 6): <learner points: alone / with hints / explained / disproved / needs evidence>

## History
- <YYYY-MM-DD> <status change, release or revalidation> (<mode>, commit <sha>)
```
