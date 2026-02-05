# Regression Module Final Exam: Agricultural Yield Prediction

## Overview
This comprehensive assessment evaluates mastery of regression concepts through a real-world agricultural yield prediction challenge. The exam tests understanding of variable selection, multiple linear regression, model interpretation, regularisation techniques, and professional data engineering practices.

## Exam Structure

### Challenge 1: Understanding Variables and Variable Selection
- Identifying independent vs dependent variables
- Dummy variable encoding for categorical data
- Handling boolean data types for OLS regression
- Statistical significance testing

### Challenge 2: Generating Multiple Linear Regression Models
- Building OLS regression models with statsmodels
- Interpreting F-statistics and p-values
- Understanding model coefficients
- Detecting heteroscedasticity and addressing it

### Challenge 3: Using Regularisation to Optimise Agricultural Yield
- Implementing Ridge regression (L2)
- Implementing LASSO regression (L1)
- Addressing multicollinearity issues
- Hyperparameter tuning for regularisation

## Skills Demonstrated

| Skill Category | Competencies |
|----------------|-------------|
| **Data Engineering** | SQL database ingestion, data pipelines, ETL processes |
| **Data Processing** | Column renaming, value corrections, data merging |
| **Statistical Analysis** | Correlation analysis, p-value interpretation, F-statistics |
| **Model Building** | OLS regression, Ridge, LASSO with sklearn and statsmodels |
| **Model Evaluation** | MSE, R-squared, residual analysis, heteroscedasticity |
| **Software Engineering** | Modular code, logging, pytest testing, configuration management |

## Project Components

```
Linear_regression_final_exam/
├── Linear_regression_MCQ_student_version.ipynb  # Main exam notebook
├── data_ingestion.py                             # Database utilities
├── field_data_processor.py                       # Data processing class
├── validate_data.py                              # Pytest test suite
└── Maji_Ndogo_farm_survey_small.db              # SQLite database
```

## Code Architecture

### data_ingestion.py
Professional-grade data ingestion module featuring:
- SQLAlchemy database engine creation
- Parameterised SQL query execution
- Web CSV data loading
- Comprehensive error handling and logging

### field_data_processor.py
Object-oriented data processing pipeline:
- Configurable via dictionary parameters
- SQL data ingestion with engine management
- Column renaming and value corrections
- Weather station data integration
- Full logging support with multiple verbosity levels

### validate_data.py
Test-driven development with pytest for data validation and quality assurance.

## Key Concepts Tested

1. **Variable Selection**
   - Correlation-based feature selection
   - Variance threshold methods
   - Handling multicollinearity

2. **Model Interpretation**
   - Coefficient interpretation in context
   - Statistical significance (p-values < 0.05)
   - F-statistic for model validity

3. **Regularisation**
   - When to use Ridge vs LASSO
   - Effect of alpha parameter
   - Bias-variance tradeoff

4. **Diagnostics**
   - Residual analysis
   - Heteroscedasticity detection
   - Weighted least squares solutions

## Technologies Used

- **Python 3.x** - Core programming language
- **pandas** - Data manipulation
- **statsmodels** - Statistical modelling and OLS
- **scikit-learn** - Ridge, LASSO, preprocessing
- **SQLAlchemy** - Database ORM
- **pytest** - Unit testing
- **logging** - Production-grade logging

---

*This exam represents the culmination of the Regression Module, demonstrating proficiency in both theoretical understanding and practical implementation of regression techniques.*

Date: January 2026
