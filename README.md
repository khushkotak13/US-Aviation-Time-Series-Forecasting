# US Aviation Time Series Analysis & Forecasting

## Overview

This project focuses on time series analysis and forecasting of US aviation metrics using statistical analysis, classical forecasting methods, and deep learning.

The analysis explores historical aviation data to identify trends, stationarity, seasonal patterns, and autocorrelation before developing forecasting models.

## Objectives

- Analyze historical US aviation metrics
- Identify trends and seasonal patterns
- Test time series stationarity
- Analyze autocorrelation and partial autocorrelation
- Develop and compare multiple forecasting models
- Evaluate forecasting performance

## Methodology

1. Data preprocessing
2. Exploratory data analysis
3. Seasonal decomposition
4. Trend analysis
5. Stationarity testing
6. Differencing
7. ACF and PACF analysis
8. Time series forecasting
9. Model evaluation

## Statistical Tests

- Mann-Kendall Test
- Kruskal-Wallis Test
- Augmented Dickey-Fuller (ADF) Test
- KPSS Test

## Forecasting Models

- Exponential Smoothing
- ARIMA
- SARIMAX
- Auto-ARIMA
- LSTM

## Results

The forecasting models were developed and evaluated to identify suitable approaches for predicting US aviation metrics.

The SARIMAX model achieved a test MAPE of approximately **7.34%** for the domestic RPM forecasting task in the uploaded project notebook.

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Scikit-learn
- TensorFlow / Keras
- PyMannKendall
- pmdarima

## Project Files

- `Airline_TS_US_Aviation_Forecasting.ipynb` — Complete analysis and forecasting notebook
- `requirements.txt` — Python libraries required for the project

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries using `requirements.txt`.
3. Open `Airline_TS_US_Aviation_Forecasting.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook cells sequentially.

## Note

The original notebook depends on the aviation dataset file `all_airlines_all_airports.csv`. The dataset is not currently included in this repository.
