Stress Prediction using Machine Learning & SHAP

This project predicts daily stress levels using a Random Forest classifier. The aim is to identify high-stress days while keeping the model easy to understand.

Along with model performance, this project focuses on explaining the predictions. SHAP is used to show which features influence stress levels, both overall and for individual predictions.

Project Overview

Predicts daily stress levels using machine learning

Higher priority given to recall to avoid missing stress cases

Class imbalance handled using class weights

SHAP used to explain model decisions

Key Features

Feature engineering using rolling window statistics

Model evaluation using precision, recall, F1-score, and ROC-AUC

Global and individual SHAP explanations

Simple and interpretable approach

Dataset

https://www.kaggle.com/datasets/swadeshi/stress-detection-dataset

Tech Stack

Python

Scikit-learn

SHAP

Pandas

NumPy

Matplotlib
