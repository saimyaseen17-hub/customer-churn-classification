# Customer Churn Prediction

## Project Overview

This project predicts whether a customer is likely to churn (leave the service) based on customer behavior, subscription details, and usage patterns.

The goal is to help businesses identify at-risk customers and take proactive measures to improve customer retention.

---

## Dataset Features

| Feature | Description |
|----------|-------------|
| CustomerID | Unique customer identifier |
| Age | Customer age |
| Gender | Customer gender |
| Tenure | Length of customer relationship |
| Usage Frequency | Service usage frequency |
| Support Calls | Number of support calls |
| Payment Delay | Payment delay history |
| Subscription Type | Customer subscription plan |
| Contract Length | Contract duration |
| Total Spend | Total amount spent |
| Last Interaction | Recent customer interaction |
| Churn | Target variable (0 = No Churn, 1 = Churn) |

---

## Project Workflow

### 1. Data Preprocessing

- Loaded dataset using Pandas
- Removed unnecessary columns
- Handled categorical variables using One-Hot Encoding
- Split dataset into training and testing sets
- Applied feature scaling using StandardScaler

### 2. Model Training

Machine Learning models used:

- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier (optional)

### 3. Model Evaluation

Performance was evaluated using:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1 Score
- Classification Report

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- XGBoost

---

## Project Structure

```text
customer-churn-classification/
│
├── customer_churn.csv
├── customer_churn.ipynb
├── README.md
└── requirements.txt
```

---

## Key Learning Outcomes

Through this project I learned:

- Data Cleaning
- Feature Encoding
- Train-Test Split
- Feature Scaling
- Classification Algorithms
- Customer Churn Prediction
- Model Evaluation Metrics
- Machine Learning Workflow

---

## Future Improvements

- Hyperparameter Tuning using GridSearchCV
- Feature Importance Analysis
- XGBoost Optimization
- Deployment using Streamlit

---

## Author

Muhammad Saim

Machine Learning Learner
