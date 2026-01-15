# Week 2: Multiple Linear Regression, Variable Selection & Regularisation

## Overview
This week builds upon simple linear regression by introducing multiple linear regression with multiple predictors, exploring techniques for variable selection, and implementing regularisation methods to improve model performance and prevent overfitting.

## Topics Covered

1. **Multiple Linear Regression**
   - Extending regression to multiple predictors
   - Statistical diagnostics using Statsmodels
   - Checking for linearity and multicollinearity
   - Interpreting OLS regression summaries
   - Backward elimination for feature selection

2. **Variables and Variable Selection**
   - Understanding variable types (numerical, categorical)
   - Dummy variable encoding with `pd.get_dummies()`
   - Correlation analysis and heatmaps
   - Variable selection by correlation and significance (p-values)
   - Variance threshold methods for dimensionality reduction

3. **Model Persistence**
   - Saving trained models using pickle/joblib
   - Restoring and reusing saved models

4. **Regularisation Techniques**
   - Data scaling and standardisation (Z-score)
   - Ridge regression (L2 regularisation)
   - LASSO regression (L1 regularisation)
   - Understanding the bias-variance tradeoff
   - Hyperparameter tuning (alpha selection)

## Notebooks

### Examples
- `Multiple_Linear_Regression_Advanced_Regression_Analysis_1.ipynb` - Statistical diagnostics, linearity checks, multicollinearity
- `Multiple_Linear_Regression_Advanced_Regression_Analysis_2.ipynb` - Advanced regression techniques
- `Multiple_linear_regression_Fitting_a_model_in_Sklearn_Example.ipynb` - Practical sklearn implementation
- `Variables_and_variable_selection_examples.ipynb` - Dummy encoding, correlation analysis, variance thresholds
- `Saving_and_restoring_models_in_Python_examples.ipynb` - Model persistence techniques
- `Regularisation_Data_scaling_examples.ipynb` - StandardScaler and data preprocessing
- `Regularisation_ridge_examples.ipynb` - Ridge regression implementation
- `Regularisation_LASSO_examples.ipynb` - LASSO regression implementation

### Exercises
- `Multiple_linear_regression_Exercise.ipynb` - Practice with multiple predictors
- `Variables_and_variable_selection_exercise.ipynb` - Variable selection techniques
- `Saving_and_restoring_models_in_Python_exercise.ipynb` - Model saving practice
- `Regularisation_exercise.ipynb` - Regularisation implementation

## Key Learnings

- Building regression models with multiple independent variables
- Using `statsmodels.OLS` for comprehensive regression diagnostics
- Detecting and handling multicollinearity using VIF and correlation analysis
- Implementing backward elimination for systematic feature selection
- Encoding categorical variables for machine learning models
- Applying variance thresholds to reduce dimensionality
- Understanding when and why to use regularisation
- Implementing Ridge and LASSO regression in scikit-learn
- Balancing model complexity with predictive accuracy

## Key Libraries Used

- `scikit-learn` - LinearRegression, Ridge, Lasso, StandardScaler, VarianceThreshold
- `statsmodels` - OLS regression, statistical tests, correlation plots
- `pandas` - Data manipulation, get_dummies for encoding
- `seaborn` - Pairplots, correlation heatmaps
- `scipy` - Pearson correlation, statistical functions

---

Date: January 2026
