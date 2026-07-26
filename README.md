# Himanshu-Bhatia
# Energy Demand Forecasting using ARIMA

## Overview

This project uses the ARIMA (AutoRegressive Integrated Moving Average) model to forecast electricity demand and solar power generation. It covers the complete workflow of a time series forecasting project, from data preprocessing to model evaluation.

## Dataset

- Source: Kaggle
- Variables used:
  - IT_load_new
  - IT_solar_generation
## Project Workflow
1. Load and visualize the dataset
2. Handle missing values
3. Check stationarity using the Augmented Dickey-Fuller (ADF) Test
4. Perform time series decomposition
5. Analyze ACF and PACF plots
6. Build ARIMA models
7. Perform Grid Search to select the best (p, d, q) parameters
8. Forecast future values
9. Evaluate the model using RMSE

## Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn

---

## Model Evaluation

### IT Load Forecasting
- Model: ARIMA
- Evaluation Metric: RMSE

### Solar Generation Forecasting
- Model: ARIMA
- Evaluation Metric: RMSE

---

## Results

The ARIMA model was able to capture the overall trend in both electricity demand and solar generation. Different ARIMA configurations were tested using grid search, and the models were evaluated using Root Mean Squared Error (RMSE).

---

## Project Structure

```
Energy-Demand-Forecasting-ARIMA/
│
├── Energy Demand Forecasting using Arima.ipynb
├── README.md
├── requirements.txt
└── dataset.csv
```

---

## Future Improvements

- Implement SARIMA/SARIMAX for seasonal forecasting.
- Compare ARIMA with machine learning and deep learning models such as XGBoost and LSTM.
- Include additional weather-related variables for improved forecasting.

---

## Author

Himanshu Bhatia
