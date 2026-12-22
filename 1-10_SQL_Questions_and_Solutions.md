<a id="q1"></a>

## Q1. Find the second-highest salary from the Employees table.

**Pattern:** Nth highest, `LIMIT/OFFSET`, `DENSE_RANK` &nbsp;|&nbsp; **Status:** ⚠️ Correct here, but fragile

**Tables**

```text
Table: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
```

**Expected Output**

```text
+-----------------------+
| second_highest_salary |
+-----------------------+
| 185000                |
+-----------------------+
```

### 💡 Approach

Sort salaries from high to low and pick the second *distinct* value. The word that matters is distinct: if two people share the top salary, the second-highest salary is still the next lower number.

### ✍️ My Solution

**Solution 1**

```sql
SELECT salary AS second_highest_salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

**Solution 2**

```sql
WITH salary_ranking AS(SELECT *,
DENSE_RANK() OVER(ORDER BY salary DESC) AS ranking
FROM employees
)

SELECT salary AS second_highest_salary
FROM salary_ranking
WHERE ranking = 2;
```

### 🔍 Review

Both queries return 185000 here. The `LIMIT 1 OFFSET 1` version has no `DISTINCT`, so it returns the top salary again if two people tie for first. The `DENSE_RANK` version returns one row per employee at rank 2, so a tie there gives duplicate rows. The `MAX < MAX` pattern below handles both cases and returns `NULL` when no second salary exists, which is what interviewers usually want to see.

### ⚡ Optimised Solution

```sql
SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**Why it's better:** Handles ties at the top and returns `NULL` when there is no second salary. No window or sort needed.

[⬆ Back to contents](#-contents)

---

<a id="q2"></a>

## Q2. Find customers who have never placed an order.

**Pattern:** Anti-join: `LEFT JOIN ... IS NULL`, `NOT EXISTS` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: customers (customer_id, customer_name, region, signup_date)
        orders (order_id, customer_id, order_date, status, amount, coupon_code, expected_delivery_date, delivered_date)
```

**Expected Output**

```text
+-------------+---------------+
| customer_id | customer_name |
+-------------+---------------+
| 15          | Om Prakash    |
| 18          | Ritu Chawla   |
| 20          | Tara Bose     |
+-------------+---------------+
```

### 💡 Approach

Keep every customer and look for a matching order. Customers with no match are the answer. `LEFT JOIN` + `IS NULL` and `NOT EXISTS` are the two standard anti-join forms.

### ✍️ My Solution

**Solution 1**

```sql
SELECT c.customer_id, c.customer_name
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

**Solution 2**

```sql
SELECT c.customer_id, c.customer_name
FROM customers c
WHERE NOT EXISTS(
	SELECT 1
	FROM orders o
	WHERE c.customer_id = o.customer_id
);
```

### 🔍 Review

Both are correct. `NOT EXISTS` is usually the better default: it stops at the first match and never multiplies rows. Avoid `NOT IN (SELECT customer_id ...)`, which returns nothing if the subquery contains a `NULL`.

[⬆ Back to contents](#-contents)

---

<a id="q3"></a>

## Q3. Find the top 3 highest-paid employees in each department.

**Pattern:** Top-N per group, `DENSE_RANK()` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
        departments (dept_id, dept_name, location)
```

**Expected Output**

```text
+-------------+-----------------+--------+-------------+
| dept_name   | emp_name        | salary | salary_rank |
+-------------+-----------------+--------+-------------+
| Engineering | Ishaan Malhotra | 185000 | 1           |
| Engineering | Priya Sharma    | 180000 | 2           |
| Engineering | Aman Verma      | 150000 | 3           |
| Engineering | Rohan Das       | 150000 | 3           |
| Finance     | Meera Iyer      | 130000 | 1           |
| Finance     | Suresh Pandey   | 130000 | 1           |
| Finance     | Divya Rao       | 98000  | 2           |
| Finance     | Harish Kulkarni | 98000  | 2           |
| HR          | Sanjay Rao      | 95000  | 1           |
| HR          | Lakshmi Menon   | 60000  | 2           |
| Marketing   | Neha Gupta      | 110000 | 1           |
| Marketing   | Aditya Narayan  | 90000  | 2           |
| Marketing   | Simran Kaur     | 90000  | 2           |
| Marketing   | Varun Bhatia    | 65000  | 3           |
| Operations  | Vikram Mehta    | 250000 | 1           |
| Operations  | Manoj Tiwari    | 75000  | 2           |
| Operations  | Rekha Saxena    | 68000  | 3           |
| Sales       | Anjali Sen      | 125000 | 1           |
| Sales       | Arjun Nair      | 120000 | 2           |
| Sales       | Deepak Yadav    | 85000  | 3           |
| Sales       | Rahul Bose      | 85000  | 3           |
+-------------+-----------------+--------+-------------+
```

### 💡 Approach

Rank salaries inside each department with `DENSE_RANK()` (ties share a rank, no gaps) and keep ranks 1 to 3. Filter in an outer query because a window function cannot be used in `WHERE`.

### ✍️ My Solution

```sql
WITH employees_department AS (SELECT d.dept_name, d.dept_id,  e.emp_name, e.salary
FROM employees e
JOIN departments d
ON e.dept_id = d.dept_id ),

salary_ranking AS(
	SELECT *,
	DENSE_RANK() OVER(PARTITION BY dept_id ORDER BY salary DESC) AS salary_rank
	FROM employees_department
)

SELECT dept_name, emp_name, salary, salary_rank
FROM salary_ranking
WHERE salary_rank <= 3;
```

### 🔍 Review

Correct. The first CTE is not needed: you can join and rank in one step. Add `ORDER BY dept_name, salary_rank` so the output order is stable.

[⬆ Back to contents](#-contents)

---

<a id="q4"></a>

## Q4. Find duplicate email addresses in the Users table.

**Pattern:** `GROUP BY` + `HAVING COUNT(*) > 1` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Table: users (user_id, user_name, email, created_at)
```

**Expected Output**

```text
+--------------------+-------------+
| email              | occurrences |
+--------------------+-------------+
| amit@example.com   | 3           |
| bhavna@example.com | 2           |
+--------------------+-------------+
```

### 💡 Approach

Group by email and keep groups with more than one row. `HAVING` filters after grouping, `WHERE` filters before.

### ✍️ My Solution

```sql
SELECT email, COUNT(*) AS occurences
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

### 🔍 Review

Correct. Small typo in the alias: `occurences` should be `occurrences`.

[⬆ Back to contents](#-contents)

---

<a id="q5"></a>

## Q5. Calculate monthly sales and the running total of sales across months.

**Pattern:** Aggregate then window: running total &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Table: orders (order_id, customer_id, order_date, status, amount, coupon_code, expected_delivery_date, delivered_date)
```

**Expected Output**

```text
+---------+-------+---------------+
| month   | sales | running_total |
+---------+-------+---------------+
| 2023-01 | 63600 | 63600         |
| 2023-02 | 36000 | 99600         |
| 2023-03 | 10000 | 109600        |
| 2023-04 | 13600 | 123200        |
| 2023-05 | 5500  | 128700        |
| 2023-06 | 6000  | 134700        |
| 2023-07 | 30000 | 164700        |
| 2023-08 | 5000  | 169700        |
| 2023-09 | 63600 | 233300        |
| 2023-10 | 26000 | 259300        |
| 2023-11 | 67000 | 326300        |
| 2023-12 | 36900 | 363200        |
| 2024-01 | 32400 | 395600        |
| 2024-02 | 66000 | 461600        |
| 2024-03 | 18800 | 480400        |
| 2024-04 | 5600  | 486000        |
| 2024-05 | 47400 | 533400        |
| 2024-06 | 9000  | 542400        |
| 2024-07 | 44200 | 586600        |
| 2024-08 | 66800 | 653400        |
| 2024-09 | 34800 | 688200        |
| 2024-10 | 67800 | 756000        |
| 2024-11 | 48500 | 804500        |
| 2024-12 | 82100 | 886600        |
+---------+-------+---------------+
```

### 💡 Approach

First collapse orders to one row per month, then run `SUM() OVER (ORDER BY month)` on that result. Sorting on `'%Y-%m'` strings works because that format sorts in date order.

### ✍️ My Solution

```sql
WITH monthly_sales AS (SELECT DATE_FORMAT(order_date, '%Y-%m') AS month, SUM(amount) AS sales
FROM orders
GROUP BY DATE_FORMAT(order_date, '%Y-%m'))

SELECT *,
SUM(sales) OVER(ORDER BY month ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM monthly_sales;
```

### 🔍 Review

Correct. Adding `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` is good practice: the default `RANGE` frame would treat equal `month` values as one peer group.

[⬆ Back to contents](#-contents)

---

<a id="q6"></a>

## Q6. Find employees who earn more than their managers.

**Pattern:** Self-join (employee to manager) &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Table: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
```

**Expected Output**

```text
+-----------------+--------+--------------+----------------+
| employee        | salary | manager      | manager_salary |
+-----------------+--------+--------------+----------------+
| Ishaan Malhotra | 185000 | Priya Sharma | 180000         |
| Anjali Sen      | 125000 | Arjun Nair   | 120000         |
+-----------------+--------+--------------+----------------+
```

### 💡 Approach

Join `employees` to itself: one copy is the employee, the other is the manager (`e.manager_id = m.emp_id`), then compare salaries.

### ✍️ My Solution

```sql
SELECT e.emp_name AS employee, e.salary AS emp_salary,  m.emp_name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m
ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```

### 🔍 Review

Correct. The inner join drops people with no manager, which is right here.

[⬆ Back to contents](#-contents)

---

<a id="q7"></a>

## Q7. Find the average salary of each department.

**Pattern:** `JOIN` + `GROUP BY` + `AVG` &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
        departments (dept_id, dept_name, location)
```

**Expected Output**

```text
+-------------+------------+
| dept_name   | avg_salary |
+-------------+------------+
| Engineering | 133750.00  |
| Finance     | 114000.00  |
| HR          | 77500.00   |
| Marketing   | 88750.00   |
| Operations  | 131000.00  |
| Sales       | 88428.57   |
+-------------+------------+
```

### 💡 Approach

Join employees to departments, group by department, `ROUND(AVG(salary), 2)`. The inner join drops the 2 employees with no department, as the ground rules ask.

### ✍️ My Solution

```sql
WITH employee_department AS (SELECT d.dept_name, d.dept_id, e.salary
FROM employees e
JOIN departments d
ON e.dept_id = d.dept_id )

SELECT dept_id, dept_name, ROUND(AVG(salary), 2) AS avg_salary
FROM employee_department
GROUP BY dept_id, dept_name
ORDER BY dept_name;
```

### 🔍 Review

Correct (it also shows `dept_id`, which is fine). The CTE is optional: `SELECT d.dept_name, ROUND(AVG(e.salary),2) FROM employees e JOIN departments d USING (dept_id) GROUP BY d.dept_id, d.dept_name` does the same.

[⬆ Back to contents](#-contents)

---

<a id="q8"></a>

## Q8. Find customers who made purchases on consecutive days.

**Pattern:** `LEAD()` + `DATEDIFF` &nbsp;|&nbsp; **Status:** ✅ Correct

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
| 2           | Bhavna Patel  |
| 19          | Sameer Kohli  |
+-------------+---------------+
```

### 💡 Approach

For every order, look at the same customer's next order date with `LEAD()`. If the gap is exactly 1 day, the customer bought on consecutive days. Group at the end so each customer appears once.

### ✍️ My Solution

```sql
WITH customer_orders AS(SELECT c.customer_id, c.customer_name, o.order_date
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id )

SELECT customer_id, customer_name
FROM
(SELECT *,
LEAD(order_date) OVER(PARTITION BY customer_id ORDER BY order_date) AS next_order_date
FROM customer_orders) t
WHERE DATEDIFF(next_order_date, order_date) = 1
GROUP BY customer_id, customer_name;
```

### 🔍 Review

Correct. Two orders on the same day give a gap of 0, which is correctly not counted as consecutive.

[⬆ Back to contents](#-contents)

---

<a id="q9"></a>

## Q9. Retrieve the third-highest distinct salary without using LIMIT.

**Pattern:** Nth highest without `LIMIT` &nbsp;|&nbsp; **Status:** ⚠️ Correct here, but fragile

**Tables**

```text
Table: employees (emp_id, emp_name, dept_id, manager_id, salary, hire_date)
```

**Expected Output**

```text
+----------------------+
| third_highest_salary |
+----------------------+
| 180000               |
+----------------------+
```

### 💡 Approach

`DENSE_RANK()` gives the Nth distinct salary without `LIMIT`. Filter on rank 3 in an outer query.

### ✍️ My Solution

```sql
WITH salary_ranking AS (SELECT *,
DENSE_RANK() OVER(ORDER BY salary DESC) AS ranking
FROM employees)

SELECT salary AS third_highest_salary
FROM salary_ranking
WHERE ranking = 3;
```

### 🔍 Review

Correct value, but without `DISTINCT` you get one row per employee who earns the 3rd-highest salary. Add `DISTINCT` (or select from a ranked list of distinct salaries).

### ⚡ Optimised Solution

```sql
SELECT DISTINCT salary AS third_highest_salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) t
WHERE rnk = 3;
```

**Why it's better:** `DISTINCT` returns one value even when several employees share the 3rd-highest salary.

[⬆ Back to contents](#-contents)

---

<a id="q10"></a>

## Q10. Find products that have never been ordered.

**Pattern:** Anti-join &nbsp;|&nbsp; **Status:** ✅ Correct

**Tables**

```text
Tables: products (product_id, product_name, category, price)
        order_items (order_item_id, order_id, product_id, quantity, unit_price)
```

**Expected Output**

```text
+------------+--------------+
| product_id | product_name |
+------------+--------------+
| 13         | Smartwatch   |
| 14         | Sofa         |
+------------+--------------+
```

### 💡 Approach

Products with no matching row in `order_items`. Same pattern as Q2.

### ✍️ My Solution

```sql
SELECT p.product_id, p.product_name
FROM products p
LEFT JOIN order_items oi
ON p.product_id = oi.product_id
WHERE oi.order_item_id IS NULL;
```

### 🔍 Review

Correct.

[⬆ Back to contents](#-contents)

---
