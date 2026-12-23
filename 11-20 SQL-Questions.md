<a id="q11"></a>

## Q11. Find the highest-paid employee in each department (show all in case of a tie).

**Pattern:** Top-1 per group with ties &nbsp;|&nbsp; **Status:** ✅ Correct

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
| Engineering | Ishaan Malhotra | 185000 |
| Finance     | Meera Iyer      | 130000 |
| Finance     | Suresh Pandey   | 130000 |
| HR          | Sanjay Rao      | 95000  |
| Marketing   | Neha Gupta      | 110000 |
| Operations  | Vikram Mehta    | 250000 |
| Sales       | Anjali Sen      | 125000 |
+-------------+-----------------+--------+
```

### 💡 Approach

Use `DENSE_RANK()` (or `RANK()`) per department and keep rank 1. Both keep ties at the top; `ROW_NUMBER()` would not.

### ✍️ My Solution

```sql
WITH employees_department AS (SELECT d.dept_name, d.dept_id, e.emp_name, e.salary
FROM employees e
JOIN departments d
ON e.dept_id = d.dept_id )

SELECT dept_name, emp_name, salary
FROM
(SELECT *,
DENSE_RANK() OVER(PARTITION BY dept_id ORDER BY salary DESC) AS ranking
FROM employees_department) t
WHERE ranking = 1
ORDER BY dept_name;
```

### 🔍 Review

Correct. Alternative without windows: `WHERE (dept_id, salary) IN (SELECT dept_id, MAX(salary) FROM employees GROUP BY dept_id)`.

[⬆ Back to contents](#-contents)

---

<a id="q12"></a>

## Q12. Calculate the percentage contribution of each product to total revenue (revenue = quantity * unit_price from order_items).

**Pattern:** Share of total: `SUM() OVER ()` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: order_items (order_item_id, order_id, product_id, quantity, unit_price)
        products (product_id, product_name, category, price)
Revenue Percentage = (Product Revenue / Total Revenue) * 100
```

**Expected Output**

```text
+--------------+---------+--------------+
| product_name | revenue | pct_of_total |
+--------------+---------+--------------+
| Laptop       | 420000  | 47.37        |
| Smartphone   | 240000  | 27.07        |
| Study Table  | 60000   | 6.77         |
| Office Chair | 40000   | 4.51         |
| Headphones   | 33000   | 3.72         |
| Jacket       | 21000   | 2.37         |
| Bookshelf    | 18000   | 2.03         |
| Jeans        | 18000   | 2.03         |
| T-Shirt      | 12600   | 1.42         |
| SQL Handbook | 9900    | 1.12         |
| Python Guide | 7700    | 0.87         |
| Mouse        | 6400    | 0.72         |
+--------------+---------+--------------+
```

### 💡 Approach

Aggregate revenue per product, then divide by `SUM(revenue) OVER ()`, the grand total repeated on every row. This avoids a second scan or a cross join.

### ✍️ My Solution

```sql
WITH product_revenue AS (SELECT p.product_id, p.product_name,
SUM(oi.quantity * oi.unit_price) AS revenue
FROM products p
JOIN order_items oi
ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name)

SELECT *,
ROUND(revenue / SUM(revenue) OVER() * 100.0, 2) AS pct_of_total
FROM product_revenue;
```

### 🔍 Review

Correct. Add `ORDER BY revenue DESC` to match the expected order.

[⬆ Back to contents](#-contents)

---

<a id="q13"></a>

## Q13. Find employees whose salary is greater than the company's average salary.

**Pattern:** Scalar subquery vs aggregate &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Table: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
```

**Expected Output**

```text
+-----------------+--------+
| emp_name        | salary |
+-----------------+--------+
| Vikram Mehta    | 250000 |
| Ishaan Malhotra | 185000 |
| Priya Sharma    | 180000 |
| Aman Verma      | 150000 |
| Rohan Das       | 150000 |
| Meera Iyer      | 130000 |
| Suresh Pandey   | 130000 |
| Anjali Sen      | 125000 |
| Arjun Nair      | 120000 |
| Kavya Reddy     | 120000 |
| Sneha Joshi     | 120000 |
| Neha Gupta      | 110000 |
+-----------------+--------+
```

### 💡 Approach

Compute the company average once in a subquery and compare each salary to it. You cannot write `WHERE salary > AVG(salary)` directly because aggregates are not allowed in `WHERE`.

### ✍️ My Solution

```sql
SELECT emp_name, salary
FROM employees
WHERE salary > (
SELECT AVG(salary) AS company_average_salary
FROM employees
);
```

### 🔍 Review

Correct.

[⬆ Back to contents](#-contents)

---

<a id="q14"></a>

## Q14. Find the number of orders placed by each customer, including customers with zero orders.

**Pattern:** `LEFT JOIN` + `COUNT(col)` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: customers (customer_id, customer_name, region, signup_date)
        orders (order_id, customer_id, order_date, status, amount, coupon_code, expected_delivery_date, delivered_date)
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
| 6           | Farah Khan    | 2           |
| 7           | Gopal Iyer    | 2           |
| 8           | Harsh Vardhan | 2           |
| 9           | Isha Malik    | 2           |
| 10          | Jatin Arora   | 2           |
| 11          | Kiran Desai   | 4           |
| 12          | Lata Joshi    | 4           |
| 13          | Mohit Gupta   | 4           |
| 14          | Nisha Verma   | 3           |
| 15          | Om Prakash    | 0           |
| 16          | Pallavi Singh | 5           |
| 17          | Qasim Ali     | 3           |
| 18          | Ritu Chawla   | 0           |
| 19          | Sameer Kohli  | 3           |
| 20          | Tara Bose     | 0           |
+-------------+---------------+-------------+
```

### 💡 Approach

Keep all customers with `LEFT JOIN` and count `o.order_id`, not `*`. `COUNT(*)` would count the NULL row and give 1 instead of 0 for customers with no orders.

### ✍️ My Solution

```sql
SELECT c.customer_id, c.customer_name, COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name;
```

### 🔍 Review

Correct, and it uses `COUNT(o.order_id)`, which is the key detail.

[⬆ Back to contents](#-contents)

---

<a id="q15"></a>

## Q15. Find the first purchase made by every customer (earliest order_date, ties broken by lowest order_id).

**Pattern:** First row per group: `ROW_NUMBER()` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: orders (order_id, customer_id, order_date, status, amount, coupon_code, expected_delivery_date, delivered_date)
        customers (customer_id, customer_name, region, signup_date)
```

**Expected Output**

```text
+-------------+---------------+----------+------------+--------+
| customer_id | customer_name | order_id | order_date | amount |
+-------------+---------------+----------+------------+--------+
| 1           | Amit Sharma   | 1001     | 2023-01-15 | 60000  |
| 2           | Bhavna Patel  | 1002     | 2023-01-28 | 3600   |
| 3           | Chetan Reddy  | 1003     | 2023-02-12 | 30000  |
| 4           | Divya Nair    | 1005     | 2023-03-05 | 900    |
| 5           | Esha Kapoor   | 1007     | 2023-03-20 | 8000   |
| 6           | Farah Khan    | 1010     | 2023-05-10 | 2000   |
| 7           | Gopal Iyer    | 1012     | 2023-06-20 | 6000   |
| 8           | Harsh Vardhan | 1015     | 2023-08-15 | 3800   |
| 9           | Isha Malik    | 1018     | 2023-09-20 | 3600   |
| 10          | Jatin Arora   | 1022     | 2023-11-25 | 7000   |
| 11          | Kiran Desai   | 1030     | 2024-01-10 | 30000  |
| 12          | Lata Joshi    | 1031     | 2024-01-30 | 1800   |
| 13          | Mohit Gupta   | 1033     | 2024-02-16 | 60000  |
| 14          | Nisha Verma   | 1040     | 2024-03-20 | 6000   |
| 16          | Pallavi Singh | 1049     | 2024-05-28 | 30000  |
| 17          | Qasim Ali     | 1061     | 2024-07-20 | 2400   |
| 19          | Sameer Kohli  | 1074     | 2024-10-20 | 60800  |
+-------------+---------------+----------+------------+--------+
```

### 💡 Approach

Number each customer's orders by `order_date, order_id` and keep row 1. The `order_id` tie-breaker makes the result deterministic.

### ✍️ My Solution

```sql
WITH employees_orders AS (SELECT c.customer_id, c.customer_name, o.order_id , o.order_date, o.amount
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id )
SELECT *
FROM
(SELECT *,
DENSE_RANK() OVER(PARTITION BY customer_id ORDER BY order_date, order_id) AS ranking
FROM employees_orders) t
WHERE ranking = 1;
```

### 🔍 Review

Correct. `ROW_NUMBER()` is the more natural choice than `DENSE_RANK()` for "exactly one row per group". Here they give the same result only because `order_id` is unique. The CTE name `employees_orders` should be `customer_orders`.

[⬆ Back to contents](#-contents)

---

<a id="q16"></a>

## Q16. Find the difference in days between consecutive purchases for every customer.

**Pattern:** `LAG()` with a deterministic order &nbsp;|&nbsp; **Status:** ❌ Wrong or incomplete

**Tables**

```text
Table: orders (order_id, customer_id, order_date, status, amount, coupon_code, expected_delivery_date, delivered_date)
```

**Expected Output**

```text
+-------------+----------+------------+-----------------+-----------------+
| customer_id | order_id | order_date | prev_order_date | days_since_prev |
+-------------+----------+------------+-----------------+-----------------+
| 1           | 1001     | 2023-01-15 | NULL            | NULL            |
| 1           | 1004     | 2023-02-20 | 2023-01-15      | 36              |
| 1           | 1009     | 2023-04-18 | 2023-02-20      | 57              |
| 1           | 1014     | 2023-07-04 | 2023-04-18      | 77              |
| 1           | 1019     | 2023-10-08 | 2023-07-04      | 96              |
| 1           | 1025     | 2023-12-20 | 2023-10-08      | 73              |
| 1           | 1029     | 2024-01-05 | 2023-12-20      | 16              |
| 1           | 1032     | 2024-02-03 | 2024-01-05      | 29              |
| 1           | 1037     | 2024-03-10 | 2024-02-03      | 36              |
| 1           | 1038     | 2024-03-11 | 2024-03-10      | 1               |
| 1           | 1042     | 2024-04-07 | 2024-03-11      | 27              |
| 1           | 1047     | 2024-05-14 | 2024-04-07      | 37              |
| 1           | 1056     | 2024-06-18 | 2024-05-14      | 35              |
| 1           | 1059     | 2024-07-09 | 2024-06-18      | 21              |
| 1           | 1064     | 2024-08-12 | 2024-07-09      | 34              |
| 1           | 1068     | 2024-09-06 | 2024-08-12      | 25              |
| 1           | 1072     | 2024-10-03 | 2024-09-06      | 27              |
| 1           | 1076     | 2024-11-02 | 2024-10-03      | 30              |
| 1           | 1080     | 2024-12-01 | 2024-11-02      | 29              |
| 2           | 1002     | 2023-01-28 | NULL            | NULL            |
| 2           | 1008     | 2023-04-02 | 2023-01-28      | 64              |
| 2           | 1017     | 2023-09-12 | 2023-04-02      | 163             |
| 2           | 1035     | 2024-02-22 | 2023-09-12      | 163             |
| 2           | 1051     | 2024-06-01 | 2024-02-22      | 100             |
| 2           | 1052     | 2024-06-02 | 2024-06-01      | 1               |
| 2           | 1053     | 2024-06-03 | 2024-06-02      | 1               |
| 2           | 1054     | 2024-06-04 | 2024-06-03      | 1               |
| 2           | 1082     | 2024-12-10 | 2024-06-04      | 189             |
| 3           | 1003     | 2023-02-12 | NULL            | NULL            |
| 3           | 1011     | 2023-05-25 | 2023-02-12      | 102             |
| 3           | 1021     | 2023-11-11 | 2023-05-25      | 170             |
| 3           | 1039     | 2024-03-15 | 2023-11-11      | 125             |
| 3           | 1043     | 2024-04-12 | 2024-03-15      | 28              |
| 3           | 1048     | 2024-05-20 | 2024-04-12      | 38              |
| 4           | 1005     | 2023-03-05 | NULL            | NULL            |
| 4           | 1006     | 2023-03-09 | 2023-03-05      | 4               |
| 4           | 1026     | 2023-12-28 | 2023-03-09      | 294             |
| 4           | 1070     | 2024-09-21 | 2023-12-28      | 268             |
| 4           | 1071     | 2024-09-21 | 2024-09-21      | 0               |
| 5           | 1007     | 2023-03-20 | NULL            | NULL            |
| 5           | 1016     | 2023-08-30 | 2023-03-20      | 163             |
| 5           | 1044     | 2024-04-25 | 2023-08-30      | 239             |
| 5           | 1057     | 2024-06-25 | 2024-04-25      | 61              |
| 5           | 1066     | 2024-08-22 | 2024-06-25      | 58              |
| 6           | 1010     | 2023-05-10 | NULL            | NULL            |
| 6           | 1077     | 2024-11-05 | 2023-05-10      | 545             |
| 7           | 1012     | 2023-06-20 | NULL            | NULL            |
| 7           | 1020     | 2023-10-21 | 2023-06-20      | 123             |
| 8           | 1015     | 2023-08-15 | NULL            | NULL            |
| 8           | 1023     | 2023-12-05 | 2023-08-15      | 112             |
| 9           | 1018     | 2023-09-20 | NULL            | NULL            |
| 9           | 1069     | 2024-09-15 | 2023-09-20      | 361             |
| 10          | 1022     | 2023-11-25 | NULL            | NULL            |
| 10          | 1024     | 2023-12-12 | 2023-11-25      | 17              |
| 11          | 1030     | 2024-01-10 | NULL            | NULL            |
| 11          | 1034     | 2024-02-20 | 2024-01-10      | 41              |
| 11          | 1045     | 2024-05-02 | 2024-02-20      | 72              |
| 11          | 1078     | 2024-11-15 | 2024-05-02      | 197             |
| 12          | 1031     | 2024-01-30 | NULL            | NULL            |
| 12          | 1036     | 2024-03-08 | 2024-01-30      | 38              |
| 12          | 1058     | 2024-07-03 | 2024-03-08      | 117             |
| 12          | 1079     | 2024-11-28 | 2024-07-03      | 148             |
| 13          | 1033     | 2024-02-16 | NULL            | NULL            |
| 13          | 1041     | 2024-03-25 | 2024-02-16      | 38              |
| 13          | 1060     | 2024-07-15 | 2024-03-25      | 112             |
| 13          | 1084     | 2024-12-20 | 2024-07-15      | 158             |
| 14          | 1040     | 2024-03-20 | NULL            | NULL            |
| 14          | 1046     | 2024-05-12 | 2024-03-20      | 53              |
| 14          | 1067     | 2024-08-28 | 2024-05-12      | 108             |
| 16          | 1049     | 2024-05-28 | NULL            | NULL            |
| 16          | 1055     | 2024-06-15 | 2024-05-28      | 18              |
| 16          | 1063     | 2024-08-10 | 2024-06-15      | 56              |
| 16          | 1073     | 2024-10-10 | 2024-08-10      | 61              |
| 16          | 1083     | 2024-12-12 | 2024-10-10      | 63              |
| 17          | 1061     | 2024-07-20 | NULL            | NULL            |
| 17          | 1062     | 2024-07-25 | 2024-07-20      | 5               |
| 17          | 1065     | 2024-08-18 | 2024-07-25      | 24              |
| 19          | 1074     | 2024-10-20 | NULL            | NULL            |
| 19          | 1075     | 2024-10-21 | 2024-10-20      | 1               |
| 19          | 1081     | 2024-12-05 | 2024-10-21      | 45              |
+-------------+----------+------------+-----------------+-----------------+
```

### 💡 Approach

Use `LAG(order_date)` per customer to get the previous order date, then `DATEDIFF` the two. The first order per customer has no previous order, so both columns are `NULL`.

### ✍️ My Solution

```sql
WITH order_previous_date AS (SELECT customer_id, order_id, order_date,
LAG(order_date) OVER(PARTITION BY customer_id ORDER BY order_date) AS prev_order_date
FROM orders)

SELECT *,
DATEDIFF(order_date, prev_order_date) AS days_since_prev
FROM order_previous_date;
```

### 🔍 Review

Customer 4 has two orders on 2024-09-21 (1070 and 1071). Ordering by `order_date` alone lets MySQL put them in either order, and on this run it swapped them (1071 got the 268-day gap, 1070 got 0). Always add a unique tie-breaker (`order_id`) to window `ORDER BY` clauses.

### ⚡ Optimised Solution

```sql
SELECT customer_id, order_id, order_date,
       LAG(order_date) OVER w AS prev_order_date,
       DATEDIFF(order_date, LAG(order_date) OVER w) AS days_since_prev
FROM orders
WINDOW w AS (PARTITION BY customer_id ORDER BY order_date, order_id)
ORDER BY customer_id, order_date, order_id;
```

**Why it's better:** `order_id` as tie-breaker makes same-day orders come out in a fixed order. The named `WINDOW` avoids repeating the definition.

[⬆ Back to contents](#-contents)

---

<a id="q17"></a>

## Q17. Find departments having more than 5 employees.

**Pattern:** `GROUP BY` + `HAVING` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
        departments (dept_id, dept_name, location)
```

**Expected Output**

```text
+-------------+----------------+
| dept_name   | employee_count |
+-------------+----------------+
| Engineering | 8              |
| Sales       | 7              |
+-------------+----------------+
```

### 💡 Approach

Count employees per department and keep counts above 5.

### ✍️ My Solution

```sql
SELECT d.dept_name, d.dept_id, COUNT(*) AS occurences
FROM employees e
JOIN departments d
ON e.dept_id = d.dept_id
GROUP BY d.dept_id, d.dept_name
HAVING COUNT(*) > 5;
```

### 🔍 Review

Correct. Rename `occurences` to `employee_count` to match the question.

[⬆ Back to contents](#-contents)

---

<a id="q18"></a>

## Q18. Find the highest-selling product in each category based on quantity sold (show ties).

**Pattern:** Top-1 per group after aggregation &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: order_items (order_item_id, order_id, product_id, quantity, unit_price)
        products (product_id, product_name, category, price)
```

**Expected Output**

```text
+-------------+--------------+----------------+
| category    | product_name | total_quantity |
+-------------+--------------+----------------+
| Books       | SQL Handbook | 11             |
| Clothing    | T-Shirt      | 21             |
| Electronics | Headphones   | 11             |
| Furniture   | Office Chair | 5              |
| Furniture   | Study Table  | 5              |
+-------------+--------------+----------------+
```

### 💡 Approach

Sum quantity per product first, then `DENSE_RANK()` inside each category and keep rank 1. `DENSE_RANK` keeps the Furniture tie (Office Chair and Study Table both 5).

### ✍️ My Solution

```sql
WITH product_quantity AS (SELECT p.product_id, p.product_name, p.category, SUM(o.quantity) AS total_product_quantity
FROM products p
JOIN order_items o
ON p.product_id = o.product_id
GROUP BY p.product_id, p.product_name, p.category )

SELECT *
FROM
(SELECT *,
DENSE_RANK() OVER(PARTITION BY category ORDER BY total_product_quantity DESC) AS ranking
FROM product_quantity ) t
WHERE ranking = 1
ORDER BY product_id;
```

### 🔍 Review

Correct.

[⬆ Back to contents](#-contents)

---

<a id="q19"></a>

## Q19. Find employees who joined in the last 30 days (today = 2024-12-31, so hire_date from 2024-12-01).

**Pattern:** Date filtering with a fixed "today" &nbsp;|&nbsp; **Status:** ⚠️ Correct here, but fragile

**Tables**

```text
Table: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
```

**Expected Output**

```text
+--------------+------------+
| emp_name     | hire_date  |
+--------------+------------+
| Tanya Kapoor | 2024-12-10 |
| Nikhil Jain  | 2024-12-16 |
| Rekha Saxena | 2024-12-20 |
+--------------+------------+
```

### 💡 Approach

"Last 30 days" from 2024-12-31 means hire dates after 2024-12-01 minus 0 days, i.e. 2024-12-01 to 2024-12-31. Use the fixed reference date, not the clock.

### ✍️ My Solution

**Solution 1**

```sql
SELECT emp_name, hire_date
FROM employees
WHERE hire_date BETWEEN '2024-12-01' AND '2024-12-31';
```

**Solution 2**

```sql
SELECT emp_name, hire_date
FROM employees
WHERE hire_date BETWEEN DATE_SUB(CURDATE(), INTERVAL 30 DAY) AND CURDATE();
```

### 🔍 Review

The first query is correct. The second uses `CURDATE()`, so it depends on the day you run it and returns nothing today. In interview datasets, always hard-code the reference date the question gives.

### ⚡ Optimised Solution

```sql
SELECT emp_name, hire_date
FROM employees
WHERE hire_date >= DATE_SUB('2024-12-31', INTERVAL 30 DAY)   -- = 2024-12-01
  AND hire_date <= '2024-12-31'
ORDER BY hire_date;
```

**Why it's better:** Uses the fixed reference date, so the answer does not change with the day you run it.

[⬆ Back to contents](#-contents)

---

<a id="q20"></a>

## Q20. Find customers who purchased 'Laptop' (Product A) but never purchased 'Mouse' (Product B).

**Pattern:** Conditional aggregation in `HAVING` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: customers (customer_id, customer_name, region, signup_date)
        orders (order_id, customer_id, order_date, status, amount, coupon_code, expected_delivery_date, delivered_date)
        order_items (order_item_id, order_id, product_id, quantity, unit_price)
        products (product_id, product_name, category, price)
```

**Expected Output**

```text
+-------------+---------------+
| customer_id | customer_name |
+-------------+---------------+
| 3           | Chetan Reddy  |
| 13          | Mohit Gupta   |
| 14          | Nisha Verma   |
+-------------+---------------+
```

### 💡 Approach

Group all purchases per customer, then demand at least one Laptop and zero Mouse: `SUM(p.product_name = 'Laptop') > 0 AND SUM(p.product_name = 'Mouse') = 0`. In MySQL a boolean is 1 or 0, so `SUM(condition)` counts matching rows.

### ✍️ My Solution

```sql
SELECT c.customer_id, c.customer_name
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id
JOIN order_items oi
ON o.order_id = oi.order_id
JOIN products p
ON oi.product_id = p.product_id
GROUP BY c.customer_id, c.customer_name
HAVING SUM(p.product_name = 'Laptop') > 0 AND SUM(p.product_name = 'Mouse') = 0;
```

### 🔍 Review

Correct and the cleanest way to write it. The portable version is `SUM(CASE WHEN p.product_name = 'Laptop' THEN 1 ELSE 0 END)`.

[⬆ Back to contents](#-contents)
