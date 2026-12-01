# Telco Customer Churn Prediction
CM2604 Machine Learning, Coursework Part 01

Binary classification: predict whether a telecom customer will churn (cancel
their service) using the Telco Customer Churn dataset (Kaggle).

All work is in the Jupyter notebook `telco_churn.ipynb`:

1. Setup and data loading
2. Data quality check and cleaning
3. Task 1: Exploratory Data Analysis and visualisation
4. Task 2: Preprocessing (stratified split, one-hot encoding, scaling)
5. Task 2: Baseline KNN, Logistic Regression and Random Forest (default hyperparameters)
6. Task 2: Hyperparameter tuning with GridSearchCV (5-fold stratified CV, F1)
7. Task 2: Evaluation and comparison of baseline vs tuned models

## How to run
1. Put `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the `data/` folder.
2. `pip install -r requirements.txt`
3. Open `telco_churn.ipynb` and run all cells.

Charts are saved to `outputs/figures/` and the comparison table to
`outputs/model_comparison.csv`.
