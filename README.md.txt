# Traffic Demand Prediction System

Traffic demand forecasting solution developed for Gridlock Hackathon 2.0.

## Overview

This project predicts traffic demand using spatial, temporal, weather, and road-network features. The solution combines extensive feature engineering, gradient boosting models, and ensemble techniques.

## Dataset

Gridlock Hackathon dataset

- Train: 77,299 rows
- Test: 41,778 rows

Features include:

- Geohash locations
- Timestamps
- Temperature
- Weather information
- No of lanes
- Residential/Highway


## Approach

- Hierarchical geohash decomposition
- Temporal feature engineering
- Historical demand aggregation
- LightGBM
- CatBoost
- Ensemble calibration

## Results

- Leaderboard Accuracy: 91.06%
- Validation R²: 0.905

## Tech Stack

Python, Pandas, NumPy, Scikit-learn, LightGBM, CatBoost

## Repository Structure

```text
README.md
requirements.txt
writeup.txt
Gridlock_Traffic_Demand_Solution.ipynb
```