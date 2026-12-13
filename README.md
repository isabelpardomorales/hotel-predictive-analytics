# 🏨 Hotel Predictive Analytics

## Project Overview

Predictive analytics project focused on improving hotel revenue
management, identifying upselling opportunities and enhancing
guest experience through Machine Learning.

The project addresses three business challenges using historical
booking data from a hotel chain.

## Tools & Technologies

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Dataset Overview

| Metric | Value |
|---|---:|
| Original records | 3,525 |
| Original variables | 28 |
| Valid bookings after cleaning | 3,356 |
| Completed stays | 2,226 |

## Methodology

- Exploratory Data Analysis (EDA)
- Data cleaning and duplicate detection
- Missing value analysis
- Outlier detection and treatment
- Feature selection and preprocessing
- Correlation analysis
- Class imbalance treatment
- Machine Learning model comparison
- Model evaluation and business interpretation

## 1. Revenue Management — Cancellation Prediction

### Business Objective

Identify bookings with a higher probability of cancellation
to support revenue forecasting and occupancy management.

### Selected Model

Balanced Logistic Regression.

### Results

- Recall: 73.45%

The model identified 73.45% of actual cancellations
in the test dataset.

### Business Application

- Improve occupancy forecasting.
- Support booking confirmation strategies.
- Identify potential revenue risks.

## 2. Upselling — Additional Spending Prediction

### Business Objective

Estimate additional guest spending to identify potential
commercial opportunities and support personalised offers.

### Selected Model

XGBoost Regressor.

### Results

- Mean Absolute Error (MAE): €73.77

The average absolute difference between predicted
and actual additional spending was €73.77.

### Business Application

- Personalise additional service recommendations.
- Support customer segmentation.
- Improve ancillary revenue planning.

## 3. Guest Experience — Dissatisfaction Prediction

### Business Objective

Identify guests at risk of dissatisfaction to enable
proactive customer service interventions.

Dissatisfaction is defined as a satisfaction score below 7.

### Selected Model

Balanced Logistic Regression.

### Results

| Metric | Result |
|---|---:|
| Recall | 76.27% |
| Precision | 48.91% |
| Dissatisfied guests detected | 45 out of 59 |
| False positives | 47 |

### Business Application

- Prioritise guest follow-up before check-out.
- Identify potential service issues.
- Support proactive customer experience management.

Given the number of false positives, the model is intended
to support human decisions rather than trigger automatic
compensation.

## Key Results

| Business Challenge | Selected Model | Performance |
|---|---|---|
| Cancellation Prediction | Balanced Logistic Regression | 73.45% Recall |
| Additional Spending | XGBoost | €73.77 MAE |
| Guest Dissatisfaction | Balanced Logistic Regression | 76.27% Recall |

## Skills Demonstrated

Exploratory Data Analysis · Data Cleaning · Machine Learning ·
Predictive Analytics · Classification · Regression ·
Model Evaluation · Business Intelligence · Data Storytelling

## Project Files

[View the complete Python Notebook](hotel_predictive_analytics.ipynb)

---

Academic project developed as part of my Data Analytics Bootcamp.

**Isabel Pardo Morales**
