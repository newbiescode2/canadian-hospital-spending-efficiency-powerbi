# Canadian Hospital Spending & Operational Efficiency Analysis (2015–2026)

## Executive Summary
An end-to-end Power BI financial and operational analysis of Canadian hospital service delivery using audited data from the **Canadian Institute for Health Information (CIHI)** (CMDB release, Nov 2026). This project evaluates how compensation pressures, drug costs, and workforce capacity (FTEs) impact unit costs across Canadian provinces.

## Business Problem & Objectives
Healthcare networks and public-sector payers face mounting financial pressure as operating expenses outpace physical bed capacity. Key questions addressed:
1. **Cost Drivers:** Which expense categories (compensation, pharmaceuticals, medical supplies) drive the highest year-over-year variance?
2. **Operational Efficiency:** How does direct cost per patient day/visit correlate with FTE staffing levels and acute bed availability across jurisdictions?
3. **Provincial Benchmarking:** Which provinces demonstrate the highest cost efficiency relative to the national baseline?

## Data Engineering & Modeling (PL-300 Methodology)
* **Source:** CIHI *Spending Trends in Health Service Delivery, 2026 — Data Tables* (Tables 1–5).
* **ETL (Power Query):** Automated ingestion of multi-tab Excel sheets, standardized data types, cleansed CIHI privacy suppression symbols (`*`, `†`, `‡`), and unpivoted wide fiscal-year matrices into normalized tabular structures.
* **Data Model:** Architected a **Star Schema** connecting 3 fact tables (`Spending`, `Unit Costs`, `Beds & FTEs`) to shared dimension tables (`Jurisdiction`, `Fiscal Year`, `Service Area`, `Expense Type`) to prevent many-to-many ambiguity.
* **DAX Analytics:** Engineered custom measures for YoY % Variance, 10-Year CAGR, Cost per FTE, and Dynamic Provincial Rank.

*(Embed screenshots of Dashboard Page 1, Page 2, and Star Schema Model View here)*

## Key Findings & Recommendations
* **[Insert your top insight, e.g., Compensation & Drug Variance]:** Compensation accounts for roughly two-thirds of hospital expenditures, acting as the primary driver of baseline cost growth.
* **[Insert provincial insight]:** [Province X] saw a [Y]% increase in direct cost per patient day despite flat bed capacity, signaling reliance on overtime/agency staffing.
* **Recommendation:** Target workforce retention and outpatient care pathways in high-variance jurisdictions to reduce reliance on high-cost inpatient acute beds.

## About the Author
**Saumyy Dixit** | HBSc Life Sciences (McMaster University) • PG Certificate in Business Analysis (Purdue University) • Microsoft Certified: Power BI Data Analyst Associate (PL-300)
