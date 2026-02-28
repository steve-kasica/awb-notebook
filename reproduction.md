# Roundup Reproduction

## Pre-roundup

1. Export sheets for years 2009-2014 from the two Excel files as CSV: `AWB KBV Meldungen und Abschlusse 2004 - 2011.xlsx` and `AWB KBV Meldungen und Abschlusse 2012 - 2014.xlsx`.

## Roundup

1. Import files `meldungen-20*.csv`.
2. Stack these tables together
3. For each table add the year as a new column (e.g. `2009` for `meldungen-2009.csv`).
4. For each table add a new column called `row_type` with the value `update`.
