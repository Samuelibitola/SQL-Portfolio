# SQL-Portfolio
# 🗂️ SQL Portfolio


A curated set of SQL problems and solutions showing joins, aggregations, window functions, and case studies.


## Topics
- Filtering & Sorting
- Aggregations (SUM, AVG, COUNT)
- Joins (INNER, LEFT)
- Window Functions (ROW_NUMBER, RANK)
- CTEs & Subqueries


## Example Snippets
```sql
-- Top 5 products by revenue
SELECT product_id, SUM(price*quantity) AS revenue
FROM sales
GROUP BY product_id
ORDER BY revenue DESC
LIMIT 5;

-- Customer order frequency
SELECT customer_id, COUNT(*) AS orders
FROM orders
GROUP BY customer_id;
