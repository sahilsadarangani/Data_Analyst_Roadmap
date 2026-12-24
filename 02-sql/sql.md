# SQL for Data Analytics

## Relational database foundations
A database stores related information in tables. A primary key uniquely identifies a row; a foreign key links a row to another table. Understand table grain before joining: one row per order, order line, customer or payment.

## Query building blocks
```sql
SELECT
    category,
    SUM(net_sales) AS revenue,
    COUNT(DISTINCT order_id) AS orders
FROM sales
WHERE order_date >= DATE '2026-01-01'
GROUP BY category
HAVING SUM(net_sales) > 0
ORDER BY revenue DESC;
```

Learn SELECT, aliases, DISTINCT, WHERE, IN, BETWEEN, LIKE, IS NULL, ORDER BY, LIMIT/TOP, CASE, GROUP BY, HAVING, aggregate functions and date/string functions. Date literal and LIMIT syntax vary by database.

## Joins
- INNER JOIN: only matching rows.
- LEFT JOIN: all left rows, matching right values where available.
- RIGHT/FULL JOIN: supported by many, but not all, engines.
- CROSS JOIN: every combination; use carefully.

Always check row counts before and after joins. Joining two one-to-many tables can multiply rows and inflate sums. Aggregate at the correct grain before joining where appropriate.

## CTEs, subqueries and window functions
```sql
WITH monthly_sales AS (
    SELECT
        DATE_TRUNC('month', order_date) AS month,
        SUM(net_sales) AS revenue
    FROM sales
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month) AS previous_month
FROM monthly_sales
ORDER BY month;
```

Practise ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD and running totals with OVER(PARTITION BY ... ORDER BY ...). Syntax such as DATE_TRUNC differs across engines.

## Analyst question bank
1. What is total revenue by month?
2. Which product categories contribute most revenue?
3. Which customers have placed more than one order?
4. What is the average order value?
5. Which products rank highest within each category?
6. What is month-over-month growth?
7. Which customers have not ordered in the last 90 days?
8. What share of orders use each payment method?

## Data quality checks
Check duplicate primary keys, orphan foreign keys, nulls in required fields, impossible dates, negative values and unexpected categories. Use COUNT(*) and COUNT(DISTINCT key) to validate grain.

## Practice
Use a small relational retail dataset with customers, orders, order_items and products. Save each question, SQL query, expected grain and a plain-English interpretation. State which SQL engine you use (PostgreSQL, MySQL, SQL Server, SQLite, etc.).
