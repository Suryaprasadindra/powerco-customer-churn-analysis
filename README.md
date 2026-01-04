# PowerCo Customer Churn Analysis

## Project Overview
This project analyzes customer churn for a utility provider serving small and medium-sized enterprises (SMEs).  
The objective was to test whether price sensitivity is the primary driver of churn and to develop a predictive model to identify at-risk customers.

This project was completed as part of a **BCG X Data Science simulation**.

---

## Business Problem
PowerCo experienced ~10% churn across its SME customer base.  
Management believed churn was primarily driven by price sensitivity and widespread discounting.

---

## Key Insights
- Price sensitivity contributes to churn but is **not the primary driver**
- **Customer value, tenure, and energy consumption** are stronger predictors
- Blanket discounts are unlikely to be cost-effective
- A Random Forest model achieved **ROC AUC ≈ 0.69**, enabling churn risk ranking

---

## Methodology
1. Exploratory Data Analysis (EDA)
2. Feature Engineering (price volatility, tenure, usage)
3. Random Forest Classification
4. Threshold tuning to improve churn recall
5. Feature importance analysis
6. Executive-level recommendations

---

## Results
- Churn recall improved from 0% to ~12% through threshold adjustment
- High-margin customers identified as disproportionately at risk
- Model suitable for **targeted retention campaigns**

---

## Repository Structure
- `notebooks/` – Analysis notebooks
- `reports/` – Executive summary (PDF)
- `data/` – Data files (not included for confidentiality)

---

## Tools Used
- Python
- pandas, numpy
- scikit-learn
- matplotlib, seaborn

---

## Disclaimer
This project uses simulated and anonymized data for educational purposes.
