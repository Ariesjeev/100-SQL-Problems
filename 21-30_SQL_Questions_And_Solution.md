<a id="q21"></a>

## Q21. Assign a unique row number to employees based on salary (highest first) within each department; break ties by emp_id.

**Pattern:** `ROW_NUMBER()` with a tie-breaker &nbsp;|&nbsp; **Status:** ❌ Wrong or incomplete

**Tables**

```text
Tables: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
        departments (dept_id, dept_name, location)
```

**Expected Output**

```text
+-------------+-----------------+--------+---------+
| dept_name   | emp_name        | salary | row_num |
+-------------+-----------------+--------+---------+
| Engineering | Ishaan Malhotra | 185000 | 1       |
| Engineering | Priya Sharma    | 180000 | 2       |
| Engineering | Rohan Das       | 150000 | 3       |
| Engineering | Aman Verma      | 150000 | 4       |
| Engineering | Kavya Reddy     | 120000 | 5       |
| Engineering | Sneha Joshi     | 120000 | 6       |
| Engineering | Karan Singh     | 95000  | 7       |
| Engineering | Tanya Kapoor    | 70000  | 8       |
| Finance     | Meera Iyer      | 130000 | 1       |
| Finance     | Suresh Pandey   | 130000 | 2       |
| Finance     | Divya Rao       | 98000  | 3       |
| Finance     | Harish Kulkarni | 98000  | 4       |
| HR          | Sanjay Rao      | 95000  | 1       |
| HR          | Lakshmi Menon   | 60000  | 2       |
| Marketing   | Neha Gupta      | 110000 | 1       |
| Marketing   | Aditya Narayan  | 90000  | 2       |
| Marketing   | Simran Kaur     | 90000  | 3       |
| Marketing   | Varun Bhatia    | 65000  | 4       |
| Operations  | Vikram Mehta    | 250000 | 1       |
| Operations  | Manoj Tiwari    | 75000  | 2       |
| Operations  | Rekha Saxena    | 68000  | 3       |
| Sales       | Anjali Sen      | 125000 | 1       |
| Sales       | Arjun Nair      | 120000 | 2       |
| Sales       | Rahul Bose      | 85000  | 3       |
| Sales       | Deepak Yadav    | 85000  | 4       |
| Sales       | Pooja Pillai    | 72000  | 5       |
| Sales       | Farhan Ali      | 72000  | 6       |
| Sales       | Nikhil Jain     | 60000  | 7       |
+-------------+-----------------+--------+---------+
```

### 💡 Approach

`ROW_NUMBER()` per department ordered by `salary DESC, emp_id`. The question asks for ties to be broken by `emp_id`, so that column must be in the window `ORDER BY`.

### ✍️ My Solution

```sql
WITH employee_department AS (SELECT d.dept_name, d.dept_id, e.emp_name, e.salary
FROM employees e
JOIN departments d
ON e.dept_id = d.dept_id )

SELECT *,
ROW_NUMBER() OVER(PARTITION BY dept_id ORDER BY salary DESC) AS row_num
FROM employee_department
ORDER BY dept_name, row_num;
```

### 🔍 Review

Missing `emp_id` in the window order. Divya Rao and Harish Kulkarni both earn 98000, and this run numbered them 4 and 3 instead of 3 and 4.

### ⚡ Optimised Solution

```sql
SELECT d.dept_name, e.emp_name, e.salary,
       ROW_NUMBER() OVER (PARTITION BY e.dept_id
                          ORDER BY e.salary DESC, e.emp_id) AS row_num
FROM employees e
JOIN departments d ON d.dept_id = e.dept_id
ORDER BY d.dept_name, row_num;
```

**Why it's better:** `emp_id` in the window order applies the tie-break the question asks for.

[⬆ Back to contents](#-contents)

---

<a id="q22"></a>

## Q22. Find the median salary of employees in each department.

**Pattern:** Median with `ROW_NUMBER()` + `COUNT() OVER` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
        departments (dept_id, dept_name, location)
```

**Expected Output**

```text
+-------------+---------------+
| dept_name   | median_salary |
+-------------+---------------+
| Engineering | 135000.00     |
| Finance     | 114000.00     |
| HR          | 77500.00      |
| Marketing   | 90000.00      |
| Operations  | 75000.00      |
| Sales       | 85000.00      |
+-------------+---------------+
```

### 💡 Approach

Number rows by salary inside each department and count the rows. The median is the middle row (odd count) or the average of the two middle rows (even count). `FLOOR((n+1)/2)` and `FLOOR((n+2)/2)` give both middle positions, and they are the same position when `n` is odd.

### ✍️ My Solution

```sql
WITH employee_department AS (SELECT d.dept_id, d.dept_name, e.salary
FROM employees e
JOIN departments d
ON e.dept_id = d.dept_id ),
ranked_employees AS(
	SELECT *,
	ROW_NUMBER() OVER(PARTITION BY dept_id ORDER BY salary) AS ranking,
	COUNT(*) OVER(PARTITION BY dept_id) AS total
	FROM employee_department
)

SELECT dept_id, dept_name, ROUND(AVG(salary), 2) AS median_salary
FROM ranked_employees
WHERE ranking IN(
	FLOOR((total + 1) / 2),
	FLOOR((total + 2) / 2)
)
GROUP BY dept_id, dept_name;
```

### 🔍 Review

Correct, and a strong answer: MySQL has no `MEDIAN()` or `PERCENTILE_CONT`, so this pattern is what interviewers expect.

[⬆ Back to contents](#-contents)

---

<a id="q23"></a>

## Q23. Find customers who placed more than 3 orders.

**Pattern:** `GROUP BY` + `HAVING` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: orders (order_id, customer_id, order_date, status, amount, coupon_code, expected_delivery_date, delivered_date)
        customers (customer_id, customer_name, region, signup_date)
```

**Expected Output**

```text
+-------------+---------------+-------------+
| customer_id | customer_name | order_count |
+-------------+---------------+-------------+
| 1           | Amit Sharma   | 19          |
| 2           | Bhavna Patel  | 9           |
| 3           | Chetan Reddy  | 6           |
| 4           | Divya Nair    | 5           |
| 5           | Esha Kapoor   | 5           |
| 16          | Pallavi Singh | 5           |
| 11          | Kiran Desai   | 4           |
| 12          | Lata Joshi    | 4           |
| 13          | Mohit Gupta   | 4           |
+-------------+---------------+-------------+
```

### 💡 Approach

Count orders per customer and keep counts above 3.

### ✍️ My Solution

```sql
SELECT c.customer_id, c.customer_name, COUNT(*) order_count
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name
HAVING COUNT(*) > 3;
```

### 🔍 Review

Correct.

[⬆ Back to contents](#-contents)

---

<a id="q24"></a>

## Q24. Find the month with the highest revenue in each year.

**Pattern:** Top-1 per group (year) &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Table: orders (order_id, customer_id, order_date, status, amount, coupon_code, expected_delivery_date, delivered_date)
```

**Expected Output**

```text
+------+---------+---------+
| year | month   | revenue |
+------+---------+---------+
| 2023 | 2023-11 | 67000   |
| 2024 | 2024-12 | 82100   |
+------+---------+---------+
```

### 💡 Approach

Aggregate revenue per month, then rank months within each year and keep rank 1.

### ✍️ My Solution

```sql
WITH monthly_revenue AS (SELECT YEAR(order_date) AS year, DATE_FORMAT(order_date, "%Y-%m") AS month, SUM(amount) AS revenue
FROM orders
GROUP BY YEAR(order_date), DATE_FORMAT(order_date, "%Y-%m"))

SELECT *
FROM
(SELECT *,
DENSE_RANK() OVER(PARTITION BY year ORDER BY revenue DESC) AS ranking
FROM monthly_revenue) t
WHERE ranking = 1;
```

### 🔍 Review

Correct.

[⬆ Back to contents](#-contents)

---

<a id="q25"></a>

## Q25. Find pairs of employees who have the same salary. Display both employee names (each pair once).

**Pattern:** Self-join pairs, `a.id < b.id` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Table: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
```

**Expected Output**

```text
+----------------+-----------------+--------+
| employee_1     | employee_2      | salary |
+----------------+-----------------+--------+
| Rohan Das      | Aman Verma      | 150000 |
| Meera Iyer     | Suresh Pandey   | 130000 |
| Arjun Nair     | Kavya Reddy     | 120000 |
| Arjun Nair     | Sneha Joshi     | 120000 |
| Kavya Reddy    | Sneha Joshi     | 120000 |
| Divya Rao      | Harish Kulkarni | 98000  |
| Sanjay Rao     | Karan Singh     | 95000  |
| Aditya Narayan | Simran Kaur     | 90000  |
| Rahul Bose     | Deepak Yadav    | 85000  |
| Pooja Pillai   | Farhan Ali      | 72000  |
| Nikhil Jain    | Lakshmi Menon   | 60000  |
+----------------+-----------------+--------+
```

### 💡 Approach

Join employees to themselves on equal salary. `e1.emp_id < e2.emp_id` removes self-pairs and keeps each pair once (A-B but not B-A).

### ✍️ My Solution

```sql
SELECT e1.emp_name AS employee_1, e2.emp_name AS employee_2, e1.salary
FROM employees e1
JOIN employees e2
ON e1.salary = e2.salary AND e1.emp_id < e2.emp_id
ORDER BY e1.salary DESC;
```

### 🔍 Review

Correct.

[⬆ Back to contents](#-contents)

---

<a id="q26"></a>

## Q26. Find the second-highest salary in each department (DENSE_RANK; show every employee who has it).

**Pattern:** Nth per group, `DENSE_RANK()` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
        departments (dept_id, dept_name, location)
```

**Expected Output**

```text
+-------------+-----------------+--------+
| dept_name   | emp_name        | salary |
+-------------+-----------------+--------+
| Engineering | Priya Sharma    | 180000 |
| Finance     | Divya Rao       | 98000  |
| Finance     | Harish Kulkarni | 98000  |
| HR          | Lakshmi Menon   | 60000  |
| Marketing   | Aditya Narayan  | 90000  |
| Marketing   | Simran Kaur     | 90000  |
| Operations  | Manoj Tiwari    | 75000  |
| Sales       | Arjun Nair      | 120000 |
+-------------+-----------------+--------+
```

### 💡 Approach

`DENSE_RANK()` per department, keep rank 2. Departments with one distinct salary simply drop out.

### ✍️ My Solution

```sql
WITH employee_department AS (SELECT d.dept_id, d.dept_name, e.emp_name, e.salary
FROM employees e
JOIN departments d
ON e.dept_id = d.dept_id )

SELECT *
FROM
(SELECT *,
DENSE_RANK() OVER(PARTITION BY dept_id ORDER BY salary DESC) AS ranking
FROM employee_department) t
WHERE ranking = 2
ORDER BY dept_name;
```

### 🔍 Review

Correct.

[⬆ Back to contents](#-contents)

---

<a id="q27"></a>

## Q27. Find employees whose names start with 'A' and end with 'n'.

**Pattern:** `LIKE` patterns &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Table: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
```

**Expected Output**

```text
+--------+----------------+
| emp_id | emp_name       |
+--------+----------------+
| 15     | Anjali Sen     |
| 20     | Aditya Narayan |
| 30     | Ayaan Khan     |
+--------+----------------+
```

### 💡 Approach

`'A%n'` = starts with A, ends with n. With MySQL's default case-insensitive collation this also matches lowercase `a...N`. Use `LIKE BINARY 'A%n'` if case must match.

### ✍️ My Solution

```sql
SELECT emp_id, emp_name
FROM employees
WHERE emp_name LIKE 'A%n';
```

### 🔍 Review

Correct.

[⬆ Back to contents](#-contents)

---

<a id="q28"></a>

## Q28. Find customers who placed orders in every month of 2024.

**Pattern:** Relational division by month count &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: orders (order_id, customer_id, order_date, status, amount, coupon_code, expected_delivery_date, delivered_date)
        customers (customer_id, customer_name, region, signup_date)
```

**Expected Output**

```text
+-------------+---------------+
| customer_id | customer_name |
+-------------+---------------+
| 1           | Amit Sharma   |
+-------------+---------------+
```

### 💡 Approach

Filter to 2024, group by customer and keep those with `COUNT(DISTINCT MONTH(order_date)) = 12`.

### ✍️ My Solution

```sql
SELECT c.customer_id, c.customer_name, COUNT(DISTINCT MONTH(order_date)) AS total_month_orders
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id
WHERE YEAR(order_date) = 2024
GROUP BY c.customer_id, c.customer_name
HAVING COUNT(DISTINCT MONTH(order_date)) = 12;
```

### 🔍 Review

Correct. A small improvement: `order_date >= '2024-01-01' AND order_date < '2025-01-01'` instead of `YEAR(order_date) = 2024` lets MySQL use an index on `order_date`.

[⬆ Back to contents](#-contents)

---

<a id="q29"></a>

## Q29. Calculate the month-over-month revenue growth percentage.

**Pattern:** `LAG()` growth % &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Table: orders (order_id, customer_id, order_date, status, amount, coupon_code, expected_delivery_date, delivered_date)
```

**Expected Output**

```text
+---------+---------+--------------+------------+
| month   | revenue | prev_revenue | growth_pct |
+---------+---------+--------------+------------+
| 2023-01 | 63600   | NULL         | NULL       |
| 2023-02 | 36000   | 63600        | -43.40     |
| 2023-03 | 10000   | 36000        | -72.22     |
| 2023-04 | 13600   | 10000        | 36.00      |
| 2023-05 | 5500    | 13600        | -59.56     |
| 2023-06 | 6000    | 5500         | 9.09       |
| 2023-07 | 30000   | 6000         | 400.00     |
| 2023-08 | 5000    | 30000        | -83.33     |
| 2023-09 | 63600   | 5000         | 1172.00    |
| 2023-10 | 26000   | 63600        | -59.12     |
| 2023-11 | 67000   | 26000        | 157.69     |
| 2023-12 | 36900   | 67000        | -44.93     |
| 2024-01 | 32400   | 36900        | -12.20     |
| 2024-02 | 66000   | 32400        | 103.70     |
| 2024-03 | 18800   | 66000        | -71.52     |
| 2024-04 | 5600    | 18800        | -70.21     |
| 2024-05 | 47400   | 5600         | 746.43     |
| 2024-06 | 9000    | 47400        | -81.01     |
| 2024-07 | 44200   | 9000         | 391.11     |
| 2024-08 | 66800   | 44200        | 51.13      |
| 2024-09 | 34800   | 66800        | -47.90     |
| 2024-10 | 67800   | 34800        | 94.83      |
| 2024-11 | 48500   | 67800        | -28.47     |
| 2024-12 | 82100   | 48500        | 69.28      |
+---------+---------+--------------+------------+
```

### 💡 Approach

Monthly revenue, then `LAG(revenue)` for the previous month and `(cur - prev) / prev * 100`. The first month has no previous value, so the growth is `NULL`.

### ✍️ My Solution

```sql
WITH monthly_revenue AS (SELECT DATE_FORMAT(order_date, '%Y-%m') AS month, SUM(amount) AS revenue
FROM orders
GROUP BY DATE_FORMAT(order_date, '%Y-%m')),
previous_month_sales AS(
	SELECT *,
	LAG(revenue) OVER(ORDER BY month) AS prev_revenue
	FROM monthly_revenue
)

SELECT *,
ROUND((revenue - prev_revenue) / prev_revenue * 100.0, 2) AS growth_pct
FROM previous_month_sales;
```

### 🔍 Review

Correct.

[⬆ Back to contents](#-contents)

---

<a id="q30"></a>

## Q30. Find the top 2 highest-revenue products in each category.

**Pattern:** Top-N per group after aggregation &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: order_items (order_item_id, order_id, product_id, quantity, unit_price)
        products (product_id, product_name, category, price)
```

**Expected Output**

```text
+-------------+--------------+---------+--------------+
| category    | product_name | revenue | revenue_rank |
+-------------+--------------+---------+--------------+
| Books       | SQL Handbook | 9900    | 1            |
| Books       | Python Guide | 7700    | 2            |
| Clothing    | Jacket       | 21000   | 1            |
| Clothing    | Jeans        | 18000   | 2            |
| Electronics | Laptop       | 420000  | 1            |
| Electronics | Smartphone   | 240000  | 2            |
| Furniture   | Study Table  | 60000   | 1            |
| Furniture   | Office Chair | 40000   | 2            |
+-------------+--------------+---------+--------------+
```

### 💡 Approach

Revenue per product, `DENSE_RANK()` inside each category, keep ranks 1 and 2.

### ✍️ My Solution

```sql
WITH products_revenue AS (SELECT p.product_id, p.product_name, p.category, SUM(oi.quantity * oi.unit_price) AS revenue
FROM products p
JOIN order_items oi
ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name, p.category ),
ranked_product AS (
	SELECT *,
	DENSE_RANK() OVER(PARTITION BY category ORDER BY revenue DESC) AS ranking
	FROM products_revenue
)

SELECT *
FROM ranked_product
WHERE ranking <= 2
ORDER BY category;
```

### 🔍 Review

Correct.

[⬆ Back to contents](#-contents)

---
