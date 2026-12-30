# Practical implementation walkthrough — Full-Fibre Broadband Coverage Gap Analysis

One recommended route that a recent bootcamp graduate can follow. The snippets are setup/inspection hints, not a finished analysis. The required deliverables and acceptance gates in the specification remain authoritative.

## 1. Confirm scope
Default: Yorkshire and The Humber; July 2026 coverage snapshot, LADs only.

## 2. Acquire actual data
- **[Ofcom fixed broadband coverage ZIP](https://www.ofcom.org.uk/siteassets/resources/documents/research-and-data/multi-sector/infrastructure-research/connected-nations-2026/202607-fixed-broadband-coverage.zip?v=429140)** — Extract archive, find local/unitary authority coverage data (not postcode or take-up).
- **[Ofcom coverage data notes](https://www.ofcom.org.uk/phones-and-broadband/coverage-and-speeds/connected-nations-2026/data-downloads-2026)** — Click About this data: Fixed broadband coverage and full fibre take-up; inspect metric definitions.
- **[ONS LAD GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Select published vintage; catalogue fallback in README.
- **[ONS LAD-to-region lookup](https://www.data.gov.uk/dataset/0d3aa3a1-1bed-4202-b786-759e806a024c/local-authority-district-to-region-april-2025-lookup-in-en-v2)** — Download CSV via Data links or linked ArcGIS Hub; verify codes align with Ofcom release.

Use the original official landing pages in [data acquisition guide](../data/README.md) as fallbacks. Retain raw files in data/raw, record exact URL and SHA-256 and observed schema in [source manifest](../data/metadata/SOURCE_MANIFEST.md). Publisher listings have been checked; the downloads and workflows have not been executed here. Report any blocker; never make up missing data.

## 3. Build in this sequence

### Step 1
Unzip coverage data. Open LibreOffice Calc or pandas and inspect sheets/files; select LAD code, full-fibre availability (not take-up) and its premises base. Confirm whether rates are 0–100 or 0–1 using metadata. Save selected rows as `data/processed/lad_coverage.csv`.

### Step 2
Download ONS LAD-to-region CSV and filter region name to Yorkshire and The Humber, then join by LAD code (verify observed join fields before use). Check selected LAD universe and unmatched codes; use official region lookup instead of name guessing.

### Step 3
In QGIS add boundary using Add Vector Layer and coverage CSV using Add Delimited Text Layer > No geometry. Processing Toolbox > Join attributes by field value: LAD boundary code vs coverage code. Keep unmatched polygons and record both join directions.

### Step 4
Calculate a benchmark gap using Field Calculator or pandas. Use official England rate with same premises definition if present, otherwise unweighted regional median of known LAD rates; clearly label choice. Do not calculate regional coverage by simple mean of LAD percentages.

### Step 5
Style the joined polygons with Graduated symbology on availability, add separate no-data colour, label date and premises type, export GeoPackage and ranking table. Independently verify five rows with raw file; sort known rates ascending, tie-break by LAD code.


## 4. Completion checkpoint

One known local authority is matched by geographic code, one source coverage rate agrees exactly with your working table, and the region filter is documented.

## 5. Before handing over

- Work through [required acceptance tests](ACCEPTANCE_CRITERIA.md) and record actual outcomes in [test outcomes CSV](../docs/03-validation/test_results.csv).
- Produce each [deliverable](DELIVERABLES.md), report all [metrics](SUCCESS_METRICS.md), and show conclusions with measured evidence. No synthetic numbers are dataset findings.
- Save reproducible steps, editable code/report/project, versions, exact commands or GUI actions, evidence paths and validation. Any blocked data, licence, runtime, or calculation must be labelled visibly.
- Complete [final submission](../submission/FINAL_SUBMISSION.md) with tag and reviewer access.
