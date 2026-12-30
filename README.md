# Full-Fibre Broadband Coverage Gap Analysis

**MTL-SOLO-GEO-062 · Mettelo Solo Project · Geospatial Analytics · Beginner–Intermediate · 7–10 days · One participant**

## 1. What you are building

Coverage statistics are published, but a regional team needs to identify local authorities with relatively low full-fibre availability without confusing availability and subscription.

**Stakeholder:** Regional digital inclusion infrastructure analyst (simulated professional assignment).

**Business decision:** Which three local authorities merit targeted infrastructure review?

You will deliver a focused, reproducible prototype or analysis, not a production system. No team or paid software/service is required.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check. For a first-time QGIS user, follow the [beginner walkthrough](data/DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis).

- [Ofcom July 2026 fixed broadband ZIP](https://www.ofcom.org.uk/siteassets/resources/documents/research-and-data/multi-sector/infrastructure-research/connected-nations-2026/202607-fixed-broadband-coverage.zip?v=429140)
- [Ofcom original page](https://www.ofcom.org.uk/phones-and-broadband/coverage-and-speeds/connected-nations-2026/data-downloads-2026)



1. **[Ofcom Connected Nations 2026](https://www.ofcom.org.uk/phones-and-broadband/coverage-and-speeds/connected-nations-2026/data-downloads-2026)** — Under Fixed broadband coverage, download the local and unitary authority fixed coverage tables and read the field definitions; choose full-fibre availability for a consistent premises type. Do not select take-up or performance as a substitute.
   - Rights: OGL v3 per Ofcom data notes; credit Ofcom.
2. **[ONS local authority boundaries](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download GeoPackage or Shapefile, use LAD code; verify geography vintage matches Ofcom. If not use publisher-matching boundaries.
   - Rights: OGL; credit ONS and OS. https://www.ons.gov.uk/methodology/geography/licences

### Direct access and exact file selection

- **[Ofcom fixed broadband coverage ZIP](https://www.ofcom.org.uk/siteassets/resources/documents/research-and-data/multi-sector/infrastructure-research/connected-nations-2026/202607-fixed-broadband-coverage.zip?v=429140)** — Extract archive, find local/unitary authority coverage data (not postcode or take-up).
- **[Ofcom coverage data notes](https://www.ofcom.org.uk/phones-and-broadband/coverage-and-speeds/connected-nations-2026/data-downloads-2026)** — Click About this data: Fixed broadband coverage and full fibre take-up; inspect metric definitions.
- **[ONS LAD GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Select published vintage; catalogue fallback in README.
- **[ONS LAD-to-region lookup](https://www.data.gov.uk/dataset/0d3aa3a1-1bed-4202-b786-759e806a024c/local-authority-district-to-region-april-2025-lookup-in-en-v2)** — Download CSV via Data links or linked ArcGIS Hub; verify codes align with Ofcom release.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

**What to look for:** Local authority code/name, geography level, reference period, full-fibre availability rate, eligible premises and covered premises if published, official England benchmark (same premises definition).

**Scope:** One English region; July 2026 snapshot; local authority-level full-fibre availability only, with England published comparable benchmark if present.

**First checkpoint:** Open the coverage file and identify a value, unit, geography code and its matching boundary.

Keep original files locally, document exact acquisition details and confirm rights before sharing. See [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md). Publisher listings have been reviewed; actual downloads and source schema must be confirmed by the participant before work.

## 3. Questions your work must answer

1. Which authorities have lowest availability?
2. How far below the comparable benchmark are they?
3. Which three should be reviewed and what extra premises-level evidence is needed?

## 4. How to complete the project

1. **Explore and scope:** Read Ofcom definitions; isolate one geography level, premises type and period. Validate percentages and codes, remove country totals from LAD rows.
2. **Prepare data:** Join to ONS geometries by code, not name. Record unmatched keys and resolve geography vintage; retain missing coverage as missing.
3. **Build and analyse:** Calculate gap = compatible benchmark minus authority percentage in percentage points; if no official benchmark use an explicitly labelled unweighted median of eligible authorities. Never average rates as a regional coverage estimate.
4. **Evaluate and validate:** Create graduated coverage map with no-data category and ranked scorecard. Verify five source figures and matched codes independently.
5. **Recommend and hand over:** Recommend three low-availability authorities; distinguish coverage from adoption, affordability, quality or actual connectivity.

**Recommended path:** Default: Yorkshire and The Humber; July 2026 coverage snapshot, LADs only.

For exact software actions and first working example, follow the [Practical implementation walkthrough](project/PRACTICAL_WALKTHROUGH.md). **First successful checkpoint:** One known local authority is matched by geographic code, one source coverage rate agrees exactly with your working table, and the region filter is documented.

**Tools:** QGIS or GeoPandas; CSV spreadsheet/LibreOffice for independent checks.

**Learning resources:** <https://docs.qgis.org/latest/en/docs/training_manual/> · <https://geopandas.org/en/stable/docs/user_guide/mergingdata.html>. Read [Getting started](project/GETTING_STARTED.md) for checkpoints and troubleshooting.

## 5. What you must submit

- **D1 — Discovery and governance:** config/scope.md and source manifest
- **D2 — Implementation:** analysis/coverage.qgz + documented processing or analysis/coverage.py
- **D3 — Measured results:** outputs/broadband_scorecard.csv, outputs/broadband.gpkg, outputs/coverage_map.png
- **D4 — Validation:** test results and independent join/rate audit
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

See the [deliverables specification](project/DELIVERABLES.md) for exact evidence and [output contract](project/LOCAL_BUILD_GUIDE.md). An editable project/code is required; screenshots alone are insufficient.

## 6. How you know you have finished

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Boundary join coverage | Matched eligible LAD codes / eligible LAD codes; 100% accounted for. |
| K2 | Availability | Published comparable percent; five spot checks match source precision. |
| K3 | Benchmark gap | Benchmark minus coverage in pp; reproduce with independent arithmetic. |
| K4 | Priority list | Three lowest eligible rates (ties documented); map and scorecard agree. |

Run [five required validation tests](project/ACCEPTANCE_CRITERIA.md) and document actual results. A proposed performance target is not a guaranteed outcome: a justified negative result can meet the assessment standard if the evidence is accurate.

**Worked interpretation (illustrative, not actual results):** Illustrative: benchmark 85%, LAD 72%; gap = 13 percentage points, not 13% relative.

## 7. Detailed instructions

| When | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Plan and build | [Requirements](project/REQUIREMENTS_TRACEABILITY.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) · [Local build](project/LOCAL_BUILD_GUIDE.md) |
| Validate | [Success metrics](project/SUCCESS_METRICS.md) · [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [100-point rubric](project/ASSESSMENT_RUBRIC.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final submission](submission/FINAL_SUBMISSION.md) · [Contribution policy](CONTRIBUTIONS.md) |

## 8. Submit your own work

Create your own delivery repository named `MTL-SOLO-GEO-062-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, use the specified structure, record the reviewed master commit, tag `v1.0-mettelo-submission`, and submit the repository URL. Work independently and disclose assistance. Do not commit large raw datasets, confidential data or credentials.

**Scope boundary:** No household inference, postcode-level estimates, subscription or investment feasibility claims.

---
**Mettelo — Built for What’s Next**
