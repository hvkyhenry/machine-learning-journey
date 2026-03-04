# Week 7: Classification with Decision Trees, SVMs & KNN

## Overview
This week consolidates the classification module by applying tree-based models in a classification setting and introducing two powerful new algorithms — **Support Vector Machines (SVMs)** and **K-Nearest Neighbours (KNN)**. The week also covers systematic model tuning using `GridSearchCV` and concludes with an image classification challenge.

## Topics Covered

1. **Tree-Based Classification**
   - `DecisionTreeClassifier`: how trees partition classes using Gini impurity / entropy
   - `RandomForestClassifier`: ensemble of trees voting on the final class
   - Multi-class classification (Iris dataset: 3 species)
   - Confusion matrix for multi-class problems
   - Feature scaling before tree-based classifiers

2. **Support Vector Machines (SVMs)**
   - Core concept: maximum separating hyperplane and support vectors
   - Linear kernel: fits a straight decision boundary
   - RBF (Radial Basis Function) kernel: the **kernel trick** for non-linear boundaries
   - Visualising decision boundaries in 2D
   - Hyperparameters: `C` (regularisation), `gamma` (RBF spread)
   - When linear SVM fails: recognising non-linearly separable data

3. **Model Tuning with GridSearchCV**
   - Exhaustive search over parameter combinations
   - Cross-validation built into the search process
   - Finding optimal `kernel`, `C`, and `gamma` combinations
   - Trade-off: tuning time vs performance gain

4. **K-Nearest Neighbours (KNN)**
   - Instance-based learning: no explicit training phase
   - Effect of `k` on model bias-variance trade-off
   - Distance metrics: Euclidean, Manhattan, Chebyshev
   - Plotting decision boundaries to visualise classification regions
   - Optimal `k` selection through experimentation

5. **Image Classification (MCQ Challenge)**
   - Applying classification concepts to image data
   - Feature extraction from pixel data

## Notebooks

| Notebook | Description |
|----------|-------------|
| `Tree_based_models_for_classification_examples.ipynb` | Decision tree and random forest classifiers on Iris dataset |
| `support_vector_machines_and_model_tuning_example.ipynb` | SVM with linear & RBF kernels, decision boundary visualisation, GridSearchCV tuning |
| `support_Vector_Machines_and_Model_Tuning_exercise.ipynb` | SVM hands-on exercises |
| `KNN_and_Naive_Bayes_exercise.ipynb` | KNN with varying k and distance metrics on Breast Cancer dataset |
| `Image_classification_MCQ_student_version-4473.ipynb` | Image classification challenge |

## Key Results

### Decision Tree vs Random Forest (Iris — 3 classes)
```
                precision  recall  f1-score
Iris-setosa      1.00      1.00      1.00
Iris-versicolor  0.94      0.94      0.94
Iris-virginica   0.93      0.93      0.93
Accuracy: 96%  (both models matched on this clean dataset)
```

### SVM: Linear vs RBF Kernel (doughnut-shaped synthetic data)
```
Linear kernel accuracy:  61%  ← fails on non-linear data
RBF kernel accuracy:     98%  ← kernel trick handles non-linearity perfectly
```

### KNN: Effect of k on Accuracy (Breast Cancer dataset)
```
k=1  → 93.0%   (overfitting to training data)
k=5  → 95.6%   (optimal generalisation)
k=9  → 95.6%   (performance plateaus)

Best distance metric: Euclidean and Chebyshev tied at 95.6%
```

## Key Learnings

- **Decision trees overfit** easily on complex data — random forests address this through bagging
- SVMs are powerful for **high-dimensional data** with clear margins between classes
- The **kernel trick** is what makes SVMs applicable to non-linearly separable problems — without it, SVMs are just linear classifiers
- **Choosing k in KNN**: small k = noisy, complex boundary; large k = smoother, more generalised boundary
- **Distance metric matters** in KNN — the optimal metric depends on the feature scale and distribution
- `GridSearchCV` automates parameter search but comes at computational cost — narrow your grid wisely
- Always visualise **decision boundaries** to build intuition about how a model is classifying space

## Libraries Used

- `scikit-learn` — DecisionTreeClassifier, RandomForestClassifier, SVC, KNeighborsClassifier, GridSearchCV
- `numpy` — mesh grid generation for decision boundary plots
- `matplotlib` — decision boundary and hyperplane visualisations
- `pandas` — data manipulation

---

Date: February 2026
