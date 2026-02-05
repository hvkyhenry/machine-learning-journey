# Week 3: Decision Trees, Random Forests & Ensemble Methods

## Overview
This week transitions from linear models to tree-based methods, exploring decision trees for regression, random forests as ensemble models, and various ensemble learning techniques including bagging, boosting, and stacking.

## Topics Covered

1. **Decision Trees**
   - Conceptual structure: root nodes, decision nodes, terminal (leaf) nodes
   - Recursive binary splitting for data partitioning
   - Split point selection using MSE minimisation
   - Hyperparameter tuning (max_depth, min_samples_leaf)
   - Visualising decision trees with sklearn

2. **Random Forests**
   - Ensemble learning fundamentals
   - Bootstrapping and aggregation (bagging)
   - How random forests reduce overfitting
   - Feature importance assessment
   - Hyperparameter optimisation (n_estimators, max_depth)

3. **Ensemble Methods**
   - Bagging (Bootstrap Aggregating)
   - Boosting (AdaBoost, Gradient Boosting, XGBoost)
   - Stacking (Stacked Generalisation)
   - Voting ensembles
   - Homogeneous vs heterogeneous ensembles

4. **Real-World Application**
   - Agricultural data processing pipeline
   - SQL database integration
   - Data validation and testing with pytest

## Directory Structure

```
week-03-decision-trees-random-forests/
├── decision trees/
│   ├── Decision_trees_with_sklearn_example.ipynb
│   ├── Decision_tree_exercise.ipynb
│   ├── data_ingestion.py
│   ├── field_data_processor.py
│   └── validate_data.py
├── random_forests/
│   ├── Introduction_to_random_forests_examples.ipynb
│   ├── The_random_forest_exercise.ipynb
│   └── Solving_a_regression_problem_examples.ipynb
├── ensemble methods/
│   ├── Understanding_the_basics_for_ensemble_methods_examples.ipynb
│   ├── Homogeneous_ensemble_methods_examples.ipynb
│   ├── Heterogeneous_ensemble_methods_examples.ipynb
│   └── Ensemble_methods_exercise.ipynb
├── Decision_tree_student_version.ipynb
├── the_random_forest_student_version.ipynb
└── Linear_regression_MCQ_student_version.ipynb
```

## Key Learnings

- Understanding when to use tree-based models vs linear models
- Implementing DecisionTreeRegressor and RandomForestRegressor in sklearn
- Visualising decision boundaries and tree structures
- Reducing overfitting through ensemble methods
- Assessing feature importance to understand predictor variable influence
- Tuning hyperparameters for optimal model performance
- Comparing model performance using MSE and RMSE metrics

## Key Libraries Used

- `scikit-learn` - DecisionTreeRegressor, RandomForestRegressor, ensemble methods
- `pandas` - Data manipulation and preprocessing
- `numpy` - Numerical computations
- `matplotlib` - Tree visualisation, performance plots
- `SQLAlchemy` - Database connectivity for real-world data pipelines

## Advantages of Tree-Based Methods

| Decision Trees | Random Forests |
|----------------|----------------|
| Easy to interpret and visualise | Less prone to overfitting |
| Handles both numerical and categorical data | High prediction accuracy |
| No need for feature scaling | Built-in feature importance |
| Resilient to outliers | Generalises well to new data |

---

Date: January 2026
