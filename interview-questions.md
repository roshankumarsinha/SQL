# SQL Interview Questions and Answers

These are the questions interviewers ask most often, with short answers you can say out loud and queries you can write on a whiteboard.

Every query uses the sample database from [README.md](README.md#the-sample-database-used-in-every-example). Every result table was produced by running the query in SQLite.

| Part | Topic                                                                                    | Questions |
| ---- | ---------------------------------------------------------------------------------------- | --------- |
| 1    | [Write-a-query questions](#part-1-write-a-query-questions)                               | 1 - 12    |
| 2    | [Joins, GROUP BY / HAVING and NULL traps](#part-2-joins-group-by--having-and-null-traps) | 13 - 27   |
| 3    | [Indexes](#part-3-indexes)                                                               | 28 - 35   |
| 4    | [Transactions and concurrency](#part-4-transactions-and-concurrency)                     | 36 - 46   |

**How to answer a query question in an interview:**

1. **Ask about the edge cases first.** What if two people have the same salary? What if there is no answer? Should NULLs count?
2. **Write the simplest correct query**, then explain a second way.
3. **Say which one you'd use and why**, for example "the window function is easier to change to the top 3".

---

## Part 1: Write-a-query questions

### Window functions in two minutes

Many answers below have a second solution using a **window function**. A window function calculates something for each row **without squashing the rows together**, unlike GROUP BY.

```sql
FUNCTION() OVER (PARTITION BY group_column ORDER BY sort_column)
```

- `PARTITION BY` = start again for each group (like GROUP BY, but every row stays).
- `ORDER BY` = the order used for ranking or running totals.

The three ranking functions differ only when there is a **tie**:

```sql
SELECT name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
       RANK()       OVER (ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS dense
FROM employees;
```

| name         | salary | row_num | rnk | dense |
| ------------ | ------ | ------- | --- | ----- |
| Asha Rao     | 250000 | 1       | 1   | 1     |
| Vikram Shah  | 180000 | 2       | 2   | 2     |
| Priya Nair   | 150000 | 3       | 3   | 3     |
| Dev Malhotra | 135000 | 4       | 4   | 4     |
| Neha Gupta   | 120000 | 5       | 5   | 5     |
| Rahul Verma  | 120000 | 6       | 5   | 5     |
| Kiran Das    | 110000 | 7       | 7   | 6     |
| ...          | ...    | ...     | ... | ...   |

| Function       | On a tie (Neha and Rahul) | Next number after the tie |
| -------------- | ------------------------- | ------------------------- |
| `ROW_NUMBER()` | different numbers (5, 6)  | 7                         |
| `RANK()`       | same number (5, 5)        | **7** (skips 6)           |
| `DENSE_RANK()` | same number (5, 5)        | **6** (no gap)            |

**Rule of thumb:** "Nth highest **salary**" → `DENSE_RANK`. "Pick exactly one row per group" → `ROW_NUMBER`.

---

### Q1. Find the second-highest salary ⭐⭐

**Way 1: MAX below the MAX** (works in every database)

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

| second_highest |
| -------------- |
| 180000         |

The inner query finds the highest (250000). The outer query finds the biggest salary **below** it.

**Way 2: sort and skip one**

```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

| salary |
| ------ |
| 180000 |

**What if there is no second salary?** Way 1 returns `NULL` (MAX of nothing is NULL). Way 2 returns **no row at all**. If the interviewer wants NULL (LeetCode does), wrap Way 2 in a subquery:

```sql
SELECT (SELECT DISTINCT salary FROM employees
        ORDER BY salary DESC LIMIT 1 OFFSET 1) AS second_highest;
```

**Why `DISTINCT`?** If two people shared the top salary, without DISTINCT the "second row" would be the top salary again. See Q3.

---

### Q2. Find the Nth-highest salary ⭐⭐

The examples use **N = 3**. The answer is 150000 (250000, 180000, **150000**).

**Way 1: LIMIT / OFFSET** (skip N - 1)

```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 2;            -- N - 1 = 2
```

**Way 2: DENSE_RANK** (easiest to explain, and shows **who** earns it)

```sql
SELECT name, salary
FROM (
  SELECT name, salary,
         DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
  FROM employees
) t
WHERE rnk = 3;
```

| name       | salary |
| ---------- | ------ |
| Priya Nair | 150000 |

**Way 3: correlated subquery** (works even without window functions)

```sql
SELECT DISTINCT e.salary
FROM employees e
WHERE 2 = (                                   -- N - 1
  SELECT COUNT(DISTINCT e2.salary)
  FROM employees e2
  WHERE e2.salary > e.salary
);
```

| salary |
| ------ |
| 150000 |

"Exactly 2 different salaries are higher than mine" means "I am the 3rd highest".

| Way            | Good                             | Watch out                                  |
| -------------- | -------------------------------- | ------------------------------------------ |
| LIMIT / OFFSET | short                            | not in SQL Server (use `OFFSET ... FETCH`) |
| DENSE_RANK     | clear, shows names, handles ties | needs window functions                     |
| Correlated     | works everywhere                 | slow on big tables (runs once per row)     |

---

### Q3. Your query returns the wrong salary when two people earn the same. Why? ⭐

Neha and Rahul both earn 120000. The distinct salaries are 250000, 180000, 150000, 135000, **120000**, **110000**, ... So the **6th-highest salary is 110000**.

Without `DISTINCT`, the 6th **row** is Rahul's duplicate 120000:

```sql
SELECT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 5;   -- 120000, wrong
```

Fix: add `DISTINCT`, or use `DENSE_RANK()` instead of `ROW_NUMBER()` or `RANK()`.

- `RANK()` would give the 120000s rank 5 and jump to 7, so **no row has rank 6**.
- `DENSE_RANK()` gives 110000 rank 6. Correct.

**Interview line:** "Highest-salary questions are about salary **values**, not rows, so I use DISTINCT or DENSE_RANK."

---

### Q4. Find duplicate values and how many times each appears ⭐

"Which salaries appear more than once?"

```sql
SELECT salary, COUNT(*) AS how_many
FROM employees
GROUP BY salary
HAVING COUNT(*) > 1;
```

| salary | how_many |
| ------ | -------- |
| 120000 | 2        |

**Show the full rows** of the duplicates, not just the value:

```sql
SELECT name, salary
FROM employees
WHERE salary IN (
  SELECT salary FROM employees GROUP BY salary HAVING COUNT(*) > 1
);
```

| name        | salary |
| ----------- | ------ |
| Neha Gupta  | 120000 |
| Rahul Verma | 120000 |

Duplicates on **several columns** (for example the same customer ordering the same product): `GROUP BY customer_id, product_id HAVING COUNT(*) > 1`.

---

### Q5. Delete duplicate rows, keeping one of each ⭐

This needs a small table with real duplicates:

| id  | email          |
| --- | -------------- |
| 1   | ravi@mail.in   |
| 2   | fatima@mail.in |
| 3   | ravi@mail.in   |
| 4   | john@mail.in   |
| 5   | ravi@mail.in   |
| 6   | fatima@mail.in |

**Way 1: keep the smallest id of each email**

```sql
DELETE FROM signups
WHERE id NOT IN (
  SELECT MIN(id) FROM signups GROUP BY email
);
```

| id  | email          |
| --- | -------------- |
| 1   | ravi@mail.in   |
| 2   | fatima@mail.in |
| 4   | john@mail.in   |

The subquery returns the ids to **keep** (1, 2, 4). Everything else is deleted.

**Way 2: ROW_NUMBER** (lets you choose which copy to keep, for example the newest)

```sql
SELECT id, email,
       ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
FROM signups;
```

| id  | email          | rn  |
| --- | -------------- | --- |
| 2   | fatima@mail.in | 1   |
| 6   | fatima@mail.in | 2   |
| 4   | john@mail.in   | 1   |
| 1   | ravi@mail.in   | 1   |
| 3   | ravi@mail.in   | 2   |
| 5   | ravi@mail.in   | 3   |

Delete every row with `rn > 1`:

```sql
DELETE FROM signups
WHERE id IN (
  SELECT id FROM (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM signups
  ) t
  WHERE rn > 1
);
```

**Say this too:** "I'd first run it as a SELECT to check what will be deleted, do it inside a transaction, and then add a `UNIQUE` constraint on email so duplicates can't come back."

---

### Q6. Find the highest-paid employee in each department ⭐

**Way 1: correlated subquery**

```sql
SELECT e.dept_id, e.name, e.salary
FROM employees e
WHERE e.salary = (
  SELECT MAX(x.salary) FROM employees x WHERE x.dept_id = e.dept_id
);
```

| dept_id | name        | salary |
| ------- | ----------- | ------ |
| 1       | Asha Rao    | 250000 |
| 2       | Priya Nair  | 150000 |
| 3       | Kiran Das   | 110000 |
| 4       | Rohan Joshi | 85000  |

**Way 2: window function**

```sql
SELECT dept_id, name, salary
FROM (
  SELECT dept_id, name, salary,
         RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
  FROM employees
  WHERE dept_id IS NOT NULL
) t
WHERE rnk = 1;
```

Same result.

**Trap:** this is **wrong**:

```sql
SELECT dept_id, name, MAX(salary) FROM employees GROUP BY dept_id;
```

`name` is neither grouped nor aggregated. Most databases give an error; SQLite and old MySQL return some name, which may not be the top earner.

**Ties:** `RANK` and the subquery both return **every** top earner if two share the top salary. Use `ROW_NUMBER` if you want exactly one per department.

---

### Q7. Find the top 3 earners in each department ⭐

The subquery trick from Q6 gets messy for "top 3". A window function makes it easy:

```sql
SELECT dept_id, name, salary, rnk
FROM (
  SELECT dept_id, name, salary,
         DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
  FROM employees
  WHERE dept_id IS NOT NULL
) t
WHERE rnk <= 3
ORDER BY dept_id, rnk;
```

| dept_id | name         | salary | rnk |
| ------- | ------------ | ------ | --- |
| 1       | Asha Rao     | 250000 | 1   |
| 1       | Vikram Shah  | 180000 | 2   |
| 1       | Dev Malhotra | 135000 | 3   |
| 2       | Priya Nair   | 150000 | 1   |
| 2       | Sara Khan    | 95000  | 2   |
| 2       | Arjun Mehta  | 90000  | 3   |
| 3       | Kiran Das    | 110000 | 1   |
| 3       | Meera Iyer   | 70000  | 2   |
| 4       | Rohan Joshi  | 85000  | 1   |

- `PARTITION BY dept_id` restarts the ranking in each department.
- Departments with fewer than 3 people simply show fewer rows.
- **Why a subquery?** You can't write `WHERE rnk <= 3` in the same query, because WHERE runs **before** SELECT creates `rnk` (README Lesson 8).

**Ask the interviewer about ties:** "If two people tie for 3rd, show both?" Yes → `DENSE_RANK`. Exactly 3 rows → `ROW_NUMBER`.

---

### Q8. Find departments with more than N employees

```sql
SELECT d.dept_name, COUNT(*) AS people
FROM employees e
JOIN departments d ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name
HAVING COUNT(*) > 2;
```

| dept_name   | people |
| ----------- | ------ |
| Engineering | 5      |
| Sales       | 3      |

`HAVING`, not `WHERE`, because the condition is about the **group** (README Lesson 7).

---

### Q9. Find employees who earn more than their department's average ⭐

**Way 1: correlated subquery**

```sql
SELECT e.name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (
  SELECT AVG(x.salary) FROM employees x WHERE x.dept_id = e.dept_id
);
```

**Way 2: join to the averages** (calculates each average once, and lets you show it)

```sql
SELECT e.name, e.dept_id, e.salary, ROUND(a.avg_sal) AS dept_avg
FROM employees e
JOIN (
  SELECT dept_id, AVG(salary) AS avg_sal
  FROM employees
  GROUP BY dept_id
) a ON a.dept_id = e.dept_id
WHERE e.salary > a.avg_sal;
```

| name        | dept_id | salary | dept_avg |
| ----------- | ------- | ------ | -------- |
| Asha Rao    | 1       | 250000 | 161000.0 |
| Vikram Shah | 1       | 180000 | 161000.0 |
| Priya Nair  | 2       | 150000 | 111667.0 |
| Kiran Das   | 3       | 110000 | 90000.0  |

Way 3: `AVG(salary) OVER (PARTITION BY dept_id)` inside a subquery, then filter outside.

Ananya (no department) is never included: `NULL = NULL` is unknown, so she matches no group.

---

### Q10. Show total sales per month

```sql
SELECT strftime('%Y-%m', order_date) AS month,
       COUNT(*)    AS orders,
       SUM(amount) AS revenue
FROM orders
WHERE status <> 'cancelled'
GROUP BY strftime('%Y-%m', order_date)
ORDER BY month;
```

| month   | orders | revenue |
| ------- | ------ | ------- |
| 2024-01 | 2      | 66000   |
| 2024-02 | 1      | 8000    |
| 2024-03 | 4      | 77300   |
| 2024-04 | 3      | 49000   |
| 2024-05 | 3      | 78000   |

Other databases: `DATE_FORMAT(order_date, '%Y-%m')` in MySQL, `DATE_TRUNC('month', order_date)` in PostgreSQL.

**Follow-up:** "A month with no sales is missing. How do you show it with 0?" Build a list of all months (a calendar table or a recursive CTE), then `LEFT JOIN` the sales to it and use `COALESCE(SUM(amount), 0)`.

---

### Q11. Find customers who ordered in one month but not the next

"Customers who ordered in March 2024 but not in April 2024."

**Way 1: EXCEPT**

```sql
SELECT customer_id FROM orders WHERE order_date LIKE '2024-03%'
EXCEPT
SELECT customer_id FROM orders WHERE order_date LIKE '2024-04%';
```

| customer_id |
| ----------- |
| 1           |

**Way 2: NOT EXISTS** (lets you show the name and other columns)

```sql
SELECT DISTINCT c.name
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_date BETWEEN '2024-03-01' AND '2024-03-31'
  AND NOT EXISTS (
    SELECT 1 FROM orders o2
    WHERE o2.customer_id = c.customer_id
      AND o2.order_date BETWEEN '2024-04-01' AND '2024-04-30'
  );
```

| name       |
| ---------- |
| Ravi Kumar |

March buyers were 1, 2, 4 and 5. Of those, 2, 4 and 5 also bought in April. Only Ravi (1) didn't.

Avoid `NOT IN` here if the column can be NULL (Q15).

---

### Q12. Calculate a running total ⭐

"For Ravi (customer 1), show each order with the total spent so far."

**Way 1: window function**

```sql
SELECT order_id, order_date, amount,
       SUM(amount) OVER (ORDER BY order_date, order_id) AS running_total
FROM orders
WHERE customer_id = 1
ORDER BY order_date;
```

| order_id | order_date | amount | running_total |
| -------- | ---------- | ------ | ------------- |
| 101      | 2024-01-10 | 60000  | 60000         |
| 102      | 2024-01-12 | 6000   | 66000         |
| 107      | 2024-03-18 | 800    | 66800         |
| 113      | 2024-05-03 | 15000  | 81800         |

`SUM(...) OVER (ORDER BY ...)` adds up every row from the first one up to the current one.

**Way 2: correlated subquery** (no window functions, but slow on big tables)

```sql
SELECT o.order_id, o.order_date, o.amount,
       (SELECT SUM(o2.amount) FROM orders o2
        WHERE o2.customer_id = 1 AND o2.order_date <= o.order_date) AS running_total
FROM orders o
WHERE o.customer_id = 1
ORDER BY o.order_date;
```

**A running total for every customer:** add `PARTITION BY customer_id`, so the total restarts for each customer:

```sql
SUM(amount) OVER (PARTITION BY customer_id ORDER BY order_date)
```

---

## Part 2: Joins, GROUP BY / HAVING and NULL traps

### NULL traps

#### Q13. What is NULL? Why does `= NULL` not work? ⭐

NULL means **unknown** or **missing**. It is not 0 and not an empty string.

Any comparison with NULL gives **unknown**, not true. WHERE keeps only true rows, so nothing matches:

```sql
SELECT COUNT(*) FROM employees WHERE email = NULL;    -- 0
SELECT COUNT(*) FROM employees WHERE email IS NULL;   -- 3
```

Always use `IS NULL` / `IS NOT NULL`.

#### Q14. Why does `WHERE dept_id <> 1` not return Ananya? ⭐

Her `dept_id` is NULL, and `NULL <> 1` is unknown, so the row is dropped. The query returns 6 rows, not 7. To include her:

```sql
WHERE dept_id <> 1 OR dept_id IS NULL
```

#### Q15. Why can `NOT IN` return no rows at all? ⭐⭐

```sql
SELECT dept_name FROM departments
WHERE dept_id NOT IN (SELECT dept_id FROM employees);    -- returns NOTHING
```

Legal has no employees, so you'd expect it. But the subquery's list contains Ananya's NULL. For Legal, SQL checks `5 <> 1 AND 5 <> 2 AND ... AND 5 <> NULL`. The last part is unknown, so the whole condition is unknown, for every row.

**Fix:** use `NOT EXISTS`, which handles NULLs safely:

```sql
SELECT dept_name FROM departments d
WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.dept_id);
```

| dept_name |
| --------- |
| Legal     |

Or remove the NULLs: `... NOT IN (SELECT dept_id FROM employees WHERE dept_id IS NOT NULL)`.

#### Q16. How do aggregates treat NULL?

- `COUNT(*)` counts every row. `COUNT(column)` skips NULLs.
- `SUM`, `AVG`, `MIN`, `MAX` ignore NULLs.
- **AVG trap:** the average of 100, NULL and 200 is **150** (divided by 2), not 100. If missing should count as 0, write `AVG(COALESCE(x, 0))`.
- With no rows at all, `COUNT` gives 0 but `SUM` gives **NULL**. Use `COALESCE(SUM(x), 0)`.

### GROUP BY and HAVING

#### Q17. What is the difference between `COUNT(*)`, `COUNT(column)` and `COUNT(DISTINCT column)`? ⭐

```sql
SELECT COUNT(*) AS all_rows, COUNT(email) AS with_email,
       COUNT(DISTINCT dept_id) AS depts
FROM employees;
```

| all_rows | with_email | depts |
| -------- | ---------- | ----- |
| 12       | 9          | 4     |

- `COUNT(*)`: every row (12).
- `COUNT(email)`: rows where email isn't NULL (9).
- `COUNT(DISTINCT dept_id)`: different non-NULL values (1, 2, 3, 4).

#### Q18. What is the difference between `WHERE` and `HAVING`? ⭐⭐

|                         | WHERE               | HAVING             |
| ----------------------- | ------------------- | ------------------ |
| Filters                 | rows                | groups             |
| Runs                    | **before** GROUP BY | **after** GROUP BY |
| Can use COUNT, SUM, AVG | no                  | yes                |

"Departments that hired at least 2 people since 2021":

```sql
SELECT dept_id, COUNT(*) AS recent_hires
FROM employees
WHERE hire_date >= '2021-01-01'      -- about each person: a row
GROUP BY dept_id
HAVING COUNT(*) >= 2;                -- about the department: a group
```

| dept_id | recent_hires |
| ------- | ------------ |
| 1       | 3            |
| 2       | 2            |

**Interview line:** "Filter in WHERE whenever you can. Fewer rows reach GROUP BY, so it's faster."

#### Q19. In what order does SQL run a query? ⭐⭐

```
 You write:   SELECT  FROM  WHERE  GROUP BY  HAVING  ORDER BY  LIMIT
 It runs:     FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT
```

This explains several rules:

| Rule                                                | Why                                                  |
| --------------------------------------------------- | ---------------------------------------------------- |
| No aggregates in WHERE                              | WHERE runs before GROUP BY; groups don't exist yet   |
| No SELECT alias in WHERE                            | WHERE runs before SELECT creates the alias           |
| A SELECT alias **is** allowed in ORDER BY           | ORDER BY runs after SELECT                           |
| A window-function result can't be filtered in WHERE | it is calculated in SELECT; filter in an outer query |

SQLite is lenient and lets you use an alias in WHERE. PostgreSQL, MySQL and SQL Server don't, so don't rely on it in an interview.

#### Q20. What is the rule for columns in SELECT when you use GROUP BY?

Every column in SELECT must be **in the GROUP BY** or **inside an aggregate**. `SELECT dept_id, name, COUNT(*) ... GROUP BY dept_id` is wrong: one department has many names, so which one should it show?

#### Q21. How do you count different things in one query? (conditional aggregation) ⭐

Put a CASE inside SUM. Each row becomes 1 or 0, and SUM adds them up:

```sql
SELECT COUNT(*) AS total,
       SUM(CASE WHEN status = 'delivered' THEN 1 ELSE 0 END) AS delivered,
       SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) AS cancelled,
       ROUND(100.0 * SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) / COUNT(*), 1) AS cancel_pct
FROM orders;
```

| total | delivered | cancelled | cancel_pct |
| ----- | --------- | --------- | ---------- |
| 15    | 10        | 2         | 13.3       |

`100.0` (not `100`) avoids integer division, which would give 0.

### Joins

#### Q22. Explain the types of JOIN ⭐⭐

Use the two "loners" from the sample data: Ananya (an employee with no department) and Legal (a department with no employees).

| Join              | Keeps                             | Ananya  | Legal   | Rows |
| ----------------- | --------------------------------- | ------- | ------- | ---- |
| `INNER JOIN`      | only matching pairs               | dropped | dropped | 11   |
| `LEFT JOIN`       | every employee                    | kept    | dropped | 12   |
| `RIGHT JOIN`      | every department                  | dropped | kept    | 12   |
| `FULL OUTER JOIN` | everything                        | kept    | kept    | 13   |
| `CROSS JOIN`      | every employee × every department | -       | -       | 60   |

(Employees joined to departments on `dept_id`. CROSS JOIN is 12 × 5.)

Unmatched columns are filled with NULL. MySQL has no FULL OUTER JOIN: combine a LEFT JOIN and a RIGHT JOIN with UNION.

#### Q23. Show each employee with their manager's name (self join) ⭐

`manager_id` points to another row in the same table, so use the table twice with two aliases:

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id;
```

| employee    | manager     |
| ----------- | ----------- |
| Asha Rao    | NULL        |
| Vikram Shah | Asha Rao    |
| Neha Gupta  | Vikram Shah |
| Rahul Verma | Vikram Shah |
| ...         | ...         |

`LEFT` keeps Asha, who has no manager. An INNER JOIN would drop her.

#### Q24. Find employees who earn more than their manager ⭐⭐

```sql
SELECT e.name, e.salary, m.name AS manager, m.salary AS mgr_salary
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```

| name         | salary | manager     | mgr_salary |
| ------------ | ------ | ----------- | ---------- |
| Sara Khan    | 95000  | Arjun Mehta | 90000      |
| Dev Malhotra | 135000 | Neha Gupta  | 120000     |

After the self join, both salaries are in the same row, so a plain WHERE can compare them.

#### Q25. Find customers who have never placed an order ⭐⭐

Three ways, all returning **Pooja Reddy**:

```sql
-- 1. LEFT JOIN, keep the rows with no match
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;

-- 2. NOT EXISTS (usually the best choice)
SELECT c.name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

-- 3. NOT IN (only safe if orders.customer_id can never be NULL)
SELECT name FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders);
```

| Way                   | Safe with NULLs? | Notes                                        |
| --------------------- | ---------------- | -------------------------------------------- |
| LEFT JOIN ... IS NULL | yes              | easy to read                                 |
| NOT EXISTS            | **yes**          | stops at the first match, usually fast       |
| NOT IN                | **no**           | returns nothing if the list has a NULL (Q15) |

This pattern is called an **anti join**.

#### Q26. Why does a join return more rows than expected? ⭐

A join gives **one row per matching pair**. 5 customers have orders, but joining them gives **15 rows**, because each order is its own row (Ravi appears 4 times).

| rows_after_join | customers |
| --------------- | --------- |
| 15              | 5         |

This causes **double counting** if you then SUM or COUNT a customer column. Fixes:

- `COUNT(DISTINCT c.customer_id)` instead of `COUNT(*)`.
- Aggregate the "many" side first (in a subquery), then join.
- Use `EXISTS` if you only need to know "has at least one order".

**Related trap:** after a LEFT JOIN, count a column from the right table, not `*`. `COUNT(*)` counts Legal's empty row as 1, while `COUNT(e.emp_id)` correctly gives 0.

#### Q27. Join or subquery: which is faster?

Usually **neither**: modern databases often turn one into the other internally. Choose the one that is clearest:

- **JOIN** when you need columns from both tables.
- **EXISTS / NOT EXISTS** when you only need to know whether a match exists. It avoids duplicates and the NOT IN trap.
- **Correlated subqueries** can be slow on big tables, because they may run once per row.

When in doubt, check the plan with `EXPLAIN`.

---

## Part 3: Indexes

#### Q28. What is an index? How does it make queries faster? ⭐⭐

An index is a **separate, sorted copy of one or more columns**, with a pointer to each full row. It works like the index at the back of a book: instead of reading every page, you look up the word and jump to the page.

```
 Without an index:  read all 1 crore rows to find customer_id = 1     (SCAN)
 With an index:     walk down a sorted tree in a few steps, jump there (SEARCH)
```

In SQLite, `EXPLAIN QUERY PLAN` shows the difference:

```sql
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE customer_id = 1;
--  SCAN orders                                                (before)

CREATE INDEX idx_orders_customer ON orders(customer_id);
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE customer_id = 1;
--  SEARCH orders USING INDEX idx_orders_customer (customer_id=?)   (after)
```

#### Q29. How does a B-tree index work?

Most indexes are **B-trees**: balanced trees where each node holds many sorted keys.

```
                       [ 50 | 100 ]
                     /      |       \
            [10 | 30]   [60 | 80]   [120 | 150]
              ...          ...          ...      <- leaves point to the rows
```

To find 80: at the root, 80 is between 50 and 100, so go to the middle child; there, find 80. Each step cuts the search down hugely, so even a crore of rows needs only **3 or 4 steps**.

Because the keys are **sorted**, a B-tree also helps with ranges (`BETWEEN`, `>`), `ORDER BY` and prefix searches (`LIKE 'Ravi%'`).

#### Q30. What does an index cost? When should you not add one? ⭐

Costs:

- **Slower writes.** Every INSERT, UPDATE and DELETE must update every index on the table.
- **Extra disk space.**

Don't add an index when:

- The table is **small**. A scan is already fast.
- The column has **few different values** (for example `status` with 3 values, or a yes/no flag). The index doesn't narrow things down much.
- The table is **written to far more often than read**.
- **No query filters, joins or sorts on that column.**

Good candidates: columns used in `WHERE`, `JOIN ... ON` (especially foreign keys) and `ORDER BY`.

#### Q31. What is the difference between a clustered and a non-clustered index? ⭐

|                    | Clustered index                                   | Non-clustered index                          |
| ------------------ | ------------------------------------------------- | -------------------------------------------- |
| What it is         | the table **itself** is stored sorted by this key | a separate structure that points to the rows |
| How many per table | **one** (a table can only be sorted one way)      | many                                         |
| Example            | the primary key in MySQL InnoDB and SQL Server    | any `CREATE INDEX` you add                   |
| Lookup             | finds the row directly                            | finds the key, then jumps to the row         |

**Like a book:** a dictionary is sorted by word itself (clustered). The index at the back of a textbook is a separate list of page numbers (non-clustered).

PostgreSQL has no automatically clustered tables: every index points into the table.

#### Q32. What is a composite index? Why does column order matter? ⭐

A composite index covers **several columns**, for example `(customer_id, order_date)`. It is sorted by the first column, then by the second inside each first value, like a phone book sorted by surname, then first name.

**Leftmost prefix rule:** the index helps only if the query uses the columns **from the left**:

| Query filters on               | Uses the index?                                                               |
| ------------------------------ | ----------------------------------------------------------------------------- |
| `customer_id`                  | yes                                                                           |
| `customer_id` and `order_date` | yes                                                                           |
| only `order_date`              | **no** (like finding everyone named "Ravi" in a phone book sorted by surname) |

```sql
CREATE INDEX idx_cust_date ON orders(customer_id, order_date);

EXPLAIN QUERY PLAN SELECT * FROM orders WHERE order_date = '2024-03-01';
--  SCAN orders      (order_date alone can't use it)
```

Put the column used with `=` first, and the one used for ranges or sorting second.

#### Q33. What stops a query from using an index? ⭐⭐

| Cause                            | Example                            | Fix                                                            |
| -------------------------------- | ---------------------------------- | -------------------------------------------------------------- |
| A function around the column     | `WHERE YEAR(hire_date) = 2021`     | `WHERE hire_date >= '2021-01-01' AND hire_date < '2022-01-01'` |
| A wildcard at the start          | `WHERE name LIKE '%Kumar'`         | `LIKE 'Ravi%'` works; for "contains", use full-text search     |
| Not using the leftmost column    | index `(a, b)`, `WHERE b = 1`      | reorder the index, or add one on `b`                           |
| Calculating on the column        | `WHERE salary * 12 > 2000000`      | `WHERE salary > 2000000 / 12.0`                                |
| Comparing different types        | text column compared with a number | compare with the same type                                     |
| Filter matches most of the table | `WHERE status <> 'cancelled'`      | nothing to fix: a scan is really faster here                   |

In SQLite, the function case looks like this:

```
 WHERE strftime('%Y', hire_date) = '2021'                  ->  SCAN employees
 WHERE hire_date >= '2021-01-01' AND hire_date < '2022-01-01'
                                                           ->  SEARCH employees USING INDEX idx_emp_hire
```

The index is sorted by `hire_date`, not by "the year of hire_date", so the database has to calculate the function for every row.

#### Q34. How would you speed up a slow query? ⭐⭐

1. **Read the plan:** `EXPLAIN` (MySQL), `EXPLAIN ANALYZE` (PostgreSQL), `EXPLAIN QUERY PLAN` (SQLite). Look for full scans of big tables.
2. **Add the right index** for the columns in WHERE, JOIN and ORDER BY, and check that the plan now uses it.
3. **Fix things that block indexes** (Q33).
4. **Fetch less:** name only the columns you need, add `LIMIT`, filter in WHERE rather than HAVING.
5. **Rewrite:** replace a slow correlated subquery with a join, `NOT IN` with `NOT EXISTS`, or a big `OFFSET` with keyset pagination (`WHERE id > last_seen_id`).
6. **Bigger changes:** cache results, keep a summary table, or partition a huge table.

#### Q35. Does the primary key need an index?

No. The database creates one automatically for the primary key and for `UNIQUE` columns. Foreign keys are **not** always indexed automatically (PostgreSQL doesn't), so add an index on foreign key columns you join on.

---

## Part 4: Transactions and concurrency

These are explained in detail, with diagrams, in [README Lesson 16](README.md#lesson-16-transactions-acid-locks-and-mvcc). Below are the short answers to say in an interview.

#### Q36. What is a transaction? ⭐⭐

A group of steps treated as **one action**: either all of them happen, or none do. Example: a money transfer is "take ₹5,000 from Ravi" plus "give ₹5,000 to Fatima". If the second step fails, the first must be undone.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 5000 WHERE id = 1;
UPDATE accounts SET balance = balance + 5000 WHERE id = 2;
COMMIT;
```

#### Q37. Explain ACID with an example ⭐⭐

Use the transfer:

| Letter          | Meaning                               | In the transfer                                 |
| --------------- | ------------------------------------- | ----------------------------------------------- |
| **Atomicity**   | all or nothing                        | both updates happen, or neither does            |
| **Consistency** | the rules always hold                 | no balance goes below 0; the total stays 12,000 |
| **Isolation**   | transactions don't disturb each other | no one sees the money "in flight"               |
| **Durability**  | committed means permanent             | after "success", even a crash can't lose it     |

**Follow-up:** "Which one is partly the app's job?" **Consistency.** The database checks the constraints you declared, but it can't know your business rules.

#### Q38. What is autocommit?

Without `BEGIN`, most databases treat **each statement as its own transaction** and commit it straight away. You need `BEGIN ... COMMIT` when **two or more statements must succeed together**. (Oracle is the exception: it waits for your `COMMIT`.)

#### Q39. How does a database survive a crash? ⭐

With the **write-ahead log (WAL)**:

1. Changes are made to pages in **memory** and recorded in a **log**.
2. On COMMIT, the log is **forced to disk** (fsync). Only then does the user get "OK".
3. The real table files are updated later, in the background.
4. After a crash, the database reads the log: committed work is **redone**; uncommitted work is **undone or ignored**.

Writing the log first is fast, because it only adds to the end of one file.

#### Q40. What is a lost update, and how do you prevent it? ⭐

Two transactions read the same value, and the second write wipes out the first:

```
 T1 reads 10,000         T2 reads 10,000
 T1 writes 11,000        T2 writes 10,500   <- T1's +1,000 is lost
```

Prevent it with:

- **An atomic update:** `UPDATE accounts SET balance = balance + 1000 ...` (the database reads and writes in one step).
- **Pessimistic locking:** `SELECT ... FOR UPDATE`, so the second transaction waits.
- **Optimistic locking:** a `version` column, so the second write changes 0 rows and retries.

#### Q41. What is the difference between a read lock and a write lock? ⭐

| I want a...    | Someone holds a READ lock | Someone holds a WRITE lock |
| -------------- | ------------------------- | -------------------------- |
| **READ lock**  | allowed                   | wait                       |
| **WRITE lock** | wait                      | wait                       |

- A **read (shared) lock**: many can hold it together; nobody may change the data meanwhile.
- A **write (exclusive) lock**: only one holder; everyone else waits.
- Write locks are held until **COMMIT or ROLLBACK**.

#### Q42. Pessimistic or optimistic locking: when do you use each? ⭐⭐

|                            | Pessimistic                              | Optimistic                                |
| -------------------------- | ---------------------------------------- | ----------------------------------------- |
| Idea                       | lock first, then work                    | don't lock; check before saving           |
| How                        | `SELECT ... FOR UPDATE`                  | `UPDATE ... WHERE id = ? AND version = ?` |
| On a clash                 | the other transaction **waits**          | the save changes **0 rows**; retry        |
| Use when                   | clashes are common (seat booking, stock) | clashes are rare (editing a profile)      |
| Works across web requests? | no (locks are per transaction)           | **yes**                                   |

```sql
-- optimistic: you read the row when its version was 7
UPDATE products SET price = 950, version = version + 1
WHERE product_id = 1 AND version = 7;
-- 0 rows changed -> someone saved first: reload and try again
```

#### Q43. How do you stop two people booking the same seat? ⭐⭐

Any of these:

1. **A UNIQUE constraint** on `(show_id, seat_no)` in the bookings table. The second INSERT fails. This is the simplest and strongest.
2. **Pessimistic locking:** `SELECT ... FROM seats WHERE seat_id = ? FOR UPDATE`, check it's free, then book.
3. **Optimistic locking** or an atomic conditional update: `UPDATE seats SET status = 'booked' WHERE seat_id = ? AND status = 'free'`, then check that 1 row changed.

#### Q44. What is MVCC? ⭐

**Multi-Version Concurrency Control.** When a row changes, the database keeps the **old version** for a while. Each reader sees a **snapshot**: the data as committed when the snapshot was taken.

- **Readers don't block writers, and writers don't block readers.**
- Two writers on the **same row** still wait for each other.
- Old versions are cleaned up later (VACUUM in PostgreSQL, purge in MySQL).
- Used by PostgreSQL, Oracle and MySQL InnoDB.

#### Q45. How does 2PC work, and what is its weakness? How is 3PC different? ⭐

**2PC:** a coordinator asks every database "can you commit?" (phase 1). Each one does the work, saves it, keeps its locks and votes YES or NO. If all say YES, the coordinator says COMMIT; otherwise ABORT (phase 2).

**Weakness: it can block.** If the coordinator crashes after everyone voted YES, the databases can't commit or abort on their own. They wait with locks held until it comes back.

**3PC** adds a "pre-commit" step ("everyone said YES, get ready"), so after a timeout each database can decide by itself. But if the **network splits**, one side may commit and the other abort. It is also slower, so it is rarely used in practice.

#### Q46. What is a Saga? ⭐

A chain of small transactions, **one per service**, each committed straight away. If a later step fails, **undo steps** (compensating transactions) run for the earlier ones, for example "refund the payment, cancel the order".

- It holds no locks across services, so nothing gets stuck.
- But others can see the in-between state, so the data is correct only **after a short while** (eventual consistency).
- Each step must be safe to repeat (idempotent), because messages can arrive twice.
- **Choreography:** each service reacts to the previous one's event. **Orchestration:** one orchestrator tells each service what to do.

---
