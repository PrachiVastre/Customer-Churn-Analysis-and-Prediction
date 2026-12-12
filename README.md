# Customer Churn Analysis & Prediction

## Project Overview

Customer Churn Analysis & Prediction is a data analytics and machine learning project that analyzes customer behavior, identifies factors influencing customer churn, and predicts whether a customer is likely to leave a company.

The project uses Python for data cleaning, Exploratory Data Analysis (EDA), and Machine Learning. It also includes an interactive Streamlit application for customer churn prediction and a Power BI dashboard for visualizing business insights.

## Objectives

- Analyze customer data to understand churn patterns.
- Identify key factors influencing customer churn.
- Perform data cleaning and Exploratory Data Analysis.
- Build and evaluate Machine Learning classification models.
- Develop an interactive customer churn prediction application using Streamlit.
- Create an interactive Power BI dashboard for business analysis.

## Technologies Used

| Category | Tools & Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Saving | Joblib |
| Web Application | Streamlit |
| Business Intelligence | Power BI |
| Development Environment | Jupyter Notebook / Google Colab |

## Dataset

The project uses the Telco Customer Churn dataset.

The dataset contains customer information related to:

- Customer demographics
- Services and subscriptions
- Contract types
- Payment methods
- Tenure
- Monthly charges
- Total charges
- Customer churn status

**Target Variable:**
- `No` – Customer stayed with the company.
- `Yes` – Customer left the company.

## Project Workflow

### 1. Data Cleaning and Preprocessing

- Loaded the original customer churn dataset.
- Checked missing values and duplicate records.
- Cleaned and prepared the data for analysis.
- Converted data into suitable formats for analysis and modeling.

### 2. Exploratory Data Analysis (EDA)

Performed analysis to understand customer churn based on:

- Contract type
- Customer tenure
- Monthly charges
- Payment method
- Internet service
- Online security
- Tech support
- Customer demographics
- Other customer services

Created visualizations to identify patterns and relationships between customer attributes and churn.

### 3. Key Business Insights

Some important findings from the analysis:

- Customers with 0–12 months of tenure had the highest churn rate of 47.44%.
- Customers using electronic checks had a churn rate of 45.29%.
- Month-to-month contract customers had a churn rate of 42.71%.
- Fiber optic customers had a churn rate of 41.89%.
- Customers without online security had a churn rate of 41.77%.

These findings help identify customer segments that may require better retention strategies.

### 4. Machine Learning

Built and evaluated the following classification models:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Balanced Logistic Regression with an optimized classification threshold

**Data preprocessing techniques:**
- Categorical encoding using One-Hot Encoding
- Feature scaling using StandardScaler
- 80% training and 20% testing split
- Class balancing for Logistic Regression

### 5. Model Evaluation

Evaluated the models using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC Curve and AUC
- Precision-Recall Curve

**Final Selected Model: Balanced Logistic Regression**

The optimized classification threshold was 0.55.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 75.37% |
| Precision | 52.51% |
| Recall | 75.40% |
| F1 Score | 61.91% |

The Balanced Logistic Regression model was selected because it achieved the highest recall and F1 Score among the evaluated models, making it more suitable for identifying customers at risk of leaving.

### 6. Streamlit Web Application

Developed an interactive Customer Churn Prediction application using Streamlit.

**Application features:**
- Enter customer information.
- Submit customer details for prediction.
- Predict whether a customer is likely to stay or leave.
- Display customer churn probability.

The application uses the saved Machine Learning model and preprocessing objects to generate predictions for new customer information.

### 7. Power BI Dashboard

Created a four-page interactive Power BI dashboard.

**Page 1 – Business Overview**
- Total Customers
- Churned Customers
- Churn Rate
- Retained Customers
- Churn analysis by contract, internet service, tenure, and payment method.

**Page 2 – Customer Demographics**
- Churn by Gender
- Churn by Senior Citizen
- Churn by Partner
- Churn by Dependents

**Page 3 – Customer Behaviour**
- Churn by Internet Service
- Churn by Payment Method
- Churn by Online Security
- Churn by Tech Support

**Page 4 – Financial Analysis**
- Total Monthly Revenue
- Average Monthly Revenue per Customer
- Monthly Revenue Lost
- Average Total Charges
- Financial analysis by churn, contract type, tenure group, and monthly charges group.

Interactive slicers allow users to filter and explore the dashboard.

## Repository Structure

```text
Customer_Churn_Analysis_and_Prediction/
│
├── 01_Dataset/
│   ├── Telco-Customer-Churn.csv
│   ├── Telco-Customer-Churn-Cleaned.csv
│   └── kaggle_link.txt
│
├── 02_Python_EDA_ML_Streamlit/
│   └── Customer_Churn_Analysis_Cleaned.ipynb
│
├── 03_PowerBI/
│   └── Customer_Churn_Analysis_and_Prediction.pbix
│
├── 04_Reports/
│   ├── Page_1_Business_Overview.png
│   ├── Page_2_Customer_Demographics.png
│   ├── Page_3_Customer_Behaviour.png
│   └── Page_4_Financial_Analysis.png
│
├── README.md
│
└── requirements.txt
```

## Conclusion

This project demonstrates the complete workflow of a customer churn analysis and prediction solution, from data cleaning and exploratory analysis to Machine Learning model development, interactive prediction, and business intelligence reporting.

The analysis helps identify customer segments with higher churn rates and provides insights that can support customer retention strategies and better business decisions.

## Author

**Prachi Vinod Vastre**

B.Tech – Computer Science Engineering (Data Science)

- GitHub: https://github.com/PrachiVastre/
- LinkedIn: https://www.linkedin.com/in/prachi-vastre/
