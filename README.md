# Hourly Temperature Forecasting | SARIMA vs. Holt–Winters

A time-series analysis coursework project at Gazi University (IST4002), comparing two statistical models for forecasting hourly air temperature nine days ahead.

[Analysis notebook (Turkish)](analiz.ipynb) · [Full report (Turkish)](rapor.pdf) · [UCI Air Quality data](https://archive.ics.uci.edu/dataset/360/air+quality)

![SARIMA and Holt–Winters forecasts with measured temperatures and 95% prediction intervals](tahmin.png)

## Results

Both models forecast the same 216-hour test period without updating on new observations. Evaluation uses only the same 178 hours with observed temperatures; the other 38 test measurements were missing.

| Model | RMSE (°C) | MAE (°C) | MAPE | 95% interval coverage | Mean interval width (°C) |
|---|---:|---:|---:|---:|---:|
| SARIMA | 4.205 | 3.682 | 13.58% | 178/178 | 20.56 |
| Additive Holt–Winters | 5.383 | 4.920 | 18.43% | 178/178 | 39.23 |

SARIMA achieved approximately 1.24 °C lower MAE and narrower prediction intervals in this specific test window. Both models covered all observed test values, but coverage alone does not establish forecast quality.

## Methodology

1. **Data and validation:** selected 2,160 consecutive hourly observations from the temperature column of the UCI Air Quality dataset (March–June 2004; `iloc[357:2517]`). Used the first 1,944 hours (81 days) for training and the final 216 hours (9 days) for testing, with daily seasonality of 24 hours.
2. **Missing values:** treated −200 as missing. Completed 41 missing training measurements using hourly mean profiles and linear interpolation of deviations; compared this method with ordinary interpolation using artificial gaps in the training data. Left test measurements missing.
3. **Transformation and stationarity:** compared raw, logarithmic and Box–Cox scales; selected Box–Cox (Guerrero λ ≈ 0.313) and first differencing using ADF, KPSS, ACF and PACF diagnostics.
4. **Model selection:** compared eight SARIMA candidates using information criteria and Ljung–Box diagnostics. Selected SARIMA(2,1,2)(1,0,1) with 24-hour seasonality and no constant.
5. **Residual diagnostics:** investigated conditional heteroskedasticity using ARCH(1) and GARCH(1,1), alongside residual ACF, Ljung–Box, ARCH–LM, Shapiro–Wilk and Jarque–Bera. GARCH was an additional diagnostic investigation, not part of the final forecasting model or prediction intervals.
6. **Forecasting:** applied inverse Box–Cox transformation with an approximate mean correction for SARIMA point forecasts and compared against additive Holt–Winters on the original Celsius scale.

## Limitations

The results describe a single nine-day window, not evidence of general superiority. Missing test observations, near-unit seasonal roots, non-normal residuals and conditional variance findings limit interpretation of the model-based prediction intervals. The nominal 95% intervals covered all observed values in this window, which does not establish calibration. MAE and RMSE are preferred for interpretation because MAPE depends on the arbitrary zero point of the Celsius scale. Rolling-origin evaluation across additional periods is a potential next step.

## Reproduce the analysis

1. Download the [UCI Air Quality dataset](https://archive.ics.uci.edu/dataset/360/air+quality). Put `AirQualityUCI.csv` in `04_veri/AirQualityUCI.csv` inside this project directory (raw data is not included).
2. Create an environment using Python 3.13.5 and install the listed dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

3. Open [analiz.ipynb](analiz.ipynb) in Jupyter-compatible software, select the environment as the kernel and use the notebook directory as the working directory.
4. Restart the kernel and run all cells in order. The saved analysis reports 1,944 training hours, 216 test hours and 178 measured test observations.

## Project information

Sena Nur Yolcu · Statistics, Gazi University · IST4002 Time Series Analysis (coursework).

The notebook and report retain their original Turkish content. Source: UCI Machine Learning Repository, Air Quality; B-number references in the notebook refer to course notes.
