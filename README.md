# How Much History Do Electricity Forecasting Models Need?

## Project Aim
This project investigates how different lengths of historical data influence 24-hour household electricity demand forecasting.

## Dataset
[UCI Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

Minute-level electricity readings are converted into hourly averages. The target is `Global_active_power` (kW).

## Forecasting Approach
- Data preprocessing, seasonality and stationarity analysis
- Five benchmark models, ARIMA, SARIMA and SARIMAX
- LightGBM using short, weekly and extended historical features
- Chronos-T5-Small with 48-, 168- and 336-hour context windows
- Forecast comparison using MAE, RMSE, bias and error diagnostics

## Testing
The final 14 days are evaluated using rolling 24-hour forecasts. Different historical context lengths are compared to determine their usefulness.

## How to Run
1. Open `history_forecasting.ipynb` in Google Colab.
2. Run all notebook cells sequentially.
3. Allow the required dataset and model downloads.
4. Review the plots and `final_forecasting_performance.csv`.

## Research Objective
To determine whether longer historical context improves forecasting accuracy enough to justify the additional model complexity.
