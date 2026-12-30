# Getting started — Full-Fibre Broadband Coverage Gap Analysis

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. QGIS or GeoPandas; CSV spreadsheet/LibreOffice for independent checks. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://docs.qgis.org/latest/en/docs/training_manual/> · <https://geopandas.org/en/stable/docs/user_guide/mergingdata.html>.

## First session (30–90 minutes excluding downloads/install)

**Before downloading:** use the [beginner data-to-QGIS walkthrough](../data/DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis) for exact required datasets, fallback routes, formats, file locations and opening steps.

1. **[Ofcom Connected Nations 2026](https://www.ofcom.org.uk/phones-and-broadband/coverage-and-speeds/connected-nations-2026/data-downloads-2026)** — Under Fixed broadband coverage, download the local and unitary authority fixed coverage tables and read the field definitions; choose full-fibre availability for a consistent premises type. Do not select take-up or performance as a substitute.
   - Rights: OGL v3 per Ofcom data notes; credit Ofcom.
2. **[ONS local authority boundaries](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download GeoPackage or Shapefile, use LAD code; verify geography vintage matches Ofcom. If not use publisher-matching boundaries.
   - Rights: OGL; credit ONS and OS. https://www.ons.gov.uk/methodology/geography/licences

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Open the coverage file and identify a value, unit, geography code and its matching boundary.

### Direct access and exact file selection

- **[Ofcom fixed broadband coverage ZIP](https://www.ofcom.org.uk/siteassets/resources/documents/research-and-data/multi-sector/infrastructure-research/connected-nations-2026/202607-fixed-broadband-coverage.zip?v=429140)** — Extract archive, find local/unitary authority coverage data (not postcode or take-up).
- **[Ofcom coverage data notes](https://www.ofcom.org.uk/phones-and-broadband/coverage-and-speeds/connected-nations-2026/data-downloads-2026)** — Click About this data: Fixed broadband coverage and full fibre take-up; inspect metric definitions.
- **[ONS LAD GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Select published vintage; catalogue fallback in README.
- **[ONS LAD-to-region lookup](https://www.data.gov.uk/dataset/0d3aa3a1-1bed-4202-b786-759e806a024c/local-authority-district-to-region-april-2025-lookup-in-en-v2)** — Download CSV via Data links or linked ArcGIS Hub; verify codes align with Ofcom release.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

## Practical tool instructions

### Recommended starting choice
Default: Yorkshire and The Humber; July 2026 coverage snapshot, LADs only.

### First five practical steps
1. Unzip coverage data. Open LibreOffice Calc or pandas and inspect sheets/files; select LAD code, full-fibre availability (not take-up) and its premises base. Confirm whether rates are 0–100 or 0–1 using metadata. Save selected rows as `data/processed/lad_coverage.csv`.
2. Download ONS LAD-to-region CSV and filter region name to Yorkshire and The Humber, then join by LAD code (verify observed join fields before use). Check selected LAD universe and unmatched codes; use official region lookup instead of name guessing.
3. In QGIS add boundary using Add Vector Layer and coverage CSV using Add Delimited Text Layer > No geometry. Processing Toolbox > Join attributes by field value: LAD boundary code vs coverage code. Keep unmatched polygons and record both join directions.
4. Calculate a benchmark gap using Field Calculator or pandas. Use official England rate with same premises definition if present, otherwise unweighted regional median of known LAD rates; clearly label choice. Do not calculate regional coverage by simple mean of LAD percentages.
5. Style the joined polygons with Graduated symbology on availability, add separate no-data colour, label date and premises type, export GeoPackage and ranking table. Independently verify five rows with raw file; sort known rates ascending, tie-break by LAD code.

**Stop-and-check:** One known local authority is matched by geographic code, one source coverage rate agrees exactly with your working table, and the region filter is documented.

[Dedicated walkthrough](PRACTICAL_WALKTHROUGH.md).

## Day 1–2 — Discovery

Read Ofcom definitions; isolate one geography level, premises type and period. Validate percentages and codes, remove country totals from LAD rows.

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze One English region; July 2026 snapshot; local authority-level full-fibre availability only, with England published comparable benchmark if present. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. Which authorities have lowest availability?
2. How far below the comparable benchmark are they?
3. Which three should be reviewed and what extra premises-level evidence is needed?

## Days 2–5 — Build

Join to ONS geometries by code, not name. Record unmatched keys and resolve geography vintage; retain missing coverage as missing.

Calculate gap = compatible benchmark minus authority percentage in percentage points; if no official benchmark use an explicitly labelled unweighted median of eligible authorities. Never average rates as a regional coverage estimate.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: outputs/broadband_scorecard.csv: lad_code, lad_name, coverage_pct, benchmark_pct, gap_pp, rank, match_status, period; outputs/broadband.gpkg, outputs/coverage_map.png.

## Days 5–8 — Validate

Create graduated coverage map with no-data category and ranked scorecard. Verify five source figures and matched codes independently.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Geography grain | Check code uniqueness and year alignment. | No duplicate LADs or mixed totals. |
| T2 — Rate bounds | Test 0,100,101 and missing percent. | Valid 0–100; invalid/missing flagged not zero-filled. |
| T3 — Join reconciliation | Compare both sides and verify five codes/rates. | Every input eligible code accounted for, exact source values. |
| T4 — Gap check | Independently calculate five gaps and ranking. | Agreement at source precision. |
| T5 — Rerun | Refresh from original files. | Same matched rows, gaps and ranking. |

Do not mark tests as passed without real evidence. Log failing/blocked checks, fixes and retest. Independently check five examples using source data or separate calculations. Report all metrics:

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Boundary join coverage | Matched eligible LAD codes / eligible LAD codes; 100% accounted for. |
| K2 | Availability | Published comparable percent; five spot checks match source precision. |
| K3 | Benchmark gap | Benchmark minus coverage in pp; reproduce with independent arithmetic. |
| K4 | Priority list | Three lowest eligible rates (ties documented); map and scorecard agree. |

## Final days — Handover

Recommend three low-availability authorities; distinguish coverage from adoption, affordability, quality or actual connectivity.

- **D1 — Discovery and governance:** config/scope.md and source manifest
- **D2 — Implementation:** analysis/coverage.qgz + documented processing or analysis/coverage.py
- **D3 — Measured results:** outputs/broadband_scorecard.csv, outputs/broadband.gpkg, outputs/coverage_map.png
- **D4 — Validation:** test results and independent join/rate audit
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

Use [rubric](ASSESSMENT_RUBRIC.md), [submission guide](../submission/SUBMISSION_GUIDE.md). Timebox within 7–10 days. Re-run or refresh from frozen inputs and check evidence path links.

## Troubleshooting and limits

If a download changes, navigate from the publisher landing page, record the new release and request scope approval rather than substituting fabricated data. If names differ, inspect and record the actual schema. If units/keys/rights cannot be verified, stop that affected calculation and log BLOCKED. Use a local free equivalent where possible. No household inference, postcode-level estimates, subscription or investment feasibility claims.

**Interpretation example (not project results):** Illustrative: benchmark 85%, LAD 72%; gap = 13 percentage points, not 13% relative.
