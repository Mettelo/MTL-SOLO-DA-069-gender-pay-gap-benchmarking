# Deliverables — MTL-SOLO-DA-069

- **D1 — Discovery and governance:** scope and source manifest, peer eligibility rules
- **D2 — Implementation:** analysis/pay_gap.py or notebook/Power Query with repeatable transformations
- **D3 — Measured results:** outputs/sector_summary.csv, employer_comparison.csv, matched_change.csv and charts
- **D4 — Validation:** test results and independent calculations
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Minimum evidence |
|---|---|
| D1 | Actual source links/version/date/hash/licence; scope, stakeholder, grain, field mapping, actual input counts and assumptions; predeclared sample/splits/thresholds where relevant. |
| D2 | Runnable implementation or editable project; reproducible configuration, input/output paths, transformation decisions and clear failure messages. Implement the specific contract below. |
| D3 | Actual measured K1–K4, numerator/denominator/units and quality exceptions; editable table and labelled visual(s), no invented values. |
| D4 | Executed T1–T5, expected vs observed evidence, independently recomputed checks, defects and retest. |
| D5 | One-page sponsor decision, 3 measured findings, 2 next actions, one uncertainty, scope boundary, runbook with instructions for source acquisition, setup, run/refresh and checks. |
| D6 | Evidence index D1–D6, AC1–AC6, T1–T5, K1–K4; review access, exact commit/tag, assistance attribution. |

## Contract
outputs/sector_summary.csv: year,sector_code,eligible_employers,median_reported_median_gap_pct,matched_count; outputs/employer_comparison.csv: employer_id,reported_gap_pct,benchmark_pct,gap_pp,female_top_pct,female_lower_pct; outputs/matched_change.csv and charts.

Equivalent paths/tools allowed only if evidence map and contract are preserved. Use labelled fixtures only for testing. Output should not contain unrestricted redistribution of data contrary to licence.
