# Gender Pay Gap Benchmarking Analysis

**MTL-SOLO-DA-069 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days · One participant**

## 1. What you are building

An HR manager needs to benchmark reported gender pay gaps against comparable sector peers rather than treating a single employer figure in isolation.

**Stakeholder:** HR analytics manager at a fictional employer (simulated professional assignment).

**Business decision:** How does one selected employer's published median hourly pay gap compare with sector peers, and what should HR investigate?

You will deliver a focused, reproducible prototype or analysis, not a production system. No team or paid software/service is required.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [2025 gender pay gap CSV](https://gender-pay-gap.service.gov.uk/viewing/download-data/2025)
- [2024 gender pay gap CSV](https://gender-pay-gap.service.gov.uk/viewing/download-data/2024)



1. **[UK gender pay gap reporting CSV](https://gender-pay-gap.service.gov.uk/Viewing/download)** — Choose 2025 to 2026 (4.22 MB) and 2024 to 2025 (4.26 MB). Read glossary on page including EmployerId, SicCodes, DiffMedianHourlyPercent and FemaleTopQuartile. Use only required public employer data; omit signatories and addresses.
   - Rights: OGL listed at https://www.data.gov.uk/dataset/54219db1-dd98-49d9-a383-a5978bb0aeb9/gender-pay-gap ; credit source; avoid personal data and third-party fields.

### Direct access and exact file selection

- **[2025–26 employer reporting CSV](https://gender-pay-gap.service.gov.uk/viewing/download-data/2025)** — Completed reporting year.
- **[2024–25 employer reporting CSV](https://gender-pay-gap.service.gov.uk/viewing/download-data/2024)** — Prior completed reporting year.
- **[Publisher column glossary](https://gender-pay-gap.service.gov.uk/Viewing/download)** — Use EmployerId, SicCodes, DiffMedianHourlyPercent and female quartile proportions; omit names of signatories and addresses.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

**What to look for:** EmployerId, EmployerName (optional for selected organisation), SicCodes, DiffMedianHourlyPercent, FemaleTopQuartile, FemaleLowerQuartile, year; optional EmployerSize if defined. Positive gap means men's hourly pay higher.

**Scope:** 2025–26 completed reporting year and 2024–25; one SIC sector defined reproducibly; employer-level benchmarking (not worker-weighted); latest cross-section and matched EmployerId cohort for change.

**First checkpoint:** Open latest CSV, inspect one employer and identify exact employer identifier, SIC list, sign convention and quartile values.

Keep original files locally, document exact acquisition details and confirm rights before sharing. See [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md). Publisher listings have been reviewed; actual downloads and source schema must be confirmed by the participant before work.

## 3. Questions your work must answer

1. What is the median of employer-reported median hourly gaps for the selected sector?
2. How far from the benchmark is the chosen employer, and how does the matched cohort change?
3. What quartile representation differences warrant further investigation?

## 4. How to complete the project

1. **Explore and scope:** Pick one SIC code/prefix and selected employer using public reporting; handle multi-code membership once per employer and define latest cohort. Validate duplicates, missing and ranges for quartile percentages (gap may be negative; not bounded as proportions).
2. **Prepare data:** Calculate latest employer-level median of reported median hourly gaps, distribution and selected employer difference in pp; report number of employers and exclusions; no worker-weighted interpretation.
3. **Build and analyse:** Match unique EmployerId across two reporting years with same scope rule, report coverage and matched changes separately; inspect female top vs lower quartile representation.
4. **Evaluate and validate:** Create comparison table and three labelled charts (distribution, matched year comparison, quartile composition). Independently reproduce five figures and verify sign convention.
5. **Recommend and hand over:** Recommend internal HR investigations without interpreting gap as proof of unequal pay for equal work or causation.

**Recommended path:** Default: select one documented SIC prefix with at least 20 eligible employers if available (e.g. SIC 62, computer programming/consultancy); select one employer with two valid releases from that peer set.

For exact software actions and first working example, follow the [Practical implementation walkthrough](project/PRACTICAL_WALKTHROUGH.md). **First successful checkpoint:** One real EmployerId appears in both reporting years; SIC inclusion and positive/negative pay-gap meanings are documented.

**Tools:** Python pandas, SQL or Excel/Power Query; Matplotlib or BI visualisation optional.

**Learning resources:** <https://pandas.pydata.org/docs/user_guide/merging.html> · <https://gender-pay-gap.service.gov.uk/Viewing/download>. Read [Getting started](project/GETTING_STARTED.md) for checkpoints and troubleshooting.

## 5. What you must submit

- **D1 — Discovery and governance:** scope and source manifest, peer eligibility rules
- **D2 — Implementation:** analysis/pay_gap.py or notebook/Power Query with repeatable transformations
- **D3 — Measured results:** outputs/sector_summary.csv, employer_comparison.csv, matched_change.csv and charts
- **D4 — Validation:** test results and independent calculations
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

See the [deliverables specification](project/DELIVERABLES.md) for exact evidence and [output contract](project/LOCAL_BUILD_GUIDE.md). An editable project/code is required; screenshots alone are insufficient.

## 6. How you know you have finished

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Sector benchmark | Unweighted median of eligible employers' reported median hourly gaps; report denominator/exclusions. |
| K2 | Employer benchmark gap | Selected reported gap minus sector benchmark pp; exact independent check. |
| K3 | Matched change | Median of employer-specific latest−prior gap changes for matched cohort; document denominator and distinct from change in cross-sectional medians. |
| K4 | Quartile representation | Selected female top and lower quartile proportions and pp difference, verify source; descriptive only. |

Run [five required validation tests](project/ACCEPTANCE_CRITERIA.md) and document actual results. A proposed performance target is not a guaranteed outcome: a justified negative result can meet the assessment standard if the evidence is accurate.

**Worked interpretation (illustrative, not actual results):** Illustrative: employer 12%, sector median of reported gaps 8%; difference +4 pp. This does not mean employees are paid 4% unfairly.

## 7. Detailed instructions

| When | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Plan and build | [Requirements](project/REQUIREMENTS_TRACEABILITY.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) · [Local build](project/LOCAL_BUILD_GUIDE.md) |
| Validate | [Success metrics](project/SUCCESS_METRICS.md) · [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [100-point rubric](project/ASSESSMENT_RUBRIC.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final submission](submission/FINAL_SUBMISSION.md) · [Contribution policy](CONTRIBUTIONS.md) |

## 8. Submit your own work

Create your own delivery repository named `MTL-SOLO-DA-069-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, use the specified structure, record the reviewed master commit, tag `v1.0-mettelo-submission`, and submit the repository URL. Work independently and disclose assistance. Do not commit large raw datasets, confidential data or credentials.

**Scope boundary:** No worker-level inference, equal pay legal conclusion, discrimination diagnosis, causal policy impact or naming/shaming; use aggregate evidence and only selected public employer output.

---
**Mettelo — Built for What’s Next**
