# Soil Moisture (SM) Dataset for AdaNTF

This dataset contains daily observations for 100 grid cells in the southeastern United States from January 1 through April 30, 2026 (120 days). The study selected these cells based on soil moisture availability after quality control. All four features share the same 9 km SMAP grid.

## Files

- [SM_locations.csv](SM_locations.csv) lists the 100 grid cell centers in model input order. Each row contains a grid cell identifier (`node_id`), latitude (`lat`, degrees north), and longitude (`lon`, degrees east). Negative longitudes indicate locations west of Greenwich.
- [smap_observed.npz](smap_observed.npz) is the compressed NumPy archive used as input to the imputation experiments. It contains the processed observations before normalization and artificial masking.

## Array layout

| Array | Shape | Description |
| --- | --- | --- |
| `values` | (120, 100, 4) | Measurements ordered by day, node, and feature |
| `dates` | (120,) | Consecutive calendar dates in YYYY-MM-DD format |
| `node_ids` | (100,) | Grid cell identifiers in the same order as the CSV rows |
| `lat`, `lon` | (100,) each | Grid cell center coordinates in decimal degrees |
| `features` | (4,) | Feature names in the order shown below |

The first data row of the CSV corresponds to the first node along the second axis of `values`. Use row position to index the array. The node identifiers are grid labels and are not consecutive.

## Features and coverage

Each feature has 12,000 possible entries across 120 days and 100 nodes.

| Index | Feature | Description | Unit | Valid entries | Missing entries |
| ---: | --- | --- | --- | ---: | ---: |
| 0 | `soil_moisture` | Volumetric surface soil moisture | m³/m³ | 5,572 | 6,428 |
| 1 | `lst_day` | Daytime land surface temperature | K | 6,494 | 5,506 |
| 2 | `lst_night` | Nighttime land surface temperature | K | 5,468 | 6,532 |
| 3 | `DEM` | Elevation | m | 12,000 | 0 |

`NaN` marks observations that were unavailable or excluded during quality control. These gaps remain unfilled. Elevation is a static input repeated across all dates for each node. The experiments keep elevation visible and generate artificial masks separately.

## Data sources and processing

The study used three products obtained through NASA AppEEARS.

- SMAP enhanced daily soil moisture (`SPL3SMP_E.006`)
- MODIS Terra daily land surface temperature (`MOD11A1.061`)
- SRTM elevation (`SRTMGL3_NC.003`)

The study aligned the data to the SMAP grid. For each day and night, it averaged valid temperature pixels within each grid cell, weighting each pixel by its overlap with the cell. No temporal interpolation was applied to the temperature observations.
