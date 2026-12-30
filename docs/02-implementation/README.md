# Implementation evidence

Save method decisions, configuration and data/metric dictionary. Join to ONS geometries by code, not name. Record unmatched keys and resolve geography vintage; retain missing coverage as missing.

Calculate gap = compatible benchmark minus authority percentage in percentage points; if no official benchmark use an explicitly labelled unweighted median of eligible authorities. Never average rates as a regional coverage estimate.

Contract: outputs/broadband_scorecard.csv: lad_code, lad_name, coverage_pct, benchmark_pct, gap_pp, rank, match_status, period; outputs/broadband.gpkg, outputs/coverage_map.png.
