# Acceptance criteria — MTL-SOLO-DA-069

Use NOT RUN, PASS, FAIL or BLOCKED. Do not conflate assignment acceptance with a proposed performance target. Critical defects block acceptance.

| Gate | Pass evidence |
|---|---|
| AC1 / D1 | Scope frozen, original source/version/date/hash, rights and attribution, data profile/field mapping, actual exclusions and assumptions recorded. |
| AC2 / D2 | R2–R3 implementation runs locally or refreshes in editable tools; output contract fulfilled; errors visible. |
| AC3 / D3 | All K1–K4 computed correctly or explicitly blocked with evidence; denominators, units, source reconciliation and decision evidence. |
| AC4 / D4 | All T1–T5 executed and recorded; critical integrity issues fixed/retested. |
| AC5 / D5 | Sponsor question answered using at least three measured findings, two next actions and one material limitation; no unsupported outcome claims. |
| AC6 / D6 | Evidence index, actual commands/GUI steps, final tag and reviewer access, assistance disclosure and contributions complete. |

## Required domain tests
| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Sector selection | Verify five SIC memberships, multi-code deduplication. | One row per employer/year; membership traceable. |
| T2 — Sign and null | Inspect positive/negative gaps and blank values; quartile bounds. | Correct sign; missing not 0; invalid quartile flagged. |
| T3 — Cohort join | Audit EmployerId intersection and exclusions. | No duplicated matched employers; count reconciles. |
| T4 — Metric audit | Independently reproduce five values and median. | Exact to source precision; no weighting claim. |
| T5 — Rerun | Execute original workflow again. | Same membership, stats, charts. |

Record all in [test-results template](../docs/03-validation/test_results.csv). Label self-testing; no imaginary reviewer. If source unavailable, mark blocked with evidence. Use [rubric](ASSESSMENT_RUBRIC.md) for threshold score.
