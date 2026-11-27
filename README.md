# Customer Shopping Behavior Analysis

An end-to-end retail analytics project analyzing 3,900 customer transactions across demographics, product categories, subscription tiers, and shipping preferences using **Python**, **MySQL**, and **Power BI**.

![Customer Behavior Dashboard](dashboard.png)

## Tech Stack
* **Python (Pandas, SQLAlchemy, PyMySQL):** Data cleaning, missing-value imputation, feature engineering (`age_group`, `purchase_frequency_days`), and database ingestion.
* **MySQL:** Relational storage and SQL querying to answer 10 core business questions.
* **Power BI:** Interactive dashboard featuring KPI cards, DAX measures, category/demographic breakdowns, and dynamic slicers.

## Key Business Insights
* **Customer Base & Spend:** 3,900 total customers with an average purchase value of **$59.76** and an average review rating of **3.75 / 5.0**.
* **Subscription Gap:** Only **27%** of customers are subscribed, while **73%** remain non-subscribers—representing a major opportunity for loyalty conversion.
* **Top-Performing Category:** **Clothing** leads both sales volume (**1,737 orders**) and total revenue (**$104K**), followed by **Accessories** (**1,240 orders**, **$74K**).
* **Demographic Driver:** **Young Adults** generate the highest revenue (**$62K**) and order count (**1,028**), outperforming Middle-aged, Senior, and Adult segments.

## Repository Structure
* `analysis.ipynb` — Data cleaning, feature engineering, and MySQL load pipeline.
* `business_analysis.sql` — 10 analytical SQL queries covering revenue drivers, discount impact, repeat-buyer conversion, and product rankings.
* `customer_behavior_dashboard.pbix` — Interactive Power BI report file.
* `dashboard.png` — Preview of the finished Power BI dashboard.