# R Project Setup

_How to set up a standardized R project at CCHH._

---

## Installation

- **R:** Download from [cran.r-project.org](https://cran.r-project.org/) — always use the latest stable version
- **RStudio:** Download from [posit.co/download/rstudio-desktop](https://posit.co/download/rstudio-desktop/)

---

## Starting a New Project

Always use **RStudio Projects** (`.Rproj`) — never set working directories with `setwd()`.

1. File → New Project → New Directory
2. Name it following the [Document Naming](Document-Naming) convention
3. Initialize a Git repo (check the box in RStudio, or run `git init` in terminal)
4. Push to the CCHH GitHub org: _[link TBD]_

---

## Package Management with `renv`

Use [`renv`](https://rstudio.github.io/renv/) to lock package versions for reproducibility.

```r
# Install renv
install.packages("renv")

# Initialize in your project
renv::init()

# After installing packages, snapshot the environment
renv::snapshot()

# To restore an environment from lockfile (e.g., on a new machine)
renv::restore()
```

Always commit `renv.lock` to GitHub.

---

## Recommended Packages

| Purpose | Package(s) |
|---|---|
| Data wrangling | `tidyverse`, `data.table` |
| Geospatial | `sf`, `terra`, `tidycensus` |
| Time-series / epi | `dlnm`, `tsModel`, `survival` |
| Visualization | `ggplot2`, `tmap`, `leaflet` |
| Modeling | `mgcv`, `lme4`, `brms` |
| Census data | `tidycensus`, `tigris` |
| Reporting | `rmarkdown`, `quarto` |

---

## Code Style

Follow the [tidyverse style guide](https://style.tidyverse.org/). Use `styler` to auto-format:

```r
install.packages("styler")
styler::style_file("my_script.R")
```

---

## Project Template

> 📝 **To fill in:** Link to CCHH R project template on GitHub.
