# Getting started — Full-Fibre Broadband Coverage Gap Analysis

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. QGIS or GeoPandas; CSV spreadsheet/LibreOffice for independent checks. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://docs.qgis.org/latest/en/docs/training_manual/> · <https://geopandas.org/en/stable/docs/user_guide/mergingdata.html>.

## First session (30–90 minutes excluding downloads/install)

1. **[Ofcom Connected Nations 2026](https://www.ofcom.org.uk/phones-and-broadband/coverage-and-speeds/connected-nations-2026/data-downloads-2026)** — Under Fixed broadband coverage, download the local and unitary authority fixed coverage tables and read the field definitions; choose full-fibre availability for a consistent premises type. Do not select take-up or performance as a substitute.
   - Rights: OGL v3 per Ofcom data notes; credit Ofcom.
2. **[ONS local authority boundaries](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download GeoPackage or Shapefile, use LAD code; verify geography vintage matches Ofcom. If not use publisher-matching boundaries.
   - Rights: OGL; credit ONS and OS. https://www.ons.gov.uk/methodology/geography/licences

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Open the coverage file and identify a value, unit, geography code and its matching boundary.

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
