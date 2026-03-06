# Customer Churn Prediction & Analytics Dashboard

## Dashboard Preview

![Customer Churn Dashboard](screenshots/dashboard.png)

## Project Overview
Customer churn is a major challenge for businesses, as losing customers directly impacts revenue and growth. This project focuses on predicting customer churn using machine learning and visualizing churn insights through an interactive Power BI dashboard.

The goal is to help businesses identify high-risk customers and understand the key factors influencing churn so that proactive retention strategies can be implemented.

---

## Objectives
- Predict whether a customer is likely to churn using machine learning.
- Identify the most important factors influencing churn.
- Build an interactive Power BI dashboard for business insights.
- Enable filtering and exploration of churn patterns across different customer segments.

---

## Dataset
The project uses the **Telco Customer Churn dataset**, which contains customer information including demographics, account details, and service usage.

Key features include:

- Tenure
- Monthly Charges
- Total Charges
- Internet Service
- Contract Type
- Payment Method
- Customer Churn Status (Target Variable)

---

## Project Workflow

### 1. Data Preprocessing
- Loaded dataset using Pandas
- Handled missing values
- Encoded categorical variables
- Prepared features for model training

### 2. Machine Learning Model
A **Random Forest Classifier** was used to predict customer churn due to its ability to handle complex relationships and provide feature importance.

Steps included:
- Train-test split
- Model training
- Performance evaluation
- Churn probability prediction

### 3. Feature Importance
Feature importance was extracted from the trained model to identify the variables that most influence customer churn.

Top influencing factors include:
- Monthly Charges
- Internet Service Type
- Tenure
- Multiple Lines
- Streaming Services

### 4. Power BI Dashboard
An interactive dashboard was created to visualize churn insights.

Dashboard components include:

- KPI cards showing total customers, churned customers, and churn rate
- Churn distribution visualization
- Feature importance analysis
- Customer churn risk pattern
- High-risk customer table
- Tenure-based filtering for interactive exploration

---

## Dashboard Insights
The dashboard helps answer key business questions such as:

- What percentage of customers are likely to churn?
- Which features influence churn the most?
- Which customers have the highest churn probability?
- How does tenure affect churn risk?

These insights help businesses design targeted retention strategies.

---

## Tools & Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook
- Power BI

---

## Project Structure

```

Customer-Churn-Analysis
│
├── data
│ └── telco_churn_dataset.csv
│
├── notebooks
│ └── churn_analysis.ipynb
│
├── outputs
│ ├── final_predictions.csv
│ └── feature_importance.csv
│
├── powerbi
│ └── churn_dashboard.pbix
│
└── README.md

```

---

## Future Improvements
- Deploy churn prediction model as a web application
- Implement advanced models such as XGBoost
- Add customer segmentation using clustering
- Integrate real-time dashboards

---

## Conclusion
This project demonstrates how machine learning and data visualization can work together to identify customer churn patterns and support data-driven decision making.
```

