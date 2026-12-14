# Before-and-after review

Output of `verify` and the diff branch of `evaluate`. Appended to `improvements/<ID>/validation.md` when persistence is on. Axes and outcome rules: references/regression-validation.md.

```markdown
## Review <YYYY-MM-DD> · <ID> · <verify | evaluate>

- Original commit: <sha> | Current commit: <sha> | Changed files: <paths>
- Outcome: <VERIFIED_IMPROVEMENT / PARTIAL_IMPROVEMENT / NO_SIGNIFICANT_CHANGE / REGRESSION / INSUFFICIENT_EVIDENCE>
- Status change: <before> -> <after>

| Axis | Original | Current | Evidence (tag) |
|---|---|---|---|
| Correctness guarantees | | | |
| Original counterexample | violates <invariant> | <holds / still violates> | |
| New failure scenarios | - | <found / none found in step 4> | |
| Complexity | | | |
| Performance | | | <measurement or reasoning> |
| Operational cost | | | |
| Test coverage | | | |
| Compatibility | | | |

### Tests
| Test | Status (PROPOSED / WRITTEN / EXECUTED / PASSED) | Fails on original? | Output |
|---|---|---|---|

### Untested assumptions
- <...>

### Verification criteria check
- <criterion from the record>: <met / not met / not evidenced>

### Remaining uncertainty
- <...>
```

`RESOLVED` requires outcome `VERIFIED_IMPROVEMENT` and every verification criterion met.
