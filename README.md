# Clinical Trial Data Wrangling with pandas

Data cleaning, quality checks and summary analysis of a synthetic, three-arm, longitudinal clinical trial using Python and pandas.

## Dataset

A synthetic randomised trial of 150 subjects allocated to **Placebo**, **Drug A** or **Drug B** across five UK sites. Endpoints (SBP, DBP and HbA1c) are collected at Baseline and Weeks 4, 8 and 12.

| File | Structure | Records |
|---|---|---|
| `baseline.csv` | Subject-level (one row per subject, ADSL-style) | 150 |
| `visits.csv` | Visit-level, long format (one row per subject per visit, BDS-style) | 580 |

The data deliberately includes real-world quality issues: sentinel codes, inconsistent identifiers, duplicate records, unmatched subjects and early discontinuations.

## Scope

- **Data quality:** missing-data profiling, sentinel and placeholder detection, duplicate checks
- **Missing data handling:** targeted `dropna`, within-subject imputation with `groupby().transform()`
- **Subsetting:** multi-condition filtering, `.loc` vs `.iloc`
- **Aggregation:** `groupby`, `agg`, per-arm and per-site summaries
- **Integration:** merging subject- and visit-level data, reshaping long to wide, change-from-baseline, completion rates

## Getting started

```bash
pip install pandas numpy jupyter
jupyter notebook
```

## Data disclaimer

All data are fully synthetic, generated programmatically with Python and NumPy. They contain no real patient information and do not represent any real individual, trial or treatment.
