# Telecom Customer Churn Prediction & ROI Analysis

Machine Learning Proof of Concept (PoC) developed to predict customer churn (31–60 days) for a telecommunications provider and evaluate the financial Return on Investment (ROI) of targeted retention campaigns.

## Project Objective
Identify customers at high risk of churning and prioritize retention budgets toward high-value segments, maximizing protected monthly revenue.

## Methodology
1. **Data Cleaning & Preprocessing:** Cleaned a 100,000-record, 100-feature dataset (99,504 valid records after removing 496 anomalies), handled missing values, and performed exploratory data analysis (EDA).
2. **Feature Engineering:** Created business-driven risk indicators (outdated device, sharp usage drop, and high-value segment > $50/month).
3. **Modeling & Evaluation:** Split the dataset into training and test sets (79,603 / 19,901 records) and compared classification models, prioritizing *Recall* to minimize false negatives (undetected at-risk customers).
4. **Financial ROI Model:** Estimated the economic impact of targeted $5–$10 retention offers assuming a conservative 30% conversion rate.

## Key Results

| Model | Accuracy | Recall (Churn) |
| :--- | :---: | :---: |
| Random Forest | 61.38% | 61.31% |
| **XGBoost (Selected)** | **62.71%** | **63.66%** |

* **Projected Financial Impact:** ~$73,905 USD/month (~$886,859 USD/year) in retained revenue from detected high-risk customers.

## Tech Stack
* **Language:** Python
* **Data Manipulation & Analysis:** Pandas, NumPy
* **Machine Learning:** Scikit-learn, XGBoost
* **Visualization & Environment:** Matplotlib, Plotly, Google Colaboratory

## Repository Structure
* `notebooks/churn_prediction_model.ipynb`: End-to-end notebook covering EDA, preprocessing, feature engineering, modeling, and ROI calculations.
* `docs/`: Executive presentation deck *(optional)*.
