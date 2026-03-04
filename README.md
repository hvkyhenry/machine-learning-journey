# Machine Learning Journey

A growing portfolio documenting my machine learning education through the ALX programme. This repository tracks my hands-on progress across supervised learning, classification, natural language processing, and beyond — with real-world datasets and production-quality code throughout.

---

## Skills & Competencies

### Machine Learning
- Regression: Linear, Multiple, Ridge, LASSO
- Classification: Logistic Regression, Decision Trees, Random Forests, SVMs, KNN
- Ensemble Methods: Bagging, Boosting, Stacking, Voting
- Natural Language Processing: Bag-of-Words, N-grams, CountVectorizer, Chi-squared testing

### Data Engineering
- SQL Database Integration (SQLAlchemy, SQLite)
- ETL Pipeline Development with OOP
- Data Validation & Testing (pytest)
- Production-grade Logging

### Technical Proficiency
- Python (pandas, numpy, scikit-learn, statsmodels, nltk)
- Jupyter Notebooks
- Git & GitHub
- Object-Oriented Programming
- Statistical Hypothesis Testing

---

## Repository Structure

```
machine-learning-journey/
├── week-01-simple-linear-regression/             # Regression foundations
├── week-02-mlr-variableselection-regularisation/ # Advanced regression & regularisation
├── week-03-decision-trees-random-forests/        # Tree-based methods (regression)
├── Linear_regression_final_exam/                 # Regression module capstone
├── week-05-logistic-regression/                  # Binary classification
├── week-06-natural-language-processing/          # Text feature extraction & NLP
├── week-07-decision-trees-SVM-KNN/               # SVMs, KNN & classification trees
├── cheat-sheets/                                 # Quick reference guides
└── README.md
```

---

## Learning Progress

### Module 1: Regression Analysis — COMPLETED

| Week | Topic | Key Skills |
|------|-------|-----------|
| **Week 1** | Simple Linear Regression | Least squares, train-test split, R², MSE, RMSE |
| **Week 2** | Multiple Linear Regression & Regularisation | Variable selection, dummy encoding, Ridge, LASSO, multicollinearity |
| **Week 3** | Decision Trees & Ensemble Methods | Recursive binary splitting, random forests, bagging, feature importance |
| **Final Exam** | Agricultural Yield Prediction | End-to-end ML pipeline, SQL ingestion, OOP data processor, pytest, Ridge/LASSO tuning |

### Module 2: Classification — COMPLETED

| Week | Topic | Key Skills |
|------|-------|-----------|
| **Week 5** | Logistic Regression & Binary Classification | Sigmoid function, confusion matrix, precision/recall/F1, RFE, GridSearchCV |
| **Week 6** | Natural Language Processing | Text preprocessing, Bag-of-Words, n-grams, CountVectorizer, chi-squared testing |
| **Week 7** | Decision Trees, SVMs & KNN | Kernel trick, hyperplane visualisation, GridSearchCV tuning, distance metrics |

---

## Featured Projects

### Agricultural Yield Prediction Pipeline
`Linear_regression_final_exam/`

A complete ML solution for predicting crop yields from soil and weather data:
- **Data Ingestion**: SQLite database via SQLAlchemy
- **Data Processing**: Configurable OOP pipeline with logging
- **Modelling**: OLS, Ridge, and LASSO regression with statsmodels and sklearn
- **Testing**: pytest suite for data quality validation

### Breast Cancer Malignancy Classifier
`week-05-logistic-regression/`

Binary classification on 30 clinical features to distinguish malignant from benign tumours:
- Feature selection with RFE narrowed down the most predictive features
- Achieved **98% accuracy** with logistic regression + StandardScaler
- Evaluated with precision, recall, F1-score — not just accuracy

### MBTI Personality NLP Analysis
`week-06-natural-language-processing/`

NLP pipeline on 316,548 social media posts to extract personality-linked language patterns:
- Full preprocessing: URL stripping, tokenisation, stop word removal
- Chi-squared testing confirmed: introverts use "I" more; extroverts use "you" more
- CountVectorizer tuning reduced 81,268 unique words to 18,193 meaningful features

### SVM Decision Boundary Visualisation
`week-07-decision-trees-SVM-KNN/`

Demonstrated the kernel trick's power on non-linearly separable data:
- Linear SVM accuracy: **61%** — fails on doughnut-shaped data
- RBF kernel SVM accuracy: **98%** — kernel trick handles non-linear geometry perfectly

---

## Technical Skills Matrix

| Category | Technologies |
|----------|-------------|
| **Languages** | Python 3.x |
| **ML Libraries** | scikit-learn, statsmodels |
| **NLP** | NLTK, CountVectorizer |
| **Data Processing** | pandas, numpy |
| **Visualisation** | matplotlib, seaborn |
| **Database** | SQLite, SQLAlchemy |
| **Testing** | pytest |
| **Version Control** | Git, GitHub |

---

## Model Performance Metrics Covered

**Regression**: R², MSE, RMSE, F-statistic, p-values, VIF (multicollinearity)

**Classification**: Accuracy, Precision, Recall, F1-score, AUC-ROC, Confusion Matrix

---

## What I Can Do

1. **Build & evaluate predictive models** — from simple linear regression to multi-class SVMs
2. **Process real-world messy data** — SQL ingestion, cleaning, feature engineering, validation
3. **Handle text data** — from raw strings to model-ready numerical feature matrices
4. **Select and tune models** — GridSearchCV, regularisation, RFE, cross-validation
5. **Interpret results clearly** — statistical significance, confusion matrices, coefficient analysis
6. **Write production-quality code** — modular, tested, logged, and documented Python

---

## Continuous Learning

- [ ] Unsupervised Learning (Clustering, PCA, Dimensionality Reduction)
- [ ] Neural Networks & Deep Learning
- [ ] Time Series Analysis
- [ ] Advanced NLP (TF-IDF, Word Embeddings)
- [ ] Computer Vision

---

**Last Updated**: March 2026

*Part of the ALX Machine Learning Track — documenting practical implementation of ML algorithms, statistical methods, and data engineering best practices.*
