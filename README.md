# Audit Risk Prediction & Classification (Python & Machine Learning)


## Project Overview

A supervised machine learning classification project analyzing 776 historical audit records across 27 financial and sector risk indicators to predict high-risk firms and assist auditors in prioritizing high-risk engagements.

## Tools & Libraries Used

• Python: Pandas, NumPy for data wrangling and cleaning
• Visualization: Matplotlib, Seaborn for correlation heatmaps and feature distributions
• Machine Learning: Scikit-Learn (Logistic Regression, Decision Tree, Random Forest, Gradient Boosting)

## Key Steps & Results

• Data Cleaning & Leakage Prevention: Imputed missing values in Money_Value, standardized non-numeric location identifiers, and dropped target-derived columns (Audit_Risk, Detection_Risk) to prevent data leakage.
• Model Comparison: Trained and evaluated four classification models using Accuracy, Precision, Recall, and F1-Score.
• Best Performance: Random Forest and Gradient Boosting achieved 98.97% test accuracy and a 0.99 F1-score, outperforming baseline Logistic Regression (97.94%).
