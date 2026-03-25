# Credit Risk Analysis & Loan Default Prediction

## Overview
Analyzed 150,000 borrowers to predict loan default 
risk using machine learning.

## Dataset
- Source: Kaggle - Give Me Some Credit
- 150,000 rows, 11 features

## Tools Used
- Python, Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn, Imbalanced-learn

## Project Structure
- Data Exploration
- Statistical Checks
- EDA Visualizations
- Data Cleaning
- Machine Learning Models

## Models & Results
| Model | Accuracy | Recall | AUC-ROC |
|-------|----------|--------|---------|
| Logistic Regression | 74.47% | 71.67% | 0.73 |
| Decision Tree | 83.54% | 39.61% | 0.63 |
| Random Forest | 88.83% | 42.47% | 0.67 |

## Key Findings
- Credit utilization is the strongest predictor
- Younger borrowers default more
- Logistic Regression recommended for banking use
