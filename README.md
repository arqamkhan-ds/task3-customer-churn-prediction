# Task 3 – Customer Churn Prediction

## Objective
Predict which bank customers are likely to leave the bank (churn) using the Churn Modelling dataset.

## Files
- `task3_customer_churn.ipynb` — Jupyter notebook with step-by-step EDA, modeling, and evaluation.
- `churn_data.csv` — dataset (rename from Kaggle download).

## Approach
1. Load and inspect data
2. Encode categorical features (Gender, Geography)
3. Scale numeric features
4. Train Random Forest classifier
5. Evaluate using accuracy, confusion matrix, classification report
6. Analyze feature importance

## Tools
Python, Pandas, Seaborn, Matplotlib, Scikit-learn

## Notes
- Use `CustomerId` and `Surname` only for record keeping; dropped for modeling.
- Next improvements: hyperparameter tuning, cross-validation, class imbalance handling.
