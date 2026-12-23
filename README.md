# FarmMate_360
FarmMate 360 – Smart Crop Decision Support System

## Run locally

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
OPENWEATHER_API_KEY=your_key python app.py
```

Open `http://127.0.0.1:5000`. The weather API key is optional; when omitted, the app uses safe fallback values.

## Retrain models

```bash
cd ml-model
python train_model.py
python train_irrigation.py
```

## Environment variables

- `OPENWEATHER_API_KEY`: OpenWeather API key used for live temperature and humidity.

## Deploy with GitHub and Render

1. Push this project to a GitHub repository.
2. Create a new Render Blueprint and select the repository.
3. Render will detect `render.yaml`.
4. Set `OPENWEATHER_API_KEY` in the Render dashboard if live weather data is needed.
5. Render will deploy the Flask application and provide a public HTTPS URL.
Overview

FarmMate 360 is a data-driven decision support system designed to help farmers select the most suitable crops based on soil conditions, weather parameters, and seasonal factors.

Instead of predicting a single crop, the system generates a ranked list of crops along with reasoning and estimated profitability, enabling more informed agricultural decisions.

Key Features
Crop recommendation using a Random Forest model
Ranked output of multiple crops (Top-N recommendations)
Profit estimation using basic market-based adjustments
Explainability using feature importance
Integration of soil, weather, and seasonal data
Data preprocessing and missing value handling
Tech Stack
Language: Python
Libraries: scikit-learn, pandas, numpy
Tools: Jupyter Notebook / VS Code
Dataset Features

The model uses the following inputs:

Soil Parameters

Nitrogen (N)
Phosphorus (P)
Potassium (K)
Soil moisture

Weather Parameters

Temperature
Rainfall
Humidity

Seasonal Information

Kharif
Rabi
Zaid
System Workflow
Data Collection
Soil, weather, and seasonal inputs are collected
Preprocessing
Missing values handled and features prepared
Model Training
Random Forest model trained on crop dataset
Prediction
Model outputs probability scores for each crop
Ranking
Crops sorted based on suitability scores
Business Logic Layer
Profit estimation adjusted using basic supply-demand assumptions
Explainability
Feature importance highlights key influencing factors
