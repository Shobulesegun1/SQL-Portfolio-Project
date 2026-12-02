# Inventory & Replenishment Analysis Using SQL Server

## Project Overview
This project analyses inventory levels and product sales across three retail store locations using Microsoft SQL Server.

The goal is to help management identify products that require urgent replenishment, monitor products with low sales activity, and understand product sales contributions.

## Business Problem
Management needs a clear view of inventory levels and sales performance across its branches to answer questions such as:

- Which products require urgent restocking?
- Which products should be monitored?
- Which store-product combinations recorded no sales?
- Which products contributed most to total units sold?

## Database Structure
The project uses four tables:

- `IC_Stores` – Store names and regions.
- `IC_Products` – Product names and categories.
- `IC_Inventory` – Current stock levels by store and product.
- `IC_StoreProductSales` – Product sales transactions.

## SQL Skills Demonstrated
- SELECT, WHERE and ORDER BY
- INNER JOIN and LEFT JOIN
- GROUP BY and aggregate functions
- COUNT(DISTINCT)
- CASE WHEN
- COALESCE
- Date filtering
- IS NULL
- Window functions using SUM() OVER()
- CAST and decimal formatting

## Key Findings

### 1. Inventory Replenishment
The analysis covered 15 store-product combinations:

- 2 products were classified as URGENT REORDER.
- 5 products were classified as REVIEW STOCK.
- 8 products were classified as STOCK OK.

Ikeja Central and Ibadan City both required urgent laptop replenishment.

### 2. Zero-Sales Investigation
Six store-product combinations recorded no sales during October 2026.

These combinations held a combined stock of 92 units, making them candidates for further investigation.

### 3. Product Sales Performance
Total units sold across the five products in October were 61.

| Product | Units Sold |
|---|---:|
| Laptop | 25 |
| Wireless Mouse | 13 |
| Keyboard | 9 |
| Office Chair | 9 |
| Printer | 5 |

### 4. Product Sales Contribution
Laptop contributed 40.98% of total units sold, making it the highest-selling product by unit volume.

Wireless Mouse followed with 21.31%.

## Business Recommendations

1. Prioritise laptop replenishment at Ikeja Central and Ibadan City.
2. Monitor the five products classified as REVIEW STOCK.
3. Investigate the six store-product combinations with zero October sales before making additional purchasing decisions.
4. Monitor product sales contribution and inventory levels regularly to support better stock management.

## Tools Used
- Microsoft SQL Server
- SQL Server Management Studio (SSMS)

## Conclusion
This project demonstrates how SQL can be used to transform retail inventory and sales data into actionable business insights that support replenishment planning, inventory monitoring and product performance evaluation.
