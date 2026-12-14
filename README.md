# Forecasting weekly cash demand at three Moscow ATMs

Do withdrawals follow the same weekly pattern at a museum, a university and a shopping centre? At the Darwin Museum, taking the median of the previous eight Mondays, Tuesdays and so on gave the smallest error on the final week.

![Observed withdrawals and seven-day forecasts for the three locations](forecast.png)

| ATM | Selected ETS | ETS MASE | Repeat last week | Weekday median |
| --- | --- | ---: | ---: | ---: |
| 0 · Journalism faculty | Seasonal | **0.443** | 0.647 | 0.674 |
| 1 · Darwin Museum | Damped trend on log scale | 0.408 | 1.108 | **0.287** |
| 2 · Okhotny Ryad | Seasonal | **1.586** | 2.285 | 1.982 |

I compared six ETS specifications on both raw and log-transformed withdrawals over eight expanding windows. The table covers **11–17 September 2017**, held out throughout model selection. MASE scales absolute error by the average daily change in the training data. Lower is better.

The shopping centre had several consecutive zero days. The file doesn't distinguish a quiet day from an unavailable ATM. That makes the rebound particularly difficult to forecast.

## Reproduce the forecasts

[Open the notebook](Cash_Demand_Forecasting.ipynb) or run it with the included withdrawals and location files.

```bash
python -m pip install -r requirements.txt
jupyter lab Cash_Demand_Forecasting.ipynb
```

The [coursework appendix](https://github.com/arishka-siplasplas/cash-demand-forecasting/blob/a1618a493ff14bbbfc30148051fcf6fc3a13991a/Cash_Demand_Forecasting.ipynb) explores recurrent estimation of ETS parameters on simulated data.
