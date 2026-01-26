AirPredict: Delhi Air Quality Forecasting System

Overview

AirPredict is a deep learning-based system for forecasting ground-level ozone (O₃) and nitrogen dioxide (NO₂) concentrations in Delhi.
It uses an ensemble of LSTM, GRU, and Transformer models trained on meteorological and pollutant time-series data.
The system features a Streamlit dashboard for real-time forecasts, AQI classification, and visualization.
This is an updated version 


Features

Deep Learning Ensemble

* Sequence length: 72-hour sliding input
* Model ensemble: LSTM + GRU + Transformer
* Weighted prediction:
  Final Output = 0.4 × GRU + 0.4 × LSTM + 0.2 × Transformer

Meteorological Inputs

* Temperature
* Specific humidity
* Wind (u, v, w)
* Forecasted weather O₃ and NO₂

Streamlit Dashboard

* Predict pollutant levels for selected site and hour
* AQI category: Good / Moderate / Poor / Severe
* Health advisory display
* 24/48/72-hour forecast graph
* Spatial pollution scatter map



Monitoring Sites

| Site   | Latitude | Longitude |
| ------ | -------- | --------- |
| Site 1 | 28.69356 | 77.18168  |
| Site 2 | 28.57180 | 77.07125  |
| Site 3 | 28.58278 | 77.23441  |


Methodology

Data Preprocessing

* Removed unused columns
* Time-index sorted, missing values interpolated
* Added cyclic encodings (hour, month)
* Calculated hourly differences for O₃ and NO₂
* Created 72-lag features for each pollutant
* Standardized data and applied 72-step sliding windows
* 75/25 train-test split

Model Training

* LSTM, GRU, and Transformer trained separately per site and pollutant
* Scalers per site and per output
* Early stopping used, best weights saved

Application Workflow

User Inputs

* Site, date, hour
* Temperature, humidity
* Wind speed components (u, v, w)
* Weather model forecasted O₃ and NO₂

Prediction Pipeline

1. Convert inputs into synthetic 72-step sequence
2. Scale with trained scalers
3. Predict via LSTM, GRU, and Transformer
4. Apply weighted ensemble
5. Inverse-transform output to µg/m³

Dashboard Output

* Predicted O₃, NO₂ concentrations
* AQI classification
* Health advisory
* Forecast plots
* Spatial pollution map
