# Lab Submission Instructions

---

## Student Details

**Name of the team on GitHub Classroom:**

**Team Member Contributions:**

**Member 1 — Group Leader**

| **Details**                                                                                        | **Comment** |
|:---------------------------------------------------------------------------------------------------|:------------|
| **Student ID:**                                                                                    | 146832      |
| **Name:**                                                                                          | Wayne Nganju |
| **What part of the lab did you personally contribute to,** <br>**and what did you learn from it?** | Group leader; coordinated the lab work and completed the Power BI dashboard. I learned to communicate forecast uncertainty and model limitations clearly in a dashboard. |

**Member 2**

| **Details**                                                                                        | **Comment** |
|:---------------------------------------------------------------------------------------------------|:------------|
| **Student ID:**                                                                                    | 150567      |
| **Name:**                                                                                          | Natasha Njoroge |
| **What part of the lab did you personally contribute to,** <br>**and what did you learn from it?** | Reviewed the data and confirmed the forecast CSV dates and columns. I learned to check date coverage and column names before using forecast data. |

**Member 3**

| **Details**                                                                                        | **Comment** |
|:---------------------------------------------------------------------------------------------------|:------------|
| **Student ID:**                                                                                    | 152384      |
| **Name:**                                                                                          | Melvin Muriithi |
| **What part of the lab did you personally contribute to,** <br>**and what did you learn from it?** | Checked the Notebook 7 horizon metrics against the results. I learned that forecasting performance can change with the horizon and should be compared with the naive baseline. |

**Member 4**

| **Details**                                                                                        | **Comment** |
|:---------------------------------------------------------------------------------------------------|:------------|
| **Student ID:**                                                                                    | 152142      |
| **Name:**                                                                                          | Vanessa Warui |
| **What part of the lab did you personally contribute to,** <br>**and what did you learn from it?** | Reviewed prediction-interval coverage and the uncertainty summary. I learned to check whether prediction intervals achieve their intended coverage and communicate when they are too narrow. |

**Member 5**

| **Details**                                                                                        | **Comment** |
|:---------------------------------------------------------------------------------------------------|:------------|
| **Student ID:**                                                                                    | 165042      |
| **Name:**                                                                                          | Ibrahim Omoi |
| **What part of the lab did you personally contribute to,** <br>**and what did you learn from it?** | Verified the Power BI pages, filters, and saved report. I learned that visual-level filters and field choices need to be checked so a dashboard presents the intended forecast data. |

## Scenario

Your client is a portfolio manager at a financial institution. The manager wants to know what the **closing price of one stock** is likely to do over the next trading day, the next week, the next month and the next quarter (63 business days). The manager has been disappointed before by forecasts that looked excellent on a chart and failed in practice, so the client has set one condition:

> Show me that your forecast beats the simplest possible forecast ("tomorrow will be the same as today") on days that your model never saw, and tell me honestly how uncertain it is.

You will answer that question using **real market data** and **several predictors at once**, with the methods taught in the notebooks.

---

## Dataset

1. Your group must forecast **a stock that is different from NVDA**. Choose a company whose price history is available on Yahoo Finance (for example MSFT, JPM, TSLA, NVDA, KO, or a company listed on another exchange).
2. Download the data with the helper script:

    ```shell
    python download_data.py --target MSFT
    ```

    and then set `TARGET_TICKER = "MSFT"` in `tslab/config.py`, so that the notebooks load your stock.
3. If your stock is not available on Yahoo Finance (many Nairobi Securities Exchange shares are not), download the daily prices by hand from another site and let the script clean the file:

    ```shell
    python download_data.py --target SCOM --from-csv "data/Download Data - STOCK_KE_XNAI_SCOM.csv"
    ```

    Check the quality report that the script prints. Missing days, repeated prices (no trading), and very short histories will limit what you can do, and you must say so in your report. A history shorter than about four years cannot support the walk-forward settings used in the notebooks; reduce `INITIAL_TRAIN` in `tslab/config.py` and explain your choice.
4. The predictors (S&P 500, a technology fund, VIX, 10-year yield, US dollar, Brent crude, gold) are downloaded for you. You may add or replace predictors if you can justify why they would matter for **your** stock (for example, a local index for a local stock). Predictors must be known **before** the day you forecast.
5. State the **date on which you downloaded your data**. Market data providers revise history, so the date matters.

---

## What Every Tier Must Respect

These rules apply to Baseline, Intermediate and Advanced alike. They are the reason this lab exists.

1. **Forecast the return, then convert to a price.** A one-day-ahead prediction of the closing price is the last close multiplied by `exp(predicted log return)`.
2. **Never shuffle time.** Use walk-forward (expanding window) validation, as in Notebook 3. A random train/test split on a time series is a serious error.
3. **Fit every scaler and every model on the training block only.**
4. **Tune on data that is before your test period**, never on the test period.
5. **Compare every model with the naive forecast**, and report whether the difference is statistically significant (Diebold-Mariano test). A model that does not beat the naive forecast is a valid finding. You will not lose marks for an honest negative result. You will lose marks for hiding it.
6. **Run the look-ahead test** (`check_no_lookahead`) on every feature that you add.

---

## Baseline (Required)

1. **Prepare and understand your data**
   - Run the data quality report for your stock, and plot a candlestick chart for a period of your choice.
   - Test the closing price and the log return for stationarity (ADF and KPSS), and state the conclusion.

2. **Forecast with multiple predictors**
   - Build the forecast of the next-day log return using the feature set of Notebook 4 (or an improved one), with **at least one** model from this list: ARMAX, Ridge regression, gradient boosting.
   - Evaluate it with walk-forward validation, and report RMSE, MAE, the out-of-sample R2 and the directional accuracy **next to the naive forecast**.

3. **Produce the 63-day forecast**
   - Produce a forecast of the closing price for the next 63 business days, **with a lower and an upper bound**.
   - Save it as `./data/forecast_basic.csv` (columns: `date`, `forecast`, `lower`, `upper`).

4. **Power BI**
   - Import the CSV file and create a line chart that shows the last year of actual closing prices, the forecast, and the range.

5. **A short written verdict** (about half a page, in this file or in a separate file) that a portfolio manager could understand: does your model beat the naive forecast, how do you know, and how much should the client trust the 63-day forecast?

---

## Intermediate Level (Recommended)

Everything in Baseline, and:

1. **Compare at least three forecasts**
   - The naive forecast, one classical model (ARIMA, ARMAX or exponential smoothing), and one machine learning model (Ridge or gradient boosting) with many predictors.
   - Use the Diebold-Mariano test for each model against the naive forecast.

2. **Feature ablation**
   - Run a feature group ablation (Notebook 4, Step 8) and explain, in your own words, which group of predictors helps and which does not. Remember that a very small R2 difference is not a finding.

3. **Prediction intervals**
   - Estimate a 10% to 90% range with quantile regression, and report the **coverage** (the share of actual outcomes inside the range). Comment on whether the model is overconfident.

4. **Multi-horizon results**
   - Report the skill of your model at horizons of 1, 5, 21 and 63 days (Notebook 7), and explain why it changes with the horizon.

5. **Save and visualise**
   - Save all the forecasts in one CSV file, with a separate column for each method (`./data/forecast_intermediate.csv`).
   - Create a Power BI dashboard with a line chart comparing the methods, a table of the forecast values, and a card or table that shows the error metrics of each method.

---

## Advanced Level (Optional)

Everything in Intermediate, and:

1. **A neural network**
   - Train at least one recurrent or convolutional network (LSTM, GRU or CNN) on windows of your features, using the protocol of Notebook 6: scalers fitted on the training block only, a validation share taken from the **end** of the training block, early stopping, and a fixed random seed.
   - Report the **zero-forecast baseline** loss next to your validation loss, so that a reader can see whether the network learned anything.

2. **Tuning and stability**
   - Tune at least two hyperparameters (for example the window length, the number of units, or the dropout rate) using the validation data **only**, and show the results in a table.
   - Train with at least three different seeds and report the spread of the results. Explain what the spread tells you.

3. **Save and visualise**
   - Save all the forecasts, with a column for each model and each neural network configuration, in a single CSV file (`./data/forecast_advanced.csv`).
   - Create a Power BI dashboard with comparative charts for all the models, a summary table, and a visual that highlights differences between models (for example error metrics, or the cumulative back-test curves).

4. **A back-test with costs**
   - Run the long/short experiment of Notebook 4 (Step 11) for your best model, with transaction costs of 0, 5 and 10 basis points, and compare it with buy and hold. Explain why the result is not a trading recommendation.

5. **Use of an NVIDIA GPU (optional)**
   - If you have access to an NVIDIA GPU, explain what is needed to use it for training (see the note in Notebook 6), and document the effect on training time and on the results.

---

## General Instructions

- Every CSV file must contain a date column for the forecast period.
- Use the notebooks and the `tslab` package as your guide. You may copy and adapt code from them. You must be able to **explain every line** that you submit.
- Use your own words in the written parts. Describe what **your** results show, not what the notebooks said about the NVDA data.
- Keep your results reproducible: set the random seed, state the download date of your data, and make sure the notebooks run from top to bottom after a restart of the kernel.

## Notebook Exercise Answers (Labs 1–4)

These answers use the group's MSFT data snapshot, covering 2015-01-02 to 2026-11-09. Results may differ if the data or model settings change.

### Lab 1: Market Data and Candlesticks

1. The `non_positive_prices` line would worry us most because log prices and returns cannot be calculated properly from zero or negative prices. Our report showed zero such cases, as well as zero missing values and duplicate dates.
2. A same-day correlation shows that two markets moved together, but it does not prove one can predict the other. For forecasting, the predictor must be available before the forecast is made and must help on unseen dates.
3. During the February 20–March 23 sell-off, average MSFT volume was about 72 million shares per day, compared with about 33 million in the preceding 20 sessions. The biggest daily drop in that period was March 16, when about 88 million shares traded, consistent with unusually high activity during the sell-off.
4. After a 50% rise and then a 50% fall, the price is `1.5 × 0.5 = 0.75` of its starting value, so the total simple return is -25%. The total log return is `ln(0.75)`, about -28.8%.
5. Assuming the red normal curve would understate the chance of extreme daily losses and could lead us to set position sizes or risk limits too aggressively. In our MSFT returns, 46 of 2,980 observations were more than three standard deviations from the mean, versus about 0.27% expected for a normal distribution.

### Lab 2: Stationarity and Returns

1. The closing-price tests indicate non-stationarity: its ADF p-value was 0.9685 and KPSS p-value was 0.01. The log-return tests support stationarity instead, so returns are a more appropriate forecasting target than the trending price level, although their direction is still difficult to predict.
2. Taking logs expresses changes proportionally and makes returns additive across time, but it does not remove the price trend. The log-price tests still indicated non-stationarity; differencing the log price to get log returns made it stationary by the notebook's tests.
3. In the repeated random-walk experiment, the share of unrelated level regressions marked significant rose from 79.4% with 100 steps to 95.8% with 5,000 steps. The changes regressions stayed near the expected false-positive rate, at 5.8% and 6.2%, showing that more data can make a spurious levels relationship look more convincing.
4. Using the USD predictor, the levels regression had R-squared = 0.186, while the changes regression had R-squared = 0.0014. The level relationship looks stronger, but daily USD changes explain almost none of MSFT's daily return variation, so that levels fit is not evidence of useful next-day forecasting.
5. MSFT log returns belong with approximately stationary series: their 63-day rolling mean had a median of 0.00102 and stayed relatively close to zero. Their rolling standard deviation varied much more, from 0.00593 to 0.04624, showing that volatility clusters even though the return level is roughly stable.
6. With a normal distribution, the GARCH estimates changed from mu = 0.127, omega = 0.0963, alpha = 0.1297, and beta = 0.8513 under the t distribution to mu = 0.1087, omega = 0.1745, alpha = 0.1311, and beta = 0.8172. The t fit had the higher log-likelihood (-5381.3 versus -5598.9), so it fit these returns better.

### Lab 3: Classical Forecasting Baselines

1. The naive no-change forecast had the lowest RMSE at $5.7772; the closest non-naive model, drift, had an RMSE of $5.7782. Drift's Diebold-Mariano p-value was 0.6156, so we cannot claim that it beats the naive forecast.
2. The first Simple Exponential Smoothing alpha estimates were high, including 0.866 and 0.874. This means the forecast puts much more weight on the latest price than on older prices, behaving almost like a "use the latest value" forecast.
3. Adding the predictors raised out-of-sample R-squared slightly, from 0.0009 for ARMA to 0.0107 for ARMAX. The increase is small, and ARMAX's DM p-value versus naive was 0.406, so the results do not show a reliable forecasting improvement.
4. Removing `.shift(1)` raised ARMAX out-of-sample R-squared from 0.0107 to 0.6070 and directional accuracy from 52.7% to 81.4%. That result is misleading because it uses same-day predictor changes that are not available at the intended forecast time, creating look-ahead leakage.
5. The weekly SARIMA variant did not improve on ARMA: its return RMSE was 0.01889 versus 0.01885, and its out-of-sample R-squared was lower (-0.0034 versus 0.0009). This broadly agrees with Notebook 2's weak weekday evidence; one weekday showed a modest effect, but it did not translate into better out-of-sample forecasts.
6. A 5-day moving average follows price changes faster, with roughly a couple of trading days of lag, while a 60-day average can lag by about a month. The longer window smooths more noise but takes longer to reflect a sudden change.
7. The interval width at day 63 is about `sqrt(63)`, or 7.9 times, the width at day 1. That reflects uncertainty growing with the forecast horizon.

### Lab 4: Forecasting with Many Predictors

1. Gradient boosting was the better of our two fitted models, but its RMSE ($5.8237) was still higher than the naive forecast's ($5.7772). Its DM p-value versus naive was 0.4631, so we cannot say it beats the naive forecast.
2. No; changing to `center=False` makes the rolling average use only current and earlier observations, so the truncation test should pass. We checked both versions: the centered version was caught as look-ahead, while the non-centered version passed.
3. A candidate feature was the 10-day average volume divided by the 60-day average volume; its in-memory `check_no_lookahead` test passed. It has not been added to [`tslab/features.py`](./tslab/features.py), so add it there and rerun the check before reporting it as implemented.
4. With a 252-day test block, both models' full-feature R-squared values were negative: -0.0278 for Ridge and -0.0105 for gradient boosting. Removing the other-market features made both results worse, though the size of the effect differed, and neither model showed strong forecasting skill.
5. Tuning on only the first 1,000 days means the chosen settings mostly reflect the earlier market conditions. If the market changes sharply, as it did in 2020, those settings may no longer fit well; tuning on the test period would not be a valid fix because it would leak test information.
6. Absolute-error loss is less affected by a few very large returns than squared-error loss, which gives extreme errors much more weight. That can make it a more robust choice when returns have fat tails.
7. Trading at the close used to make the forecast is optimistic because the final closing price is not known until the market has closed. A real trade may execute later at a different price and incur slippage and transaction costs.

## Intermediate Results and Written Verdict

These results use the group's MSFT snapshot through 2026-11-09. The combined forecast file contains the one-day walk-forward results and Notebook 7's 63-step future path; the separate metrics file contains the model comparisons.

### One-day walk-forward comparison

| Model | RMSE (USD) | MAE (USD) | Directional accuracy | OOS R-squared | DM p-value vs naive |
|:--|--:|--:|--:|--:|--:|
| Naive (no change) | 5.7772 | 3.9863 | — | 0.0000 | — |
| ARMAX (1,0), 7 predictors | 5.8068 | 4.0190 | 52.67% | 0.0107 | 0.4060 |
| Ridge | 5.8680 | 4.0646 | 50.65% | -0.0166 | 0.2008 |
| Gradient boosting (Notebook 4) | 5.8237 | 4.0239 | 51.99% | -0.0071 | 0.4631 |
| Gradient boosting (Notebook 7, one day) | 5.8756 | 4.0742 | 51.60% | -0.0252 | 0.0524 |

### Notebook 7: multi-horizon comparison

| Horizon (trading days) | Model RMSE (USD) | Naive RMSE (USD) | OOS R-squared | Directional accuracy | 10–90% range coverage |
|--:|--:|--:|--:|--:|--:|
| 1 | 5.8756 | 5.7772 | -0.0252 | 51.60% | 77.43% |
| 5 | 12.7909 | 12.6125 | -0.0262 | 53.30% | 72.31% |
| 21 | 26.3559 | 25.4490 | -0.0358 | 55.60% | 63.18% |
| 63 | 50.7893 | 45.4382 | -0.1097 | 63.43% | 54.86% |

### Verdict

Across our MSFT walk-forward tests, none of the one-day fitted models reliably beat the naive no-change forecast: its RMSE was $5.7772, lower than ARMAX, Ridge, and both gradient-boosting results. Notebook 7's RMSE was also higher than naive at all four horizons, and its out-of-sample R-squared was negative throughout. Directional accuracy reached 63.43% at 63 days, but that figure alone does not demonstrate useful skill; it must be compared with the horizon's base rate. At 63 days, the 10–90% range covered only 54.86% of outcomes rather than the intended 80%, so the range was too narrow and the forecasts are not reliable trading signals.

**Calendar note:** Notebook 7 generates future dates with weekday business-day offsets, not a validated exchange calendar. Some forecast dates may therefore fall on market holidays; treat the dates as forecast-step labels, not confirmed MSFT trading sessions. These are forecasts based on the saved data ending 2026-11-09, not live forecasts.

### Notebook 7 Exercises

1. Skill is highest at 1 day because its out-of-sample R-squared (-0.0252) is least negative, and lowest at 63 days (-0.1097). Although there are 1,657 63-day test rows, the forecast periods overlap, leaving only about 26 non-overlapping quarterly blocks, so evidence at this horizon is limited.
2. At 21 days, the model's RMSE ($26.3559) was worse than naive ($25.4490), and its out-of-sample R-squared was -0.0358. Its range covered 63.18% of outcomes rather than the intended 80%, so the model adds no reliable signal and its range is too narrow.
3. With `gap=0`, RMSE improved to $25.8016 and out-of-sample R-squared to 0.0098, compared with $26.3559 and -0.0358 using the required 20-row gap. The apparent improvement is misleading because training labels can then extend into the 21-day test period, leaking future outcomes.
4. The 63-day range width (20.2857% of price) is about 5.23 times the 1-day width (3.8801%), below `sqrt(63)`, about 7.94. The range still widens substantially, but coverage falls from 77.43% to 54.86%, showing that these intervals do not capture long-horizon risk well.
5. With the 20-row gap, Ridge (`alpha=1000`) had an RMSE of $26.3723 and out-of-sample R-squared of -0.0575; gradient boosting had $26.3559 and -0.0358. Gradient boosting was marginally better, but both were worse than naive and neither demonstrated useful skill.
6. We imported [`data/forecast_intermediate.csv`](./data/forecast_intermediate.csv) into Power BI and completed a dashboard with a forecast chart, model metrics, and a future-values table. The table shows the date, multi-horizon forecast, and 10–90% bounds, filtered to `future_multi_horizon_forecast`.

### Video Demonstration

For all three tiers, submit the link to a short video (not more than 4 minutes) that shows:

1. Your stock and the data quality report.
2. Your main result table, with the naive forecast in it, and what you conclude from it.
3. Your Power BI report or dashboard with the forecast and the range.

| **Key**                | **Value** |
|:-----------------------|:----------|
| **Link to the video:** | https://drive.google.com/file/d/1ezMKwavhZTgVMqqNaKc3JO7_BbXEkljX/view?usp=sharing |

---

## How Your Submission Will Be Marked (Out of 100)

| #   | What you need to show                                                                                                                | Marks |
|:----|:-------------------------------------------------------------------------------------------------------------------------------------|------:|
| 1   | **Data**: a justified stock, a data quality check, a stated download date, and a stationarity analysis                               | 10    |
| 2   | **Honest validation**: walk-forward validation, no look-ahead, tuning before the test period, scalers fitted on the training block   | 25    |
| 3   | **Evaluation against the naive forecast**: metrics, the Diebold-Mariano test, and a correct reading of the result                    | 20    |
| 4   | **Modelling quality** for your tier (see the tier descriptions above)                                                                | 15    |
| 5   | **Uncertainty**: a forecast range, and (Intermediate and Advanced) the coverage of the range                                          | 10    |
| 6   | **Power BI** report or dashboard for your tier, readable by a manager                                                                | 10    |
| 7   | **Written verdict and video**: clear, honest, in your own words, within 4 minutes                                                    | 10    |

### Caps (these apply to the whole submission)

- **No naive forecast as a comparison**: your total is capped at 50.
- **Randomly shuffled train/test split, or any scaler or model that was fitted using the test period**: your total is capped at 50.
- **Features that use future information** (look-ahead bias) in the final model: your total is capped at 60.
- **Same stock as the notebooks (NVDA)**: your total is capped at 60.
- **No individual contribution documented** for a team member: minus 5 for each such member.

### Grading Approach

- Baseline = Pass >= 60%
- Intermediate = Merit 75 to 85%
- Advanced = Distinction >= 86%

A model that does **not** beat the naive forecast does not lose marks for that reason. A claim that it does, without the evidence, does.

### Before You Submit, Check

- [ ] The notebooks run from top to bottom after restarting the kernel.
- [ ] The naive forecast appears in every result table.
- [ ] The CSV files for your tier are in the `data` folder and open correctly in Power BI.
- [ ] Your written verdict says plainly whether the model beats the naive forecast.
- [ ] The video is not longer than 4 minutes and the link works without a login.
- [ ] The contribution of every team member is filled in at the top of this file.
