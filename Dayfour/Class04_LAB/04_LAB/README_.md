# Week 12 Class 4 - Investigation

## Analytical question
Which well is the top oil producer, is water rising over time, and does downtime explain the low producers?

## Data source, version and licence
Synthetic teaching data: `production_operations_case_SYNTHETIC.csv` (120 rows, 2026-02-01 to 2026-03-02, 4 wells). Created for coursework. No licence restrictions.
Planned authentic source for Project 1: Volve production-only release (Equinor Volve field, public dataset) - variables planned: date, well_id, oil_bpd, water_bpd, choke_pct, bhp_psi, temperature_c, operating_status. Cannot assume gas rate, reservoir pressure, completion details, workover history or maintenance logs exist in the production-only release.

## Steps to reproduce
`python -m pip install -r requirements.txt`
Open `Class4_Energy_EDA_STARTER.ipynb` and Run All. It loads the CSV, audits missing/duplicates, shows RUN vs DOWN counts, per-well means, and plots oil and water over time by well.

## Evidence-backed findings
1. W-ALPHA is top producer: mean oil 847.7 bpd vs W-DELTA 401.9 bpd - more than double.
2. Water is rising for all wells: from ~100 bpd in early Feb to ~170 bpd by early Mar. Mean water is similar across wells (123 to 134 bpd).
3. Downtime is only on BRAVO and DELTA: 116 RUN vs 4 DOWN total. ALPHA and CHARLIE had 0 DOWN days. BRAVO and DELTA each had 2 DOWN days, visible as drops to 0 in the plots.

## Limitations and alternative explanations
1. Short period: only 30 days per well, so we cannot see long-term decline.
2. Synthetic data: choke, pressure and temperature are almost identical across wells, so we cannot explain why ALPHA is better. Alternative explanation could be reservoir quality or well condition, not operating settings.

## AWS scenario reflection
If this were real production data on AWS, I would store the raw CSV in S3, keep the notebook reproducible, and not assume extra variables exist. I would only use the variables actually present in the production-only release.

## GitHub Pull Request URL
https://github.com/hussaenakawure-cell/Charlotte-week-12/pull/3
