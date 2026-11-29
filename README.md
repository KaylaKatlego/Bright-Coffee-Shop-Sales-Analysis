# ☕ Bright Coffee Shop Sales Analysis

## Project Overview

This project analyses transactional sales data for **Bright Coffee Shop** to identify sales trends, product performance, peak trading periods, and store-level performance.

The analysis was completed using **SQL, Databricks, Microsoft Excel, Looker Studio, and Power BI**, with each platform used to explore a different area of the business.

The main objective was to turn raw transaction data into meaningful business insights that can support decisions around product performance, staffing, inventory, promotions, and store operations.

---

## Business Questions

The analysis focused on the following questions:

- How is the business performing overall?
- Which products and product categories generate the most revenue?
- Which products sell the most units?
- What times of the day generate the highest sales?
- Which days perform best?
- How does performance differ across store locations?
- What opportunities exist to improve sales and operational planning?

---

## Dataset

The dataset contains **149,116 transaction records** covering the period:

**January 2023 – June 2023**

Key fields include:

- Transaction ID
- Transaction Date
- Transaction Time
- Transaction Quantity
- Store Location
- Product Category
- Product Type
- Product Detail
- Unit Price

---

## Data Preparation

The raw dataset was cleaned and transformed in **Databricks using SQL**.

The main preparation steps included:

- Standardising `unit_price`
- Calculating revenue using:

  `Total Amount = Unit Price × Transaction Quantity`

- Extracting day and month information from transaction dates
- Extracting hour of day from transaction time
- Classifying transactions as **Weekday or Weekend**
- Creating 3-hour time buckets
- Creating customer-friendly time periods such as Morning, Late Morning, Afternoon and Evening
- Checking for missing values and duplicate transactions

The final cleaned dataset contained **149,116 records with no missing values or duplicate transaction IDs**.

---

# Dashboard Analysis

## 📊 Excel — Executive Overview

Excel was used to provide a high-level overview of business performance.

The dashboard focuses on:

- Total Revenue
- Total Transactions
- Total Units Sold
- Average Transaction Value
- Monthly Revenue Trend
- Revenue by Product Category
- Revenue by Store
- Weekday vs Weekend performance

This dashboard provides management with a quick view of overall business performance.

---

## ⏰ Looker Studio — Sales Timing Analysis

Looker Studio was used to analyse **when customers are buying**.

### Key Findings

- **Peak Sales Period:** 09:00–11:59
- **Peak Sales Hour:** 10:00–11:00
- **Best Sales Day:** Monday
- **Highest-demand period:** Late Morning

The **09:00–11:59** period generated approximately **R220K in revenue**, making late morning the strongest trading period.

The dashboard also compares:

- Revenue by time bucket
- Units sold by time period
- Sales by day of the week
- Revenue distribution across different periods of the day

Filters allow the analysis to be explored by store, month, product category and weekday/weekend classification.

---

## 🛒 Databricks — Product Performance

Databricks was used for deeper product-level analysis.

### Key Findings

- **Products analysed:** 80
- **Top product by revenue:** Sustainably Grown Organic Lg
- **Top product revenue:** approximately R21.15K
- **Top product by units sold:** Earl Grey Rg
- **Top product category:** Coffee
- **Coffee category revenue:** approximately R269.95K

The dashboard includes:

- Top products by revenue
- Revenue vs units sold analysis
- Product performance summary
- Product category performance by store

A product performance table was also created to compare:

- Units sold
- Total revenue
- Number of transactions
- Average unit price
- Revenue per unit

This helped distinguish between high-volume products and products that generate higher revenue.

---

## 🏪 Power BI — Store Performance & Sales Drivers

Power BI was used to analyse **where sales are generated and what drives store performance**.

### Key Findings

- **Top-performing store:** Hell's Kitchen
- **Top store revenue:** approximately R236.51K
- **Average revenue per store:** approximately R232.94K
- **Top category at the leading store:** Coffee

The dashboard includes:

- Store Revenue vs Units Sold
- Category Mix by Store
- Store × Product Category Matrix
- Revenue vs Sales Volume by Store and Product Category

The analysis shows that revenue across the three locations is relatively close, while product mix and category performance provide additional insight into what drives each store.

---

# Key Business Insights

### 1. Late morning is the strongest trading period

Sales are concentrated during the morning and late-morning periods, with **09:00–11:59 generating the highest revenue**.

This period should therefore receive particular attention when planning staffing, stock availability and promotional activity.

### 2. Coffee is the strongest product category

Coffee generates the highest overall category revenue and remains an important revenue driver across store locations.

### 3. Revenue and sales volume should be analysed together

The highest-selling product by units is not necessarily the highest revenue-generating product.

This highlights the importance of considering both **customer demand and product value** when evaluating product performance.

### 4. Store performance is relatively balanced

Revenue is distributed fairly closely across the three Bright Coffee locations.

However, analysing product-category performance by store reveals differences in product mix that can support location-specific decisions.

### 5. Product performance varies significantly

Some products generate strong revenue because of high sales volume, while others generate value despite selling fewer units.

This creates opportunities for targeted promotions, stock optimisation and product-level decision-making.

---

# Recommendations

Based on the analysis, Bright Coffee Shop could:

- Ensure sufficient stock and staffing during the **09:00–11:59 peak period**
- Maintain strong availability of high-performing coffee products
- Use targeted promotions to improve demand for weaker-performing products
- Review low-volume products to determine whether they require promotion, repositioning or reduced inventory
- Tailor product and inventory planning to individual store demand
- Use high-performing products for bundles or cross-selling opportunities
- Continue monitoring revenue and unit sales together rather than relying on a single performance measure

---

# Tools & Technologies

| Tool | Purpose |
|------|---------|
| **SQL** | Data cleaning, transformation and aggregation |
| **Databricks** | Data processing and product analysis |
| **Microsoft Excel** | Executive sales dashboard and PivotTable analysis |
| **Looker Studio** | Sales timing and customer buying-pattern analysis |
| **Power BI** | Store performance and sales-driver analysis |
| **PowerPoint** | Presentation of findings and recommendations |

---

# Project Structure

```text
Bright-Coffee-Shop-Sales-Analysis/
│
├── Data/
│   ├── Raw_Data
│   └── Cleaned_Data
│
├── SQL/
│   └── Bright_Coffee_Data_Cleaning.sql
│
├── Excel/
│   └── Bright_Coffee_Executive_Dashboard.xlsx
│
├── Databricks/
│   └── Product_Performance_Dashboard
│
├── Looker_Studio/
│   └── Sales_Timing_Dashboard.pdf
│
├── Power_BI/
│   └── Bright_Coffee_PBI_Dashboard.pdf
│
├── Presentation/
│   └── Bright_Coffee_CEO_Presentation.pptx
│
└── README.md
