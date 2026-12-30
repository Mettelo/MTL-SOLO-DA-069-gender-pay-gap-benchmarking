# Practical implementation walkthrough — Gender Pay Gap Benchmarking Analysis

One recommended route that a recent bootcamp graduate can follow. The snippets are setup/inspection hints, not a finished analysis. The required deliverables and acceptance gates in the specification remain authoritative.

## 1. Confirm scope
Default: select one documented SIC prefix with at least 20 eligible employers if available (e.g. SIC 62, computer programming/consultancy); select one employer with two valid releases from that peer set.

## 2. Acquire actual data
- **[2025–26 employer reporting CSV](https://gender-pay-gap.service.gov.uk/viewing/download-data/2025)** — Completed reporting year.
- **[2024–25 employer reporting CSV](https://gender-pay-gap.service.gov.uk/viewing/download-data/2024)** — Prior completed reporting year.
- **[Publisher column glossary](https://gender-pay-gap.service.gov.uk/Viewing/download)** — Use EmployerId, SicCodes, DiffMedianHourlyPercent and female quartile proportions; omit names of signatories and addresses.

Use the original official landing pages in [data acquisition guide](../data/README.md) as fallbacks. Retain raw files in data/raw, record exact URL and SHA-256 and observed schema in [source manifest](../data/metadata/SOURCE_MANIFEST.md). Publisher listings have been checked; the downloads and workflows have not been executed here. Report any blocker; never make up missing data.

## 3. Build in this sequence

### Step 1
Download both CSVs. Install `pip install pandas matplotlib` or use Excel Power Query. Inspect columns with `pd.read_csv(path,nrows=5)`. Keep EmployerId, employer name for selected public employer only, SicCodes, DiffMedianHourlyPercent, FemaleTopQuartile and FemaleLowerQuartile. Confirm sign convention; do not copy signatory/address fields.

### Step 2
Parse SIC into separate exact codes using observed separators, match chosen prefix to individual codes, not substring across an entire string. Preserve a single employer/year if multiple codes match. Profile blank/duplicate IDs and conflicting values, no silent deduplication. Choose an employer present in both eligible years; freeze scope.

### Step 3
Compute latest peer median of employers' reported median hourly gaps (including selected employer by default, explicitly state); report denominator and excluded gaps. Compute selected employer gap minus benchmark in percentage points. Join eligible years on EmployerId (one-to-one); compute within-employer changes then their median. Do not treat cross-sectional average as worker-weighted.

### Step 4
Create distribution plot of latest peer gaps, two-year chosen employer vs comparable peer benchmark chart, and top/lower quartile chart. Independently calculate five source values and median. Preserve null values, avoid group counts with misleading denominators.

### Step 5
Export aggregate/selected employer outputs, three findings, two next actions; no causal or legal equal-pay inference. If fewer than 20 eligible peers, report small sample or predeclare another prefix before analysis.


## 4. Completion checkpoint

One real EmployerId appears in both reporting years; SIC inclusion and positive/negative pay-gap meanings are documented.

## 5. Before handing over

- Work through [required acceptance tests](ACCEPTANCE_CRITERIA.md) and record actual outcomes in [test outcomes CSV](../docs/03-validation/test_results.csv).
- Produce each [deliverable](DELIVERABLES.md), report all [metrics](SUCCESS_METRICS.md), and show conclusions with measured evidence. No synthetic numbers are dataset findings.
- Save reproducible steps, editable code/report/project, versions, exact commands or GUI actions, evidence paths and validation. Any blocked data, licence, runtime, or calculation must be labelled visibly.
- Complete [final submission](../submission/FINAL_SUBMISSION.md) with tag and reviewer access.
