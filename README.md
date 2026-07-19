# Customer Churn Analysis & Prediction

A data mining project analyzing customer churn behavior using exploratory data analysis, feature correlation analysis, classification, and clustering to identify key churn drivers and customer segments.

## Overview

This project explores a customer churn dataset to understand why customers leave, predict which customers are at risk, and segment the customer base into actionable groups. The analysis moves through six phases: data exploration, feature-churn correlation analysis, classification, clustering, and a final business-facing summary report.

## Dataset

`customer_churn_dataset` — customer records including demographics (age), account details (tenure, contract type), usage behavior (support calls, total spend), and a binary churn label.

## Methods

**1. Exploratory Data Analysis**
- Null value handling and data cleaning
- Mosaic plots for categorical variables vs. churn
- Distribution analysis (IQR, skewness detection, log transformation on Support Calls)
- Pairplots and boxplots to inspect relationships between features

**2. Feature-Churn Correlation Analysis**
- Binned continuous variables (age, tenure, total spend) into meaningful groups
- Calculated support, confidence, and lift to identify which customer segments are most associated with churn

**3. Classification (Decision Tree)**
- Train/test split with feature scaling
- Hyperparameter tuning via `GridSearchCV`
- Evaluation using classification report, confusion matrix, and ROC curve
- Feature importance ranking to identify top churn predictors

**4. Clustering (K-Means)**
- Elbow method to determine optimal number of clusters
- Silhouette score validation (sampled for performance on large data)
- Customer segmentation based on behavioral and demographic features

**5. Business Summary**
- Translated technical findings into a management-facing report covering key churn drivers, customer segments, and recommended action items (support prioritization, contract/pricing strategy, billing)

## Key Findings

- Support call frequency and contract type were among the strongest predictors of churn
- Customer segments identified through clustering showed distinct churn risk profiles, useful for targeted retention strategies

## Tools & Libraries

`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Scikit-learn` (DecisionTreeClassifier, KMeans, GridSearchCV) · `Statsmodels`



