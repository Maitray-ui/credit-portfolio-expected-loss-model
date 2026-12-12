# Credit Portfolio Risk & Expected Loss Modeling

End-to-end credit risk analysis and stress-testing model built on **255,347 loan records** (**₹32.58B** total Exposure at Default), combining an **AWS S3** 3-tier data layout, **Excel Power Query** ETL, statistical hypothesis testing, and dynamic financial scenario modeling.

---

## Architecture & Pipeline

1. **Cloud Storage (`AWS S3`):**
   - `raw/Loan_default.csv` — Source dataset (255,347 records; 29,653 defaults; 11.61% baseline default rate).
   - `curated/curated_risk_segments.csv` — Aggregated 12-segment risk summary exported from Power Query.
   - `outputs/loan_portfolio_expected_loss_model.xlsx` — Dynamic Expected Loss workbook and executive charts.
2. **ETL & Risk Segmentation (`Power Query`):**
   - Engineered custom conditional tiers across **Credit Score** (`Super-Prime 750+`, `Prime 650-749`, `Near-Prime 550-649`, `Subprime <550`) and **Interest Rate** (`Low <=10%`, `Mid 10-18%`, `High >18%`), compressing 255K+ rows into **12 auditable risk segments**.
3. **Statistical Validation:**
   - Conducted Chi-Square tests of independence ($p < 0.05$), confirming statistically significant relationships between default rates and **Interest Rate**, **Credit Score**, and **Employment Type**.
4. **Expected Loss & Stress-Testing Engine (`Excel`):**
   - Implemented $\text{EL} = \text{EAD} \times \text{PD} \times \text{LGD}$ using `XLOOKUP`, `SUMIFS`, `SUMPRODUCT`, and Data Validation dropdown controls.

---

## Key Analytical Findings

- **Loss Concentration:** **Subprime (`<550`)** borrowers represent **58.19%** (**₹1.21B**) of total baseline expected losses, with default rates peaking at **18.37%** in the `Subprime + High Rate (>18%)` segment.
- **Scenario Stress-Testing Results:**

| Scenario | PD Multiplier | LGD Multiplier | Total EAD | Expected Loss | EL % of EAD | Loss Increase vs. Base |
| :--- | :---: | :---: | ---: | ---: | :---: | ---: |
| **Base Case** | 1.00x | 1.00x | ₹32,57,68,80,572 | ₹2,08,28,90,552 | 6.39% | — |
| **Moderate Stress** | 1.25x | 1.10x | ₹32,57,68,80,572 | ₹2,86,39,74,509 | 8.79% | +₹78,10,83,957 (+37.5%) |
| **Severe Recession** | 1.50x | 1.20x | ₹32,57,68,80,572 | ₹3,74,92,02,994 | 11.51% | +₹1,66,63,12,442 (+80.0%) |

---

## Visual Preview

![Expected Loss Model Dashboard](<img width="1280" height="832" alt="dashboard_overview" src="https://github.com/user-attachments/assets/e8f2e077-d4be-425d-8f75-7eb2bf7cb12a" />
)
![AWS S3 3-Tier Data Architecture](<img width="1280" height="832" alt="S3_architecture" src="https://github.com/user-attachments/assets/41106319-5ec9-4772-b131-5545a8e06095" />
)
