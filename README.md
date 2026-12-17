# Quick-Commerce Operations & Delivery SLA Analytics



An end-to-end Python, SQL, and Power BI portfolio project analyzing **200,000 quick-commerce orders** across **60 dark stores** in 6 Indian metro and Tier-2 cities. The project evaluates order cancellations, pre-pack vs. post-pack operational waste, delivery SLA breaches, and peak-hour bottlenecks to generate actionable logistics and inventory recommendations.

---

## 📑 Table of Contents
- [About This Project](#about-this-project)
- [Problem Statement](#problem-statement)
- [Business Questions](#business-questions)
- [Dataset Overview](#dataset-overview)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Dashboard Preview](#dashboard-preview)
- [Key Findings](#key-findings)
- [Overall KPI Summary](#overall-kpi-summary)
- [Business Recommendations](#business-recommendations)
- [Technical Specifications](#technical-specifications)
- [How to Review the Project](#how-to-review-the-project)
- [Limitations](#limitations)
- [Author](#author)

---

## About This Project
Quick-commerce platforms operate on razor-thin delivery timelines (15–30 minutes) where even minor warehouse packing delays or rider shortages trigger order cancellations and SLA breaches. This project builds a complete analytical pipeline—from raw data sanitization in **Python**, relational querying in **SQLite**, to executive storytelling in **Power BI**.

The project demonstrates:
- **Large-Scale Data Sanitization (Python):** Auditing and cleaning **200,000+ transaction records** by fixing timestamp paradoxes, negative fees, and missing operational timestamps without distorting cancelled order records.
- **Relational SQL Analysis:** Joining order logs with dark store metadata to isolate pre-pack vs. post-pack cancellations, city-tier bottlenecks, and hourly SLA stress patterns.
- **Executive BI Reporting:** Visualizing revenue, AOV, payment preferences, top-performing dark stores, and hourly SLA spikes in an interactive Power BI dashboard.
- **Operational Recommendations:** Translating fulfillment bottlenecks into targeted staffing, dynamic SLA buffer, and inventory allocation strategies.

---

## Problem Statement
Examining overall order volume or gross revenue alone hides critical operational inefficiencies in quick-commerce fulfillment. High cancellation rates after an order has already been packed (*post-pack cancellations*) result in wasted warehouse labor and perishable inventory loss, while sudden SLA breaches during specific meal hours erode customer retention.

This analysis evaluates operational performance across **cities, store tiers, payment modes, and hours of the day** to answer three core business questions.

---

## Business Questions
1. **City-Level Cancellation & Revenue Leakage:** Which cities experience the highest order cancellation rates and lost revenue, and what proportion of cancellations occur *pre-pack* vs. *post-pack*?
2. **Delivery Bottleneck & SLA Breach Analysis:** How do packing times, transit times, and SLA breach rates vary across cities and dark store tiers (`Tier 1`, `Tier 2`, `Tier 3`)?
3. **Peak Hour Stress & Capacity Analysis:** At which hours of the day do SLA breaches and cancellations spike, and are delays driven purely by order volume or by external rider/traffic bottlenecks?

---

## Dataset Overview
The project uses two relational source datasets covering **200,000 customer orders** fulfilled across **60 dark stores**.

| Dataset | Description |
| :--- | :--- |
| `orders_raw.csv` | Order-level logs including timestamps (`order_time`, `packed_time`, `promised_delivery_time`, `delivered_time`), financials (`order_value_inr`, `delivery_fee_inr`, `discount_inr`), `payment_mode`, and `order_status` |
| `dark_stores_raw.csv` | Store-level master table containing `store_id`, `city`, `zone`, `store_tier`, and `rider_fleet_size` |

### Dataset Summary

| Attribute | Details |
| :--- | :--- |
| Order records | 200,000 (188,774 Delivered, 11,226 Cancelled) |
| Dark store records | 60 (across 6 Cities & 3 Store Tiers) |
| Cities covered | Mumbai, Bengaluru, Indore, Delhi NCR, Pune, Hyderabad |
| Source format | CSV |
| Cleaned outputs | `orders_clean.csv`, `dark_stores_clean.csv` |

---

## Project Structure

```text
quick-commerce-sla-analytics/
│
├── Dataset/
│   ├── dark_stores_raw.csv
│   ├── orders_raw.csv
│   ├── dark_stores_clean.csv
│   └── orders_clean.csv
│
├── Python/
│   └── 01_Data_Cleaning_and_SQL_Pipeline.ipynb
│
├── SQL/
│   └── 02_Quick_Commerce_SLA_Analysis.sql
│
├── SQL Output/
│   ├── Q01_City_Cancellation_Analysis.csv
│   ├── Q02_SLA_Breach_Bottlenecks.csv
│   └── Q03_Peak_Hour_Stress.csv
│
├── Power BI/
│   ├── Quick_Commerce_Executive_Dashboard.pbix
│   └── Quick_Commerce_Executive_Dashboard.pdf
│
├── Screenshots/
│   └── Executive_Overview_Dashboard.png
│
└── README.md
```

---

## Methodology

### 1. Python Data Cleaning & Anomaly Resolution
Using `Pandas` and `NumPy`, raw datasets were audited for structural integrity, domain logic, and missingness before loading into SQLite:
- **Text & Category Standardization:** Stripped trailing whitespace and standardized casing across `city`, `zone`, `store_tier`, `order_status`, and `payment_mode`. Imputed missing `customer_id` as `CUST-UNKNOWN` and missing `payment_mode` as `UNKNOWN`.
- **Context-Aware Null Handling:** Preserved `NULL` values in `packed_time` (7,029 rows) and `delivered_time` (11,226 rows) for `Cancelled` orders to accurately separate pre-pack vs. post-pack cancellations, while imputing missing timestamps only for `Delivered` orders using median/mean operational durations.
- **Logical Paradox & Outlier Resolution:**
  - Converted **6 negative `delivery_fee_inr` entries** (`-₹15` to `-₹30`) to absolute positive values.
  - Resolved **25 impossible timestamp records** where `packed_time < order_time` using the median packing gap.
  - Resolved **20 impossible transit records** where `delivered_time < packed_time` using the median transit gap.
  - Capped **6 records** where `discount_inr > order_value_inr` at 100% of the order value.
  - Imputed missing `order_value_inr` using store-level median order values to prevent city/tier distortion.

### 2. SQL Business Analysis
Cleaned CSVs (`orders_clean.csv` and `dark_stores_clean.csv`) were loaded into a relational **SQLite** database (`quick_commerce`) to execute analytical queries using `JOIN`, `CASE WHEN`, `julianday()` time-difference calculations, and `strftime()` hourly extractions:

| Query Output | Purpose |
| :--- | :--- |
| `Q01_City_Cancellation_Analysis.csv` | Evaluates total orders, cancellation rates, pre-pack vs. post-pack cancellations, and lost revenue by city |
| `Q02_SLA_Breach_Bottlenecks.csv` | Measures average packing minutes, transit minutes, total fulfillment time, and SLA breach % across city and store tiers |
| `Q03_Peak_Hour_Stress.csv` | Tracks hourly order volume (08:00–23:00) alongside cancellation rate % and SLA breach % |

### 3. KPI Definitions

| KPI | Definition / Formula |
| :--- | :--- |
| **Total Orders** | Total count of unique orders placed (`200,000`) |
| **Net Revenue** | Total revenue realized from delivered orders (`₹128.37M`) |
| **Average Order Value (AOV)** | Mean order value across orders (`₹682.42`) |
| **Cancellation Rate %** | `(Cancelled Orders / Total Orders) * 100` (`5.95%`) |
| **SLA Breach %** | `(Delivered Orders where delivered_time > promised_delivery_time / Total Delivered Orders) * 100` (`24.18%`) |

### 4. Power BI Executive Dashboard
The single-page executive report integrates the cleaned relational tables with interactive slicers for **City**, **Store Tier**, and **Zone**, featuring:
- **Top KPI Ribbon:** Total Orders, Net Revenue, Average Order Value, Cancellation Rate %, and SLA Breach %.
- **Geographic & Store Performance:** Horizontal bar chart of Net Revenue by City and a Top 15 Performing Stores table ranked by order volume and revenue.
- **Customer Payment Mix:** Donut chart breaking down order share across UPI, Card, Wallet, and Cash.
- **Temporal & Operational Stress Trends:** Combo chart tracking Hourly Order Volume vs. SLA Breach %, paired with a Monthly Net Revenue trend line.

---

## Dashboard Preview

### Executive Overview Dashboard
<img width="1430" height="807" alt="Screenshot 2026-12-17 115432" src="https://github.com/user-attachments/assets/7f90c429-6d6d-44e8-a79e-99611a176efb" />




---

## Key Findings

### 1. Metro Cities Lead Cancellation Rates, While Indore Drives Peak Order Volume
- **Indore** recorded the highest total order volume (**39,490 orders**) and consequently the highest absolute lost revenue from cancellations (**₹17.69 Lakh** across 2,274 cancelled orders).
- **Mumbai (6.65%)** and **Bengaluru (6.64%)** suffered the highest percentage cancellation rates, compared to **Hyderabad (5.41%)**, which maintained the lowest cancellation rate despite high order volume (38,136 orders).
- Across all cities, **~40% to 43% of all cancellations occurred *post-pack*** (e.g., 912 in Indore, 871 in Bengaluru, 851 in Hyderabad), representing direct wasted picker labor and reverse-logistics overhead.

### 2. Transit Time (Not Warehouse Packing) Is the Primary Fulfillment Bottleneck
- Across all 17 city-tier combinations, **warehouse packing speed is highly consistent at ~9.11 to 9.28 minutes**, whereas **last-mile transit consumes ~18.61 to 18.90 minutes** (nearly **67% of total fulfillment time** of ~27.9 minutes).
- **Delhi NCR Tier 3 stores** recorded the highest SLA breach rate at **27.19%** (5,660 delivered orders), followed closely by **Bengaluru Tier 1 (26.88%)** and **Pune Tier 3 (26.88%)**.

### 3. Meal-Time Traffic Doubles SLA Breaches Even When Order Volume Is Moderate
- **Severe Meal-Hour Spikes:** SLA breaches nearly **double to ~40%** during lunch hours (**12:00 PM – 1:00 PM: 40.86% & 40.21%**) and dinner hours (**7:00 PM – 9:00 PM: 39.67%, 40.12%, & 39.70%**), compared to a steady **~20.7%–21.6%** baseline across all other hours.
- **Volume vs. Traffic Paradox:** Peak order volume actually occurs at **6:00 PM (25,944 orders)** and **11:00 PM (25,630 orders)**, yet SLA breaches remain low at **20.71%** and **21.61%** respectively. This proves that meal-time SLA failures are driven by **road congestion and rider supply competition** during lunch/dinner windows rather than warehouse order overload.

### 4. Store Concentration & Digital Payment Dominance
- Top dark stores significantly outperform network averages, led by **DS052 (9,126 orders | ₹58.70 Lakh revenue)** and **DS051 (6,493 orders | ₹42.13 Lakh revenue)**.
- **UPI dominates customer transactions at 57.94%** of total orders, followed by Card (**21.55%**) and Wallet (**11.33%**).

---

## Overall KPI Summary

| Metric | Result |
| :--- | :--- |
| **Total Orders** | 200,000 |
| **Delivered Orders** | 188,774 |
| **Cancelled Orders** | 11,226 (5.95%) |
| **Total Dark Stores** | 60 (across 6 Cities) |
| **Net Revenue** | ₹128.37 Million (₹12.84 Crore) |
| **Average Order Value (AOV)** | ₹682.42 |
| **Overall SLA Breach Rate** | 24.18% |

---

## Business Recommendations
1. **Introduce Dynamic SLA Buffers During Meal Windows (12–1 PM & 7–9 PM):** Adjust promised delivery estimates by +5 to +7 minutes during lunch and dinner rush hours when transit congestion spikes SLA breaches to ~40%, protecting customer trust without over-hiring full-time riders.
2. **Shift Rider Incentives to Meal-Hour Surge Blocks:** Offer targeted per-delivery surge incentives between **12:00–14:00** and **19:00–21:30** rather than flat evening shifts, as 6:00 PM and 11:00 PM volumes are already handled efficiently at ~21% breach rates.
3. **Curb Post-Pack Cancellations in High-Loss Cities:** Audit rider dispatch wait times in **Indore, Bengaluru, and Mumbai**—where over 850+ orders per city are cancelled *after* packing—by triggering automated rider assignment as soon as order picking reaches 70% completion.
4. **Target Last-Mile Micro-Routing in Tier 3 Zones:** Prioritize hyperlocal radius tightening and dark store micro-hub audits in **Delhi NCR Tier 3 (27.19% breach)** and **Pune Tier 3 (26.88% breach)**, since warehouse packing speeds (~9.2 mins) are already at benchmark levels.

---

## Technical Specifications

| Component | Technology / Approach |
| :--- | :--- |
| **Data Input** | Raw CSV logs (`200,000` orders, `60` stores) |
| **Data Cleaning & Pipeline** | Python (`Pandas`, `NumPy`, `sqlite3`) |
| **Business Analysis** | SQLite (Joins, Conditional Aggregations, `julianday()` time calculations) |
| **Data Visualization** | Microsoft Power BI (`DAX`, `Power Query`) |
| **Output Formats** | CSV, IPYNB, SQL, PBIX, PDF, PNG, Markdown |

---

## How to Review the Project
1. **Inspect Raw & Cleaned Data:** Navigate to `Dataset/` to review the raw CSV inputs and sanitized outputs.
2. **Run the Python Pipeline:** Open `Python/01_Data_Cleaning_and_SQL_Pipeline.ipynb` in Google Colab or Jupyter Notebook to inspect the anomaly detection rules and SQLite database creation.
3. **Review Analytical SQL Queries:** Check `SQL/02_Quick_Commerce_SLA_Analysis.sql` and compare the generated CSV tables inside `SQL Output/`.
4. **Explore the Power BI Dashboard:** Open `Power BI/Quick_Commerce_Executive_Dashboard.pbix` in Power BI Desktop (or view `Quick_Commerce_Executive_Dashboard.pdf`) to interact with city, zone, and store-tier slicers.

---

## Limitations
- **Synthetic / Operational Scope:** The dataset captures operational timestamps and order financials across 60 stores but does not include weather conditions, traffic API telemetry, or SKU-level stockout logs.
- **Profitability Metrics:** Net revenue reflects realized order value after discounts; rider payout costs, dark store rent, and gross product margins are outside the scope of this dataset.

---

## Author
**Yash Shrivastava**

- GitHub: https://github.com/yash-shrivastava03
- LinkedIn: www.linkedin.com/in/yash-shrivastava03
