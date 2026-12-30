# Local build and reproducibility

Python pandas, SQL or Excel/Power Query; Matplotlib or BI visualisation optional.

1. **Explore and scope:** Pick one SIC code/prefix and selected employer using public reporting; handle multi-code membership once per employer and define latest cohort. Validate duplicates, missing and ranges for quartile percentages (gap may be negative; not bounded as proportions).
2. **Prepare data:** Calculate latest employer-level median of reported median hourly gaps, distribution and selected employer difference in pp; report number of employers and exclusions; no worker-weighted interpretation.
3. **Build and analyse:** Match unique EmployerId across two reporting years with same scope rule, report coverage and matched changes separately; inspect female top vs lower quartile representation.
4. **Evaluate and validate:** Create comparison table and three labelled charts (distribution, matched year comparison, quartile composition). Independently reproduce five figures and verify sign convention.
5. **Recommend and hand over:** Recommend internal HR investigations without interpreting gap as proof of unequal pay for equal work or causation.

## Local setup
Record OS, software version, packages tested, input file locators and paths. Python: isolated virtual environment, tested requirements, run commands and separate evaluation/check command. GUI: save editable file and document menu actions/processing model, refresh settings and exports. No paid dependencies required. Store raw data ignored, preserve input hashes.

## Output contract
outputs/sector_summary.csv: year,sector_code,eligible_employers,median_reported_median_gap_pct,matched_count; outputs/employer_comparison.csv: employer_id,reported_gap_pct,benchmark_pct,gap_pp,female_top_pct,female_lower_pct; outputs/matched_change.csv and charts.

## Clean rerun and recovery
Re-run from frozen input using documented commands. Missing inputs or schema changes must fail visibly; log exception, fix and retest. Never silently replace data or tune on final test labels. Record actual execution time and any blockers.


## Recommended actual implementation route

Follow [practical walkthrough](PRACTICAL_WALKTHROUGH.md) for precise tool steps, inspection commands and checkpoints.
