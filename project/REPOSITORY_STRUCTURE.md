# Delivery repository structure

```
README.md
CONTRIBUTIONS.md
project/                 # specification and rubric
config/                  # scope and settings/splits
analysis/                # notebooks, QGIS/BI projects, SQL or scripts
src/                     # reusable code if applicable
data/raw/                # original data kept locally (ignored)
data/processed/          # generated data kept locally (ignored)
data/metadata/            # source manifest and dictionaries
docs/01-discovery/       # requirements, profile, scope
docs/02-implementation/  # methods and decisions
docs/03-validation/      # tests and evidence
docs/04-handover/        # recommendation and runbook
outputs/                 # required shareable outputs
evaluation/              # model evidence where applicable
tests/                   # executable or manual checks
submission/              # completed evidence index
```

- **D1 — Discovery and governance:** scope and source manifest, peer eligibility rules
- **D2 — Implementation:** analysis/pay_gap.py or notebook/Power Query with repeatable transformations
- **D3 — Measured results:** outputs/sector_summary.csv, employer_comparison.csv, matched_change.csv and charts
- **D4 — Validation:** test results and independent calculations
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

outputs/sector_summary.csv: year,sector_code,eligible_employers,median_reported_median_gap_pct,matched_count; outputs/employer_comparison.csv: employer_id,reported_gap_pct,benchmark_pct,gap_pp,female_top_pct,female_lower_pct; outputs/matched_change.csv and charts.

Use clear relative paths and preserve data licensing. Add files as you implement; placeholders are not completed work.


The master also contains `project/PRACTICAL_WALKTHROUGH.md`, the recommended implementation pathway.
