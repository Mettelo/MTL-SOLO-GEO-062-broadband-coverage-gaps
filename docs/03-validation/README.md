# Validation evidence

Populate test_results.csv with actual outcomes; keep independent spot-check files and test outputs. Create graduated coverage map with no-data category and ranked scorecard. Verify five source figures and matched codes independently.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Geography grain | Check code uniqueness and year alignment. | No duplicate LADs or mixed totals. |
| T2 — Rate bounds | Test 0,100,101 and missing percent. | Valid 0–100; invalid/missing flagged not zero-filled. |
| T3 — Join reconciliation | Compare both sides and verify five codes/rates. | Every input eligible code accounted for, exact source values. |
| T4 — Gap check | Independently calculate five gaps and ranking. | Agreement at source precision. |
| T5 — Rerun | Refresh from original files. | Same matched rows, gaps and ranking. |
