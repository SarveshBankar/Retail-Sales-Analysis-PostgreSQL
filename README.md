# Retail Sales Analysis Using PostgreSQL

**Prepared by:** Sarvesh Bankar

---

## Project Overview

This project uses PostgreSQL to explore retail transaction data and answer practical business questions. The analysis focuses on sales performance, product categories, customer purchasing patterns, monthly revenue, and transaction timing.

---

## Project Objectives

- Inspect the structure and completeness of the retail sales dataset.
- Standardize gender values and identify records with missing information.
- Measure sales and transaction activity by product category and customer group.
- Identify high-value transactions, top-spending customers, and best-selling months.
- Summarize transaction activity by time-of-day shift.

---

## Tools Used

- PostgreSQL
- pgAdmin 4
- SQL

---

## Dataset Description

The `retail_sales` table stores transaction-level retail data, where each row represents a recorded sales transaction identified by `transaction_id`:

- `transaction_id` – Integer identifier for each transaction (Primary Key)
- `sale_date` – Date of the transaction
- `sale_time` – Time of the transaction
- `customer_id` – Identifier for the customer
- `gender` – Customer gender (`M`/`F` standardized to `Male`/`Female`)
- `age` – Customer age, where available
- `category` – Product category (`Clothing`, `Beauty`, `Electronics`)
- `price_per_unit` – Price charged for one unit
- `quantity` – Number of units recorded
- `cogs` – Cost of goods sold
- `total_sale` – Total sale amount for the transaction

---

## SQL Concepts Used

- `CREATE TABLE`, `DROP TABLE IF EXISTS`, `PRIMARY KEY`
- `SELECT`, `WHERE`, `DISTINCT`, `ORDER BY`, `LIMIT`
- `DELETE`, `UPDATE`, `IS NULL`
- `TO_DATE`, `EXTRACT`, `CASE WHEN`
- `GROUP BY`, `HAVING`
- `SUM`, `AVG`, `ROUND`, `COUNT`, `COUNT(DISTINCT)`
- Common Table Expressions (`WITH`) and Window Functions (`RANK() OVER`)

---

## Data Cleaning

- Imported `sale_date` values from `DD-MM-YYYY` format as `TEXT` and converted them to `DATE` using `TO_DATE`.
- Checked all columns for missing (`NULL`) values.
- Removed rows containing `NULL` values across the selected fields.
- Standardized gender labels from `M`/`F` to `Male`/`Female`.
- Verified the cleaned table before running analysis queries.

---

## Business Questions

1. Sales on November 5, 2022.
2. Clothing transactions with quantity greater than 2 in November 2022.
3. Sales revenue and transaction count by category.
4. Average age of Beauty customers.
5. Transactions with total sales of 1,000 or more.
6. Transaction count by gender and category.
7. Best-selling month in each year.
8. Top five customers by total sales.
9. Unique customers by category.
10. Transactions by time-of-day shift (Morning, Afternoon, Evening).

---

## Additional Validation

The project also includes validation queries to:

- Count total records.
- Calculate overall sales.
- Check duplicate transaction IDs.

---

## Key Findings

- Electronics generated the highest total sales (`313,810`), followed by Clothing (`311,070`) and Beauty (`286,840`).
- The average age of Beauty customers was **40.39 years**.
- Customer ID **3** recorded the highest cumulative purchases (`38,440`).
- December was the highest-sales month in both years included in the analysis (`72,880` in 2022 and `69,145` in 2023).
- The Evening shift recorded the largest number of transactions (`1,062`).
- Clothing had the highest number of unique customers (`149`).
- Transaction counts varied across gender and product categories, supporting further customer behavior analysis.

---

## Business Value

This analysis helps businesses:

- Compare sales performance across product categories.
- Understand customer demographics.
- Identify high-value customers for retention strategies.
- Recognize seasonal sales trends for inventory planning.
- Improve staffing decisions using transaction timing.
- Evaluate customer reach across product categories.
- Support business decisions using SQL-based analysis.

---

## Conclusion

This project demonstrates how PostgreSQL can be used to clean, organize, and analyze retail sales data. The analysis provides insights into category performance, customer demographics, top customers, seasonal trends, and transaction timing, helping support marketing, inventory, and operational planning. Additional analysis would be required to determine the underlying causes of these observed patterns.
