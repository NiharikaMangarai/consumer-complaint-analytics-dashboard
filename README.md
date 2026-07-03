# consumer-complaint-analytics-dashboard
# Customer Complaint Analytics & Resolution Intelligence Dashboard
  
**Tools:** Python (Pandas, Scikit-learn, Matplotlib, Seaborn) · Power BI (DAX, Power Query)  
**Dataset:** CFPB Consumer Financial Complaints (2020–2024) · 1,526,734 records 

---

## Project Overview

Financial regulators and consumer protection departments receive millions of complaints every year. Without systematic analysis, patterns stay hidden, emerging issues go undetected, and policy decisions are made on instinct.

This project builds an **end-to-end complaint analytics pipeline** — from raw complaint text to actionable intelligence 

> *"From 1.5M raw complaints to automated theme discovery, resolution intelligence, and emerging issue detection — without reading a single complaint manually."*

---

## Pipeline Architecture

```
Raw CSV (2M rows, 2011–2024)
        ↓
Phase 1: Data Ingestion & Filtering (2020–2024 → 1.53M rows)
        ↓
Phase 2: Feature Engineering (time features, binary flags, MoM growth rate)
        ↓
Phase 3: Exploratory Data Analysis (volume trends, geography, resolution)
        ↓
Phase 4: NLP Clustering (TF-IDF + KMeans on 25,000 narratives)
        ↓
complaints_engineered.csv + complaints_clustered.csv
        ↓
Power BI: 4-page interactive dashboard
```

---

## Project Files

| File | Location |
|---|---|
| Python Notebook (Phases 1–4) | [Kaggle](https://www.kaggle.com/code/niharikamangarai/customer-complaint-analytics) |
| Dashboard Screenshots | See `/screenshots` folder |

---

## Dashboard Pages

### Page 1 - Complaint Command Center
*"What is happening overall?"*
- KPI cards: Total Complaints, Timely Response Rate, Total Companies, Top Category
- Monthly complaint volume trend (2020–2024)
- Complaints by product category (bar chart)
- Timely vs untimely response split (donut)
- Slicers: Year, Product Category

### Page 2 - Resolution Intelligence
*"Where is the system failing?"*
- Timely response rate by company — Top 15 by complaint volume
- Bank of America category breakdown (resolution rate by product type)
- Debt Collection complaint volume trend (the category where resolution is weakest)

### Page 3 - Emerging Issues Tracker
*"Where are complaints accelerating?"*
- Monthly complaint volume trend by category (2020–2024)
- Average MoM growth rate by category (spike months only, >10% threshold)
- Top spike events table: category + month + growth rate

### Page 4 - Systematic Complaint Classification Using NLP
*"What are consumers actually complaining about?"*
- 25 complaint themes automatically discovered across 5 categories
- Interactive slicer: filter themes by product category
- Equal sampling note: 5,000 narratives per category for unbiased clustering

---

## Key Findings

### Finding 1 - Complaint Volume Has Exploded
- Monthly complaints grew ~6x from early 2022 (~17K) to May 2024 (~71K)
- Growth accelerated sharply from late 2022 - structural shift, not normal growth

### Finding 2 - One Category Is Driving Everything
- Credit Reporting = 67% of all complaints, growing from 60% in 2020
- Other 4 categories remained flat in absolute volume
- Aggregate statistics without category breakdown are misleading

### Finding 3 - Geographic Concentration
- Top 5 states: FL, TX, CA, GA, NY
- Georgia ranks 4th despite not being a top-4 population state
- 76% of Georgia complaints are Credit Reporting related vs 67% dataset average

### Finding 4 - Bank of America Resolution Outlier
- Overall timely response rate: 98.7%
- Bank of America: 95.4% - ~15-20x more late responses than peers
- Worst categories: Debt Collection (92.4%), Credit Reporting (93.5%)
- BoA is slowest precisely in its two highest-volume categories

### Finding 5 - Dominant Complaint Theme Per Category
- Debt Collection → Harassment / Repeated Calls (39% of sample)
- Credit Reporting → Inaccurate Late Payment Reporting (54%)
- Loans → Mortgage Servicing Disputes (47%)
- Credit Card Services → Disputed Charges / Billing Errors (48%)
- Bank Accounts → Wire Transfer / Digital Payment Issues (53%)

### Finding 6 - Fraud Is a Cross-Cutting Issue
- Identity theft clusters appeared independently across 3 categories
- Suggests fraud is systemic, not category-specific
- Siloed monitoring would underestimate its true scale

### Finding 7 - Spikes Are Category-Specific, Not Market-Wide
- Bank Accounts, Jan 2023: +64.3% (regional banking stress period)
- Debt Collection, Mar 2024: +59.1% (emerging enforcement issue)
- 6 of top 10 spikes came from the two smallest categories
- Growth rate tracking catches risks that raw volume charts miss entirely

---

## NLP Methodology

**Problem:** 1.5M complaint narratives - impossible to read manually.

**Solution:** Unsupervised clustering pipeline:
1. Text cleaning - remove CFPB redactions (XXXX), punctuation, stopwords
2. TF-IDF vectorization - convert text to numerical importance scores (1,000 features)
3. KMeans clustering - group similar complaints into k=5 themes per category
4. Human interpretation - top 10 keywords per cluster used to assign meaningful labels

**Why per-category clustering:** Running one global clustering on all 1.5M rows would produce Credit Reporting-dominated clusters (67% of data) drowning out patterns in smaller categories. Clustering within each category independently gives 5 meaningful themes per category = 25 total themes across the dataset.



`Python` `Pandas` `Scikit-learn` `TF-IDF` `KMeans` `NLP` `EDA`  
`Power BI` `DAX` `Power Query` `SQL` `Data Cleaning` `Feature Engineering`  
`Statistical Analysis` `Data Visualization` `Complaint Analytics`
