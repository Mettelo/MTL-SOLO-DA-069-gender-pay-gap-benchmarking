# Data acquisition — MTL-SOLO-DA-069

1. **[UK gender pay gap reporting CSV](https://gender-pay-gap.service.gov.uk/Viewing/download)** — Choose 2025 to 2026 (4.22 MB) and 2024 to 2025 (4.26 MB). Read glossary on page including EmployerId, SicCodes, DiffMedianHourlyPercent and FemaleTopQuartile. Use only required public employer data; omit signatories and addresses.
   - Rights: OGL listed at https://www.data.gov.uk/dataset/54219db1-dd98-49d9-a383-a5978bb0aeb9/gender-pay-gap ; credit source; avoid personal data and third-party fields.

## Data grain and expected fields
EmployerId, EmployerName (optional for selected organisation), SicCodes, DiffMedianHourlyPercent, FemaleTopQuartile, FemaleLowerQuartile, year; optional EmployerSize if defined. Positive gap means men's hourly pay higher.

2025–26 completed reporting year and 2024–25; one SIC sector defined reproducibly; employer-level benchmarking (not worker-weighted); latest cross-section and matched EmployerId cohort for change.

## Capture provenance
Save local original files without altering them. Record exact downloaded URL, date, edition, SHA-256 (e.g. `sha256sum filename` or Windows `Get-FileHash filename -Algorithm SHA256`), size, record count, licence, attribution and observed column mapping in [manifest](metadata/SOURCE_MANIFEST.md). No raw data bundled with this challenge; provider-listed download navigation has been checked but binaries/schema not executed. Prefer links and acquisition instructions over redistributing third-party records. If any source terms or version differ, document and resolve before publishing.

See [first steps](../project/GETTING_STARTED.md).
