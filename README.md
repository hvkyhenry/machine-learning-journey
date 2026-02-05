# Machine Learning Journey

A comprehensive portfolio documenting my machine learning education through the ALX programme. This repository showcases hands-on projects, exercises, and real-world applications demonstrating proficiency in regression analysis, tree-based methods, and ensemble learning.

## Skills & Competencies

### Statistical Modelling
- Simple & Multiple Linear Regression
- Ridge & LASSO Regularisation
- Decision Trees & Random Forests
- Ensemble Methods (Bagging, Boosting, Stacking)

### Data Engineering
- SQL Database Integration (SQLAlchemy)
- ETL Pipeline Development
- Data Validation & Testing (pytest)
- Production-grade Logging

### Technical Proficiency
- Python (pandas, numpy, scikit-learn, statsmodels)
- Jupyter Notebooks
- Git Version Control
- Object-Oriented Programming

## Repository Structure

```
machine-learning-journey/
├── week-01-simple-linear-regression/     # Foundations
├── week-02-mlr-variableselection-regularisation/  # Advanced Regression
├── week-03-decision-trees-random-forests/  # Tree-Based Methods
├── Linear_regression_final_exam/          # Capstone Assessment
├── cheat-sheets/                          # Quick Reference Guides
└── README.md
```

## Learning Progress

### Module 1: Regression Analysis (Completed)

| Week | Topic | Key Skills |
|------|-------|-----------|
| **Week 1** | Simple Linear Regression | Least squares, train-test split, R², MSE, RMSE |
| **Week 2** | Multiple Linear Regression & Regularisation | Variable selection, dummy encoding, Ridge, LASSO, multicollinearity |
| **Week 3** | Decision Trees & Ensemble Methods | Tree visualisation, random forests, bagging, boosting, feature importance |
| **Final Exam** | Agricultural Yield Prediction | End-to-end ML pipeline, statistical interpretation, regularisation tuning |

## Featured Projects

### Agricultural Yield Prediction Pipeline
*Location: `Linear_regression_final_exam/`*

A complete machine learning solution for predicting crop yields:
- **Data Ingestion**: SQLite database integration with SQLAlchemy
- **Data Processing**: OOP-based pipeline with configurable parameters
- **Feature Engineering**: Dummy encoding, weather data integration
- **Model Building**: OLS, Ridge, and LASSO regression
- **Validation**: pytest test suite for data quality assurance

### Key Techniques Demonstrated
```python
# Example: Building a regularised regression model
from sklearn.linear_model import Ridge, Lasso
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X_train)

ridge_model = Ridge(alpha=1.0)
ridge_model.fit(X_scaled, y_train)
```

## Technical Skills Matrix

| Category | Technologies |
|----------|-------------|
| **Languages** | Python 3.x |
| **ML Libraries** | scikit-learn, statsmodels |
| **Data Processing** | pandas, numpy |
| **Visualisation** | matplotlib, seaborn |
| **Database** | SQLite, SQLAlchemy |
| **Testing** | pytest |
| **Version Control** | Git, GitHub |

## Model Performance Metrics Covered

- **R-squared (R²)**: Coefficient of determination
- **Mean Squared Error (MSE)**: Average squared residuals
- **Root Mean Squared Error (RMSE)**: Interpretable error metric
- **F-statistic**: Overall model significance
- **p-values**: Individual coefficient significance
- **VIF**: Variance Inflation Factor for multicollinearity

## What I Can Do

1. **Build Predictive Models**: From simple linear regression to complex ensemble methods
2. **Process Real-World Data**: SQL ingestion, cleaning, transformation, and validation
3. **Select Optimal Features**: Using correlation analysis, p-values, and variance thresholds
4. **Prevent Overfitting**: Through regularisation (Ridge/LASSO) and ensemble techniques
5. **Interpret Results**: Statistical significance, coefficient meaning, model diagnostics
6. **Write Production Code**: Modular, tested, and well-documented Python code

## Continuous Learning

This repository is actively updated as I progress through:
- [ ] Classification algorithms
- [ ] Clustering techniques
- [ ] Neural networks & deep learning
- [ ] Natural language processing
- [ ] Computer vision

## Connect With Me

I'm actively seeking opportunities in data science and machine learning. Feel free to explore my code and reach out!

---

**Last Updated**: February 2026

*This repository is part of the ALX Machine Learning Track, demonstrating practical implementation of machine learning algorithms and data engineering best practices.*
