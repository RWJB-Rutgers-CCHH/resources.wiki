_Standards for producing clear, consistent, publication-ready figures at CCHH._



## General Rules

- Keep it simple — remove chartjunk (unnecessary gridlines, borders, legends)
- Label axes clearly with units
- Use a consistent font across all figures in a paper
- Caption should describe what the figure shows and define all abbreviations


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

Avoid red-green combinations — most common form of color blindness.


## File Formats

| Use Case | Format | Notes |
|---|---|---|
| Journal submission | PDF or EPS | Vector, scalable |
| Presentations | PNG (300 DPI) | Or PDF |
| Web / interactive | SVG or PNG | |


