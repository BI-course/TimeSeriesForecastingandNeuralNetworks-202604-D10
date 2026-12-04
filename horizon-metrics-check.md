# Notebook 7 horizon metrics check: D10 MSFT forecast

**Author:** Melvin Muriithi (152384)
**Date:** 3 December 2026
**Branch:** `melvin-horizon-check`
**Work checked:** Wayne's submission, commit `27dd6a0` ("Add D10 MSFT forecasting lab submission"), merged into `main` through [PR #1](https://github.com/BI-course/TimeSeriesForecastingandNeuralNetworks-202604-D10/pull/1)
**Data:** MSFT, 2,981 trading days from 2015-01-02 to 2026-11-09, with 7 predictor series

## What I checked

My part was to check that the Notebook 7 multi-horizon metrics reported in `lab_submission_instructions.md` match the results the notebook produced. I compared three sources:

1. the Step 4 output table printed in `7_multi_horizon_forecast_and_power_bi_export.ipynb`;
2. the exported metrics file, `data/forecast_intermediate_metrics.csv`;
3. my own recalculation from the exported forecasts in `data/forecast_intermediate.csv`.

## 1. Recalculation from the exported forecasts (horizon 1)

`forecast_intermediate.csv` has 1,781 walk-forward backtest rows for the one-day horizon. From the `actual_close`, `naive_forecast` and `notebook7_one_day_forecast` columns, I recalculated:

| Measure | Recalculated | Reported | Match |
|:--|--:|--:|:--|
| Model RMSE (USD) | 5.8756 | 5.8756 | Yes |
| Naive RMSE (USD) | 5.7772 | 5.7772 | Yes |
| Test rows | 1,781 | 1,781 | Yes |

The file's remaining 63 rows are the future 63-day forecast path. They have no actual prices yet, so no error can be computed for them.

## 2. All four horizons: notebook, metrics file and report

| Horizon (trading days) | Test rows | Model RMSE (USD) | Naive RMSE (USD) | Model vs naive | OOS R² | Directional accuracy | 10–90% coverage | Range width (% of price) |
|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 1 | 1,781 | 5.8756 | 5.7772 | 1.7% worse | -0.0252 | 51.60% | 77.43% | 3.88 |
| 5 | 1,773 | 12.7909 | 12.6125 | 1.4% worse | -0.0262 | 53.30% | 72.31% | 7.51 |
| 21 | 1,741 | 26.3559 | 25.4490 | 3.6% worse | -0.0358 | 55.60% | 63.18% | 13.11 |
| 63 | 1,657 | 50.7893 | 45.4382 | 11.8% worse | -0.1097 | 63.43% | 54.86% | 20.29 |

Every value in this table is the same in the notebook output, in `forecast_intermediate_metrics.csv` and in the report's Notebook 7 table. **I found no discrepancies.**

## 3. What the metrics show

- **The model does not beat the naive forecast at any horizon.** Its RMSE is higher than the naive forecast's at all four horizons, and its out-of-sample R² is negative throughout.
- **Skill falls as the horizon grows.** R² is least negative at 1 day (-0.0252) and most negative at 63 days (-0.1097). The gap to the naive forecast widens from 1.7% to 11.8%.
- **The forecast ranges are too narrow.** The 10–90% range should contain about 80% of actual prices. It contains 77.43% at 1 day and only 54.86% at 63 days, so the model becomes more overconfident at longer horizons.
- **The range widens, but more slowly than the square-root-of-time rule suggests.** The 63-day range is about 5.2 times the 1-day width (20.29% vs 3.88% of the price). The rule would give about 7.9 times (√63). This is consistent with the coverage shortfall.
- **The 63-day directional accuracy of 63.43% should not be over-read.** The 63-day test windows overlap, which leaves only about 26 independent quarters.

The group report states these conclusions correctly. It says plainly that the model does not beat the naive forecast, which the marking guide requires.

## What I learned

Forecasting performance has to be checked at each horizon separately, and always against the naive "no change" forecast. A model can look reasonable on a chart and still be worse than naive at every horizon. Its uncertainty ranges also need checking, because they become less reliable the further ahead it forecasts.
