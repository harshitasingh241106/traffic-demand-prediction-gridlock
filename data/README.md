# Dataset Description

This folder contains the training and test datasets used for the **Traffic Demand Prediction System**, developed for Flipkart Gridlock Hackathon 2.0.

## Files

| File | Rows | Description |
|---|---:|---|
| `train.csv` | 77,299 | Training data, including the target variable `demand` |
| `test.csv` | 41,778 | Test data used for generating demand predictions |

## Dataset Features

The datasets contain spatial, temporal, road-network and weather-related information.

| Feature | Description |
|---|---|
| `Index` | Record identifier |
| `geohash` | Encoded geographical location |
| `day` | Sequential day identifier |
| `timestamp` | Time associated with the observation |
| `RoadType` | Road category |
| `NumberofLanes` | Number of lanes on the road |
| `LargeVehicles` | Large-vehicle related feature |
| `Landmarks` | Landmark-related feature |
| `Temperature` | Temperature information |
| `Weather` | Weather conditions |
| `demand` | Target variable representing traffic demand |

**Note:** The `demand` column is available only in `train.csv`. It is the variable to be predicted for the test records.

## Data Source and Attribution

The traffic-demand prediction task is related to the **Grab AI for S.E.A. 2019 Traffic Management Challenge**, which focuses on forecasting geographical and time-based ride demand.

The dataset used in this hackathon includes traffic-demand records and additional contextual features supplied with the Gridlock challenge.

References:
- [Grab AI for S.E.A. – Traffic Management Challenge](https://www.grab.com/sg/aiforsea/aiforsea-traffic/)
- [Grab AI Traffic Management dataset mirror](https://github.com/jychia/GrabAITraffic)

## Usage

Load the datasets using pandas:

```python
import pandas as pd

train_df = pd.read_csv("data/train.csv")
test_df = pd.read_csv("data/test.csv")

print("Training shape:", train_df.shape)
print("Test shape:", test_df.shape)
```

Use `train.csv` for model training and validation. Use `test.csv` for generating predictions.
