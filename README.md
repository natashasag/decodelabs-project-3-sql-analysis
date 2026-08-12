
---

# 3️⃣ Project 3 — SQL Data Analysis

Repository: `decodelabs-project-3-sql-analysis`

# DecodeLabs Project 3 – SQL Data Analysis

## 📌 Project Overview

This project focuses on analyzing an e-commerce dataset using SQL queries.

The objective was to retrieve, filter, sort, group, and aggregate data to answer business-oriented questions and extract meaningful insights.

The project demonstrates the use of fundamental SQL concepts required for data analysis.

---

## 🎯 Objectives

- Retrieve data using SELECT
- Filter records using WHERE
- Sort results using ORDER BY
- Group data using GROUP BY
- Count records using COUNT
- Calculate totals using SUM
- Calculate averages using AVG
- Use HAVING for grouped filtering
- Extract business insights from query results

---

## 🛠️ SQL Concepts Used

SELECT
WHERE
ORDER BY
GROUP BY
COUNT()
SUM()
AVG()
HAVING

📂 Dataset

The project uses an e-commerce/order dataset containing fields such as:

Order ID
Date
Product
Quantity
Unit Price
Total Price
Payment Method
Order Status
Coupon Code


🔍 SQL Analysis
1. SELECT

Retrieved selected columns from the dataset to inspect order information.

Example:

SELECT OrderID, Product, Quantity, TotalPrice
FROM orders;
2. WHERE

Filtered records according to specific conditions.

Example:

SELECT OrderID, Product, TotalPrice
FROM orders
WHERE TotalPrice > 2000;
3. ORDER BY

Sorted records to identify high-value or low-value observations.

Example:

SELECT OrderID, Product, TotalPrice
FROM orders
ORDER BY TotalPrice DESC;
4. GROUP BY + COUNT

Calculated the number of orders for each product.

Example:

SELECT Product, COUNT(*) AS Order_Count
FROM orders
GROUP BY Product
ORDER BY Order_Count DESC;
5. GROUP BY + SUM

Calculated total sales by product.

Example:

SELECT Product, SUM(TotalPrice) AS Total_Sales
FROM orders
GROUP BY Product
ORDER BY Total_Sales DESC;
6. GROUP BY + AVG

Calculated average order value by product.

Example:

SELECT Product, AVG(TotalPrice) AS Average_Order_Value
FROM orders
GROUP BY Product
ORDER BY Average_Order_Value DESC;
7. HAVING

Used HAVING to filter grouped results.

Example:

SELECT Product, COUNT(*) AS Order_Count
FROM orders
GROUP BY Product
HAVING COUNT(*) > 100;


📊 Business Questions Answered

The SQL analysis investigates questions such as:

Which products have the highest number of orders?
Which products generate the highest sales?
What is the average order value by product?
Which orders have unusually high values?
Which order status occurs most frequently?
Which payment method generates the highest sales?
What percentage of total sales comes from each product?


💡 Key Insights

The SQL results were converted into business-oriented observations, including:

Overall order volume
Total sales
Average order value
Top-performing products
Order-status distribution
Payment-method performance
High-value orders


📁 Project Files
├── README.md
├── Project_3_SQL_Data_Analysis.xlsx
├── queries.sql
└── documentation/


🎓 Skills Demonstrated
SQL
Data Extraction
Data Filtering
Data Aggregation
Business Querying
Analytical Thinking
Insight Generation


👩‍💻 Author

Natasha Gundaye

B.Sc. Computer Science | Aspiring Data Analyst

📌 Internship

DecodeLabs – Data Analytics Internship
