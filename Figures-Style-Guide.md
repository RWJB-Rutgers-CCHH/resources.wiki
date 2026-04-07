# Figures Style Guide

_Standards for producing clear, consistent, publication-ready figures at CCHH._

---

## General Rules

- Keep it simple — remove chartjunk (unnecessary gridlines, borders, legends)
- Label axes clearly with units
- Use a consistent font across all figures in a paper
- Caption should describe what the figure shows and define all abbreviations

---

## Color

### Use colorblind-accessible palettes

Recommended palettes:
- **Viridis** — sequential, colorblind-safe (built into `ggplot2` and `matplotlib`)
- **ColorBrewer** — for categorical and diverging data ([colorbrewer2.org](https://colorbrewer2.org/))
- **Okabe-Ito** — categorical, colorblind-friendly

```r
# R — viridis
library(viridis)
scale_fill_viridis_c()

# R — ColorBrewer
scale_fill_brewer(palette = "RdYlBu")
```

```python
# Python — matplotlib
import matplotlib.pyplot as plt
plt.cm.viridis
```

> ⚠️ Avoid red-green combinations — most common form of color blindness.

---

## Fonts

> 📝 **To fill in:** Preferred font family for figures (e.g., Arial, Helvetica, or journal-specific requirements). Minimum font size for readability.

---

## File Formats

| Use Case | Format | Notes |
|---|---|---|
| Journal submission | PDF or EPS | Vector, scalable |
| Presentations | PNG (300 DPI) | Or PDF |
| Web / interactive | SVG or PNG | |

---

## R (`ggplot2`) Template

> 📝 **To fill in:** A standard `ggplot2` theme used across CCHH figures. Share as a function in a shared package or script.

```r
# Example base theme — customize for CCHH
theme_cchh <- function() {
  theme_minimal(base_size = 12) +
  theme(
    panel.grid.minor = element_blank(),
    axis.line = element_line(color = "black"),
    legend.position = "bottom"
  )
}
```

---

## Maps

See [Mapping & Geospatial Visualization](Mapping-and-Geospatial-Visualization) for map-specific guidance.

---

## Journal-Specific Requirements

> 📝 **To fill in:** Figure size, resolution, and format requirements for journals commonly targeted by CCHH (e.g., Environmental Health Perspectives, AJPH, NEJM, Lancet Planet Health).
