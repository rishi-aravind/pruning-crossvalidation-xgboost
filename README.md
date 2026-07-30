# Pruning, Cross-Validation and XGBoost on Decision Trees

Assignment project for the Summer Training Programme on Machine Learning and Agentic AI
(Electronics & ICT Academy, IIT Roorkee).

## Overview

This notebook works through an unpruned baseline Decision Tree, pre-pruning, cost-complexity
post-pruning, 5-fold cross-validation with `GridSearchCV`, and XGBoost, on two real datasets:

| Task | Dataset | Target |
|---|---|---|
| Regression | Used_Car_Price_Prediction.csv | sale_price |
| Classification | Employee_Attrition_DataSet.csv | Attrition (Yes/No) |

## Contents

- `Rishi_Pruning_CrossValidation_XGBoost_Assignment.ipynb` — full notebook with all parts (A–E)
- `Next Step Assignment- Pruning, Cross-Validation, and XGBoost.pdf` — original assignment brief

## Key Results

**Regression (Used Car Price)**

| Model | Test RMSE | Test R2 |
|---|---|---|
| Unpruned Decision Tree | 135,469 | 0.7364 |
| Pre-pruned Decision Tree | 139,765 | 0.7194 |
| Post-pruned Decision Tree | 121,250 | 0.7888 |
| Cross-validated Decision Tree | 122,543 | 0.7843 |
| XGBoost Regressor | 92,978 | 0.8758 |

**Classification (Employee Attrition)**

| Model | Accuracy | F1-score |
|---|---|---|
| Unpruned Decision Tree | 0.8360 | 0.0989 |
| Pre-pruned Decision Tree | 0.6285 | 0.2121 |
| Post-pruned Decision Tree | 0.7745 | 0.2211 |
| Cross-validated Decision Tree | 0.5905 | 0.2193 |
| XGBoost Classifier | 0.7500 | 0.2284 |

## Tools

Python, pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn, Jupyter Notebook.

## Author

Rishi Aravind M — BBA Data Science, SRM University, Kattankulathur.
