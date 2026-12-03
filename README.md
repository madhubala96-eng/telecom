Telecom Customer Churn & Revenue Analytics

Project Overview

This project analyzes telecom customer data to understand customer churn, identify factors associated with customer attrition, and study revenue trends. The goal is to generate insights that can help businesses understand customer behavior and improve retention strategies.

Project Objectives

Calculate the overall customer churn rate.

Analyze churn across contract types, regions, subscription plans, and age groups.

Identify the most common reasons for customer churn.

Analyze monthly revenue trends.

Compare customer usage patterns between active and churned customers.

Explore retention offer patterns.

Tools & Technologies

Python: Pandas, NumPy, Matplotlib

MySQL: Data storage and SQL analysis

Power BI: Interactive dashboards and data visualization

Excel: Initial data inspection

GitHub: Project documentation and portfolio

Dataset Description

The project uses five datasets containing 1,000 unique customers and monthly transaction and usage records.

Dataset

Records

Customers

1,000

Subscriptions

1,000

Payments

10,634

Usage

10,634

Churn Records

1,000

The monthly records cover November 2025 to October 2026.

Project Workflow

1. Python – Data Cleaning & Exploratory Data Analysis

Loaded multiple CSV datasets using Pandas.

Checked missing values and duplicate records.

Converted date columns into appropriate date formats.

Validated primary and foreign keys.

Checked customer-month records for duplicates.

Merged datasets to create a final analysis dataset.

Performed exploratory data analysis.

Created visualizations to understand churn and revenue patterns.

2. MySQL – Data Analysis

Created a MySQL database named telecom_churn.

Performed SQL analysis using:

SELECT, WHERE and ORDER BY

GROUP BY and aggregate functions

CASE statements

JOIN operations

Subqueries and CTEs

Customer churn calculations

Revenue and subscription analysis

3. Power BI – Dashboard Development

Developed an interactive dashboard with two pages.

Page 1 – Customer Churn Overview

Total Customers

Churned Customers

Churn Rate

Total Revenue

Active vs Churned Customers

Churn by Contract Type

Churn by Region

Churn by Subscription Plan

Monthly Revenue Trend

Page 2 – Churn Analysis

Churn by Reason

Churn by Acquisition Channel

Churn by Age Group

Retention Offer Analysis

Key Findings

Total customers: 1,000

Churned customers: 258

Overall churn rate: 25.8%

Month-to-month contracts had the highest churn rate (33.57%).

Two-year contracts had a lower churn rate (13.92%).

The North region recorded the highest churn rate (32.5%).

Price was the most frequently recorded churn reason (49 customers).

Monthly revenue declined from ₹626,614 in November 2025 to ₹482,414 in October 2026.

Business Insights

Month-to-month customers may need additional retention attention.

Contract type and region are useful dimensions for monitoring churn.

Pricing and competitor-related concerns deserve further investigation.

The decline in monthly revenue highlights the importance of monitoring customer retention and revenue performance.

Limitations

This project uses a synthetic dataset created for learning and portfolio demonstration. The findings describe patterns in this dataset and should not be treated as proof of real-world causal relationships.

Project Outcome

This project demonstrates practical skills in Python data cleaning, exploratory data analysis, MySQL querying, data visualization, and Power BI dashboard development.

Author

Madhu Bala
Aspiring Data Analyst
Skills: Python | SQL | MySQL | Excel | Power BI
