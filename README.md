# Stress Prediction using Machine Learning & SHAP

This project predicts daily stress levels using a Random Forest classifier. The aim is to detect high-stress days while keeping the model understandable.

SHAP is used to explain which features influence the predictions, both at an overall level and for individual cases.

## Overview
- Predicts daily stress levels
- Focuses on recall to avoid missing stress cases
- Handles class imbalance using class weights
- Uses SHAP for model explainability

## Features
- Rolling window feature engineering
- Precision, recall, F1-score, and ROC-AUC evaluation
- Global and local SHAP explanations

## Dataset
https://www.kaggle.com/datasets/swadeshi/stress-detection-dataset

## Tech Stack
- Python
- Scikit-learn
- SHAP
- Pandas
- NumPy
- Matplotlib
