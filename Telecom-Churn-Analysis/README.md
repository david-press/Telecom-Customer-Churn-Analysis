# Telecom Customer Churn Analysis

## Project Overview

This project analyzes customer churn behavior in a telecom company using Exploratory Data Analysis (EDA), feature engineering, and business-driven insights.

The goal was to identify:
- Why customers churn
- Which customer segments are most vulnerable
- What business actions can reduce churn and revenue leakage

The analysis was structured into:
- Customer Profile Analysis
- Customer Commitment Analysis
- Product Usage Analysis
- Revenue & Pricing Analysis

---

# Business Problem

Customer churn is one of the biggest revenue leakage problems in subscription-based businesses.

This project investigates:
- Where churn is concentrated
- Which behaviors increase churn risk
- How pricing, commitment, and product adoption affect retention

---

# Dataset

Dataset Used:
Telco Customer Churn Dataset

Source:
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

---

# Tech Stack

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# Key Analysis Areas

## 1. Customer Profile
Analyzed:
- Gender
- Senior Citizens
- Dependents
- Partner Status

### Key Finding
Demographics alone weakly explain churn compared to behavioral and financial factors.

---

## 2. Customer Commitment
Analyzed:
- Tenure
- Tenure Groups
- Contract Types

### Key Finding
Churn is heavily concentrated among:
- New customers
- Month-to-month subscribers

---

## 3. Product Usage
Analyzed:
- Tech Support
- Online Security
- Device Protection
- Phone Service

### Key Finding
Customers with low service adoption churn significantly more.

---

## 4. Revenue & Pricing
Analyzed:
- Monthly Charges
- Total Charges
- Engineered Features
- Revenue Segments

### Key Finding
High-paying early-stage customers exhibit elevated churn risk due to weak value realization.

---

# Feature Engineering

Created custom features including:
- ChargeToTenureRatio
- ValueGap
- ServiceCoverage
- Tenure Groups
- Charge Tiers

These features helped uncover:
- pricing pressure
- lifecycle instability
- customer value imbalance

---

# Visualizations Used

- Bar Charts
- Count Plots
- Boxplots
- Histograms
- Scatter Plots
- Correlation Heatmaps
- Stacked Distribution Charts

---

# Major Insights

- Churn is primarily a lifecycle and commitment problem.
- Month-to-month customers are the highest-risk segment.
- Low product engagement strongly correlates with churn.
- Premium customers require stronger value delivery.
- Early-stage retention failure drives major revenue leakage.

---

# Business Recommendations

- Improve onboarding for new customers
- Incentivize long-term contracts
- Increase adoption of support/security services
- Improve premium customer experience
- Reduce early-stage pricing friction

---

# Project Structure

```bash

Telecom-Churn-Analysis/
│
├── data/
├── notebooks/
│   └── Telecom_customer_churn_analysis.ipynb
│
├── reports/
│   └── INSIGHTS_REPORT.md
│
├── visualizations/
├── README.md