# FNP-Sales-Analysis
FNP Sales Analysis Dashboard using Microsoft Excel and chat gpt
# 🌸 Ferns and Petals (FNP) — Interactive Sales & Revenue Analysis Dashboard

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-blue?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Power_Pivot-Data_Modeling-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

An end-to-end **Excel Data Analytics project** analyzing **1,000+ orders** for **Ferns and Petals (FNP)** across major Indian festivals and gifting occasions. Built to uncover revenue drivers, seasonal demand spikes, customer spending patterns, and delivery turnaround efficiency.

---

## 📊 Executive Dashboard

![FNP Sales Analysis Dashboard](Screenshot%202024-10-24%20160552.png)

> 💡 **Interactive Features:** Dynamic **Occasion Slicers** along with **Order Date** and **Delivery Date Timelines** allow instant filtering across periods and festive categories.

---

## 🎯 Business Objectives

The goal of this analysis is to answer critical business questions for FNP's gifting operations:
1. Measure overall **Total Revenue**, **Order Volume**, and **Average Customer Spend**.
2. Evaluate **Order-to-Delivery Time** across order quantities and locations.
3. Track **Monthly & Hourly Sales Trends** to pinpoint peak buying windows.
4. Compare **Occasion-wise** and **Category-wise** revenue performance.
5. Identify **Top Revenue-Generating Products** and **Top Ordering Cities**.

---

## 📌 Key Performance Indicators (KPIs)

| Metric | Value | Business Takeaway |
| :--- | :---: | :--- |
| **Total Orders** | **1,000** | Healthy order volume across 7+ gifting occasions |
| **Total Revenue** | **₹35,20,984.00** | Strong overall sales performance |
| **Avg. Delivery Time** | **5.53 Days** | Standard turnaround time across cities |
| **Avg. Customer Spend** | **₹3,520.98** | High average order value per customer |

---

## 🔍 Key Analytical Insights

* **🎉 Top Revenue Occasions:** **Anniversary** (`~₹6.8L`) and **Raksha Bandhan** (`~₹6.3L`) generate the highest revenue, followed by **All Occasions** and **Holi** (`~₹5.8L`).
* **📦 Leading Product Categories:** **Colors** (`~₹10L`), **Soft Toys** (`~₹7.5L`), and **Sweets** (`~₹7.3L`) dominate total category sales.
* **🏆 Top 5 Products by Revenue:** *Magnam Set* (`~₹1.22L`), *Quia Gift* (`~₹1.15L`), *Dolores Gift* (`~₹1.07L`), *Harum Pack* (`~₹1.01L`), and *Deserunt Box* (`~₹98K`).
* **📅 Seasonal Demand Peaks:** Revenue spikes sharply in **August** (`~₹7.4L` — Raksha Bandhan), **February** (`~₹7.0L` — Valentine's & Wedding season), and **November** (`~₹4.5L` — Diwali).
* **⏰ Peak Ordering Hours:** Customer activity peaks early morning (**6:00 AM – 7:00 AM**) and late evening (**6:00 PM – 8:00 PM**).
* **🏙️ Top Ordering Cities:** **Imphal**, **Dhanbad**, and **Kavali** lead in total order count among the top 10 cities.

---

## 💡 Strategic Recommendations

1. **Pre-Peak Inventory & Logistics Scaling:** Stock up on *Colors*, *Sweets*, and *Soft Toys* ahead of **February**, **August**, and **November** to prevent stockouts and cut down the `5.53-day` average delivery time.
2. **Targeted Flash Promotions:** Schedule push notifications and discount campaigns during peak order windows (**6–7 AM** and **6–8 PM**) to maximize conversion rates.
3. **Bundled Gifting Combos:** Pair top performers like *Magnam Set* and *Quia Gift* with occasion-specific add-ons for Anniversary and Raksha Bandhan shoppers to lift average order value beyond `₹3,520`.

---

## 🛠️ Tech Stack & Workflow

* **Data Extraction & Cleaning:** Power Query (handling missing values, formatting dates, extracting order hours).
* **Data Modeling:** Power Pivot (establishing relational schema across `orders`, `products`, and `customers` tables).
* **Visualization & Reporting:** Pivot Tables, Pivot Charts, KPI Cards, Slicers, and Timeline Controls.

---

## 📂 Repository Contents

```text
├── dataset/
│   ├── customers.csv                        # Customer demographics & city details
│   ├── orders.csv                           # Order transactions, timestamps & quantities
│   └── products.csv                         # Product catalog, categories & pricing
├── project.xlsx                             # Full Excel workbook with Data Model & Dashboard
├── Ferns and Petals Sales Analysis.pdf      # Case study problem statement
├── Screenshot 2024-10-24 160552.png         # Dashboard preview image
└── README.md                                # Project documentation
