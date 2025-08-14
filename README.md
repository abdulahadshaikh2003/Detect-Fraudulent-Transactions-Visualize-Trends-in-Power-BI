# Detect Fraudulent Transactions & Visualize Trends in Power BI

## Project Overview
This project focuses on detecting fraudulent transactions from a financial dataset and visualizing key trends using **Power BI**.  
The aim is to provide actionable insights for fraud prevention teams by identifying patterns in fraudulent activities, such as time of occurrence, transaction amounts, and feature-based relationships.

## Objectives
- **Identify** fraudulent transactions using dataset flags.
- **Visualize** trends and patterns in fraud vs. legitimate transactions.
- **Highlight** peak risk hours and suspicious transaction amounts.
- **Support** decision-making for fraud investigation teams.

## Dataset
- **Source:** Publicly available credit card transaction dataset. - https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
- **Records:** ~284K transactions.
- **Fraud Cases:** 473 transactions (~0.17%).
- **Key Columns:**
  - `Time` → Transaction time in seconds (converted to hours).
  - `Amount` → Transaction amount.
  - `Class` → 1 = Fraud, 0 = Legit.
  - `V1` to `V28` → Anonymized features from PCA transformation.

## Data Cleaning & Preparation
1. **Loaded** dataset into Power BI using Power Query.
2. **Created** new calculated columns:
   - `TransactionHour` → Extracted from `Time`.
   - `FraudFlag` → `"Fraud"` if `Class` = 1 else `"Legit"`.
3. **Handled** missing values (none found in this dataset).
4. **Checked** for outliers (kept for analysis as they can indicate fraud).

## Visualizations in Dashboard
## **KPI Cards**
- **Total Transactions**
- **Fraud Transactions**
- **Fraud %**

### **Bar Chart**
- Fraud count by `TransactionHour` → Identifies peak fraud hours.

### **Pie Chart**
- Fraud vs Legit percentage → Highlights class imbalance.

### **Line Chart**
- Transaction amount trends over time (Fraud vs Legit).

### **Histogram**
- Amount distribution for Fraud vs Legit transactions.

### **Scatter Plot**
- Relationship between `V1`, `V2`, and `Amount` to detect fraud patterns.

## Key Insights
- Fraud mostly occurs during certain hours (peaks at ~8 AM and ~11 AM).
- Extremely **low fraud rate (0.17%)** → severe class imbalance.
- Many fraudulent transactions are of **smaller amounts**, though high-value frauds also exist.
- Feature patterns (`V1`, `V2`) show clustering for fraud transactions.

## Future Improvements
- Add **machine learning model predictions** into Power BI.
- Implement **real-time fraud monitoring**.
- Include **geolocation mapping** (if data available).
- Create **drill-through detail pages** for fraud transactions.
- Set up **alerts** for unusual spikes in fraud count.

## Dashboard Preview
![Power BI Dashboard Screenshot](dashboard.png)

## Tools & Technologies
- **Power BI** → Data visualization & dashboard creation.
- **Power Query** → Data cleaning and transformation.
- **DAX** → Calculated columns & measures.
- **Excel/Python (optional)** → Data preprocessing.
