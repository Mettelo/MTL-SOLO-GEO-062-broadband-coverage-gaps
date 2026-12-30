# Data acquisition — MTL-SOLO-GEO-062

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate. **New to geospatial data?** Follow the [beginner walkthrough](DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis) in order: required files, publisher download actions, extraction, QGIS import and checks.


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


### Direct access and exact file selection

- **[Ofcom fixed broadband coverage ZIP](https://www.ofcom.org.uk/siteassets/resources/documents/research-and-data/multi-sector/infrastructure-research/connected-nations-2026/202607-fixed-broadband-coverage.zip?v=429140)** — Extract archive, find local/unitary authority coverage data (not postcode or take-up).
- **[Ofcom coverage data notes](https://www.ofcom.org.uk/phones-and-broadband/coverage-and-speeds/connected-nations-2026/data-downloads-2026)** — Click About this data: Fixed broadband coverage and full fibre take-up; inspect metric definitions.
- **[ONS LAD GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Select published vintage; catalogue fallback in README.
- **[ONS LAD-to-region lookup](https://www.data.gov.uk/dataset/0d3aa3a1-1bed-4202-b786-759e806a024c/local-authority-district-to-region-april-2025-lookup-in-en-v2)** — Download CSV via Data links or linked ArcGIS Hub; verify codes align with Ofcom release.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.
