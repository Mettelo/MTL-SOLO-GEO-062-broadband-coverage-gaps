# Project brief — MTL-SOLO-GEO-062

**Full-Fibre Broadband Coverage Gap Analysis** | Geospatial Analytics | 7–10 days | Beginner–Intermediate | Solo

## Commission
Coverage statistics are published, but a regional team needs to identify local authorities with relatively low full-fibre availability without confusing availability and subscription.

Stakeholder: Regional digital inclusion infrastructure analyst. Decision: Which three local authorities merit targeted infrastructure review?

## Scope
One English region; July 2026 snapshot; local authority-level full-fibre availability only, with England published comparable benchmark if present.

## Required questions
1. Which authorities have lowest availability?
2. How far below the comparable benchmark are they?
3. Which three should be reviewed and what extra premises-level evidence is needed?

## Core requirements
- R1: Freeze the scope, source versions, data grain, definitions and eligibility rules; Read Ofcom definitions; isolate one geography level, premises type and period. Validate percentages and codes, remove country totals from LAD rows.
- R2: Join to ONS geometries by code, not name. Record unmatched keys and resolve geography vintage; retain missing coverage as missing.
- R3: Calculate gap = compatible benchmark minus authority percentage in percentage points; if no official benchmark use an explicitly labelled unweighted median of eligible authorities. Never average rates as a regional coverage estimate.
- R4: Create graduated coverage map with no-data category and ranked scorecard. Verify five source figures and matched codes independently.
- R5: Recommend three low-availability authorities; distinguish coverage from adoption, affordability, quality or actual connectivity.

## Data
1. **[Ofcom Connected Nations 2026](https://www.ofcom.org.uk/phones-and-broadband/coverage-and-speeds/connected-nations-2026/data-downloads-2026)** — Under Fixed broadband coverage, download the local and unitary authority fixed coverage tables and read the field definitions; choose full-fibre availability for a consistent premises type. Do not select take-up or performance as a substitute.
   - Rights: OGL v3 per Ofcom data notes; credit Ofcom.
2. **[ONS local authority boundaries](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download GeoPackage or Shapefile, use LAD code; verify geography vintage matches Ofcom. If not use publisher-matching boundaries.
   - Rights: OGL; credit ONS and OS. https://www.ons.gov.uk/methodology/geography/licences

## Output contract
outputs/broadband_scorecard.csv: lad_code, lad_name, coverage_pct, benchmark_pct, gap_pp, rank, match_status, period; outputs/broadband.gpkg, outputs/coverage_map.png.

## Acceptance and handover
- **D1 — Discovery and governance:** config/scope.md and source manifest
- **D2 — Implementation:** analysis/coverage.qgz + documented processing or analysis/coverage.py
- **D3 — Measured results:** outputs/broadband_scorecard.csv, outputs/broadband.gpkg, outputs/coverage_map.png
- **D4 — Validation:** test results and independent join/rate audit
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Boundary join coverage | Matched eligible LAD codes / eligible LAD codes; 100% accounted for. |
| K2 | Availability | Published comparable percent; five spot checks match source precision. |
| K3 | Benchmark gap | Benchmark minus coverage in pp; reproduce with independent arithmetic. |
| K4 | Priority list | Three lowest eligible rates (ties documented); map and scorecard agree. |

No household inference, postcode-level estimates, subscription or investment feasibility claims.

See [criteria](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md), [getting started](GETTING_STARTED.md).
