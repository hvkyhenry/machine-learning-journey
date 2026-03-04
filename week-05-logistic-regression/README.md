# Week 5: Logistic Regression & Binary Classification

## Overview
This week marks the transition from regression to **classification** — one of the most important paradigms in machine learning. The focus is on logistic regression as a binary classifier, understanding classification metrics beyond accuracy, and building models for real-world problems including medical diagnosis and conservation biology.

## Topics Covered

1. **Binary Classification with Logistic Regression**
   - From linear to logistic: modelling probability instead of a continuous value
   - The sigmoid function and decision boundary
   - Implementing `LogisticRegression` in scikit-learn
   - Feature scaling with `StandardScaler` before training

2. **Exploratory Data Analysis for Classification**
   - Distribution plots for feature inspection
   - Correlation heatmaps to detect multicollinearity
   - Analysing class balance and imbalance
   - Understanding when accuracy is a misleading metric

3. **Classification Metrics**
   - Confusion matrix: True Positives, True Negatives, False Positives, False Negatives
   - Accuracy, Precision, Recall (Sensitivity), F1 Score
   - Classification report interpretation
   - AUC-ROC as a robust performance indicator for imbalanced classes

4. **Model Improvement Techniques**
   - Recursive Feature Elimination (RFE) for feature selection
   - Hyperparameter tuning: the `C` regularisation parameter
   - `GridSearchCV` with cross-validation for optimal parameter search
   - Stratified train-test splitting for class imbalance

## Notebooks

| Notebook | Description |
|----------|-------------|
| `Introduction_to_binary_classification_using_logistic_regression_exercise.ipynb` | Full logistic regression workflow on Breast Cancer dataset — EDA, training, evaluation, and improvement |
| `Binary_classification_metrics_exercise.ipynb` | Deep dive into confusion matrix and classification metrics using a habitat suitability dataset |
| `Logistic_regression_code_challenge_student_version.ipynb` | End-to-end classification challenge |

## Real-World Datasets Applied

- **Breast Cancer Wisconsin (Diagnostic)**: 569 samples, 30 features — classifying malignant vs benign tumours
  - Achieved **97–98% accuracy** using logistic regression with feature selection
- **Habitat Suitability**: Environmental and ecological features predicting whether a habitat is suitable for an endangered species

## Key Results

```
Breast Cancer Classification Report (with feature selection):
              precision    recall  f1-score
malignant         1.00      0.95      0.98
benign            0.97      1.00      0.99
accuracy                              0.98
```

## Key Learnings

- Logistic regression produces **probabilities**, not just class labels — ideal for risk scoring
- **Class imbalance** makes accuracy a misleading metric — always check precision, recall, and F1
- **RFE** reduced 30 features to the most impactful ones, maintaining high accuracy with fewer inputs
- **Regularisation strength (C)**: lower C = stronger regularisation, reducing overfitting
- Feature correlations inform which predictors to keep or discard before model training

## Libraries Used

- `scikit-learn` — LogisticRegression, StandardScaler, RFE, GridSearchCV, confusion_matrix, classification_report
- `pandas`, `numpy` — data manipulation
- `matplotlib`, `seaborn` — EDA visualisations

---

Date: February 2026
