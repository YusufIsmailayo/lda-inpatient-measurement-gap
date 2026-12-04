# The target is measured against the smaller count

Article: [Same Month. Same Question. Three Answers.](https://pub.towardsai.net/same-month-same-question-three-answers-6f98837c46f0) (Towards AI on Medium, December 2026)

This is a verification pipeline for a measurement question. England counts people with a learning disability and autistic people in mental health hospitals in two collections:

- **Assuring Transformation (AT)**, a commissioner return that counts people.
- **MHSDS**, a provider return that counts hospital spells.

The two give very different totals. The national ambition, a reduction of at least 30% by March 2027 against March 2024, is tracked on AT. Before I write anything about that, I want to know exactly what the numbers do and don't show.

This is a sensitive subject. The people in these counts are a small population of vulnerable people who could be identified, so I treat it as a measurement argument throughout and apply disclosure control as a hard rule.

## Status

Published. Steps 1–3 (Bronze, reconciliation gate, finding) are done, and the three article charts are built in notebook 04. The March 2024 baseline is confirmed against the table attached to UK Parliament written question 128116, and chart 3 shows the 30% level.

## Layout

```
bronze/2026-11-19/            raw files from NHS England's 19 November 2026 release, unmodified
bronze/2026-11-19/captures/   page excerpts and dashboard screenshots I captured on 28 November 2026
bronze/2026-11-19/external/   the baseline table attached to written question 128116 (I read only its England row)
bronze/MANIFEST_2026-11-19.csv  SHA-256 and size for every Bronze file
notebooks/01_bronze_manifest.ipynb      I re-verify every checksum before reading anything
notebooks/02_reconciliation_gate.ipynb  I rebuild the published headlines exactly, then write Silver
notebooks/03_finding.ipynb              the same-month comparison, the ambition's baseline, revisions
notebooks/04_charts.ipynb               the three article charts, with alt text, read only from Silver
charts/                                 PNG exports for Medium, with alt text files
silver/*.parquet                        long tables with a status column for every cell
```

## Running it

```
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_bronze_manifest.ipynb 02_reconciliation_gate.ipynb 03_finding.ipynb
```

Notebook 03 refuses to run unless notebook 02's gate has passed.

## Disclosure rules I follow

- I read everything as strings first. `*` (suppressed, fewer than 5 including zero), `z`, `:` and `-` are kept exactly as published, and each cell carries a status.
- A suppressed cell is never treated as zero, never estimated, and never worked out by subtracting from a total.
- I use national figures only: no ICB, provider or commissioner cuts, and no cross-tabs.
- Every count in both collections is rounded to the nearest 5, so I quote differences as approximate (roughly ±5–10).
- AT and MHSDS figures always stay in separate, labelled columns. I never add them into one number.

## Sources

- NHS England, *Statistics on people with a learning disability and autistic people in mental health hospitals, AT: October 2026, MHSDS: September 2026*, published 19 November 2026.
- NHS England, *Mental Health, Learning Disability and Autism Overview Statistics, Quarter 2 2026-27*, published 19 November 2026, including the interactive dashboard.

Both are published under the Open Government Licence v3.0.
