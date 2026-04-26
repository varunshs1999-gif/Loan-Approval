# Loan-Approval
Loan Approval Prediction System - One Page Summary
Project Overview
Student Name: Varun Shukla
Roll No: 25202
Division: Finance 5
Subject: Machine Learning for AI

This project develops a machine learning model to automate loan approval decisions for financial institutions using applicant demographic and financial data.

Dataset Summary
Aspect	Details
Total Records	1000 loan applications
Total Features	12 columns
Target Variable	Loan Status (Approved / Rejected)
Data Split	80% Training (800 records), 20% Testing (200 records)
Key Features
The dataset contains categorical features (Gender, Married, Education, Employment Type, Property Area) and numerical features (Dependents, Applicant Income, Loan Amount, Loan Term, Credit History).

Data Cleaning Steps Performed
Issue	Treatment Method
Missing Employment Type (20 records)	Filled with mode
Missing Loan Amount (35 records)	Filled with median
Missing Credit History (25 records)	Filled with median
Categorical variables	Label encoding applied
Loan ID column	Removed (not useful for prediction)
Feature Engineering
Two new features were created to improve predictive power:

Total Income (household earning capacity)

Income to Loan Ratio (debt repayment ability indicator)

Models Implemented
Model	Accuracy	Key Strength
Logistic Regression	59%	Better overall accuracy, lower false positives
Random Forest	57%	Better at identifying approved loans
Best Model Results (Logistic Regression)
Metric	Score
Accuracy	59%
Precision (Rejected Class)	59%
Recall (Rejected Class)	98%
Precision (Approved Class)	50%
Recall (Approved Class)	2%
Confusion Matrix:

True Negatives (correctly rejected): 116

False Positives (wrongly approved): 2

False Negatives (wrongly rejected): 80

True Positives (correctly approved): 2

Critical Insight from EDA
Credit History emerged as the strongest predictor of loan approval. Applicants with good credit history (value = 1) have an 85.7% approval rate, while those with bad credit history (value = 0) have only a 22.7% approval rate.

Conclusion
The Logistic Regression model achieved 59% accuracy and was selected as the best model. While the model performs well at identifying rejected applications (98% recall), it struggles to identify approved applications (only 2% recall). This makes the model suitable as a decision support tool for flagging high-risk applications rather than for fully autonomous approval decisions. Future improvements should focus on addressing class imbalance and collecting additional training data.

