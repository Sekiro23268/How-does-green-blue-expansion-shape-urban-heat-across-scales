# Green-blue cover and summer land surface temperature in China, 2016-2025: city and 1 km grid panels

Processed land-cover and thermal observations for 297 Chinese cities and 50,405 nominal 1 km cells in Shanghai, Wuhan, Nanjing, Hangzhou, Changsha and Guangzhou. The city panel contains 2,970 city-years; the grid panel contains 504,050 cell-years. Both span 2016-2025. Derived carbon pathway estimates are included separately. The data support an analysis of urban green-blue expansion and summer land surface temperature.

Associated study: How does green-blue expansion shape urban heat across scales? Evidence from Chinese cities

CSV files are comma-delimited UTF-8 with header rows. Blank fields are missing, not zero.
See dictionary.csv for column names and units. Use the first line of each file as the header.


**city_2016_2025.csv**: one row per administrative code and year. Use adcode as text.
There are 2,960 complete city-years for the thermal regressions with weather controls.

**grid_CITY_2016_2025.csv.gz** (collectively grid_2016_2025.csv in the dictionary): one row per grid_id and year. Grid and city scales are analysed
separately. Not all grid-years qualify as matched observations. Spatial indices and blocks
are retained to support within-city comparisons. For the composite event use the mean
share of the two preceding years as the baseline. Required gains are 0.075 in the event
year and 0.050 the next year. The balanced cohorts run from 2019 through 2022.

**carbon_2016_2025.csv**: aggregate model results, not annual emissions measurements.
The 2025 carbon series is extrapolated from 2020-2024, with a 2024 carry-forward check.
These results use 296 matched cities. No third-party source workbook is distributed.

Sources: summer Landsat land surface temperature, Dynamic World class probabilities
and weather summaries as described in Sections 3 and 4 and the supplementary material.
Landsat Collection 2: https://www.usgs.gov/landsat-missions/landsat-collection-2
Dynamic World: https://doi.org/10.1038/s41597-022-01307-4
Percentages in the article correspond to probability shares multiplied by 100.
The archive covers the main thermal panels, not a complete replication environment.
Original scenes, exact geographic coordinates, population surfaces, socioeconomic
controls and third-party emissions series are outside this release.

## Reading the grid panel

Each gzip file contains one UTF-8 CSV with a header. Stack the six files by row.
Check file integrity against SHA256SUMS.txt before use.

~~~python
from pathlib import Path
import pandas as pd
paths = sorted(Path('.').glob('grid_*_2016_2025.csv.gz'))
cells = pd.concat([pd.read_csv(p) for p in paths], ignore_index=True)
assert len(cells) == 504050 and cells.grid_id.nunique() == 50405
assert not cells.duplicated(['grid_id', 'year']).any()
~~~

City | Cell-years
:-- | --:
Changsha | 135,210
Guangzhou | 8,580
Hangzhou | 159,160
Nanjing | 24,110
Shanghai | 83,120
Wuhan | 93,870

## Sources and attribution

- Landsat Collection 2, US Geological Survey. See the article for seasonal aggregation.
- Dynamic World V1 (https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_DYNAMICWORLD_V1), CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). This dataset is produced for the Dynamic World Project by Google in partnership with National Geographic Society and the World Resources Institute. Class probabilities were aggregated to grid cells and city areas.
- Weather summaries via Open-Meteo (https://open-meteo.com/), CC BY 4.0. Summer summaries are derived data.
- geoBoundaries administrative geometry (https://www.geoboundaries.org/), used for spatial support; no boundary geometries are distributed.
- See the associated article for the spatial masks, treatment definition and specifications.
