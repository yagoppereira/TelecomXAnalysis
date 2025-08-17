Telecom X – Customer Churn Analysis
📌 Project Overview

This project focuses on customer churn prediction for a telecom company (“Telecom X”). The goal is to identify patterns and factors that drive customer churn and evaluate different machine learning models to predict whether a client is likely to leave.

Both data analysis and predictive modeling are performed, with emphasis on explainability and feature importance across models such as Logistic Regression and Random Forest.

🔍 Project Workflow

Data Reading, Cleaning, and Preparation

Initial data exploration and removal of irrelevant categories.

Transformation of categorical and numerical variables.

Feature Encoding Setup

Separation of columns for encoding (categorical vs. numerical).

Preparation of preprocessing pipelines.

Target Variable Analysis

Exploration of churn distribution (Yes/No).

Identification of class imbalance issues.

Exploratory Data Analysis (EDA)

Correlation matrix inspection.

Boxplots and scatter plots for key variables.

Churn Proportion in Training and Testing Sets

Ensured stratification to maintain churn proportions in data splits.

Preprocessing & Model Training

Pipelines created for Logistic Regression and Random Forest.

Feature scaling and encoding applied consistently.

Model Evaluation

Metrics compared: Accuracy, Precision, Recall, F1-score.

Trade-offs discussed (e.g., recall vs. precision).

Feature Importance Analysis

Logistic Regression: Coefficients interpreted (positive/negative impact on churn).

Random Forest: Importance based on impurity reduction.

Comparison Across Models

Account charges consistently emerge as the most influential feature.

Contract type shows strong correlation with churn likelihood.

Longer customer tenure reduces churn probability.

📊 Key Insights

High account charges and month-to-month contracts increase churn risk.

Two-year contracts and long tenure reduce churn likelihood.

Electronic check payments are strongly associated with churn.

Internet services (fiber optic, streaming, lack of tech support) significantly impact churn.

🛠️ Tech Stack

Python (pandas, numpy, scikit-learn, matplotlib, seaborn)

Machine Learning Models: Logistic Regression, Random Forest, SVM, KNN

Jupyter Notebook for analysis and visualization

🚀 How to Run the Project

Clone this repository:

git clone https://github.com/yagoppereira/TelecomXAnalysis.git
cd TelecomXAnalysis


Install dependencies:

pip install -r requirements.txt


Open the notebook:

jupyter notebook Telecom_X_Analysis.ipynb


👤 Author

Developed by Yago Gutterres as part of a data analysis and modeling case study on customer churn prediction.
