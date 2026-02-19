Geospatial visualization dataset

Files
1 regions.csv
  Region level attributes for choropleth mapping. Includes literacy_rate_pct, unemployment_rate_pct, and population_density.
  grid_row and grid_col are provided so students can construct a simple polygon grid in R and join by region_id.

2 crime_incidents.csv
  Point coordinates for simulated crime incidents for hexagonal binning maps.

3 hospitals.csv
  Point coordinates for simulated hospital locations for dot maps.

Coordinate reference
Longitude and latitude are in WGS84.

Intended use
Use sf to create a bounding box and st_make_grid for polygons, then join regions.csv.
Use ggplot2 stat_bin_hex for hexagonal binning.
Use geom_point for dot maps.
