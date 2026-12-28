# Brazilian E-Commerce Analytics (Olist) — End-to-End Tableau Prep & Desktop Project

[![Tableau Public](https://img.shields.io/badge/Tableau%20Public-Live%20Interactive%20Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)](#live-dashboard)
[![Tool: Tableau Prep](https://img.shields.io/badge/ETL-Tableau%20Prep%20Builder-1F4E79?style=for-the-badge)](#etl-pipeline-tableau-prep-builder)
[![Tool: Tableau Desktop](https://img.shields.io/badge/BI-Tableau%20Desktop-2B6CB0?style=for-the-badge)](#interactive-dashboards)

## Project Overview
An end-to-end Business Intelligence project analyzing **99,441 real commercial orders** (`R$16.01M` in gross payment volume) from the **Brazilian E-Commerce Public Dataset by Olist (2016–2018)**.

Rather than visualizing a single pre-cleaned flat file, this project demonstrates a complete analytics workflow: ingesting **7 relational CSV tables** in **Tableau Prep Builder**, resolving multi-row fan-out traps via pre-aggregation, engineering delivery & revenue KPIs, modeling two clean outputs via a **Tableau Relationship**, and delivering **3 interactive dashboards + a 4-point Executive Story**.

---

## Live Dashboard
> **Interactive Tableau Public Link:** *(https://public.tableau.com/app/profile/divy.javiya8745/viz/OlistBrazilianE-CommerceAnalyticsETLDashboards/ExecutiveOverview#1)*

---

## Executive Summary & Key Business Insights
* **Strong Growth, Concentrated Market:** Olist generated **R$16,008,872** across **99,441 orders** (**R$160.99 AOV**), with revenue heavily concentrated in Southeast Brazil (led by **São Paulo `SP`**, **Rio de Janeiro `RJ`**, and **Minas Gerais `MG`**). **Credit Card** dominates payments at **79.56%** (`R$12.74M`), followed by **Boleto** at **17.92%** (`R$2.87M`).
* **Late Deliveries Destroy Customer Satisfaction:** While overall On-Time Delivery is strong (**93.2%** of delivered orders), late deliveries cause average review scores to plunge from **4.29 ★** (On-Time / Early) down to **2.27 ★** (Late) and **1.75 ★** (Not Delivered).
* **Regional Logistics Bottlenecks:** North and Northeast states—especially **Alagoas (`AL`)**, **Maranhão (`MA`)**, **Sergipe (`SE`)**, **Piauí (`PI`)**, and **Ceará (`CE`)**—fall well below the national on-time benchmark, with Alagoas experiencing **20.58%** late deliveries.
* **Massive Customer Retention Gap:** Using a `FIXED` LOD expression on `customer_unique_id`, **96.88%** of buyers (**93,099 customers**) are **One-Time Customers**, while only **3.12%** (**2,997 customers**) ever place a repeat order.
* **Product & Freight Economics:** The top 5 categories—**Health Beauty (`R$1.44M`)**, **Watches Gifts (`R$1.31M`)**, **Bed Bath Table (`R$1.24M`)**, **Sports Leisure (`R$1.16M`)**, and **Computers Accessories (`R$1.06M`)**—drive the bulk of sales, while **Computers**, **Office Furniture**, and **Furniture Living Room** stand out as high-freight-cost outliers.

---

## ETL Pipeline (Tableau Prep Builder)
Raw Olist tables contain mixed granularities (multiple split payments, multiple reviews, and multiple line items per order). Joining them directly causes row multiplication and inflated revenue.

1. **Pre-Aggregation:** Aggregated `Payments` (`SUM` value, `MAX` installments, `MIN` primary type), `Reviews` (`AVG` score, `CNT` reviews), and `Order Items` (`CNT` items, `SUM` totals) by `order_id` before joining.
2. **4 Chained Left Joins:** Preserved **100% of all 99,441 orders** (including canceled and unreviewed orders) with **0% row duplication**.
3. **Cleaning & Feature Engineering:** Translated Portuguese product categories to English Titlecase (`IFNULL(REPLACE(...))`), standardized city names & geographic roles, and engineered `Delivery Days`, `Delivery Delay Days`, and `Delivery Status`.
4. **Dual Clean CSV Outputs:** Exported `olist_orders_master.csv` (99,441 rows, 24 fields) and `olist_order_items_clean.csv` (112,650 rows), connected in Tableau Desktop via a **Logical Layer Relationship** (`order_id = order_id`).

![Tableau Prep ETL Flow](02_prep_flow/prep_01_full_flow.png)
{Above ss is ai genrated , visit 20_perp_flow for orignal ss}

---

## Interactive Dashboards

### 1. Executive Overview
*Headline KPIs, Brazil State Revenue Map (Use as Filter), Dual-Axis Monthly Revenue & Order Trend, and Payment Method Mix.*
![Executive Overview Dashboard](03_tableau_workbook/Executive%20Overview.png)

### 2. Delivery & Logistics Performance
*Delivery Status Share, Review Score Impact (On-Time vs. Late), Ranked State On-Time % with National Benchmark, and Top 10 States Delivery Days Box & Whisker Plot.*
![Delivery & Logistics Dashboard](03_tableau_workbook/Delivery%20%26%20Logistics.png)

### 3. Product Category, Freight & Customer Retention Deep-Dive
*Dynamic Top N Categories Bar Chart (Parameter + Set), Avg. Price vs. Freight Cost Scatter Plot (`IN/OUT` Set + Quadrant Averages), and Repeat vs. One-Time Customer Retention (`FIXED` LOD).*
![Product & Customer Dashboard](03_tableau_workbook/Product%20%26%20Customer.png)

---

## Repository Structure
```text
Olist_Tableau_Project/
├── 01_raw_data/                         # Original 9 Kaggle CSVs (untouched)
├── 02_prep_flow/
│   ├── Olist_ETL_Flow.tfl               # Tableau Prep Builder flow
│   ├── Olist_ETL_Flow.tflx              # Packaged Prep flow
│   ├── olist_orders_master.csv          # Clean order-grain output (99,441 rows)
│   ├── olist_order_items_clean.csv      # Clean item-grain output (112,650 rows)
│   ├── prep_01_full_flow.png            # Full ETL canvas screenshot
│  
├── 03_tableau_workbook/
│   ├── Olist_Ecommerce_Analytics.twbx   # Packaged Tableau workbook
│   ├── Executive Overview.png
│   ├── Delivery & Logistics.png
│   ├── Product & Customer.png
│   └── Olist_Project1_Tableau_Desktop_Playbook.md
└── README.md
```

---

## Strategic Recommendations
1. **Target Logistics SLAs in North/Northeast Brazil:** Renegotiate carrier SLAs or add regional fulfillment hubs serving `AL`, `MA`, `SE`, `PI`, and `CE` to reduce late deliveries and recover ~2.0 full stars in customer review scores.
2. **Launch a Post-Purchase Retention Program:** With **96.88%** one-time buyers, introduce targeted 30-day reorder vouchers on high-frequency categories (*Health Beauty*, *Bed Bath Table*) to lift repeat purchase rates from 3% toward 10%+.
3. **Optimize Freight Pricing on Bulky Outliers:** Audit shipping subsidies and carrier rates for *Office Furniture*, *Furniture Living Room*, and *Computers*, where average freight exceeds `R$35–R$48` per item.

---

## Tech Stack & Skills Demonstrated
* **Tableau Prep Builder:** Multi-table Left Joins, Pre-Aggregation, Branching, Calculated Fields (`DATEDIFF`, `IFNULL`, `REPLACE`), Data Roles, Row-Count Auditing.
* **Tableau Desktop:** Logical Layer Relationships, `FIXED` LOD Expressions, Parameters, Dynamic `IN/OUT` Sets, Quick Table Calculations (`% of Total`), Dual-Axis Charts, Choropleth Maps, Box & Whisker Plots, Dashboard Filter Actions, and 4-Point Storytelling.