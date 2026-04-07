# Python Project Setup

_How to set up a standardized Python project at CCHH._

---

## Installation

- **Python 3.10+** recommended — download from [python.org](https://www.python.org/) or via `conda`
- **Conda / Mamba:** Recommended for environment management — [docs.conda.io](https://docs.conda.io/)
- **VS Code** or **JupyterLab** for editing

---

## Environment Management

Always use a virtual environment — never install packages into your base Python.

### With conda (recommended):
```bash
# Create a new environment
conda create -n my-project python=3.11

# Activate it
conda activate my-project

# Export environment to file (commit this to GitHub)
conda env export > environment.yml

# Recreate from file
conda env create -f environment.yml
```

### With venv:
```bash
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
pip freeze > requirements.txt   # Export
pip install -r requirements.txt # Restore
```

---

## Recommended Packages

| Purpose | Package(s) |
|---|---|
| Data wrangling | `pandas`, `numpy` |
| Geospatial | `geopandas`, `rasterio`, `shapely` |
| Visualization | `matplotlib`, `seaborn`, `plotly` |
| Modeling / stats | `statsmodels`, `scipy`, `pymc` |
| Census data | `cenpy`, `pygris` |
| Notebooks | `jupyter`, `jupyterlab` |
| Climate / NetCDF | `xarray`, `netCDF4`, `cfgrib` |

---

## Code Style

Follow [PEP 8](https://peps.python.org/pep-0008/). Use `black` for auto-formatting:

```bash
pip install black
black my_script.py
```

---

## Project Template

> 📝 **To fill in:** Link to CCHH Python project template on GitHub.
