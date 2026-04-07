# Geospatial Data

_Spatial datasets and resources for geospatial analysis at CCHH._

---

## Administrative Boundaries

| Dataset | Source | Notes |
|---|---|---|
| US Census TIGER/Line shapefiles | [census.gov/geographies/mapping-files](https://www.census.gov/geographies/mapping-files.html) | States, counties, tracts, zip codes |
| NJ county / municipality boundaries | [NJ Geographic Information Network](https://njgin.nj.gov/) | |

---

## Land Cover & Environment

| Dataset | Source | Notes |
|---|---|---|
| National Land Cover Database (NLCD) | [mrlc.gov](https://www.mrlc.gov/) | 30m resolution, US |
| NOAA Coastal land cover | [noaa.gov](https://www.coast.noaa.gov/digitalcoast/) | Useful for NJ coastal work |
| Tree canopy | _TBD_ | |

---

## Urban Heat Island

> 📝 **To fill in:** Sources for urban heat island data (NLCD impervious surface, NASA ECOSTRESS, local datasets).

---

## Geocoding

> 📝 **To fill in:** How to geocode addresses used at CCHH. Preferred tools (Census geocoder, ArcGIS, R `tidygeocoder`). Notes on accuracy and when to manually verify.

---

## Coordinate Reference Systems

- Default CRS for NJ work: **EPSG:32618** (UTM Zone 18N) for projected analyses; **EPSG:4326** (WGS84) for web mapping
- Always check and align CRS before spatial joins

---

## Geospatial Data Core

> 📝 **To fill in:** Details on CCHH's Geospatial Data Core — what datasets are centrally maintained, training opportunities, and how to get support.

---

## Tools

See [Methods & Analysis](Methods-and-Analysis) for R/Python tools for spatial analysis (`sf`, `terra`, `geopandas`, etc.).
