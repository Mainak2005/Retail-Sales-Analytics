# 📊 Retail Sales Analytics — Excel Project

## 📌 Project Overview

**Retail Sales Analytics** is an end-to-end Microsoft Excel data analytics project focused on transforming raw retail transaction data into meaningful business insights.

The project covers the complete analytics workflow — from **raw data validation and cleaning** to **calculation of KPIs, PivotTable analysis, PivotCharts, and dashboard-ready insights**.

The project was built using **Microsoft Excel** and demonstrates practical skills required for entry-level Data Analyst roles.

---

## 🎯 Project Objectives

- Clean and validate retail sales data
- Identify and check data-quality issues
- Perform calculations and derive important KPIs
- Analyze sales, profit, quantity, customers, products, regions, and salespersons
- Identify top and bottom-performing products
- Analyze monthly sales trends
- Compare regional performance
- Evaluate salesperson performance
- Build PivotTables and PivotCharts for business analysis
- Create a structured Excel analytics workflow from raw data to insights

---

## 🗂️ Dataset

The dataset contains **1,000 retail orders** with information about customers, products, sales, costs, discounts, payments, shipping, and profitability.

### Key Columns

| Column | Description |
|---|---|
| `Order_ID` | Unique order identifier |
| `Order_Date` | Date of the order |
| `Customer_ID` | Unique customer identifier |
| `Customer_Name` | Customer name |
| `Gender` | Customer gender |
| `Age` | Customer age |
| `City` | Customer city |
| `Region` | Sales region |
| `Salesperson` | Salesperson responsible for the order |
| `Product_ID` | Product identifier |
| `Product_Name` | Product name |
| `Category` | Product category |
| `Quantity` | Quantity purchased |
| `Unit_Price` | Price per unit |
| `Discount` | Discount applied |
| `Payment_Method` | Payment method |
| `Shipping_Days` | Number of shipping days |
| `Sales` | Total sales value |
| `Cost` | Product/order cost |
| `Profit` | Profit generated |

---

## 🧹 Data Cleaning & Quality Checks

The workbook includes a dedicated **Data Cleaning** section to validate the dataset before analysis.

### Checks performed

- Total record count
- Unique order ID validation
- Missing-value checks
- Duplicate checks
- Categorical data validation
- Unique city checks
- Numerical range checks
- Sales and profit validation
- Standardization of customer names
- Standardization of cities
- Standardization of categories
- Standardization of payment methods
- Sales calculation verification
- Profit calculation verification

A separate **`Clean_Data`** sheet contains the processed dataset and additional validation columns.

---

## 📐 Calculated KPIs

The project calculates key business metrics including:

| KPI | Value |
|---|---:|
| Total Sales | ₹43,685,052 |
| Total Cost | ₹34,336,350 |
| Total Profit | ₹9,348,702 |
| Total Orders | 1,000 |
| Total Quantity Sold | 3,003 |
| Average Order Value | ₹43,685.05 |
| Average Profit per Order | ₹9,348.70 |
| Highest Order Value | ₹325,000 |
| Lowest Order Value | ₹704 |
| Profit Margin | 21.40% |

These KPIs provide a high-level view of overall business performance.

---

## 📊 PivotTable Analysis

Multiple PivotTables were created to analyze different dimensions of the retail business.

### 1. Category Analysis

Analyzes:

- Total Sales
- Total Profit
- Total Quantity
- Total Orders

Categories analyzed include:

- Electronics
- Accessories
- Networking
- Storage

---

### 2. Region-Wise Analysis

Compares regions based on:

- Total Sales
- Total Profit
- Number of Orders
- Quantity Sold

Regions include:

- East
- West
- North
- South

---

### 3. Product Performance

Product-level analysis includes:

- Total Sales
- Total Profit
- Orders
- Quantity Sold

The project also identifies:

- Top 5 products by sales
- Top 5 products by profit
- Bottom 5 products by sales

---

### 4. Monthly Sales Analysis

Monthly performance is analyzed using:

- Total Sales
- Total Profit
- Number of Orders

This helps identify sales trends throughout the year.

---

### 5. Customer Performance

Customer-level analysis includes:

- Sales generated
- Profit generated
- Quantity purchased
- Number of orders

The project also identifies the **Top 5 Customers by Sales**.

---

### 6. Salesperson Performance

Salespersons are compared using:

- Total Sales
- Number of Orders
- Quantity Sold
- Total Profit

This allows individual salesperson performance to be evaluated.

---

## 📈 PivotCharts

PivotCharts were created to visually communicate the analytical results.

The charts cover areas such as:

- Category-wise sales
- Category-wise profit
- Product sales
- Regional performance
- Monthly sales trends
- Customer sales
- Salesperson performance
- Gender-wise sales
- Other business performance comparisons

These visualizations make it easier to identify patterns and compare different business segments.

---

## 🛠️ Excel Features Used

This project demonstrates a wide range of Excel features:

### Data Cleaning
- Remove duplicates
- Data validation
- Standardization
- Text functions
- Data quality checks
- Error checking

### Formulas & Functions
- `IF`
- `IFERROR`
- `COUNT`
- `COUNTA`
- `COUNTIF`
- `COUNTIFS`
- `SUM`
- `SUMIF`
- `SUMIFS`
- `AVERAGE`
- `MAX`
- `MIN`
- Text functions
- Lookup functions
- Logical functions

### Data Analysis
- Excel Tables
- Calculated columns
- KPI calculations
- PivotTables
- Value filters
- Sorting and filtering
- Grouping
- Aggregation

### Visualization
- PivotCharts
- Interactive analysis
- Dashboard-oriented visualizations

---

## 📁 Workbook Structure

The Excel workbook is organized into multiple sheets:

```text
Retail_Sales_Analytics.xlsb
│
├── 01_Raw_Data
│   └── Original retail transaction dataset
│
├── 02_Data_Cleaning
│   └── Data quality checks and validation
│
├── 03_Calculations
│   └── Business KPI calculations
│
├── Clean_Data
│   └── Cleaned and validated dataset
│
├── 05_PivotTables
│   └── Business analysis using PivotTables
│
├── 06_PivotCharts
│   └── Visual analysis using PivotCharts
│
└── Dashboard
    └── Dashboard analysis area
```

---

## 🔎 Key Business Insights

Based on the analysis:

- The business generated **₹43.69 million in total sales**.
- Total profit was approximately **₹9.35 million**.
- Overall profit margin was approximately **21.40%**.
- **Electronics** was the strongest product category by both sales and profit.
- **Laptops** were the highest-selling individual product.
- The **West region** generated the highest regional sales.
- Monthly sales varied significantly throughout the year, with **May** recording particularly strong performance.
- Salesperson performance varied considerably, allowing high-performing and lower-performing salespersons to be identified.
- Customer-level analysis highlights the customers contributing the most revenue.

---

## 💡 Business Questions Answered

The project can be used to answer questions such as:

1. What are the total sales and profit generated?
2. What is the overall profit margin?
3. Which product category generates the highest sales?
4. Which category generates the highest profit?
5. Which products are the top performers?
6. Which products have the lowest sales?
7. Which region generates the most revenue?
8. Which months have the highest sales?
9. Who are the top customers by sales?
10. Which salesperson generates the highest sales?
11. Which salesperson generates the highest profit?
12. How does product performance vary across categories?
13. How many units have been sold overall?
14. What is the average order value?
15. What are the highest and lowest order values?

---

## 🧰 Tools & Technologies

**Microsoft Excel**

Key Excel capabilities used:

- Data Cleaning
- Excel Tables
- Formulas
- Lookup Functions
- Conditional Logic
- Data Validation
- PivotTables
- PivotCharts
- KPI Analysis
- Data Visualization
- Business Analysis

---

## 📚 Skills Demonstrated

This project demonstrates practical skills in:

- Data Cleaning
- Data Validation
- Exploratory Data Analysis
- Data Transformation
- KPI Development
- Business Intelligence
- PivotTable Analysis
- Data Visualization
- Trend Analysis
- Customer Analysis
- Product Analysis
- Regional Analysis
- Sales Performance Analysis
- Excel-based Reporting

---

## 🚀 Project Workflow

```text
Raw Data
    ↓
Data Quality Checks
    ↓
Data Cleaning & Standardization
    ↓
Calculated Fields & Validation
    ↓
KPI Calculation
    ↓
PivotTable Analysis
    ↓
PivotCharts
    ↓
Business Insights
```

---

## 📌 Project Purpose

This project was created as a practical **Excel Data Analytics portfolio project** to demonstrate the ability to take a raw business dataset and transform it into structured, validated, and actionable business insights using Microsoft Excel.

It covers the complete workflow expected in a beginner-to-intermediate **Data Analyst / Business Analyst** Excel project.

---

## 👤 Author

**Mainak Bal**

B.Tech — Electronics & Communication Engineering  
Aspiring Data Analyst

### Skills
`Excel` `SQL` `Python` `Pandas` `Power BI` `Data Analysis` `Machine Learning`

---

## ⭐ If you found this project useful

Feel free to explore the workbook, review the analysis, and use the project as a reference for learning Excel-based data analytics.
