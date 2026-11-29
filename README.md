# Customer-churn-prediction-and-intervention-recommendation-system

# Customer Churn Prediction & Retention Strategy

## Project Overview

Customer churn is an important challenge for telecom companies. Losing existing customers can affect revenue and business growth.

In this project, I worked on a telecom customer churn dataset to identify customers who are likely to leave the company. I built machine learning models to predict churn probability and developed a rule-based recommendation system to suggest suitable customer retention actions.

The main objective is not only to predict customer churn but also to help businesses identify at-risk customers and take preventive actions.

## Objectives

- Analyze customer data and identify churn patterns.
- Perform data cleaning and exploratory data analysis.
- Build machine learning models to predict customer churn.
- Compare different classification algorithms.
- Identify customers based on churn risk.
- Generate personalized retention recommendations.
- Export prediction results for business analysis in Power BI.

## Dataset

**Dataset:** Telco Customer Churn

The dataset contains customer information related to:

- Customer demographics
- Account information
- Internet and phone services
- Contract details
- Monthly and total charges
- Customer churn status

**Target Variable:** `Churn`

- Yes: Customer left the company.
- No: Customer stayed with the company.

During data cleaning, 11 records with missing `TotalCharges` values were removed.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Power BI (for exported data analysis)

## Project Workflow

### 1. Data Cleaning
- Loaded and inspected the dataset.
- Checked missing values and duplicate customer IDs.
- Converted `TotalCharges` into numeric format.
- Removed records with missing total charges.
- Removed the customer ID column before model training.

### 2. Exploratory Data Analysis (EDA)

Analyzed customer churn patterns based on:
- Contract type
- Customer tenure
- Monthly charges
- Internet service
- Technical support

Created visualizations to understand customer behavior and identify patterns associated with churn.

### 3. Feature Engineering

Created additional features to improve customer-level analysis:

- `tenure_group`: Groups customers based on their relationship duration.
- `charge_ratio`: Compares actual total charges with expected charges based on tenure and monthly charges.
- `active_addons_count`: Counts the number of active optional services.
- `high_risk_fiber_mtm`: Identifies customers with fiber optic service and month-to-month contracts.

### 4. Data Preprocessing

- Separated input features and target variable.
- Used an 80/20 train-test split.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.
- Used Scikit-learn pipelines to combine preprocessing and model training.

### 5. Machine Learning Models

Compared the following classification algorithms:

1. Logistic Regression
2. Random Forest Classifier
3. Gradient Boosting Classifier

Evaluated model performance using:
- ROC-AUC Score
- Precision
- Recall
- F1-score
- Confusion Matrix

### 6. Customer Risk Segmentation

Calculated churn probability for customers and assigned risk categories.

| Risk Category | Churn Probability |
|---|---|
| High | 60% or above |
| Medium | 35% to below 60% |
| Low | Below 35% |

These thresholds are used as business rules for customer prioritization.

### 7. Retention Recommendations

Developed a rule-based recommendation system using customer information.

Some examples include:

- Month-to-month customers: Offer annual or two-year contract discounts.
- Fiber optic customers without technical support: Offer a technical support trial.
- Customers with tenure of 12 months or less: Provide an early-tenure check-in or loyalty credit.
- Customers with higher monthly charges: Review their plan and suggest suitable bundles.

These recommendations are intended as possible retention actions and are not guaranteed to prevent churn.

### 8. Power BI Export

Exported scored customer data into a CSV file containing:
- Customer features
- Actual churn status
- Predicted churn probability
- Risk category
- Recommended retention actions
- Tenure group

This file can be used to build a customer churn analysis dashboard in Power BI.


## Key Learnings

Through this project, I gained practical experience in:

- Exploratory Data Analysis
- Data Cleaning and Feature Engineering
- Machine Learning Classification
- Model Evaluation and Comparison
- Scikit-learn Pipelines
- Customer Risk Segmentation
- Business-oriented Recommendation Systems
- Exporting ML results for Power BI

## Future Improvements

- Develop an interactive Streamlit dashboard.
- Experiment with additional classification models.
- Tune prediction thresholds based on business costs.
- Improve retention recommendations using customer feedback and campaign results.
- Evaluate the actual impact of retention strategies.

