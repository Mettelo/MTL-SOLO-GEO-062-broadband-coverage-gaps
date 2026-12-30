# Local build and reproducibility

QGIS or GeoPandas; CSV spreadsheet/LibreOffice for independent checks.

1. **Explore and scope:** Read Ofcom definitions; isolate one geography level, premises type and period. Validate percentages and codes, remove country totals from LAD rows.
2. **Prepare data:** Join to ONS geometries by code, not name. Record unmatched keys and resolve geography vintage; retain missing coverage as missing.
3. **Build and analyse:** Calculate gap = compatible benchmark minus authority percentage in percentage points; if no official benchmark use an explicitly labelled unweighted median of eligible authorities. Never average rates as a regional coverage estimate.
4. **Evaluate and validate:** Create graduated coverage map with no-data category and ranked scorecard. Verify five source figures and matched codes independently.
5. **Recommend and hand over:** Recommend three low-availability authorities; distinguish coverage from adoption, affordability, quality or actual connectivity.

## Local setup
Record OS, software version, packages tested, input file locators and paths. Python: isolated virtual environment, tested requirements, run commands and separate evaluation/check command. GUI: save editable file and document menu actions/processing model, refresh settings and exports. No paid dependencies required. Store raw data ignored, preserve input hashes.

## Output contract
outputs/broadband_scorecard.csv: lad_code, lad_name, coverage_pct, benchmark_pct, gap_pp, rank, match_status, period; outputs/broadband.gpkg, outputs/coverage_map.png.

## Clean rerun and recovery
Re-run from frozen input using documented commands. Missing inputs or schema changes must fail visibly; log exception, fix and retest. Never silently replace data or tune on final test labels. Record actual execution time and any blockers.


## Recommended actual implementation route

Follow [practical walkthrough](PRACTICAL_WALKTHROUGH.md) for precise tool steps, inspection commands and checkpoints.
