# 📺 OTT Customer Churn Analytics Dashboard

> **An end-to-end Data Analytics project that identifies customer churn drivers, quantifies business impact, and provides actionable retention strategies using Python, SQLite, and Power BI.**

![Dashboard Preview](Images/dashboard.png)

---

# 📌 Project Overview

Customer retention is one of the most critical business challenges for subscription-based businesses such as Netflix, Disney+, Amazon Prime Video, and Hotstar. Losing existing customers directly impacts recurring revenue and Customer Lifetime Value (CLTV).

This project analyzes customer demographics, subscription behavior, and customer support interactions to uncover the key factors influencing customer churn. The solution transforms raw relational data into executive-level business insights through Python analytics and an interactive Power BI dashboard.

The project demonstrates the complete analytics lifecycle—from SQL database extraction to business storytelling—following industry practices commonly used in consulting and business analytics.

---

# 🎯 Business Problem

Customer churn analysis helps businesses answer three strategic questions:

| Business Question | Objective |
|-------------------|-----------|
| **Who is leaving?** | Identify customers who have churned or are at risk of churning. |
| **Why are they leaving?** | Analyze subscription behavior, customer support interactions, pricing, and cancellation patterns. |
| **When are they likely to leave?** | Identify the critical intervention period before churn occurs. |

### Project Scope

This project focuses on the first two business questions:

- **Who** are the customers exhibiting churn behavior?
- **Why** are they leaving the OTT platform?

The findings support data-driven retention strategies that help reduce revenue loss and improve customer lifetime value.

---

# 🏗️ Project Architecture

```text
SQLite Database
│
├── db_customer
├── db_subscription
└── db_support
        │
        ▼
Python (sqlite3 + Pandas)
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Matplotlib & Seaborn
        │
        ▼
Power BI Dashboard
        │
        ▼
Business Insights & Recommendations
```

---

# 🗄️ Database Structure

The project uses a normalized SQLite database containing three relational tables.

| Table | Description |
|--------|-------------|
| **db_customer** | Customer demographics including gender, country, state, and date of birth |
| **db_subscription** | Subscription details including plan type, contract type, monthly charges, churn score, CLTV, renewal and cancellation information |
| **db_support** | Customer complaint history, escalations, CSAT score, and support interactions |

The three tables are integrated using **Customer ID** to create a unified analytical dataset.

![Database Schema](Images/database_schema.png)

---

# ⚙️ Technology Stack

## Programming Language

- Python

## Python Libraries

- Pandas
- NumPy
- sqlite3
- Matplotlib
- Seaborn

## Business Intelligence

- Microsoft Power BI

## Database

- SQLite

---

# 🧹 Data Preparation

The following preprocessing activities were performed:

- Imported relational data from SQLite
- Renamed inconsistent column names
- Converted date columns into datetime format
- Standardized categorical values
- Treated missing values
- Removed redundant columns
- Eliminated duplicate support records
- Merged three relational tables
- Performed quality validation checks

---

# ⚡ Feature Engineering

Business-oriented features were created to support customer churn analysis.

- Churn Flag
- Customer Tenure
- Complaint Count
- Churn Risk Category
- Revenue at Risk
- Average Revenue Per User (ARPU)
- Average Customer Tenure
- Customer Lifetime Value (CLTV)
- Escalation Rate

---

# 📊 Key Performance Indicators

| KPI | Description |
|------|-------------|
| Customer Churn Rate | Percentage of customers who cancelled subscriptions |
| Retention Rate | Percentage of retained customers |
| ARPU | Average Revenue Per User |
| Revenue at Risk | Revenue associated with churned customers |
| Revenue Loss % | Percentage revenue lost due to churn |
| CLTV Lost | Customer Lifetime Value lost due to churn |
| Average Customer Tenure | Average customer relationship duration |
| Escalation Rate | Percentage of customers with escalated complaints |
| Churn by Plan Type | Churn across Basic, Standard and Premium plans |
| Churn by Contract Type | Monthly vs Annual churn |
| Churn by State | Geographic churn distribution |
| Monthly Churn Trend | Monthly churn pattern |
| Subscription Distribution | Customer acquisition mix |
| Cancellation Reasons | Primary reasons for customer attrition |

---

# 📈 Dashboard Preview

![Power BI Dashboard](Images/dashboard.png)

---

# 🔍 Key Insights

- **Customer Churn Rate:** **28.6%**
- **Retention Rate:** **71.4%**
- Basic subscription plan recorded the highest churn rate (**60%**)
- Monthly subscribers exhibited significantly higher churn than Annual subscribers
- Karnataka recorded the highest churn rate in the dataset
- Revenue at Risk estimated at **₹74**
- Estimated CLTV Lost: **₹2,047**
- Escalation trends indicate a relationship between customer support issues and churn behavior

---

# 💼 Business Recommendations

- Prioritize retention campaigns for Basic Plan subscribers.
- Encourage migration from Monthly to Annual subscriptions.
- Investigate competitor-driven cancellations.
- Improve customer support resolution to reduce escalations.
- Monitor high-risk customers using churn scores.
- Focus regional retention strategies in high-churn states.

---

# 📈 Business Impact

The analysis transforms customer, subscription, and support data into actionable business intelligence that enables organizations to:

- Identify high-risk customer segments.
- Reduce recurring revenue loss through targeted retention initiatives.
- Improve Customer Lifetime Value (CLTV).
- Optimize subscription and pricing strategies.
- Support executive decision-making through interactive dashboards.
- Establish a repeatable customer churn analytics framework for continuous monitoring.

---

# 📁 Repository Structure

```text
OTT-Customer-Churn-Analytics/
│
├── customer_churn.db
│
├── churn_analysis.ipynb
│
├── OTT Customer Churn Dashboard.pbix
│
├── OTT_Customer_Churn_Document.pdf
│
├── Images/
│   ├── dashboard.png
│   └── database_schema.png
│
└── README.md
```

---

# 🚀 Future Enhancements

- Predictive Churn Modeling using Machine Learning
- Customer Segmentation using Clustering
- Automated Power BI Data Refresh
- SQL Query Optimization
- Time-Series Churn Forecasting
- Executive KPI Monitoring
- Retention Campaign Effectiveness Analysis

---

# 🌟 Project Highlights

- ✅ End-to-End Data Analytics Project
- ✅ Relational Database Integration
- ✅ SQL + Python Analytics
- ✅ Data Cleaning & Feature Engineering
- ✅ Exploratory Data Analysis (EDA)
- ✅ Executive KPI Development
- ✅ Interactive Power BI Dashboard
- ✅ Business Storytelling
- ✅ Consulting-Oriented Recommendations

---

# 👨‍💻 Author

**Himanshu Gupta**

**LinkedIn:** https://www.linkedin.com/in/hiimaanshu369/

**GitHub:** https://github.com/Himanshu-Gupta3817

---

## ⭐ If you found this project helpful, consider giving it a star!
