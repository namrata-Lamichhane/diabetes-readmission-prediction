# Explainable Machine Learning for Early Hospital Readmission Prediction

## Project Definition

An end-to-end machine learning project that analyzes hospital encounter data to identify patients at risk of early readmission after discharge.

## Project Description

Hospital readmissions are an important healthcare challenge. Identifying patients who may require hospital care again shortly after discharge can help healthcare providers understand readmission patterns and explore opportunities for better follow-up care.

This project uses the **Diabetes 130-US Hospitals dataset** to investigate factors associated with early hospital readmission and develop machine learning models for prediction.

The main objective is to classify whether a patient will be readmitted within 30 days of discharge.

## Dataset

- **Dataset:** Diabetes 130-US Hospitals for Years 1999–2008
- **Records:** 101,766 hospital encounters
- **Features:** 50 attributes
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/296/diabetes-130-us-hospitals-for-years-1999-2008)
- **Kaggle source:** To be added after verifying the exact dataset page.

## Methodology

1. Data collection and understanding
2. Exploratory Data Analysis (EDA)
3. Data cleaning and preprocessing
4. Feature engineering and selection
5. Patient-level training and testing split
6. Machine learning model development
7. Model evaluation and comparison
8. Model explainability using SHAP

## Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

## Prediction Objective

The primary task is binary classification:

- **Early Readmission:** Patient readmitted within 30 days (`<30`)
- **No Early Readmission:** Patient readmitted after 30 days (`>30`) or not readmitted (`NO`)

The original three-class target will also be explored during analysis.

## Model Evaluation

Models will be evaluated using:

- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC
- Confusion Matrix

Special attention will be given to identifying early readmissions rather than relying only on overall accuracy.

## Tech Stack

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP
- GitHub

## Project Structure

```text
diabetes-readmission-prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_data_preprocessing.ipynb
│   ├── 04_model_training.ipynb
│   ├── 05_model_evaluation.ipynb
│   └── 06_model_explainability.ipynb
│
├── src/
├── models/
├── reports/
│   └── figures/
│
├── requirements.txt
├── .gitignore
└── README.md
```

## What Makes This Project Stand Out?

- Uses a real-world healthcare dataset.
- Focuses on early readmission rather than diabetes diagnosis.
- Compares multiple machine learning algorithms.
- Uses patient-level data splitting to reduce data leakage.
- Applies explainable AI techniques to understand model predictions.
- Evaluates performance using metrics suitable for an imbalanced dataset.

## Limitations

- The dataset represents historical hospital encounters from the United States (1999–2008).
- Findings may not generalize to current hospitals or healthcare systems in Nepal.
- The model is an academic research project, not a clinical decision-making tool.
- Predictive associations do not establish causation.

## Project Status

🚧 In Progress — Dataset exploration, preprocessing, model development and evaluation are planned.

## Author

BSc (Hons) Computer Science with Artificial Intelligence Student
