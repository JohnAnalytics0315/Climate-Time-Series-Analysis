# Do Multivariate Models Forecast Davao City Temperature Better? A Univariate, Multivariate and Deep Learning Comparison

This project compares **SARIMA, SARIMAX, VAR, VECM and LSTM** models for monthly mean temperature in Davao City, Philippines. It uses NASA POWER weather data and NOAA climate indices from 1984 to 2026, checks every model for overfitting and underfitting, and ends with a 12-month forecast.

The full analysis, with all outputs and figures, is in [`Davao_Time_Series_TM2.ipynb`](Davao_Time_Series_TM2.ipynb).

**Short answer: not consistently.** The multivariate VECM was better from 2006 to 2018. The univariate SARIMA has been better since 2018, including on the 2022–2026 test window.

## Key results

*Results are from the run on December 25, 2026, with data up to November 2026.*

### One month ahead

Test window: April 2022 – March 2026 (48 months). RMSE in °C, lower is better.

| Model | Type | Training | Cross-validation | Test | Fit |
|---|---|---|---|---|---|
| **SARIMA** | Univariate | 0.2865 | 0.2474 | **0.2611** | Balanced |
| SARIMAX | Multivariate | 0.2829 | 0.2462 | 0.2632 | Balanced |
| VECM | Multivariate | 0.2521 | 0.2371 | 0.2776 | Balanced |
| LSTM (temperature only) | Univariate | 0.2712 | 0.2530 | 0.2868 | Balanced |
| VAR | Multivariate | 0.2502 | 0.2408 | 0.2873 | Balanced |
| AR(1) reference | Univariate | 0.2628 | 0.2516 | 0.2916 | Balanced |
| LSTM | Multivariate | 0.2524 | 0.2437 | 0.3015 | Balanced |
| Seasonal Naïve | Univariate | – | – | 0.3682 | – |

SARIMA is 29% more accurate than the Seasonal Naïve. Its lead over the VECM at one month is not statistically significant (p = 0.32).

![Training, cross-validation and test error for each model, with LSTM learning curves](fit_check.png)

### Twelve months ahead, by period

Average RMSE over months 1–12, in °C.

| Period | SARIMA | VECM | SARIMA + VECM |
|---|---|---|---|
| 2006–2010 | 0.2726 | **0.2607** | 0.2645 |
| 2010–2014 | 0.2363 | **0.1866** | 0.2050 |
| 2014–2018 | 0.3474 | **0.2818** | 0.2965 |
| 2018–2022 | **0.3605** | 0.3898 | 0.3669 |
| Test 2022–2026 | **0.2983** | 0.4055 | 0.3367 |
| Average | 0.3030 | 0.3049 | **0.2939** |

![Forecast error by horizon and by period](horizon_comparison.png)

### Forecast: December 2026 – November 2027

The final forecast is the average of SARIMA and VECM. It is above the historical mean in all 12 months, by **+0.64 °C** on average, with a peak of **29.00 °C in May 2027**.

![Twelve-month temperature forecast](forecast_12month.png)

## Findings

- **The winner changes over time.** SARIMA adjusts to recent warm years. The VAR and VECM return toward a long-run average that is now too cold, by about 0.3 °C or more on the test window.
- **Pressure and ENSO carry useful information.** They improved cross-validation error. Temperature responds to a pressure shock after about 3 months and to a Niño 3.4 shock after about 10 months.
- **The LSTM is easy to misfit.** Of 24 settings, 8 overfit, 9 underfit and 7 were balanced. Even the best balanced version did not beat SARIMA.
- **Davao is warming.** The trend rose by 0.49 °C over 42 years, about 0.12 °C per decade.

## Conclusion

Using more variables does not guarantee a better forecast. For this location, SARIMA is the best choice for one-month forecasts in recent years. For 12-month planning, the average of SARIMA and VECM is a safer choice, because neither model is best in every period. Above-normal temperature is likely through November 2027, but the exact size is uncertain.

## Method

| Component | Details |
|---|---|
| Target | Monthly mean air temperature at 2 m (`T2M`), Davao City (7.07°N, 125.61°E) |
| Data | 515 months, January 1984 – November 2026 |
| Cross-validation | Four expanding-window folds of 48 months, April 2006 – March 2022 |
| Test | April 2022 – March 2026, plus April – November 2026 as a fresh check |
| Overfit rule | Cross-validation to training error ratio more than 10% above that of AR(1) |
| Underfit rule | Cross-validation error more than 2% above AR(1) |
| Variable selection | A variable is kept only if it improves the average error and at least 3 of 4 folds (VAR, SARIMAX) |
| Significance tests | Diebold-Mariano test; Newey-West errors for 12-month forecasts |
| Structural analysis | ADF, KPSS, Johansen, Granger causality, impulse responses, variance decomposition |

### Selected models

| Model | Settings |
|---|---|
| SARIMA | (1,1,1)(0,1,1)₁₂ |
| SARIMAX | Same order, plus last month's wind speed and minimum temperature |
| VAR | 3 lags: temperature, Niño 3.4, pressure, maximum temperature |
| VECM | 3 lags, rank 2: temperature, pressure, Niño 3.4 |
| LSTM | 8 hidden units, 6-month window, linear shortcut: temperature, pressure, Niño 3.4, SOI |

## Project files

| File | Content |
|---|---|
| `Davao_Time_Series_TM2.ipynb` | Main notebook with all outputs |
| `davao_climate_data_merged.csv` | Merged monthly dataset, rewritten on every run |
| `*.png` | Figures saved by the notebook |
| `LICENSE` | MIT License |

## Running the notebook

Tested with Python 3.13 on a laptop CPU. A full run takes about 5 minutes and needs an internet connection.

```bash
git clone https://github.com/JohnAnalytics0315/Climate-Time-Series-Analysis.git
cd Climate-Time-Series-Analysis
pip install pandas numpy scipy matplotlib seaborn statsmodels scikit-learn joblib requests torch jupyterlab
jupyter lab Davao_Time_Series_TM2.ipynb
```

The notebook downloads live data. A later run will include newer months and revised index values, so its results can differ from the numbers above.

## Data sources

| Data | Source |
|---|---|
| Local weather | [NASA POWER](https://power.larc.nasa.gov/) monthly API |
| Niño 3.4, SOI, PDO, DMI | [NOAA Physical Sciences Laboratory](https://psl.noaa.gov/) |

## Limitations

- NASA POWER values are gridded estimates, not station measurements.
- The test window was seen in earlier versions of the notebook. Settings were chosen by cross-validation only, and April – November 2026 is the only fresh check.
- The final forecast model was chosen with the test window included, so its five-period average is not an independent score.
- Niño 3.4 reached 2.89 in November 2026, the highest value in the dataset, so models that use it are extrapolating.
- The Granger tests are pairwise. They do not control for the other variables, are not corrected for multiple testing, and do not prove physical causation.
- The forecast has no intervals. Typical error over 12 months is about 0.3 °C.

This is a research and portfolio project, not an official forecast. Official forecasts in the Philippines come from PAGASA.

## License

The code is released under the [MIT License](LICENSE). The data keep the terms of their original providers, listed above.

## Author

**JohnAnalytics0315** – [GitHub profile](https://github.com/JohnAnalytics0315)
