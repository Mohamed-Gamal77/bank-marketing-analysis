#  Bank Marketing Analysis

##  Project Overview
This project analyzes a **Portuguese bank's marketing campaign** to understand what factors influence customers' decisions to subscribe to a **term deposit**. The analysis covers data cleaning, exploratory data analysis (EDA), and an interactive Power BI dashboard.


##  Business Problem

> **Who is the customer most likely to subscribe to a term deposit?**

##  Dataset

- **Source:** [Bank Marketing Dataset - Kaggle](https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset)
- **Records:** 10,635 customers (after cleaning)
- **Features:** 17 columns covering customer demographics, financial info, and campaign details

##  Key Insights

### 1- Call Duration Matters
- Customers who subscribed had an **average call duration of ~500 seconds**
- Customers who declined averaged only **~150 seconds**
-  *Longer calls = higher chance of subscription*

### 2- Age Plays a Role
- Customers aged **60+** are more likely to subscribe
- Customers aged **30-50** tend to decline more often

### 3- Job Type Influences Decision
- **Retired** and **student** customers show the highest subscription rates
- **Blue-collar** workers show the lowest subscription rates

### 4- Balanced Dataset
- Yes: 5,021 (47.22%)
- No: 5,613 (52.78%)
-  *Well-balanced — no bias issues*

## Recommendations:

- **Focus on retired and older customers** — They show the highest subscription rates; target them with personalized offers and dedicated campaigns

- **Train sales teams to extend call duration** — Customers with calls exceeding 5 minutes are significantly more likely to subscribe; quality conversations drive decisions

- **Redirect resources away from blue-collar workers** — They show the lowest subscription rates; investing in more responsive segments will improve campaign efficiency

##  Dashboard (Power BI)

The dashboard includes:
-  KPI Cards: Total Customers, Accepted Customers, Average Age
-  Deposit Distribution (Donut Chart)
-  Deposit by Job (Bar Chart)
-  Deposit by Age (Column Chart)
-  Average Call Duration by Decision

 ##  Tools & Technology

 Python (pandas, numpy) => Data cleaning & analysis 
 Matplotlib & Seaborn => Data visualization 
 Power BI => dashboard
 Jupyter Notebook => Development environment