# Requirements traceability — MTL-SOLO-GEO-062

| Requirement | Deliverable | Gate | Test/evidence |
|---|---|---|---|
| R1 — Freeze the scope, source versions, data grain, definitions and eligibility rules; Read Ofcom definitions; isolate one geography level, premises type and period. Validate percentages and codes, remove country totals from LAD rows. | D1 | AC1 | T1 plus artefact |
| R2 — Join to ONS geometries by code, not name. Record unmatched keys and resolve geography vintage; retain missing coverage as missing. | D2 | AC2 | T2 plus artefact |
| R3 — Calculate gap = compatible benchmark minus authority percentage in percentage points; if no official benchmark use an explicitly labelled unweighted median of eligible authorities. Never average rates as a regional coverage estimate. | D2 | AC2 | T3 plus artefact |
| R4 — Create graduated coverage map with no-data category and ranked scorecard. Verify five source figures and matched codes independently. | D3 | AC3 | T4 plus artefact |
| R5 — Recommend three low-availability authorities; distinguish coverage from adoption, affordability, quality or actual connectivity. | D5 | AC5 | T5 plus artefact |

D4 includes all tests, D6 evidence index. Record deviations and impacted metrics before final submission.
