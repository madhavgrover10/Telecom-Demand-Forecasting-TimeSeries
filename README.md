# 📈 Telecom Demand Forecasting

Time-series forecasting of daily broadband repair requests from my internship at Airtel Digital: **266,375 requests across 11 Delhi zones over 208 days** (13 Sep 2022 to 8 Apr 2023). I benchmarked 7 forecasting approaches and generated a **14-day forward forecast** for operational planning.

---

## 🎯 Problem

Telecom providers need to anticipate how many repair requests will come in, and where, to plan capacity and resources.

The goal of this project was to identify patterns in daily repair requests, compare forecasting approaches, and generate a short-term forecast that could support operational decisions.

---

## 🔍 Approach

The project followed a structured time-series forecasting workflow:

### 1. Data Preparation

- Analysed **208 days** of daily repair request counts
- Examined request volumes across **11 Delhi zones**
- Prepared the time-series data for forecasting
- Investigated trends and seasonal behaviour

### 2. Time-Series Analysis

- Analysed demand patterns over time
- Investigated trend and seasonality
- Performed time-series decomposition
- Compared demand behaviour across regions

### 3. Model Benchmarking

Benchmarked **7 forecasting approaches** on one zone (Delhi_4):

- Naive (last value)
- 7-day moving average
- Simple exponential smoothing
- Exponential smoothing with weekly seasonality
- ARIMA
- SARIMA
- Prophet

The first 166 days were used for training and the last 42 days for testing, in date order, so no model saw future data.

### 4. Model Evaluation

Models were compared using:

- MAE
- RMSE
- SMAPE

### 5. Forecasting

The best-performing approach was selected and used to generate **14-day forward forecasts**.

---

## 📈 Results

### Best Model: Prophet

| Metric | Result |
|---|---:|
| MAE | **20.90** (naive baseline: 23.48) |
| RMSE | **27.58** |
| SMAPE | **16.07%** |
| Forecast Horizon | **14 days** |

Prophet had the lowest error on all three metrics, with an MAE about 11% lower than the naive baseline. The other models were close to the naive baseline, and exponential smoothing with seasonality did worse than it.

---

## 📊 Forecast Visualisation

### 14-Day Forecast

![Forecast Plot](images/Next-14-Days-Forecasting.png)

### Model Comparison

![Model Comparison](images/Model-Comparision.png)

### Seasonal Decomposition

![Seasonal Decomposition](images/Seasonal-Decomposition.png)

---

## 🔍 Key Insights

- Repair requests showed clear **trend and weekly seasonal patterns**.
- Volumes varied a lot across the **11 zones**.
- **Prophet** captured the weekly pattern best. Its 14-day forecast for Delhi_4 shows Mondays at nearly double the volume of Sundays.

### Limits

- Models were compared on one zone and one 42-day test period, so the ranking may differ for other zones.
- The 14-day forecast comes from the model trained on the first 166 days, not refit on all 208 days.

---

## 🔄 Forecasting Pipeline

```text
Raw Demand Data
       ↓
Data Preparation
       ↓
Exploratory Time-Series Analysis
       ↓
Trend & Seasonality Analysis
       ↓
Chronological Validation
       ↓
7 Forecasting Approaches
       ↓
Model Evaluation
       ↓
Best Model Selection
       ↓
14-Day Forecast
