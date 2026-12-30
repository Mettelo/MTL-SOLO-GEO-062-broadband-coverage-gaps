# Data acquisition — MTL-SOLO-GEO-062

1. **[Ofcom Connected Nations 2026](https://www.ofcom.org.uk/phones-and-broadband/coverage-and-speeds/connected-nations-2026/data-downloads-2026)** — Under Fixed broadband coverage, download the local and unitary authority fixed coverage tables and read the field definitions; choose full-fibre availability for a consistent premises type. Do not select take-up or performance as a substitute.
   - Rights: OGL v3 per Ofcom data notes; credit Ofcom.
2. **[ONS local authority boundaries](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download GeoPackage or Shapefile, use LAD code; verify geography vintage matches Ofcom. If not use publisher-matching boundaries.
   - Rights: OGL; credit ONS and OS. https://www.ons.gov.uk/methodology/geography/licences

## Data grain and expected fields
Local authority code/name, geography level, reference period, full-fibre availability rate, eligible premises and covered premises if published, official England benchmark (same premises definition).

One English region; July 2026 snapshot; local authority-level full-fibre availability only, with England published comparable benchmark if present.

## Capture provenance
Save local original files without altering them. Record exact downloaded URL, date, edition, SHA-256 (e.g. `sha256sum filename` or Windows `Get-FileHash filename -Algorithm SHA256`), size, record count, licence, attribution and observed column mapping in [manifest](metadata/SOURCE_MANIFEST.md). No raw data bundled with this challenge; provider-listed download navigation has been checked but binaries/schema not executed. Prefer links and acquisition instructions over redistributing third-party records. If any source terms or version differ, document and resolve before publishing.

See [first steps](../project/GETTING_STARTED.md).
