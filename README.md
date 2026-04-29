# Customer Churn Analysis

## Overview

This project performs exploratory data analysis (EDA) on a customer churn dataset to identify key factors that contribute to customer attrition. The goal is to understand patterns in customer behavior and derive insights that can help businesses reduce churn.

---

## Dataset

* Telco Customer Churn Dataset
* Contains customer demographics, account details, and service usage information

---

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## Key Analysis

* Churn distribution across customers
* Churn vs Contract type
* Churn vs Monthly Charges
* Churn vs Tenure
* Comparison of churned vs non-churned customers
* Correlation analysis between numerical features

---

## Data Cleaning

* Removed unnecessary columns (e.g., customerID)
* Converted TotalCharges to numeric format
* Handled missing values using median imputation
* Standardized column names

---

## Key Insights

* Customers with **month-to-month contracts** have higher churn rates
* Higher **monthly charges** are associated with increased churn
* Customers with **low tenure** are more likely to leave
* Long-term contracts help reduce churn

---

## Conclusion

The analysis shows that pricing, contract type, and customer tenure significantly impact churn behavior. Businesses can reduce churn by encouraging long-term contracts and optimizing pricing strategies.

---

## Project Goal

To analyze customer behavior and identify actionable insights using exploratory data analysis techniques.

---
## How to Run
1. Open the notebook in Jupyter Notebook or VS Code
2. Install required libraries:
   pip install pandas numpy matplotlib seaborn
3. Run all cells to reproduce analysis