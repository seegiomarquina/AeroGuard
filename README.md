# AeroGuard AI
### Aircraft Failure Prediction & Predictive Maintenance Intelligence System

**Day 31 | Data Science & Machine Learning Project**

AeroGuard AI is an end-to-end predictive maintenance research platform designed to analyze aircraft engine sensor data, predict potential component failure risks, estimate Remaining Useful Life (RUL), and identify abnormal operating patterns.

The system combines machine learning, anomaly detection, predictive analytics and Data Structures & Algorithms to demonstrate an intelligent aircraft fleet monitoring workflow.

---

## 1. Project Overview

Aircraft engines generate continuous sensor readings during operation. Identifying unusual sensor behaviour and estimating component degradation can help maintenance teams prioritize engineering inspections.

AeroGuard AI demonstrates how machine learning can transform sensor observations into actionable maintenance intelligence.

### Core Capabilities

- Aircraft engine failure risk prediction.
- Remaining Useful Life (RUL) estimation.
- Sensor anomaly detection.
- Engine health scoring.
- Sensor degradation analysis.
- Fleet-wide risk ranking.
- Predictive maintenance recommendations.
- Executive-level fleet analytics.

## 2. Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Anomaly Detection | Isolation Forest |
| Visualization | Matplotlib |
| Model Persistence | Joblib |
| Explainable AI | SHAP |
| Environment | Google Colab |
| DSA | Python Deque, Sliding Window |

## 3. Machine Learning Architecture

### A. Failure Prediction

Two classification models are trained:

- Random Forest Classifier
- XGBoost Classifier

**Prediction target:** Whether an engine is within its final 20 simulated operating cycles.

The models generate failure-risk probabilities for individual observations.

### B. Remaining Useful Life Prediction

A Random Forest Regressor estimates the remaining simulated operating cycles before the end of an engine's generated lifecycle.

Evaluation metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### C. Anomaly Detection

Isolation Forest identifies unusual sensor patterns that differ from normal operating observations.

### D. Engine Health Intelligence

AeroGuard AI calculates a model-derived health indicator:

Health Score = 100 × (1 − Failure Probability)

The score is categorized into:

- Excellent
- Good
- Warning
- Poor
- Critical

This is an illustrative risk indicator, not a certified engineering health measurement.

## 4. Dataset Description

The project generates a synthetic aircraft engine sensor dataset.

**Dataset characteristics:**
- 150 simulated aircraft engines.
- Variable operating lifecycles.
- Multiple sensor measurements.
- Engine degradation patterns.
- Simulated failure-risk labels.
- Simulated abnormal sensor disturbances.

### Sensor Features

| Feature | Description |
|---|---|
| Vibration | Engine vibration measurement |
| Exhaust Temperature | Exhaust thermal measurement |
| Pressure | Engine pressure measurement |
| Oil Pressure | Lubrication system pressure |
| Fuel Flow | Fuel consumption measurement |
| RPM | Engine rotational speed |
| Bearing Temperature | Bearing thermal measurement |
| Humidity | Environmental humidity |
| Operating Load | Simulated engine load |

Additional engineered features include rolling averages, rolling standard deviations, sensor interactions and thermal indicators.

**Dataset disclaimer:** All generated observations are synthetic and intended for educational and research purposes.

## 5. Project Architecture

```text
AeroGuard_AI/
│
├── data/
│   ├── aircraft_sensor_data.csv
│   └── engine_features.csv
│
├── models/
│   ├── failure_prediction_model.pkl
│   ├── rul_prediction_model.pkl
│   ├── anomaly_detection_model.pkl
│   ├── sensor_scaler.pkl
│   └── feature_columns.pkl
│
├── reports/
│   ├── classification_metrics.csv
│   ├── rul_metrics.csv
│   ├── anomaly_detection_results.csv
│   ├── maintenance_priority_report.csv
│   ├── engine_degradation_analysis.csv
│   ├── advanced_maintenance_schedule.csv
│   ├── engine_health_ranking.csv
│   ├── executive_intelligence_summary.json
│   ├── complete_fleet_intelligence.csv
│   └── fleet_executive_report.json
│
├── figures/
│   ├──


Unleash the unlimit
