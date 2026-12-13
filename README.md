# Multi-Model Ensemble for Noisy Data Classification

## Project Overview
This project implements and compares multiple machine learning classification algorithms using the Titanic passenger survival dataset.

The main objective is to evaluate individual classification models and an ensemble learning technique on real-world data.

## Algorithms Implemented
- Decision Tree
- Gaussian Naive Bayes
- Support Vector Machine (SVM)
- Bagging Ensemble

## Data Preprocessing
- Missing value imputation
- IQR-based outlier capping
- One-hot encoding of categorical features
- Standardization of numerical features
- Feature selection using Mutual Information

## Model Evaluation
The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Stratified 5-fold cross-validation
- Confusion matrices

## Results

| Model | Test F1-score |
|---|---:|
| Decision Tree | 0.767 |
| Naive Bayes | 0.742 |
| SVM | 0.719 |
| Bagging Ensemble | 0.705 |

The Decision Tree achieved the highest test F1-score in this experiment.

## Project Files
- `Multi_Model_Ensemble_Noisy_Data.ipynb` – Complete implementation and evaluation.
- `Multi_Model_Ensemble_Report.docx` – Project report.
- `titanic.csv` – Dataset, if included.

## Tools and Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, and Jupyter Notebook.
