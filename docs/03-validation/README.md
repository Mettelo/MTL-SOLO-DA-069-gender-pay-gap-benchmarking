# Validation evidence

Populate test_results.csv with actual outcomes; keep independent spot-check files and test outputs. Create comparison table and three labelled charts (distribution, matched year comparison, quartile composition). Independently reproduce five figures and verify sign convention.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Sector selection | Verify five SIC memberships, multi-code deduplication. | One row per employer/year; membership traceable. |
| T2 — Sign and null | Inspect positive/negative gaps and blank values; quartile bounds. | Correct sign; missing not 0; invalid quartile flagged. |
| T3 — Cohort join | Audit EmployerId intersection and exclusions. | No duplicated matched employers; count reconciles. |
| T4 — Metric audit | Independently reproduce five values and median. | Exact to source precision; no weighting claim. |
| T5 — Rerun | Execute original workflow again. | Same membership, stats, charts. |
