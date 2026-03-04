Time series forecasting project using **StatsForecast** to model and evaluate daily sales for a French bakery.
I basically compared baseline models, ARIMA/SARIMA models, exogenous variable forecasting, feature engineering, cross-validation, and probabilistic forecasting using multiple evaluation metrics.

Overview

The goal of this project is to:

* Forecast daily product sales (e.g., BAGUETTE, CROISSANT)
* Compare statistical forecasting models
* Evaluate model performance using robust cross-validation
* Incorporate exogenous variables (e.g., price)
* Generate prediction intervals
* Compare deterministic and probabilistic forecast accuracy

---

📂 Dataset

File: https://github.com/marcopeix/youtube_tutorials/tree/main/data
Columns:

| Column     | Description   |
| ---------- | ------------- |
| unique_id  | Product name  |
| ds         | Date          |
| y          | Sales volume  |
| unit_price | Product price |

We:

* Filter products with at least 28 observations
* Forecast at daily frequency (`freq="D"`)
* Use a 7-day forecasting horizon

i used Python: pandas, numpy, matplotlib, statsforecast, utilsforecast

Install dependencies:
pip install statsforecast utilsforecast pandas numpy matplotlib

Modeling Approach:

---Baseline Models

We first compare simple statistical benchmarks:

* Naive
* HistoricAverage
* WindowAverage (7-day)
* SeasonalNaive (7-day seasonality)

Result (Mean MAE)

| Model           | MAE      |
| --------------- | -------- |
| Naive           | 6.11     |
| HistoricAverage | 5.23     |
| WindowAverage   | 5.01     |
| SeasonalNaive   | **4.61** |

SeasonalNaive performed best among baselines

---ARIMA & SARIMA Models

We applied:

* AutoARIMA (non-seasonal)
* AutoARIMA with weekly seasonality (SARIMA)

Result (Cross-validated MAE)

| Model         | MAE       |
| ------------- | --------- |
| ARIMA         | 21.23     |
| SeasonalNaive | 21.12     |
| SARIMA        | **19.28** |

SARIMA outperformed both ARIMA and Seasonal Naive after proper cross-validation.

---

Cross Validation

We implemented rolling cross-validation:

* 8 windows
* 7-day horizon
* Step size = 7
* Refitting enabled

This prevents misleading conclusions from single train/test splits.

Forecasting with Exogenous Variables

We incorporated:

* Product unit_price as an external regressor

Model:

SARIMA with exogenous price
result:

| Model          | MAE       |
| -------------- | --------- |
| SARIMA         | 19.28     |
| SARIMA + price | **19.21** |

Price slightly improves forecasting performance.

---

Feature Engineering from Timestamp

Created additional time-based features:

* Fourier terms (weekly seasonality)
* Day
* Week
* Month

Model:

* SARIMA with engineered time features

Result:

| Model            | MAE   |
| ---------------- | ----- |
| SARIMA_time_exog | 19.53 |

Time features helped, but price exogenous variable performed slightly better.

---

Prediction Intervals

Generated 80% prediction intervals using:
sf.predict(level=[80])

Evaluated using:

* scaled_crps
* interval coverage

This allows probabilistic evaluation, not just point forecasts.

---
Final Model Comparison

Models evaluated:

* SARIMA + Price (best)
* SeasonalNaive

Metrics used:

* MAE
* MSE
* RMSE
* MAPE
* SMAPE
* MASE
* Scaled CRPS

Final Results (Averaged)

| Metric      | SARIMA_exog | SeasonalNaive |
| ----------- | ----------- | ------------- |
| MAE         | **19.21**   | 21.12         |
| RMSE        | **24.98**   | 27.88         |
| MAPE        | **0.33**    | 0.38          |
| SMAPE       | **0.17**    | 0.21          |
| MASE        | **1.18**    | 1.33          |
| Scaled CRPS | **0.15**    | 0.17          |

Best Model: SARIMA with price as exogenous variable**

---

Key Insights

* Simple models can perform surprisingly well.
* Cross-validation is critical — single splits can mislead.
* SARIMA captures weekly seasonality effectively.
* External regressors (like price) improve performance.
* Probabilistic metrics provide deeper evaluation than MAE alone.

---

Future Improvements

* Add holiday/calendar effects
* Try machine learning models (LightGBM, XGBoost)
* Use hierarchical forecasting
* Hyperparameter tuning
* Deploy as forecasting API

---
What This Project Demonstrates

* End-to-end time series forecasting pipeline
* Model benchmarking best practices
* Rolling cross-validation
* Exogenous variable integration
* Feature engineering for seasonality
* Probabilistic forecasting
* Multi-metric model evaluation

---

How to Run

1. Clone repository
2. Add dataset file
3. Run notebook or script

```bash
python forecast.py
```
