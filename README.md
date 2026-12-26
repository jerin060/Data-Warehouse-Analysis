# 📊 Retail Analytics Dashboard

**Turning raw sales data into clear business answers with SQL Server and Power BI.**

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)

![Executive overview dashboard](images/overview.png)

## 💡 Key Findings

- 🚲 **Bikes drive the business:** about 96% of revenue.
- 📈 **2013 was the biggest year:** revenue of 16.3M, nearly 3 times that of 2012.
- 🌏 **Two markets lead:** the United States and Australia bring in about 63% of revenue.
- 🏆 **11% of customers are Champions**, while 12% are At Risk.

## ❓ What It Answers

| Area      | Question                                  |
| --------- | ----------------------------------------- |
| Sales     | How much are we selling, and is it growing? |
| Products  | Which products and categories earn the most? |
| Customers | Who are our best customers?               |
| Retention | Which customers might we lose?            |

## ⚙️ How It Works

```text
CRM + ERP data → Clean tables → SQL analysis → Power BI dashboard
```

## 🎯 Customer Groups (RFM)

Customers are grouped by **Recency** (last purchase), **Frequency** (how often) and **Monetary** value (how much they spend).

| Group        | Meaning                              |
| ------------ | ------------------------------------ |
| 🏆 Champions | Best customers: recent, frequent, high spend |
| ⭐ Loyal      | Buy regularly                        |
| 👥 Regular   | Average buying activity              |
| ⚠️ At Risk   | Have not bought in a while           |

## 📈 Dashboards

**Customers:** who buys, and how much
![Customer dashboard](images/customer_analysis.png)

**Products:** what sells best
![Product dashboard](images/product_dashboard.png)

**RFM:** which customers to reward or win back
![RFM dashboard](images/rfm_dashboard.png)

## 🗄️ Data Model

A star schema: one sales table linked to customer, product and RFM reports.

![Data model](images/data_model.png)

## 🧠 Skills Shown

- **SQL:** joins, CTEs, CASE, views, window and ranking functions
- **Analysis:** trends, running totals, moving averages, segmentation, category share
- **BI:** star schema, KPI reporting, dashboard design

## 🚀 Run It

1. Run `scripts/db_init.sql` in SSMS (check the file paths inside it first).
2. Run `scripts/EDA_analysis.sql`, then `scripts/Advance_Query.sql`.
3. Open `powerbi/Retail_Analytics_Dashboard.pbix` in Power BI Desktop and connect it to your server.

## 📂 Files
```text
Data-Warehouse-Analysis/
│
├── datasets/
│   ├── gold_layer/
|       ├── gold.dim_customers.csv
|       ├── gold.dim_products.csv
|       ├── gold.fact_sales.csv
|
├── scripts/
|   ├── db_init.sql
|   ├── EDA_analysis.sql
|   ├── Advance_Query.sql
|
├── powerbi/
│   └── Retail_Analytics_Dashboard.pbix
│
├── images/
│   ├── data_model.png
│   ├── executive_dashboard.png
│   ├── customer_dashboard.png
│   ├── product_dashboard.png
│   └── rfm_dashboard.png
│
└── README.md
```

## 👩‍💻 Author

**Jarin Akther** · Data Analytics & Business Intelligence

## 📚 Credit

Datasets and warehouse design come from [Data with Baraa's SQL Data Warehouse Project](https://github.com/DataWithBaraa/sql-data-warehouse-project). This repository adds SQL analytics, RFM segmentation and Power BI dashboards.
