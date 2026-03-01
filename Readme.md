# 📊 Sales Analysis Dashboard – Power BI Project

## 📌 Project Overview
This project presents an interactive **Sales Analysis Dashboard** developed using **Power BI** to analyze business performance, sales trends, customer behavior, and regional profitability.

The dashboard transforms raw sales data into meaningful visual insights that support data-driven decision-making.

> ⚠️ Note: This repository contains only the **Power BI visualization project**.  
> Machine Learning models are not included.

---

## 🎯 Project Objectives
- Analyze overall sales performance
- Identify top-performing products and categories
- Compare regional and segment-wise sales
- Monitor profit and order trends
- Provide interactive business insights

---

## 📂 Dataset Information
The dataset contains retail sales transaction details such as:

- Order ID  
- Order Date  
- Customer Segment  
- Region & State  
- Product Category & Sub-Category  
- Sales Amount  
- Profit  
- Quantity Ordered  

Dataset Used: **Sample Superstore Sales Dataset**

---

## 🛠️ Tools & Technologies
- Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- Data Visualization Techniques

---

## 📊 Dashboard Features

### ✅ Sales Overview
- Total Sales
- Total Profit
- Total Orders
- Quantity Sold

### ✅ Regional Analysis
- Region-wise sales distribution
- Profit comparison by region
- State-level performance insights

### ✅ Product Analysis
- Category & Sub-category performance
- Top-selling products
- Profit contribution analysis

### ✅ Time-Based Analysis
- Monthly sales trends
- Year-wise comparison
- Order growth patterns

---

## 📈 Key KPIs
- Total Sales Revenue
- Total Profit
- Profit Margin
- Total Orders
- Sales Trend Analysis

---

## 🧹 Data Preparation
- Removed missing and duplicate values
- Corrected data types
- Performed data transformation using Power Query
- Created calculated columns and measures

---

## 🧮 DAX Measures Used
```DAX
Total Sales = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Total Orders = DISTINCTCOUNT(Orders[Order ID])

Profit Margin = DIVIDE([Total Profit], [Total Sales])