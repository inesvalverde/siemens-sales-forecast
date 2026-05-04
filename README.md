# siemens-sales-forecast
## Description
The primary purpose of this project is to enhance the precision of Siemens monthly sales forecasting in the Smart Infrastructure sector by leveraging advanced time series machine learning models, such as SARIMA, Prophet, TimeGPT, and HoltWinters models.

## Features
- Implementation of multiple forecasting models: SARIMA (Seasonal ARIMA), Holt-Winters (Exponential Smoothing), Prophet, and TimeGPT
- Time series preprocessing and data cleaning
- Train/test split for temporal data
- Model evaluation using metrics such as MAE, RMSE, and MAPE
- Visualization of forecasts vs actual sales
- Comparative analysis of model performance

## Tech Stack
- Python
- Pandas & NumPy (data processing)
- Matplotlib / Seaborn (visualization)
- Statsmodels (SARIMA, Holt-Winters)
- Prophet (forecasting)
- TimeGPT API (Nixtla)
  
## Screenshots
Seasonal Decomposition 
<img width="1328" height="662" alt="2c994908-fd05-4ff3-848c-6f580f066a4e" src="https://github.com/user-attachments/assets/9e10336d-1854-4f55-9835-1aaa498d5f88" />

Example of Model Validation (Prophet)
<img width="860" height="560" alt="67317486-fc2d-4b57-970d-cf19a940b6ec" src="https://github.com/user-attachments/assets/d8a12559-0196-436b-b26a-89ab68ec66a0" />

## What I Learned
- Practical differences between classical statistical models and modern ML-based forecasting approaches
- Importance of seasonality and trend decomposition in time series data
- How to evaluate forecasting models using appropriate metrics
- Challenges of real-world data (missing values, noise, inconsistencies)
- Trade-offs between model complexity, interpretability, and performance
