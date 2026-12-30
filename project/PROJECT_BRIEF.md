# Project brief — MTL-SOLO-DA-069

**Gender Pay Gap Benchmarking Analysis** | Data Analytics | 7–10 days | Beginner–Intermediate | Solo

## Commission
An HR manager needs to benchmark reported gender pay gaps against comparable sector peers rather than treating a single employer figure in isolation.

Stakeholder: HR analytics manager at a fictional employer. Decision: How does one selected employer's published median hourly pay gap compare with sector peers, and what should HR investigate?

## Scope
2025–26 completed reporting year and 2024–25; one SIC sector defined reproducibly; employer-level benchmarking (not worker-weighted); latest cross-section and matched EmployerId cohort for change.

## Required questions
1. What is the median of employer-reported median hourly gaps for the selected sector?
2. How far from the benchmark is the chosen employer, and how does the matched cohort change?
3. What quartile representation differences warrant further investigation?

## Core requirements
- R1: Freeze the scope, source versions, data grain, definitions and eligibility rules; Pick one SIC code/prefix and selected employer using public reporting; handle multi-code membership once per employer and define latest cohort. Validate duplicates, missing and ranges for quartile percentages (gap may be negative; not bounded as proportions).
- R2: Calculate latest employer-level median of reported median hourly gaps, distribution and selected employer difference in pp; report number of employers and exclusions; no worker-weighted interpretation.
- R3: Match unique EmployerId across two reporting years with same scope rule, report coverage and matched changes separately; inspect female top vs lower quartile representation.
- R4: Create comparison table and three labelled charts (distribution, matched year comparison, quartile composition). Independently reproduce five figures and verify sign convention.
- R5: Recommend internal HR investigations without interpreting gap as proof of unequal pay for equal work or causation.

## Data
1. **[UK gender pay gap reporting CSV](https://gender-pay-gap.service.gov.uk/Viewing/download)** — Choose 2025 to 2026 (4.22 MB) and 2024 to 2025 (4.26 MB). Read glossary on page including EmployerId, SicCodes, DiffMedianHourlyPercent and FemaleTopQuartile. Use only required public employer data; omit signatories and addresses.
   - Rights: OGL listed at https://www.data.gov.uk/dataset/54219db1-dd98-49d9-a383-a5978bb0aeb9/gender-pay-gap ; credit source; avoid personal data and third-party fields.

## Output contract
outputs/sector_summary.csv: year,sector_code,eligible_employers,median_reported_median_gap_pct,matched_count; outputs/employer_comparison.csv: employer_id,reported_gap_pct,benchmark_pct,gap_pp,female_top_pct,female_lower_pct; outputs/matched_change.csv and charts.

## Acceptance and handover
- **D1 — Discovery and governance:** scope and source manifest, peer eligibility rules
- **D2 — Implementation:** analysis/pay_gap.py or notebook/Power Query with repeatable transformations
- **D3 — Measured results:** outputs/sector_summary.csv, employer_comparison.csv, matched_change.csv and charts
- **D4 — Validation:** test results and independent calculations
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Sector benchmark | Unweighted median of eligible employers' reported median hourly gaps; report denominator/exclusions. |
| K2 | Employer benchmark gap | Selected reported gap minus sector benchmark pp; exact independent check. |
| K3 | Matched change | Median of employer-specific latest−prior gap changes for matched cohort; document denominator and distinct from change in cross-sectional medians. |
| K4 | Quartile representation | Selected female top and lower quartile proportions and pp difference, verify source; descriptive only. |

No worker-level inference, equal pay legal conclusion, discrimination diagnosis, causal policy impact or naming/shaming; use aggregate evidence and only selected public employer output.

See [criteria](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md), [getting started](GETTING_STARTED.md).
