# Lucknow-Rainfall-Analysis
# 🌧️ Lucknow Rainfall Prediction & Analysis

A Machine Learning project focused on analyzing historical rainfall patterns in Lucknow, Uttar Pradesh, and predicting rainy days using Python and Scikit-learn.

## 📌 Project Overview

This project explores historical weather data to identify rainfall trends, understand seasonal patterns, and build a predictive model to classify whether a day is likely to receive rainfall.

The project combines Exploratory Data Analysis (EDA), time-series feature engineering, and machine learning to develop a rainfall classification model.

## 🎯 Objectives

- Analyze historical rainfall and temperature patterns in Lucknow.
- Identify wettest and driest years and rainfall distribution.
- Explore relationships between temperature and precipitation.
- Engineer time-based features to capture recent rainfall patterns.
- Train and evaluate machine learning models for rainy-day prediction.

## 📊 Dataset

The dataset contains **11,894 daily weather records**, covering:

- **Start Date:** January 1, 1990
- **End Date:** July 25, 2022

### Features

| Feature | Description |
|---|---|
| `tavg` | Average temperature |
| `tmin` | Minimum temperature |
| `tmax` | Maximum temperature |
| `prcp` | Daily precipitation |

## 🔍 Exploratory Data Analysis

The following analyses were performed:

- Rainfall distribution and statistical analysis.
- Identification of rainy and non-rainy days.
- Yearly rainfall trends.
- Wettest and driest year comparisons.
- Temperature and precipitation analysis.
- Missing-value and duplicate checks.

### Key Findings

- Total observations: 11,894 daily records.
- Zero-rainfall days: 10,049.
- Rainy days: 1,845.
- Average daily precipitation: 2.19 mm.
- Maximum recorded daily precipitation: 470.9 mm.
- Wettest year: 2008, with 1,776.5 mm of rainfall.
- Driest full year: 1995, with 375.6 mm of rainfall.

## ⚙️ Feature Engineering

To capture temporal rainfall patterns, the following features were engineered:

- **7-Day Lag:** Previous rainfall observation.
- **7-Day Rolling Mean:** Average rainfall over the previous seven days.
- **7-Day Rainy-Day Count:** Number of rainy days in the previous seven days.

Chronological splitting was used to preserve the time-series order and avoid randomly mixing past and future observations.

## 🤖 Machine Learning Model

**Algorithm:** Random Forest Classifier

The model predicts whether a day will be rainy or non-rainy based on historical weather patterns and engineered temporal features.

### Model Performance

| Metric | Result |
|---|---:|
| Accuracy | 83.6% |
| Rainy-day Precision | 50% |
| Rainy-day Recall | 68% |
| Rainy-day F1-Score | 0.58 |

### Evaluation

The model was evaluated using a chronological train-test split.

A Dummy Classifier was also used as a baseline. Although the baseline achieved approximately 84% accuracy, it failed to identify rainy days.

This highlights why accuracy alone is not sufficient for imbalanced classification problems. Precision, recall, and F1-score provide a more meaningful evaluation of rainy-day prediction performance.

## 🛠️ Technology Stack

- **Programming:** Python
- **Data Processing:** Pandas, NumPy
- **Data Visualization:** Matplotlib
- **Machine Learning:** Scikit-learn
- **Environment:** Jupyter Notebook

## 📁 Project Structure

```text
Lucknow-Rainfall-Prediction/
│
├── data/
│   └── rainfall_data.csv
│
├── notebooks/
│   └── rainfall_prediction.ipynb
│
├── models/
│   └── random_forest_model.pkl
│
├── requirements.txt
└── README.md
```

*Adjust the structure to match the actual files in your repository.*

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Lucknow-Rainfall-Prediction
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Notebook

```bash
jupyter notebook
```

Open the rainfall prediction notebook and execute the cells to explore the analysis, feature engineering, and model evaluation.

## 🔮 Future Enhancements

- Develop an interactive web interface for rainfall prediction.
- Integrate live weather information through a weather API.
- Deploy the application using Google Cloud Platform (GCP).
- Experiment with additional time-series forecasting and classification models.
- Improve rainy-day prediction performance through feature engineering and model tuning.

## 👩‍💻 Author

**Arzoo Fatima**

B.Tech – Computer Science Engineering (AI & Data Science)

