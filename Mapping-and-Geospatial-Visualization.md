# Mapping & Geospatial Visualization

_Guidance for producing maps at CCHH._

---

## Tools

| Tool | Language | Best For |
|---|---|---|
| `tmap` | R | Publication-quality static maps |
| `ggplot2` + `sf` | R | Integrated with ggplot workflow |
| `leaflet` | R / Python | Interactive web maps |
| `geopandas` + `matplotlib` | Python | Static maps in Python |
| `folium` | Python | Interactive maps |
| QGIS | Desktop GUI | Exploratory, non-programmatic |

---

## Basic Map in R (`tmap`)

```r
library(tmap)
library(sf)

# Load a shapefile
nj <- st_read("data/nj_counties.shp")

# Make a choropleth map
tm_shape(nj) +
  tm_polygons("variable", palette = "viridis", title = "My Variable") +
  tm_layout(title = "NJ County Map", legend.outside = TRUE)
```

---

## Basic Map in R (`ggplot2` + `sf`)

```r
library(ggplot2)
library(sf)

ggplot(nj_sf) +
  geom_sf(aes(fill = variable)) +
  scale_fill_viridis_c() +
  theme_void() +
  labs(title = "NJ County Map", fill = "Variable")
```

---

## Coordinate Reference Systems (CRS)

Always check CRS alignment before spatial operations:

```r
st_crs(layer1)          # Check CRS
st_transform(layer1, 4326)  # Reproject to WGS84
```

- **EPSG:4326** — WGS84, for web maps and lat/lon
- **EPSG:32618** — UTM Zone 18N, for NJ/Northeast distance calculations
- **EPSG:3857** — Web Mercator, for tile basemaps

---

## NJ Base Layers

> 📝 **To fill in:** Where to find and how to load standard NJ base layers (counties, municipalities, zip codes). Link to shared data folder.

---

## Map Style Guide

- Include a scale bar and north arrow for static maps
- Label only what is necessary — avoid overcrowding
- Use the same color palette conventions as [Figures Style Guide](Figures-Style-Guide)
- Inset maps for national context when showing NJ-only data
