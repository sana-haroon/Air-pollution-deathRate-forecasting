
---
title: AeroPredict AI
emoji: 🌍
colorFrom: green
colorTo: blue
sdk: gradio
sdk_version: 6.0.0
app_file: app.py
pinned: false
---

# 🌍 AeroPredict AI
## Air Pollution Death Rate Forecasting Using RNN and LSTM

AeroPredict AI is a Deep Learning project designed to forecast air pollution-related death rates using historical time-series data.

The project uses three deep learning models to analyze historical trends and predict the next year's age-standardized air pollution death rate.

## 🎯 Project Objectives

- Analyze historical air pollution death-rate trends.
- Apply Recurrent Neural Networks for time-series forecasting.
- Compare Simple RNN and LSTM architectures.
- Explore feature engineering to improve forecasting performance.

## 📊 Dataset

- **Source:** Kaggle – Air Pollution Dataset
- **Records:** 6,468
- **Entities:** 231
- **Time Period:** 1990–2017
- **Target:** Age-standardized air pollution death rate.

## 🧠 Deep Learning Models

### 1. Simple RNN
Uses historical time-series patterns to forecast future death rates.

### 2. LSTM V1
Uses Long Short-Term Memory networks to learn temporal dependencies.

### 3. LSTM V2
Uses LSTM with additional engineered features:
- Yearly Change
- Percentage Change
- Rolling Mean (3 years)
- Rolling Standard Deviation (3 years)

## ⚙️ Methodology

1. Data loading and preprocessing
2. Exploratory Data Analysis
3. Time-series sequence creation
4. Feature engineering
5. Feature scaling
6. Model training
7. Model evaluation
8. Future forecasting

Each prediction uses the latest 10 historical years.

## 📈 Model Evaluation

Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

A Persistence Baseline was also used for comparison.

## 🚀 How to Use

1. Upload the original air pollution dataset CSV.
2. Enter a country or entity name.
3. Click **Predict Death Rate**.
4. Compare predictions from Simple RNN, LSTM V1, and LSTM V2.

## ⚠️ Disclaimer

Predictions are research-based model estimates and should not be considered official health statistics or medical advice.

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Gradio
- Hugging Face Spaces

## 👩‍💻 Project Information

**Project:** Air Pollution Death Rate Forecasting

**Category:** Deep Learning / Time-Series Forecasting

**Models:** Simple RNN, LSTM V1, LSTM V2
