# 📊 Customer Churn Intelligence – Power BI Dashboard

## 📌 Project Overview
This project analyzes customer churn in the banking sector using an interactive Power BI dashboard. The goal is to uncover why customers leave, when they are most likely to churn, and which customer segments are at risk, enabling banks to make data-driven retention decisions.
The solution integrates demographic, behavioral, and financial attributes into a star schema data model, providing fast, scalable, and interactive analytics.

## 🎯 Objectives
Identify demographic and behavioral factors influencing churn.

Visualize churn trends across time, geography, gender, credit scores, and product ownership.

Provide drill-down and filter-based interactivity for stakeholders.

Generate actionable insights to design targeted customer retention strategies.

Lay the foundation for predictive churn modeling in the future.

## 🛠️ Tech Stack

Power BI Desktop

DAX Queries

Data Modeling (Star Schema, ERD)

Business Intelligence & Data Visualization

## 🗂️ Data Model

The dashboard is powered by a Star Schema:

Fact Table: Bank_Churn (exit status, activity, credit card ownership, churn metrics)

Dimension Tables: CustomerInfo (ID, demographics), Gender, Geography, CreditCard, ActiveCustomer, ExitCustomer, Date Master (enables monthly/yearly analysis and time intelligence)

This design ensures scalability, efficiency, and easy integration of new dimensions such as income, occupation, or marital status.

## 📊 Dashboard Features

✔️ Customer Summary Overview – total, active, inactive, retained, and churned customers

✔️ Exit Customers by Month & Year – seasonal churn trends with previous month comparison

✔️ Churn by Gender – female vs male churn distribution

✔️ Churn by Credit Score – segmentation into Excellent, Very Good, Good, Fair, and Poor

✔️ Churn by Credit Card Ownership – surprising insights on cardholder exits

✔️ Churn by Geography – regional analysis (Germany, France, Spain)

✔️ Churn by Age – retention vs exit patterns across age groups

✔️ Dynamic Filtering – by year, month, geography, active status, gender, and category

## 🔑 Key Insights

Churn Rate: ~20% (2,037 out of 10,000 customers)

Gender: Females show higher churn (55.92%) than males.

Geography: Spain has lowest churn, while Germany & France face higher exits.

Credit Score: Customers with Fair/Poor scores churn the most; Excellent customers are highly loyal.

Credit Card Holders: Surprisingly, 69.91% of churned customers own credit cards, suggesting dissatisfaction with card services.

Age Factor: Middle-aged customers (30–45) show the highest churn risk.

Seasonality: March & May consistently show churn spikes across multiple years.

## 📈 Results & Business Value

✅ Provides data-driven churn intelligence for banking executives.

✅ Helps design targeted retention strategies for high-risk segments.

✅ Offers interactive dashboards that replace static reporting.

✅ Establishes a foundation for predictive churn modeling and real-time alerts.

## 🚀 Future Scope
Integration of Machine Learning models for predictive churn classification.

Adding more dimensions (income brackets, occupation, marital status).

Real-time churn monitoring with Power BI + cloud integration.

Customer Lifetime Value (CLV) estimation and forecasting.

## 📷 Dashboard Screenshots
![Customer Churn Analysis Report_page-0001](https://github.com/user-attachments/assets/d1998f52-7307-4138-a1bf-4c3b4098f101)
![Customer Churn Analysis Report_page-0002](https://github.com/user-attachments/assets/c72d3d20-fa02-4f0a-9272-851fb701e6b1)

