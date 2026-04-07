# Reproducible Research

_Standards for making CCHH research transparent, reproducible, and reusable._

---

## Why It Matters

Reproducibility is fundamental to scientific credibility. At CCHH, we aim for all published analyses to be fully reproducible from raw data to final results.

---

## Version Control with Git & GitHub

All analysis code should live in a GitHub repository under the CCHH organization: _[link TBD]_

**Basic workflow:**
1. Create a new repo for each project (use the CCHH project template — _link TBD_)
2. Commit frequently with meaningful messages
3. Use branches for experimental work; merge to `main` when stable
4. Tag commits that correspond to manuscript submissions

> 📝 **To fill in:** Link to a Git/GitHub primer for those new to version control.

---

## Project Structure

Follow the standard folder structure in [Data Management](Data-Management).

Every project repo should have a `README.md` that describes:
- Project title and description
- Data sources (and how to access them)
- How to run the analysis end-to-end
- Software versions / environment

---

## Environment Management

> 📝 **To fill in:** How to document and share R/Python environments.
> - R: `renv` for package management
> - Python: `conda` or `venv` + `requirements.txt` or `environment.yml`

---

## Code Style

> 📝 **To fill in:** Any code style conventions used at CCHH (e.g., tidyverse style for R, PEP 8 for Python).

---

## Pre-Publication Checklist

Before submitting a paper, ensure:
- [ ] All code is in the CCHH GitHub org and linked in the manuscript
- [ ] A README explains how to reproduce results
- [ ] Data sources are documented
- [ ] Any restricted data is noted with access instructions
- [ ] Figures can be regenerated from code

---

## Resources

- [The Turing Way — reproducible research guide](https://the-turing-way.netlify.app/)
- [renv documentation](https://rstudio.github.io/renv/)
- [Git for Scientists](https://swcarpentry.github.io/git-novice/)
