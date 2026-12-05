# Project 1: Well Performance and Non-Productive Time Dashboard

## User Persona
Production Manager at an oil and gas operating company. Checks well performance every morning and decides which wells need intervention, maintenance, or shutdown.

## Decision to Support
Which wells should we keep running, fix, or shut down to reduce lost production and improve overall field performance?

## Questions the Dashboard Must Answer
1. Which wells have the highest Non-Productive Time (NPT)?
2. Is production falling because of shutdowns, or because the well is depleting?
3. How much oil are we losing during shutdown periods?

## Required Fields
`well_id, date, oil_rate, gas_rate, water_rate, operating_status`

## Data Sources / Licences
- Teaching data: `well_operations_teaching_SYNTHETIC.csv` - synthetic data for learning
- Real data: Volve Field Data, Equinor - used under Equinor licence, must be cited in dashboard and report

## Quality Checks
- Missing sensor reading is NOT zero - treat as missing
- Zero output during a scheduled shutdown is NOT a failure
- Check for duplicate dates, negative rates, and missing well_ids
- Rate (bbl/day) is NOT the same as Volume (total bbl)

## Known Absent Labels
We have no real failure labels. The data does not tell us *why* a well stopped. We cannot claim mechanical failure, only that production stopped.

## Candidate KPIs
- Total Oil Produced (bbl)
- % Non-Productive Time (NPT %)
- Average Oil Rate When Flowing (bbl/day)
- Shutdown Days

## Definition of Success
A Production Manager can open the dashboard and in under 1 minute see: the worst wells by NPT, how much oil was lost, and whether the loss was from shutdowns or decline.

## First GitHub Issue
Create Project 1 Charter + Clean well_operations_teaching_SYNTHETIC.csv - check missing values, shutdowns, and duplicates

## Data Engineering Note (AWS)
Data stored in S3, described in Glue Catalog, and queried with Athena. If the schema changes, Glue Catalog will catch it and the dashboard will fail clearly, instead of silently showing wrong numbers.

## Exit Questions
**Which parts are synthetic?** Almost everything - rates, dates, and shutdowns in this CSV are simulated for teaching.

**Can oil decline be attributed to depletion from a short simulated series alone?** No. Too short, and decline could be shutdowns, sensor gaps, or simulation. You need long real history + pressure data to claim depletion.

## GitHUb PR URL
https://github.com/hussaenakawure-cell/Charlotte-week-12/pull/2/changes/9400eaa5c3593b76abe3b245f4adb2d39b798977g