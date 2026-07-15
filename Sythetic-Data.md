# Synthetic Data for Code Development
## Purpose

The lab runs a two-track workflow so that code development and data access are decoupled.

- **Track 1 (anyone):** write and debug analysis code against synthetic data. No secure-server access or data-use agreement required. Iterate freely, including with copy-paste and internet.
- **Track 2 (approved analysts):** point the finished, tested script at the real data on the secure server and run it.

The synthetic data reproduce the *structure* of the real data (file layout, file names, variable names, variable types, keys) exactly. If a script runs end to end against the synthetic files, it should run against the real files with no edits other than the data path.

## What the synthetic data are

- Files that mirror the real data's folder structure, file names, and column schema.
- Simulated values only. No real people, no real records, no PHI.
- Correct variable **types**, plausible **ranges**, and valid **category levels** for each field.

## What the synthetic data are not

- Not statistically faithful. Distributions, correlations, and exposure-outcome associations are arbitrary unless a field explicitly documents otherwise. Do not read anything into the numbers.
- Not for results. No estimate, table, figure, or count from synthetic data goes into a manuscript, abstract, or report.
- Not a substitute for validation. Passing on synthetic data confirms the code runs, not that it is correct. Logic still needs review against the real data.

Because the synthetic files contain no PHI, they can be stored and shared off the secure server (local machines, shared drive, repo). Confirm the storage location in [Access](#accessing-the-synthetic-data) below.


## Datasets covered



## File and folder structure

The synthetic tree matches the real tree exactly, so that relative paths resolve identically in both tracks.

```
<DATA_ROOT>/
  2017/
    taf_iph.parquet        # inpatient header
    taf_iph_line.parquet   # inpatient line
    taf_oth.parquet        # other services header
    taf_oth_line.parquet   # other services line
    taf_rxh.parquet        # pharmacy header
    taf_rxh_line.parquet   # pharmacy line
  2018/
    ...
  2019/
    ...
```

## Keys and joins

- Composite person key: **`bene_id` + `msis_id`**. Neither is unique on its own; always join on both.
- Header-to-line joins use [claim/link ID, e.g. `clm_id`]. [Confirm the exact link variable per file.]
- Synthetic keys are internally consistent: the same synthetic person appears across files and years so that longitudinal and cross-file joins can be tested.


## Accessing the synthetic data

- **Location:** [shared drive path / repo URL / release location]
- **Access:** [open to lab / request from owner]
- **Size:** [approx.]


## Workflow

```r

```

## How the synthetic data are generated

*To be completed.* 

## Maintenance
