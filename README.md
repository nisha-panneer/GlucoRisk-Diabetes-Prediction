# GlucoRisk-Diabetes-Prediction

A professional machine learning project focused on predicting diabetes outcomes from clinical and demographic features in the Pima Indians Diabetes dataset. This repository demonstrates a complete applied ML workflow, including data preparation, exploratory data analysis, feature engineering considerations, model training, evaluation, and reproducibility practices.

## Project Overview

This project uses patient-level medical attributes such as glucose concentration, blood pressure, BMI, insulin, age, and diabetes pedigree function to build classification models that predict whether a patient shows signs of diabetes.

The repository is designed to be suitable for:
- portfolio presentation
- academic submission
- interview discussion
- reproducible machine learning experimentation

## Dataset

The dataset contains the following features:

| Feature | Description |
|---|---|
| Pregnancies | Number of times pregnant |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure |
| SkinThickness | Triceps skin fold thickness |
| Insulin | 2-Hour serum insulin |
| BMI | Body mass index |
| DiabetesPedigreeFunction | Diabetes pedigree function |
| Age | Age in years |
| Outcome | Target variable: 1 = diabetes, 0 = non-diabetes |

## Objectives

- Build a reliable binary classification model for diabetes prediction
- Identify the most influential medical features
- Evaluate model performance using appropriate classification metrics
- Maintain a clean, reproducible, and professional project structure

## Project Structure

```text
GlucoRisk-Diabetes-Prediction/
│
├── data/
│   ├── raw/
│   │   └── diabetes.csv
│   └── processed/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_model_training.ipynb
│   └── 05_model_evaluation.ipynb
│
├── src/
│   ├── data_preprocessing.py
│   ├── train.py
│   ├── evaluate.py
│   └── utils.py
│
├── models/
│
├── reports/
│   └── figures/
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
