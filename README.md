# Portuguese-Bank-Marketing

# Portuguese Bank Marketing – Term Deposit Subscription Prediction

## Project Overview
This project analyzes Portuguese bank marketing campaign data and develops a machine learning classification model to predict whether a customer will subscribe to a term deposit.

The goal is to help the bank identify potential subscribers and improve the efficiency of its marketing campaigns through data-driven decision-making.

## Business Problem
Bank marketing campaigns involve contacting many customers, but only a small proportion subscribe to term deposits.

This project uses historical campaign data to identify customers with a higher probability of subscribing, helping the bank prioritize its marketing efforts.

## Tools & Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data loading and understanding
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature engineering
5. Handling class imbalance
6. Model building and comparison
7. Cross-validation
8. Probability threshold tuning
9. Model evaluation
10. Customer ranking and business recommendations

## Machine Learning Models
- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

Gradient Boosting was selected based on cross-validation performance.

## Model Evaluation
The final model, which excludes call duration to avoid target leakage, achieved:

| Metric | Score |
|---|---:|
| ROC-AUC | 0.815 |
| PR-AUC | 0.495 |
| Recall at tuned threshold | 59.6% |
| Precision at tuned threshold | 47.6% |
| F1-score at tuned threshold | 0.529 |

The classification threshold was adjusted from 0.50 to 0.21 to improve the identification of potential subscribers.

## Business Insights
- Prioritizing customers using predicted subscription probabilities can improve campaign targeting.
- Previous campaign interactions provide useful predictive information.
- Campaign contact frequency and communication channels are associated with subscription outcomes.
- Regular model monitoring is important as customer behaviour may change.

## Important Consideration
Call duration was excluded from the final model because it is only known after the customer call. Including it in a pre-call prediction model would introduce target leakage.

## Conclusion
This project demonstrates how exploratory data analysis and machine learning can help banks understand customer behaviour, identify potential term deposit subscribers, and support more efficient marketing campaign decisions.

---

**Project Type:** Data Science | Classification | Predictive Analytics
