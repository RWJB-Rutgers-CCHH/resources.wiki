# Data Management

_Standards for storing, organizing, and protecting research data at CCHH._


## Guiding Principles

- Raw data is **never modified** — always work from copies.
- All data lives on approved Rutgers secure spaces — not personal laptops.
- Sensitive / identifiable data requires additional safeguards (see below).
- Document your data sources and processing steps so others can reproduce your work.

## Folder Structure Convention

```
project-name/
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
├── code/
├── output/
│   ├── figures/
│   └── tables/
├── docs/
└── README.md
```

## File Naming Conventions


- Use **lowercase** and **hyphens** (no spaces, no underscores for most cases)
- Be **descriptive but concise**
- Include **dates** where version history matters: `YYYY-MM-DD` format
- Never use: `final`, `final_v2`, `FINAL_USE_THIS` 😅

## Folder Naming

Use the same lowercase-hyphen convention:
```
01-raw-data/
02-processed-data/
03-analysis/
04-figures/
05-tables/
```

## Manuscript Drafts

When collaborating on a manuscript:

```
[project]-manuscript-[YYYY-MM-DD]-[initials].[ext]
```

## Data Documentation

Every dataset used in a project should have a **data dictionary** or README describing:
- Source and access method
- Variables and definitions
- Any known limitations or caveats
- Date of download / data vintage


