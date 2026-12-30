# Acceptance criteria — MTL-SOLO-GEO-062

Use NOT RUN, PASS, FAIL or BLOCKED. Do not conflate assignment acceptance with a proposed performance target. Critical defects block acceptance.

| Gate | Pass evidence |
|---|---|
| AC1 / D1 | Scope frozen, original source/version/date/hash, rights and attribution, data profile/field mapping, actual exclusions and assumptions recorded. |
| AC2 / D2 | R2–R3 implementation runs locally or refreshes in editable tools; output contract fulfilled; errors visible. |
| AC3 / D3 | All K1–K4 computed correctly or explicitly blocked with evidence; denominators, units, source reconciliation and decision evidence. |
| AC4 / D4 | All T1–T5 executed and recorded; critical integrity issues fixed/retested. |
| AC5 / D5 | Sponsor question answered using at least three measured findings, two next actions and one material limitation; no unsupported outcome claims. |
| AC6 / D6 | Evidence index, actual commands/GUI steps, final tag and reviewer access, assistance disclosure and contributions complete. |

## Required domain tests
| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Geography grain | Check code uniqueness and year alignment. | No duplicate LADs or mixed totals. |
| T2 — Rate bounds | Test 0,100,101 and missing percent. | Valid 0–100; invalid/missing flagged not zero-filled. |
| T3 — Join reconciliation | Compare both sides and verify five codes/rates. | Every input eligible code accounted for, exact source values. |
| T4 — Gap check | Independently calculate five gaps and ranking. | Agreement at source precision. |
| T5 — Rerun | Refresh from original files. | Same matched rows, gaps and ranking. |

Record all in [test-results template](../docs/03-validation/test_results.csv). Label self-testing; no imaginary reviewer. If source unavailable, mark blocked with evidence. Use [rubric](ASSESSMENT_RUBRIC.md) for threshold score.
