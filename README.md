# Risk-aware-and-Explainable-Readmission-Prediction-Framework-for-Diabetic-Patients
Project Overview

This project develops an explainable machine learning framework to predict hospital readmission risk among diabetic patients. The framework combines advanced machine learning models, feature engineering, class imbalance handling, SHAP-based explainability, and deployment to support healthcare decision-making.

Objectives
Predict diabetic patient readmission risk.
Improve prediction performance using ensemble learning techniques.
Provide explainable predictions using SHAP.
Categorize patients into risk groups.
Deploy the model for real-time prediction.
Dataset

The project uses the Diabetes 130-US Hospitals dataset containing over 100,000 patient encounters collected from multiple hospitals in the United States.

Features Include:
Demographic Information
Diagnosis Codes
Medication Records
Laboratory Results
Hospital Utilization Features
Admission and Discharge Information
Methodology
Data Preprocessing
Missing value handling
Categorical encoding
Feature engineering
Class imbalance handling
Data normalization
Feature Engineering
Procedures per Day
Medications per Diagnosis
Total Visits
Elderly Flag
High Inpatient Flag
High Emergency Flag
Machine Learning Models
CatBoost
LightGBM
XGBoost
Voting Ensemble
Hyperparameter Optimization
Optuna-based tuning
Threshold calibration
Cross-validation
Explainable AI

SHAP (SHapley Additive Explanations) was used to provide:

Global Feature Importance
Local Patient-Level Explanations
SHAP Summary Plot
SHAP Waterfall Plot
SHAP Dependency Plot
Results
Binary Classification
Accuracy: ~86%
Strong ROC-AUC Performance
Multiclass Classification
Accuracy: ~61%
Improved risk stratification performance
Key Findings
LightGBM achieved strong ROC-AUC performance.
CatBoost provided stable classification performance.
SHAP improved model transparency and interpretability.
Deployment

The model was deployed using:

Gradio
Hugging Face Spaces

The deployment enables:

Real-time prediction
Risk categorization
Explainable prediction outputs
Future Work
Real-world hospital validation
Integration with Electronic Health Records (EHR)
Continuous risk monitoring
Advanced deep learning models
Cloud-based clinical decision support systems
Technologies Used
Python
Scikit-Learn
CatBoost
LightGBM
XGBoost
SHAP
Optuna
Gradio
Hugging Face

Author
Abirami S
Msc Data Science
Sastra Deemed University
