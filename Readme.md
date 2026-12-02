# King County Housing & Earthquakes Analysis

A data science project that combines King County residential real estate data (`kc_house_data.csv`) with seismic event data from the USGS Earthquake API to explore spatial and temporal relationships with housing prices.

## Data Sources
- **Housing Data:** `data/raw/raw_kc_house_data.csv`
- **Earthquake Data:** USGS Earthquake API (`lat` from `47.2` to `47.8`, `lon` from `-123.0` to `-121.0`)

## Team Roles (5 Members)
- **Member 1:** Earthquake API ingestion and preprocessing (`src/fetch_quakes.py`)
- **Member 2:** Housing data cleaning and feature engineering (`src/clean_houses.py`)
- **Member 3:** Spatial-temporal join and dataset integration (`src/spatial_join.py`)
- **Member 4:** Exploratory data analysis and visualization (`notebooks/02_eda_and_visuals.ipynb`)
- **Member 5:** Modeling, evaluation, and final integration (`src/train_evaluate.py`, `notebooks/03_modeling_results.ipynb`)

## Setup & Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt