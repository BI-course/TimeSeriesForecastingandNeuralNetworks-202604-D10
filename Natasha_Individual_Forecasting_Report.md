# Individual Forecasting Work – Natasha Njoroge

**Student ID:** 150567  
**Branch:** `natasha-review-forecast`  
**Stock selected:** Microsoft (MSFT)  
**Course:** BBT 4206 / BFS 4102

## Aim
This individual work investigates whether a model using historical MSFT returns and lagged market predictors can improve on the naive forecast that the next closing price will equal the latest closing price.

## Method
The accompanying notebook downloads daily adjusted market data from Yahoo Finance. It records the download date, checks the data structure, creates daily log returns, and applies ADF and KPSS stationarity tests to both closing prices and log returns.

For the initial modelling exercise, a Ridge regression model is evaluated with an expanding-window walk-forward procedure. The final 252 observations are used as a chronological test period. The scaler and model are fitted only on data available before each test observation. A zero-return forecast is used as the naive benchmark.

## Results
**Complete this section after running the notebook.** Insert the actual metrics produced by the notebook. Do not use the group's results as if they were produced by this individual run.

| Metric | Naive forecast | Ridge |
|---|---:|---:|
| RMSE | To be calculated | To be calculated |
| MAE | To be calculated | To be calculated |
| Out-of-sample R-squared | To be calculated | To be calculated |
| Directional accuracy | To be calculated | To be calculated |

## Interpretation
The model should only be considered useful if it improves on the naive benchmark on unseen dates. A small difference in error is not enough by itself to establish reliable forecasting skill. The statistical comparison and the size of the errors should also be considered.

## Limitations and next steps
This is an initial individual analysis, not the complete Baseline or Intermediate submission. The remaining tasks are to run the course look-ahead checks, compare a classical model and a machine-learning model using the course's official evaluation functions, report the official Diebold–Mariano tests, create the 63-business-day forecast with lower and upper bounds, assess the 1-, 5-, 21- and 63-day horizons, and build the Power BI dashboard.

The forecast is an educational exercise and is not investment advice.
