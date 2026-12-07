# Explainable Machine Learning for Early Hospital Readmission Prediction in Diabetic Patients

## Project Definition

This project develops an explainable machine learning framework to predict early hospital readmission among diabetic patients using historical hospital encounter records.

The objective is to identify patients at risk of being readmitted within 30 days after discharge and investigate the clinical and administrative factors associated with readmission outcomes.

## Dataset Description

**Dataset:** Diabetes 130-US Hospitals Dataset

**Source:** UCI Machine Learning Repository / Kaggle

**Original Research:** Strack et al. (2014)

| Dataset Information | Details |
|---|---|
| Total encounters | 101,766 |
| Original features | 50 |
| Hospitals | 130 US hospitals |
| Data period | 1999–2008 |
| Target variable | `readmitted` |

The dataset contains historical inpatient encounters involving diabetic patients, including demographic information, diagnoses, medications, laboratory measurements and hospital utilization.

## Project Objectives

- Analyze historical hospital encounter data.
- Identify patterns associated with early readmission.
- Develop machine learning classification models.
- Compare models using appropriate evaluation metrics.
- Investigate influential predictive features.
- Apply explainable AI techniques to interpret model predictions.

## Methodology Overview

1. Exploratory Data Analysis (EDA)
2. Data Cleaning and Missing Value Analysis
3. Data Preprocessing and Encoding
4. Feature Engineering
5. Feature Selection
6. Model Development
7. Hyperparameter Optimization
8. Model Evaluation and Comparison
9. Explainable AI using SHAP

## Machine Learning Models

Models to be investigated:

- Logistic Regression (Baseline)
- Decision Tree
- Random Forest
- XGBoost
- LightGBM

## Feature Selection Techniques

- Mutual Information
- Recursive Feature Elimination (RFE)
- Random Forest Feature Importance

A comparison will be conducted between models trained using all original features and selected feature subsets.

## Model Evaluation

The project will investigate:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Precision-Recall AUC (PR-AUC)
- ROC-AUC
- Model Calibration

Special attention will be given to identifying patients at risk of early readmission.

## Explainable AI

SHAP (SHapley Additive exPlanations) will be used to investigate global feature importance and individual model predictions.

## Repository Structure

```text
Diabetes-Readmission-Prediction/
│
├── diabetic_data.csv
├── README.md
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Preprocessing.ipynb
│   ├── 03_Feature_Selection.ipynb
│   ├── 04_Model_Training.ipynb
│  
