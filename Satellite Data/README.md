# Satellite Data Analysis: Temperature Trends and BAP Compositing

A Python project exploring satellite and geospatial data using Google Earth Engine and geemap. The project visualizes Sentinel-2 imagery over Berlin and analyzes historical summer maximum temperatures using CHIRTS daily data. It also compares average temperature measurements with the Best Available Pixel (BAP) compositing approach.

## What it does

1. **Satellite imagery:** Retrieves Sentinel-2 imagery over Berlin for summer 2025 and visualizes true-colour composites.
2. **Geospatial analysis:** Uses Google Earth Engine to filter and process satellite and climate datasets.
3. **Temperature trends:** Analyzes average summer maximum temperatures in Berlin from 2000 to 2023 using CHIRTS daily data.
4. **BAP compositing:** Applies `qualityMosaic()` to select the highest observed maximum temperature for each pixel during each summer.
5. **Method comparison:** Compares mean temperature composites with BAP results to investigate how different aggregation methods influence measured temperature patterns.
6. **Visualization:** Uses Matplotlib and geemap to display satellite imagery and historical temperature trends.

## Technologies

- Python
- Google Earth Engine
- geemap
- Sentinel-2 satellite imagery
- CHIRTS daily temperature dataset
- NumPy and Matplotlib

## Requirements

- Python 3
- Google Earth Engine account and API access
- Jupyter Notebook or JupyterLab
- Internet connection

## Installation

```bash
pip install earthengine-api geemap matplotlib numpy
```

## Usage

1. Authenticate with Google Earth Engine.
2. Run the notebook cells in order.
3. Visualize Sentinel-2 imagery over Berlin.
4. Retrieve and process CHIRTS daily temperature data.
5. Compare average summer temperatures with BAP composites.

## Data Sources

| Dataset | Purpose |
|---|---|
| `COPERNICUS/S2` | Sentinel-2 satellite imagery |
| `UCSB-CHG/CHIRTS/DAILY` | Daily maximum temperature data |

## Methodological Discussion

**Data quality:** Satellite observations can be affected by cloud cover and shadows, which reduce image quality. For temperature measurements, cloud contamination can also affect infrared observations. Cloud masking and careful temporal filtering can help improve data reliability.

**Observation frequency:** Satellite observations are not continuous. Their revisit frequency determines which measurements are available, making temporal consistency an important consideration when comparing observations.

**BAP vs. mean composites:** The BAP approach selects the pixel with the highest quality score during the selected period. In this project, maximum temperature is used as the quality band, meaning BAP selects the highest recorded temperature for each pixel. This produces a different result from averaging observations over the summer.

**Potential limitations:** Selecting the maximum value can make the results sensitive to unusually high observations and outliers. Mean or median composites can provide more robust alternatives, depending on the research objective.

## Objective

Explore geospatial data processing and remote sensing techniques while investigating how different compositing methods influence the analysis of historical temperature patterns.