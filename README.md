# 📊 E-commerce Sales Analytics (SQL + Power BI + Excel)

## 📌 Project Overview
This project analyzes an e-commerce dataset to derive key business insights related to revenue, customer behavior, and sales trends. The goal is to simulate a real-world business analytics workflow using SQL, Excel, and Power BI.

---

## 🎯 Objectives
- Analyze overall business performance using key KPIs  
- Identify monthly trends in revenue, orders, and AOV  
- Segment customers based on their contribution to revenue  
- Provide actionable insights for business growth  

---

## 🛠️ Tools & Technologies
- **SQL (MySQL)** – Data extraction, joins, aggregations  
- **Power BI** – Dashboard creation & data visualization  
- **Excel** – Data validation, pivot tables, quick analysis  

---

## 📂 Dataset Description
The dataset consists of 4 main tables:

- **customers** – Customer details (ID, location)  
- **orders** – Order status, timestamps  
- **order_items** – Product-level order details  
- **payments** – Payment type, value, installments  

---

## 📊 Key KPIs
- **Total Revenue** → Sum of payment values for delivered orders  
- **Total Orders** → Count of delivered orders  
- **Average Order Value (AOV)** → Revenue / Total Orders  

---

## 📈 Analysis Performed

### 🔹 1. KPI Analysis
- Computed overall revenue, order volume, and AOV using SQL  
- Ensured accuracy by filtering only delivered orders  

### 🔹 2. Monthly Trends
- Analyzed revenue, orders, and AOV over time  
- Identified consistent revenue growth driven by increasing order volume  

### 🔹 3. Customer Segmentation
- Segmented customers using **NTILE (3)** into:
  - High Value  
  - Medium Value  
  - Low Value  
- Found that high-value customers contribute disproportionately to revenue  

---

## 📊 Dashboard (Power BI)

The dashboard consists of 3 pages:

### 📍 1. Executive Overview
- KPI Cards (Revenue, Orders, AOV)  
- Revenue Trend  
- Revenue by Customer Segment  

### 📍 2. Trend Analysis
- Monthly Revenue Trend  
- Monthly Orders Trend  
- Monthly AOV Trend  
- Key business insights  

### 📍 3. Customer Segmentation
- Revenue by Segment  
- Average Revenue per Customer  
- Segment-based business insights  

---

## 🔍 Key Insights

- Revenue shows a consistent upward trend over time  
- Growth is **volume-driven** (increase in orders), while AOV remains stable (~165)  
- A small group of high-value customers contributes a large portion of total revenue  
- Opportunity exists to increase AOV through upselling and bundling strategies  

---

## 📁 Project Structure
Ecommerce-Analysis-Project/
│
├── SQL/
│ └── analysis.sql
│
├── dataset/
│ └── csv files
│
├── raw data/
│ └── original csv files
│
├── Dashboard/
│ └── Ecommerce_Dashboard.pdf
│
└── README.md

---

## 🚀 How to Run

1. Import dataset into MySQL  
2. Run SQL queries from `analysis.sql`  
3. Export results as CSV  
4. Load data into Power BI  
5. Build dashboard using provided structure  

---

## 📌 Conclusion

This project demonstrates the ability to:
- Work with relational databases using SQL  
- Perform end-to-end data analysis  
- Build business-focused dashboards  
- Translate data into actionable insights  

---

## ⭐ If you like this project, consider giving it a star!
