# Getting started — Gender Pay Gap Benchmarking Analysis

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. Python pandas, SQL or Excel/Power Query; Matplotlib or BI visualisation optional. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://pandas.pydata.org/docs/user_guide/merging.html> · <https://gender-pay-gap.service.gov.uk/Viewing/download>.

## First session (30–90 minutes excluding downloads/install)

1. **[UK gender pay gap reporting CSV](https://gender-pay-gap.service.gov.uk/Viewing/download)** — Choose 2025 to 2026 (4.22 MB) and 2024 to 2025 (4.26 MB). Read glossary on page including EmployerId, SicCodes, DiffMedianHourlyPercent and FemaleTopQuartile. Use only required public employer data; omit signatories and addresses.
   - Rights: OGL listed at https://www.data.gov.uk/dataset/54219db1-dd98-49d9-a383-a5978bb0aeb9/gender-pay-gap ; credit source; avoid personal data and third-party fields.

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Open latest CSV, inspect one employer and identify exact employer identifier, SIC list, sign convention and quartile values.

### Direct access and exact file selection

- **[2025–26 employer reporting CSV](https://gender-pay-gap.service.gov.uk/viewing/download-data/2025)** — Completed reporting year.
- **[2024–25 employer reporting CSV](https://gender-pay-gap.service.gov.uk/viewing/download-data/2024)** — Prior completed reporting year.
- **[Publisher column glossary](https://gender-pay-gap.service.gov.uk/Viewing/download)** — Use EmployerId, SicCodes, DiffMedianHourlyPercent and female quartile proportions; omit names of signatories and addresses.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

## Practical tool instructions

### Recommended starting choice
Default: select one documented SIC prefix with at least 20 eligible employers if available (e.g. SIC 62, computer programming/consultancy); select one employer with two valid releases from that peer set.

### First five practical steps
1. Download both CSVs. Install `pip install pandas matplotlib` or use Excel Power Query. Inspect columns with `pd.read_csv(path,nrows=5)`. Keep EmployerId, employer name for selected public employer only, SicCodes, DiffMedianHourlyPercent, FemaleTopQuartile and FemaleLowerQuartile. Confirm sign convention; do not copy signatory/address fields.
2. Parse SIC into separate exact codes using observed separators, match chosen prefix to individual codes, not substring across an entire string. Preserve a single employer/year if multiple codes match. Profile blank/duplicate IDs and conflicting values, no silent deduplication. Choose an employer present in both eligible years; freeze scope.
3. Compute latest peer median of employers' reported median hourly gaps (including selected employer by default, explicitly state); report denominator and excluded gaps. Compute selected employer gap minus benchmark in percentage points. Join eligible years on EmployerId (one-to-one); compute within-employer changes then their median. Do not treat cross-sectional average as worker-weighted.
4. Create distribution plot of latest peer gaps, two-year chosen employer vs comparable peer benchmark chart, and top/lower quartile chart. Independently calculate five source values and median. Preserve null values, avoid group counts with misleading denominators.
5. Export aggregate/selected employer outputs, three findings, two next actions; no causal or legal equal-pay inference. If fewer than 20 eligible peers, report small sample or predeclare another prefix before analysis.

**Stop-and-check:** One real EmployerId appears in both reporting years; SIC inclusion and positive/negative pay-gap meanings are documented.

[Dedicated walkthrough](PRACTICAL_WALKTHROUGH.md).

## Day 1–2 — Discovery

Pick one SIC code/prefix and selected employer using public reporting; handle multi-code membership once per employer and define latest cohort. Validate duplicates, missing and ranges for quartile percentages (gap may be negative; not bounded as proportions).

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze 2025–26 completed reporting year and 2024–25; one SIC sector defined reproducibly; employer-level benchmarking (not worker-weighted); latest cross-section and matched EmployerId cohort for change. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. What is the median of employer-reported median hourly gaps for the selected sector?
2. How far from the benchmark is the chosen employer, and how does the matched cohort change?
3. What quartile representation differences warrant further investigation?

## Days 2–5 — Build

Calculate latest employer-level median of reported median hourly gaps, distribution and selected employer difference in pp; report number of employers and exclusions; no worker-weighted interpretation.

Match unique EmployerId across two reporting years with same scope rule, report coverage and matched changes separately; inspect female top vs lower quartile representation.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: outputs/sector_summary.csv: year,sector_code,eligible_employers,median_reported_median_gap_pct,matched_count; outputs/employer_comparison.csv: employer_id,reported_gap_pct,benchmark_pct,gap_pp,female_top_pct,female_lower_pct; outputs/matched_change.csv and charts.

## Days 5–8 — Validate

Create comparison table and three labelled charts (distribution, matched year comparison, quartile composition). Independently reproduce five figures and verify sign convention.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Sector selection | Verify five SIC memberships, multi-code deduplication. | One row per employer/year; membership traceable. |
| T2 — Sign and null | Inspect positive/negative gaps and blank values; quartile bounds. | Correct sign; missing not 0; invalid quartile flagged. |
| T3 — Cohort join | Audit EmployerId intersection and exclusions. | No duplicated matched employers; count reconciles. |
| T4 — Metric audit | Independently reproduce five values and median. | Exact to source precision; no weighting claim. |
| T5 — Rerun | Execute original workflow again. | Same membership, stats, charts. |

Do not mark tests as passed without real evidence. Log failing/blocked checks, fixes and retest. Independently check five examples using source data or separate calculations. Report all metrics:

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Sector benchmark | Unweighted median of eligible employers' reported median hourly gaps; report denominator/exclusions. |
| K2 | Employer benchmark gap | Selected reported gap minus sector benchmark pp; exact independent check. |
| K3 | Matched change | Median of employer-specific latest−prior gap changes for matched cohort; document denominator and distinct from change in cross-sectional medians. |
| K4 | Quartile representation | Selected female top and lower quartile proportions and pp difference, verify source; descriptive only. |

## Final days — Handover

Recommend internal HR investigations without interpreting gap as proof of unequal pay for equal work or causation.

- **D1 — Discovery and governance:** scope and source manifest, peer eligibility rules
- **D2 — Implementation:** analysis/pay_gap.py or notebook/Power Query with repeatable transformations
- **D3 — Measured results:** outputs/sector_summary.csv, employer_comparison.csv, matched_change.csv and charts
- **D4 — Validation:** test results and independent calculations
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

Use [rubric](ASSESSMENT_RUBRIC.md), [submission guide](../submission/SUBMISSION_GUIDE.md). Timebox within 7–10 days. Re-run or refresh from frozen inputs and check evidence path links.

## Troubleshooting and limits

If a download changes, navigate from the publisher landing page, record the new release and request scope approval rather than substituting fabricated data. If names differ, inspect and record the actual schema. If units/keys/rights cannot be verified, stop that affected calculation and log BLOCKED. Use a local free equivalent where possible. No worker-level inference, equal pay legal conclusion, discrimination diagnosis, causal policy impact or naming/shaming; use aggregate evidence and only selected public employer output.

**Interpretation example (not project results):** Illustrative: employer 12%, sector median of reported gaps 8%; difference +4 pp. This does not mean employees are paid 4% unfairly.
