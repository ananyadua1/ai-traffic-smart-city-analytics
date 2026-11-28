# AI-Powered Traffic & Smart City Analytics

A data analytics and machine learning project that explores traffic patterns, predicts hourly vehicle volume, examines air quality, and identifies collision concentrations using public datasets.


## Overview

This project uses historical data to investigate questions relevant to smart city planning. The notebook combines data preparation, exploratory analysis, predictive modeling, spatial clustering, and a route-selection demonstration.

Its main forecasting task predicts hourly vehicle counts at a westbound I-94 traffic counter in Minnesota. Two additional analyses explore regional PM2.5 levels and collision locations in New York City.

## Project Features

- **Traffic analysis:** Explore how vehicle volume varies by hour, weekday, season, and weather.
- **Traffic forecasting:** Compare machine learning models against a previous-day traffic-volume baseline.
- **Air quality analysis:** Examine the relationship between daily traffic volume and regional PM2.5 concentrations.
- **Collision clustering:** Identify concentrations of reported NYC collisions using DBSCAN and K-means.
- **Route selection:** Demonstrate Dijkstra’s shortest-path algorithm on a synthetic road network.
- **Visualizations:** Present patterns, model performance, and clustering results through plots and tables.

## Datasets

| Dataset | Purpose | Source |
|---|---|---|
| Metro Interstate Traffic Volume | Hourly I-94 traffic counts and historical weather observations, 2012–2018 | [UCI Machine Learning Repository](https://doi.org/10.24432/C5X60B) |
| Daily PM2.5 | Regional air quality observations for 2018 | [US EPA AirData](https://aqs.epa.gov/aqsweb/airdata/download_files.html) |
| Motor Vehicle Collisions | A sample of reported NYC collisions with geographic coordinates | [NYC Open Data](https://data.cityofnewyork.us/d/h9gi-nx95) |

The NYC collision analysis is a separate case study and is not merged with the I-94 traffic data.

## Methodology

1. Acquire and audit the datasets.
2. Clean the traffic data and create calendar and historical traffic-count features.
3. Train and evaluate forecasting models using a chronological train–test split.
4. Compare predictions using mean absolute error (MAE), root mean squared error (RMSE), and R².
5. Explore daily traffic and PM2.5 observations.
6. Cluster NYC collision locations.
7. Demonstrate shortest-path selection on a synthetic graph.

## Results

In the notebook’s recorded run:

- The cleaned I-94 dataset contains **40,575 distinct observed hours**.
- **XGBoost** achieved a test MAE of **147.22 vehicles per hour**, compared with **565.70** for the previous-day baseline—an approximately **74% reduction**.
- The Pearson correlation between daily I-94 traffic and PM2.5 at the selected monitor was **−0.041** across 269 matched days.
- DBSCAN identified **206 dense collision groups** in the filtered NYC sample using the notebook’s selected parameters.

Results describe the particular datasets, time periods, and settings used in the notebook. They should not be interpreted as measurements of causal effects or crash risk.

## Technologies

- Python
- Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- XGBoost
- Matplotlib

## Getting Started

### 1. Install dependencies

```bash
pip install jupyter pandas numpy scikit-learn xgboost matplotlib
```

### 2. Open the notebook

Place `AI_Traffic_Smart_City_Analytics.ipynb` in your project folder, then launch Jupyter:

```bash
jupyter notebook
```

Open the notebook and run its cells in order.

### 3. Access the data and results

The notebook creates `data/` and `results/` folders in the current working directory. If the expected CSV files are absent, it downloads and prepares the public datasets. An internet connection is therefore needed for the first run without local data.

## Limitations

- The forecasting results apply to traffic **volume at one I-94 counter**, not travel time or congestion speed.
- The retrospective forecast uses observed weather at the target hour and historical traffic counts.
- The PM2.5 analysis is exploratory and does not establish a causal relationship between traffic and air quality.
- NYC collision clusters represent reported incident concentrations, not risk rates adjusted for traffic exposure.
- The routing example uses a synthetic graph; it does not use a live road network or real-time traffic data.
- A later download of the NYC API sample may produce different records.

## Acknowledgments

This project uses publicly available data from the UCI Machine Learning Repository, the US Environmental Protection Agency, and NYC Open Data.
