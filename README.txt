Customer Segmentation and Financial Data Analysis

Financial Data Visualization Using R

Program Overview

This project performs financial data analysis and customer segmentation using the BankChurners dataset.

The objective is to analyze customer spending behavior, credit utilization patterns, and churn-related indicators using statistical visualization techniques and clustering methods in R.

The analysis focuses on:

Financial distribution analysis

Customer segmentation using K-means clustering

Correlation analysis using heatmaps

Business insight generation

Dataset Information

Dataset Name: BankChurners.csv

The dataset contains 10,000 customer records with demographic, financial, and behavioral attributes used for churn prediction and financial risk analysis.

Key Columns Used in Analysis:

CLIENTNUM

Attrition_Flag

Customer_Age

Gender

Dependent_count

Education_Level

Marital_Status

Income_Category

Card_Category

Months_on_book

Total_Relationship_Count

Months_Inactive_12_mon

Contacts_Count_12_mon

Credit_Limit

Total_Revolving_Bal

Avg_Open_To_Buy

Total_Amt_Chng_Q4_Q1

Total_Trans_Amt

Total_Trans_Ct

Total_Ct_Chng_Q4_Q1

Avg_Utilization_Ratio

Naive_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12_mon_Dependent_count_Education_Level_Months_Inactive_12_mon_1

Naive_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12_mon_Dependent_count_Education_Level_Months_Inactive_12_mon_2

Tasks Performed

Part A – Boxplot for Financial Distribution Analysis

Loaded the dataset into R.

Created boxplots for:

Credit_Limit

Total_Trans_Amt

Avg_Utilization_Ratio

Identified distribution spread and outliers.

Part B – K-means Clustering for Customer Segmentation

Selected numerical features:

Credit_Limit

Total_Trans_Amt

Avg_Utilization_Ratio

Normalized data using scale().

Applied K-means clustering with k = 3.

Visualized clusters using fviz_cluster().

Part C – Correlation Heatmap Analysis

Computed correlation matrix for financial variables.

Created correlation heatmap.

Tools and Libraries Used

R Programming

ggplot2

dplyr

readr

corrplot

factoextra (for clustering visualization)

Conclusion

This analysis demonstrates how financial visualization and clustering techniques can uncover customer segments, identify risk patterns, and support data-driven business decisions.

K-means clustering effectively segments customers based on credit and spending behavior, while correlation analysis highlights relationships between credit utilization and transaction trends.
