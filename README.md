# 😊 Customer Satisfaction Prediction Framework

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange.svg)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-Boosting-green.svg)](https://xgboost.ai/)
[![LightGBM](https://img.shields.io/badge/LightGBM-Gradient%20Boosting-lightgreen.svg)](https://lightgbm.readthedocs.io/)
[![CatBoost](https://img.shields.io/badge/CatBoost-Machine%20Learning-yellow.svg)](https://catboost.ai/)
[![SHAP](https://img.shields.io/badge/Explainable%20AI-SHAP-red.svg)](https://shap.readthedocs.io/)

An end-to-end machine learning framework for predicting customer satisfaction scores using advanced regression models, automated preprocessing, hyperparameter optimization, explainable AI (XAI), and statistical validation. The framework evaluates multiple state-of-the-art machine learning algorithms and identifies the most accurate model for customer satisfaction prediction.

---

## 🎯 Project Objectives

* Predict customer satisfaction scores from customer feedback data.
* Compare multiple machine learning regression algorithms.
* Optimize model performance through hyperparameter tuning.
* Provide interpretable predictions using Explainable AI (SHAP).
* Validate model performance using statistical significance testing.
* Support data-driven customer experience improvement strategies.

---

## ✨ Key Features

### 🤖 Multiple Machine Learning Models

* Random Forest Regressor
* Gradient Boosting Regressor
* XGBoost Regressor
* LightGBM Regressor
* CatBoost Regressor

### 🔄 Automated Data Preprocessing

* Numerical feature scaling using MinMaxScaler
* Categorical feature encoding using One-Hot Encoding
* Unified preprocessing pipeline using ColumnTransformer

### 📊 Cross-Validation Evaluation

* 5-Fold Cross Validation
* RMSE Evaluation
* MAE Evaluation
* R² Score Analysis

### ⚙️ Hyperparameter Optimization

* Automated Grid Search
* Best model selection
* Performance-driven parameter tuning

### 🔍 Explainable AI (XAI)

* SHAP explainability analysis
* Feature importance visualization
* Model interpretation support

### 📈 Advanced Model Validation

* Statistical significance testing (Paired t-test)
* Residual analysis
* Performance comparison across models

---

## 🏗️ Framework Architecture

```text
Customer Feedback Dataset
            │
            ▼
      Data Loading
            │
            ▼
      Preprocessing
            │
 ┌──────────┴──────────┐
 │                     │
 ▼                     ▼
Numerical Data    Categorical Data
 │                     │
 ▼                     ▼
MinMaxScaler     OneHotEncoder
 │                     │
 └──────────┬──────────┘
            ▼
   Feature Transformation
            │
            ▼
      Train/Test Split
            │
            ▼
   Model Training & Evaluation
            │
 ┌──────┬──────┬──────┬──────┬──────┐
 ▼      ▼      ▼      ▼      ▼
RF     GB     XGB   LGBM   CAT
 │      │      │      │      │
 └──────┴──────┴──────┴──────┘
            ▼
    Cross Validation
            ▼
 Hyperparameter Tuning
            ▼
     Best Model
            ▼
 Explainability (SHAP)
            ▼
 Statistical Validation
            ▼
   Performance Report
```

---

## 📂 Dataset

The framework uses customer feedback and satisfaction data.

### Target Variable

* **SatisfactionScore**

### Input Features

The pipeline automatically handles:

* Numerical attributes
* Categorical attributes
* Mixed-type customer feedback data

---

## 🧠 Machine Learning Models

### Random Forest (RF)

Ensemble-based regression model that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

### Gradient Boosting (GB)

Sequential ensemble learning technique that minimizes prediction errors through iterative boosting.

### XGBoost (XGB)

Optimized gradient boosting framework known for high performance, scalability, and predictive power.

### LightGBM (LGBM)

Fast gradient boosting framework designed for large-scale machine learning tasks.

### CatBoost (CAT)

Advanced boosting algorithm with native handling of categorical features and reduced preprocessing requirements.

---

## 📊 Evaluation Metrics

The framework evaluates models using:

| Metric   | Description                  |
| -------- | ---------------------------- |
| RMSE     | Root Mean Squared Error      |
| MAE      | Mean Absolute Error          |
| R² Score | Coefficient of Determination |

Lower RMSE and MAE indicate better predictive performance, while higher R² values indicate stronger explanatory power.

---

## ⚙️ Hyperparameter Tuning

The best-performing model is automatically selected and optimized using GridSearchCV.

Parameters tuned include:

* Number of estimators
* Learning rate
* Tree depth
* Iterations (CatBoost)

This process ensures optimal model configuration and improved prediction accuracy.

---

## 🔬 Statistical Validation

The framework performs paired t-tests to determine whether performance differences between models are statistically significant.

Benefits include:

* Scientific model comparison
* Research-grade validation
* Reliable performance assessment

---

## 🔍 Explainable AI (SHAP)

SHAP (SHapley Additive exPlanations) is used to explain model predictions and identify the most influential features affecting customer satisfaction.

Generated outputs include:

* SHAP Summary Plot
* Global Feature Importance
* Local Prediction Explanations

---

## 📈 Feature Importance Analysis

For tree-based models, feature importance scores are calculated and visualized to identify the factors that most strongly influence customer satisfaction.

Benefits:

* Improved business insights
* Better customer experience strategies
* Enhanced decision-making

---

## 📉 Residual Analysis

Residual plots are generated to evaluate:

* Prediction errors
* Model bias
* Model consistency

This helps validate the reliability of the final predictive model.

---

## 🛠️ Technology Stack

* Python
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* LightGBM
* CatBoost
* SHAP
* Matplotlib
* SciPy

---

## 🚀 Future Enhancements

Potential improvements include:

* Deep Learning Models (ANN, Transformer Networks)
* Automated Feature Selection
* Real-Time Customer Satisfaction Prediction
* Dashboard Integration
* Cloud Deployment
* Explainable AI Dashboards
* AutoML Integration

---

## 🎓 Research Contribution

This framework provides a comprehensive and research-oriented approach for customer satisfaction prediction by combining:

✔ Advanced Machine Learning Models

✔ Automated Hyperparameter Optimization

✔ Explainable Artificial Intelligence

✔ Statistical Validation

✔ Comprehensive Performance Evaluation

The framework can support organizations in understanding customer behavior, improving service quality, and enhancing customer experience through data-driven decision-making.

---

## 📜 License

This project is licensed under the MIT License.
