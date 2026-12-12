# Method: rules before the result

Every idea is treated as a hypothesis and tested the same way.

1. **Pre-register.** Before looking at any outcome, the rule, the data window and the bar it must clear are written down and frozen.
2. **Judge once.** The result is read once, against the frozen rule. No tuning after the fact.
3. **Confirm forward.** A rule that passes is only used after it holds on a later period it has never seen. Many first passes do not survive this step.
4. **Keep the failures.** Failed ideas stay in the record, so they are not rebuilt later without new data.

Status words used in RESULTS.md:

| Status | Meaning |
|---|---|
| CONFIRMED | held in two separate periods |
| PASS | met its frozen bar once |
| EXPLORING | signal seen in one period, not yet confirmed |
| FAIL / NEGATIVE | did not hold |
| MIXED, INCONCLUSIVE, INSUFFICIENT | no clear answer or too little data |
| VOID | discarded because of a data problem |

Real execution is part of the grading: fills, slippage and fees are counted, not ideal prices.
