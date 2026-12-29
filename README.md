# AdventureWorks Sales & Returns Analysis | Power BI Dashboard

## Project Overview

AdventureWorks Sales & Returns Analysis is an interactive business intelligence project developed using Microsoft Power BI. The main objective of this project is to analyze sales performance, product profitability, customer trends, and product returns to generate meaningful business insights.

This project transforms raw sales and returns data into interactive dashboards that help businesses monitor performance, identify trends, and make data-driven decisions.

## Project Objectives

- Analyze overall sales and profit performance.
- Understand monthly sales trends.
- Identify top-performing products and categories.
- Evaluate product profitability and performance.
- Analyze product returns across territories and categories.
- Identify return trends and frequently returned products.
- Support better business decisions through interactive visualizations.

## Tools & Technologies Used

- **Power BI Desktop** – Dashboard development and data visualization.
- **Power Query Editor** – Data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – Calculated measures and KPIs.
- **Data Modeling** – Relationships between fact and dimension tables.
- **CSV Files** – Source datasets.

## Dashboard Pages

### 1. Sales Overview

This dashboard provides an overall view of business sales performance.

**Key Performance Indicators (KPIs):**
- Total Sales
- Total Profit
- Total Customers
- Profit Margin
- Total Orders

**Visualizations:**
- Monthly Sales Trend
- Sales by Territory
- Sales by Product Category
- Profit by Territory
- Top 10 Products by Profit

### 2. Product Performance

This dashboard focuses on product-level performance, revenue generation, and profitability.

**Key Performance Indicators (KPIs):**
- Product Activation Rate
- Unsold Products
- Revenue per Active Product
- Average Product Cost
- Total Units Sold

**Visualizations:**
  Product Profitability Drivers
  Product Revenue vs Gross Profit
   Revenue Contribution by Subcategory
   Slow-Moving Products (Top 5
### 3. Returns Analysis

This dashboard provides insights into product returns and helps identify return patterns.

**Key Performance Indicators (KPIs):**
- Total Returned Units
- Products Affected
- Territories with Returns
- Average Returns per Product
- Highest Product Returns

**Visualizations:**
- Return Distribution by Territory
- Returned Units vs Target
- Product Category Returns Ranking
- Monthly Returns Trend by Year

## Data Preparation & Modeling

The project involved the following data preparation activities:

1. Imported AdventureWorks datasets in CSV format.
2. Cleaned and transformed the data using Power Query Editor.
3. Removed unnecessary data and prepared the required columns.
4. Created and organized fact and dimension tables.
5. Established relationships between tables using appropriate keys.
6. Created a date dimension for time-based analysis.
7. Developed DAX measures for business KPIs and calculations.

## DAX Measures

DAX was used to create calculated measures for business analysis.

Example:

**Product Activation Rate**

```dax
Product Activation Rate =
DIVIDE(
    [Active Products],
    [Total Products],
    0
)
```

Other measures were developed to calculate total sales, total profit, profit margin, customer count, returned units, and product performance.

## Business Benefits

- Helps monitor overall business performance.
- Identifies profitable and underperforming products.
- Provides insights into sales trends and territory performance.
- Helps understand product return patterns.
- Supports data-driven business decisions.
- Presents complex business data in an easy-to-understand format.

## Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and transformation using Power Query.
- Data modeling and table relationships.
- Creating DAX measures and calculated KPIs.
- Designing interactive Power BI dashboards.
- Working with different charts and visualizations.
- Analyzing business data and generating insights.

## Conclusion

The AdventureWorks Sales & Returns Analysis project demonstrates how Power BI can transform business data into meaningful insights. By combining sales, product performance, and returns analysis into three interactive dashboards, this project provides a comprehensive view of business performance and supports informed decision-making.

