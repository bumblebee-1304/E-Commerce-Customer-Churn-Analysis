# E-Commerce Customer Churn Analysis (MySQL)

## Project Overview
This project focuses on analyzing customer churn in an e-commerce business using MySQL. The objective is to identify customer behavior patterns, understand factors contributing to churn, and derive insights that can help businesses improve customer retention.

## Project Tasks

- **Data Cleaning:** Handled missing values using mean and mode imputation, removed outliers, and standardized inconsistent values.
- **Data Transformation:** Renamed columns, created `ComplaintReceived` and `ChurnStatus` columns, and dropped unnecessary columns.
- **Data Exploration & Analysis:** Analyzed customer churn, tenure, cashback, payment preferences, satisfaction scores, coupon usage, order behavior, and customer demographics.
- **Customer Segmentation:** Categorized customers based on warehouse-to-home distance and analyzed churn distribution across categories.
- **Subquery & Aggregate Analysis:** Used aggregate functions, GROUP BY, HAVING, and subqueries to identify customer trends and patterns.
- **Table Creation & Joins:** Created a `customer_returns` table, inserted return records, and joined it with customer data to identify churned customers who had submitted complaints.

## SQL Concepts Used
- Data Cleaning and Transformation
- UPDATE, ALTER TABLE, and DELETE
- Aggregate Functions (COUNT, SUM, AVG, MAX)
- GROUP BY, HAVING, and ORDER BY
- WHERE and CASE Statements
- Subqueries
- INNER JOIN
- Data Categorization

## Conclusion
This project provided insights into customer churn patterns and purchasing behavior in the e-commerce sector. Through SQL-based data cleaning, transformation, and analysis, I explored the relationship between customer demographics, payment preferences, satisfaction, complaints, and purchasing activity.

The analysis helps identify customer segments associated with higher churn and provides a foundation for developing targeted customer retention strategies.
