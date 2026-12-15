# SQL Notes: Lessons 1 to 11

| #   | Lesson                                                            | One-line idea                                                        |
| --- | ----------------------------------------------------------------- | -------------------------------------------------------------------- |
| 1   | [Databases and tables](#lesson-1-databases-and-tables)            | Data lives in tables made of rows and columns                        |
| 2   | [SELECT: picking columns](#lesson-2-select-picking-columns)       | Choose, rename, calculate and de-duplicate columns                   |
| 3   | [WHERE: filtering rows](#lesson-3-where-filtering-rows)           | Keep only the rows you want                                          |
| 4   | [ORDER BY and LIMIT](#lesson-4-order-by-and-limit)                | Sort the rows and take only some of them                             |
| 5   | [Functions and CASE](#lesson-5-functions-and-case)                | Change values row by row, and write if-then logic                    |
| 6   | [Aggregate functions](#lesson-6-aggregate-functions)              | Turn many rows into one number                                       |
| 7   | [GROUP BY and HAVING](#lesson-7-group-by-and-having)              | One summary row per group, and filter the groups                     |
| 8   | [How a query runs](#lesson-8-how-a-query-runs)                    | The order you write clauses in is not the order they run in          |
| 9   | [JOINs](#lesson-9-joins)                                          | Combine rows from two tables: INNER, LEFT, RIGHT, FULL and CROSS     |
| 10  | [Self joins and anti joins](#lesson-10-self-joins-and-anti-joins) | Join a table to itself, find what is missing, join on ranges         |
| 11  | [UNION, INTERSECT, EXCEPT](#lesson-11-union-intersect-except)     | Stack results on top of each other, or find what they share or don't |

---

## The sample database (used in every example)

Keep this section open while reading. All examples use these tables.

**`employees`** (salary is a monthly amount in rupees)

| emp_id | name         | dept_id | manager_id | salary | hire_date  | email          |
| ------ | ------------ | ------- | ---------- | ------ | ---------- | -------------- |
| 1      | Asha Rao     | 1       | NULL       | 250000 | 2018-03-12 | asha@corp.in   |
| 2      | Vikram Shah  | 1       | 1          | 180000 | 2019-07-01 | vikram@corp.in |
| 3      | Neha Gupta   | 1       | 2          | 120000 | 2021-01-15 | neha@corp.in   |
| 4      | Rahul Verma  | 1       | 2          | 120000 | 2022-06-20 | NULL           |
| 5      | Priya Nair   | 2       | 1          | 150000 | 2019-11-05 | priya@corp.in  |
| 6      | Arjun Mehta  | 2       | 5          | 90000  | 2021-09-10 | arjun@corp.in  |
| 7      | Sara Khan    | 2       | 6          | 95000  | 2023-02-01 | NULL           |
| 8      | Kiran Das    | 3       | 1          | 110000 | 2020-04-18 | kiran@corp.in  |
| 9      | Meera Iyer   | 3       | 8          | 70000  | 2022-12-01 | meera@corp.in  |
| 10     | Rohan Joshi  | 4       | 1          | 85000  | 2020-08-25 | rohan@corp.in  |
| 11     | Ananya Bose  | NULL    | 2          | 60000  | 2024-01-08 | NULL           |
| 12     | Dev Malhotra | 1       | 3          | 135000 | 2023-05-15 | dev@corp.in    |

Watch out for the NULLs: Ananya has no department, and Rahul, Sara and Ananya have no email. Many trick questions use exactly these rows.

**`departments`**

| dept_id | dept_name   | location  |
| ------- | ----------- | --------- |
| 1       | Engineering | Bengaluru |
| 2       | Sales       | Mumbai    |
| 3       | Marketing   | Delhi     |
| 4       | HR          | Bengaluru |
| 5       | Legal       | Pune      |

**`products`**

| product_id | name       | category    | price |
| ---------- | ---------- | ----------- | ----- |
| 1          | Laptop     | Electronics | 60000 |
| 2          | Headphones | Electronics | 3000  |
| 3          | Desk Chair | Furniture   | 8000  |
| 4          | Coffee Mug | Kitchen     | 400   |
| 5          | Notebook   | Stationery  | 150   |
| 6          | Monitor    | Electronics | 15000 |
| 7          | Bookshelf  | Furniture   | 12000 |

**`customers`**

| customer_id | name          | city      | signup_date |
| ----------- | ------------- | --------- | ----------- |
| 1           | Ravi Kumar    | Bengaluru | 2024-01-05  |
| 2           | Fatima Sheikh | Mumbai    | 2024-02-11  |
| 3           | John Dsouza   | Goa       | 2024-02-20  |
| 4           | Lakshmi Menon | Kochi     | 2024-03-02  |
| 5           | Aman Singh    | Delhi     | 2024-03-15  |
| 6           | Pooja Reddy   | Hyderabad | 2024-04-01  |

**`orders`**

| order_id | customer_id | product_id | quantity | amount | order_date | status    |
| -------- | ----------- | ---------- | -------- | ------ | ---------- | --------- |
| 101      | 1           | 1          | 1        | 60000  | 2024-01-10 | delivered |
| 102      | 1           | 2          | 2        | 6000   | 2024-01-12 | delivered |
| 103      | 2           | 3          | 1        | 8000   | 2024-02-14 | delivered |
| 104      | 3           | 4          | 4        | 1600   | 2024-02-25 | cancelled |
| 105      | 2           | 6          | 1        | 15000  | 2024-03-01 | delivered |
| 106      | 4           | 5          | 10       | 1500   | 2024-03-05 | delivered |
| 107      | 1           | 4          | 2        | 800    | 2024-03-18 | shipped   |
| 108      | 5           | 1          | 1        | 60000  | 2024-03-20 | delivered |
| 109      | 3           | 2          | 1        | 3000   | 2024-04-02 | delivered |
| 110      | 4           | 3          | 2        | 16000  | 2024-04-10 | shipped   |
| 111      | 2           | 2          | 1        | 3000   | 2024-04-15 | cancelled |
| 112      | 5           | 6          | 2        | 30000  | 2024-04-22 | delivered |
| 113      | 1           | 6          | 1        | 15000  | 2024-05-03 | pending   |
| 114      | 4           | 2          | 1        | 3000   | 2024-05-08 | delivered |
| 115      | 3           | 1          | 1        | 60000  | 2024-05-20 | delivered |

How the tables connect:

```
 departments                employees                    customers
+-------------+          +---------------+             +--------------+
| dept_id (PK)|<---------| dept_id  (FK) |             |customer_id PK|<--+
| dept_name   |          | emp_id   (PK) |<--+         | name         |   |
| location    |          | manager_id(FK)|---+ (points  | city         |   |
+-------------+          | name, salary  |    to boss) +--------------+   |
                         +---------------+                                |
  products                 orders                                         |
+---------------+        +----------------+                               |
|product_id (PK)|<-------| product_id (FK)|                               |
| name, category|        | customer_id(FK)|-------------------------------+
| price         |        | order_id   (PK)|
+---------------+        | amount, status |
                         +----------------+
PK = primary key (unique id of the row)   FK = foreign key (points to a PK)
```

---

## Lesson 1: Databases and tables

### The idea in simple words

A **database** is an organised place to keep data so you can find it again quickly. Think of it as a very strict, very fast cupboard of spreadsheets.

Most business software (banking apps, Swiggy, Zomato, HR tools) uses a **relational database**. It stores data in **tables**.

A table looks like an Excel sheet, but with strict rules:

| Word                 | Also called | Meaning                                                                                           | Example                                             |
| -------------------- | ----------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| **Row**              | record      | One thing                                                                                         | One employee (Asha Rao)                             |
| **Column**           | field       | One fact about every thing                                                                        | `salary`                                            |
| **Primary key (PK)** |             | A column whose value is **unique** for every row. It points at exactly one row.                   | `emp_id`                                            |
| **Foreign key (FK)** |             | A column that holds **another table's primary key**. This link is the "relation" in "relational". | `employees.dept_id` points to `departments.dept_id` |

Every value in one column has the same type: a number, text or a date.

```
                employees table
         columns (fields) --->
        +--------+-------------+---------+--------+
        | emp_id | name        | dept_id | salary |
        +--------+-------------+---------+--------+
row --> |   1    | Asha Rao    |    1    | 250000 |   <- one record
row --> |   2    | Vikram Shah |    1    | 180000 |
        +--------+-------------+---------+--------+
            ^                       ^
       primary key            foreign key (points to departments)
```

### What SQL is

**SQL** (Structured Query Language) is the language you use to talk to the database.

SQL is **declarative**: you say **what** you want ("names of people in Sales"), not **how** to get it. The database works out the "how" by itself.

### The five families of SQL commands

| Family  | Full name                    | What it does                              | Commands                     |
| ------- | ---------------------------- | ----------------------------------------- | ---------------------------- |
| **DQL** | Data Query Language          | **Reads** data                            | `SELECT`                     |
| **DML** | Data Manipulation Language   | **Changes rows**                          | `INSERT`, `UPDATE`, `DELETE` |
| **DDL** | Data Definition Language     | **Changes structure** (tables themselves) | `CREATE`, `ALTER`, `DROP`    |
| **DCL** | Data Control Language        | **Controls who can access**               | `GRANT`, `REVOKE`            |
| **TCL** | Transaction Control Language | **Controls transactions**                 | `COMMIT`, `ROLLBACK`         |

### Syntax

```sql
SELECT * FROM table_name;
```

`*` means "every column". No `WHERE` means "every row".

### Examples

List every table in the database (SQLite keeps a catalogue of its own tables):

```sql
SELECT name FROM sqlite_master WHERE type = 'table';
```

In MySQL you would write `SHOW TABLES;` instead.

### Dialects (different databases)

MySQL, PostgreSQL, SQL Server, Oracle and SQLite all speak SQL, and about **90% is the same**. The course runs SQLite in the browser, so these notes use SQLite, and point out where others differ.

### Common mistakes

- Thinking `DELETE` and `DROP` are the same. `DELETE` removes **rows** (DML). `DROP` removes the **whole table** (DDL).
- Thinking a foreign key is the table's own id. `emp_id` is the employees table's own primary key; `dept_id` inside employees is the foreign key.
- Using `SELECT *` in real code. It is fine for exploring, but in real code name the columns you need (more on this in Lesson 2).

---

## Lesson 2: SELECT: picking columns

### The idea in simple words

Every read query starts with two words:

- `SELECT` = **which columns** you want to see
- `FROM` = **which table** they come from

Think of `SELECT` as choosing which columns of the spreadsheet to keep visible.

### Syntax

```sql
SELECT column1, column2, ...      -- pick columns
FROM table_name;

SELECT column AS new_name ...     -- rename a column in the result
SELECT column * 12 AS annual ...  -- calculate a new column
SELECT DISTINCT column ...        -- remove duplicate rows
-- one-line comment
/* comment over
   many lines */
```

### 2.1 Pick only some columns

```sql
SELECT name, salary FROM employees;
```

| name        | salary |
| ----------- | ------ |
| Asha Rao    | 250000 |
| Vikram Shah | 180000 |
| Neha Gupta  | 120000 |
| Rahul Verma | 120000 |
| Priya Nair  | 150000 |
| Arjun Mehta | 90000  |
| ...         | ...    |

All 12 rows come back, but only 2 columns.

### 2.2 Rename with AS, and calculate new columns

```sql
SELECT name, salary AS monthly, salary * 12 AS annual
FROM employees;
```

| name        | monthly | annual  |
| ----------- | ------- | ------- |
| Asha Rao    | 250000  | 3000000 |
| Vikram Shah | 180000  | 2160000 |
| Neha Gupta  | 120000  | 1440000 |
| Rahul Verma | 120000  | 1440000 |
| ...         | ...     | ...     |

- `AS monthly` only changes the **heading in the result**. The real table is **not** changed.
- `salary * 12` creates a brand new column on the fly. You can use `+ - * /`.
- The name after `AS` is called an **alias**.

Another example: 10% discount on every product.

```sql
SELECT name, price, price * 0.9 AS sale_price FROM products;
```

| name       | price | sale_price |
| ---------- | ----- | ---------- |
| Laptop     | 60000 | 54000.0    |
| Headphones | 3000  | 2700.0     |
| Desk Chair | 8000  | 7200.0     |
| ...        | ...   | ...        |

Using `0.9` (a decimal) instead of `9/10` avoids integer division (see Lesson 5).

### 2.3 DISTINCT: remove duplicates

`DISTINCT` shows each different value only once.

```sql
SELECT DISTINCT dept_id FROM employees;
```

| dept_id |
| ------- |
| 1       |
| 2       |
| 3       |
| 4       |
| NULL    |

The `employees` table has 12 rows but only 5 different `dept_id` values. Notice **NULL counts as one distinct value**.

**Very important: DISTINCT works on the whole row you select, not on one column.**

```sql
SELECT DISTINCT category, price > 10000 AS pricey FROM products;
```

| category    | pricey |
| ----------- | ------ |
| Electronics | 1      |
| Electronics | 0      |
| Furniture   | 0      |
| Kitchen     | 0      |
| Stationery  | 0      |
| Furniture   | 1      |

"Electronics" appears twice because the **pair** (Electronics, 1) is different from the pair (Electronics, 0). DISTINCT removes rows where **every selected column** is the same.

```
DISTINCT looks at the full selected row:

 (Electronics, 1)  Laptop 60000      \ same pair -> keep once
 (Electronics, 1)  Monitor 15000     /
 (Electronics, 0)  Headphones 3000   -> different pair -> also kept
```

(`price > 10000` is a true/false test. SQLite shows true as `1` and false as `0`.)

### Why avoid SELECT \* (interview favourite)

1. It sends columns you don't need over the network (slower).
2. Code can break when someone adds a new column to the table.
3. It stops the database from using a "covering index" (an index that already has all the columns you need, covered in later lessons).

So: **name the columns you need.**

### Common mistakes

- Thinking `AS` renames the column in the table. It only renames it in your result.
- Thinking `SELECT DISTINCT a, b` removes duplicates of `a` only. It removes duplicate **(a, b) pairs**.
- Forgetting the comma between columns: `SELECT name salary` actually means "show `name`, renamed to `salary`". No error, just a wrong result.
- Writing a trailing comma: `SELECT name, salary, FROM employees` is an error.

---

## Lesson 3: WHERE: filtering rows

### The idea in simple words

`SELECT` chooses **columns**. `WHERE` chooses **rows**.

`WHERE` checks every row against a condition. If the condition is **true**, the row is kept. If it is false (or unknown, see NULL below), the row is thrown away.

```
 all 12 employees ---> [ WHERE salary > 100000 ] ---> 7 employees
                          test each row:
                          Asha 250000  -> true   keep
                          Arjun 90000  -> false  drop
                          ...
```

### Syntax

```sql
SELECT columns
FROM table
WHERE condition;
```

### 3.1 Comparison operators

| Operator     | Meaning               | Example                     |
| ------------ | --------------------- | --------------------------- |
| `=`          | equal to              | `dept_id = 1`               |
| `<>` or `!=` | **not equal to**      | `status <> 'cancelled'`     |
| `<`          | less than             | `salary < 90000`            |
| `>`          | greater than          | `salary > 100000`           |
| `<=`         | less than or equal    | `price <= 400`              |
| `>=`         | greater than or equal | `hire_date >= '2023-01-01'` |

`<>` and `!=` mean exactly the same thing. `<>` is the official SQL standard spelling, so it works everywhere; `!=` also works in almost every database.

Text and dates go in **single quotes**: `'Sales'`, `'2024-01-31'`. Numbers don't need quotes.

```sql
SELECT name, salary FROM employees WHERE salary > 100000;
```

| name         | salary |
| ------------ | ------ |
| Asha Rao     | 250000 |
| Vikram Shah  | 180000 |
| Neha Gupta   | 120000 |
| Rahul Verma  | 120000 |
| Priya Nair   | 150000 |
| Kiran Das    | 110000 |
| Dev Malhotra | 135000 |

### 3.2 Combine conditions: AND, OR, NOT

| Word  | Keeps the row when                |
| ----- | --------------------------------- |
| `AND` | **both** sides are true           |
| `OR`  | **at least one** side is true     |
| `NOT` | the condition is false (flips it) |

**Trap: AND runs before OR** (just like `*` runs before `+` in maths). Use brackets to be safe.

With brackets (correct):

```sql
SELECT name, dept_id, salary, hire_date
FROM employees
WHERE dept_id = 1 AND (salary > 150000 OR hire_date >= '2023-01-01');
```

| name         | dept_id | salary | hire_date  |
| ------------ | ------- | ------ | ---------- |
| Asha Rao     | 1       | 250000 | 2018-03-12 |
| Vikram Shah  | 1       | 180000 | 2019-07-01 |
| Dev Malhotra | 1       | 135000 | 2023-05-15 |

Meaning: "Engineering people who are either highly paid or hired recently."

Without brackets (wrong):

```sql
WHERE dept_id = 1 AND salary > 150000 OR hire_date >= '2023-01-01'
```

| name         | dept_id | salary | hire_date  |
| ------------ | ------- | ------ | ---------- |
| Asha Rao     | 1       | 250000 | 2018-03-12 |
| Vikram Shah  | 1       | 180000 | 2019-07-01 |
| Sara Khan    | 2       | 95000  | 2023-02-01 |
| Ananya Bose  | NULL    | 60000  | 2024-01-08 |
| Dev Malhotra | 1       | 135000 | 2023-05-15 |

The database read it as `(dept_id = 1 AND salary > 150000) OR (hire_date >= '2023-01-01')`, so Sara (Sales) and Ananya (no department) sneaked in.

### 3.3 IN: shorthand for many ORs

```sql
WHERE dept_id IN (2, 3)
-- is the same as
WHERE dept_id = 2 OR dept_id = 3
```

```sql
SELECT name, dept_id FROM employees WHERE dept_id IN (2, 3);
```

| name        | dept_id |
| ----------- | ------- |
| Priya Nair  | 2       |
| Arjun Mehta | 2       |
| Sara Khan   | 2       |
| Kiran Das   | 3       |
| Meera Iyer  | 3       |

Works with text too:

```sql
SELECT order_id, status FROM orders WHERE status IN ('cancelled', 'pending');
```

| order_id | status    |
| -------- | --------- |
| 104      | cancelled |
| 111      | cancelled |
| 113      | pending   |

`NOT IN` is the opposite: `WHERE dept_id NOT IN (1, 2)` gives Kiran, Meera and Rohan (Ananya is missing because her dept_id is NULL, see 3.6).

### 3.4 BETWEEN: a range, both ends included

```sql
SELECT name, salary FROM employees WHERE salary BETWEEN 90000 AND 120000;
```

| name        | salary |
| ----------- | ------ |
| Neha Gupta  | 120000 |
| Rahul Verma | 120000 |
| Arjun Mehta | 90000  |
| Sara Khan   | 95000  |
| Kiran Das   | 110000 |

90000 and 120000 themselves are **included**. `BETWEEN a AND b` means `>= a AND <= b`.

It works with dates too:

```sql
SELECT name, hire_date FROM employees
WHERE dept_id IN (2, 3)
  AND hire_date BETWEEN '2020-01-01' AND '2022-12-31';
```

| name        | hire_date  |
| ----------- | ---------- |
| Arjun Mehta | 2021-09-10 |
| Kiran Das   | 2020-04-18 |
| Meera Iyer  | 2022-12-01 |

### 3.5 LIKE: text patterns

Two wildcard symbols:

| Symbol | Means                                | Example | Matches            |
| ------ | ------------------------------------ | ------- | ------------------ |
| `%`    | any number of characters (even zero) | `'A%'`  | starts with A      |
| `_`    | exactly **one** character            | `'_a%'` | second letter is a |

| Pattern  | Meaning              |
| -------- | -------------------- |
| `'A%'`   | starts with A        |
| `'%a'`   | ends with a          |
| `'%an%'` | has "an" anywhere    |
| `'_a%'`  | a is the 2nd letter  |
| `'____'` | exactly 4 characters |

```sql
SELECT name FROM employees WHERE name LIKE '%a';    -- ends with a
```

| name         |
| ------------ |
| Neha Gupta   |
| Rahul Verma  |
| Arjun Mehta  |
| Dev Malhotra |

```sql
SELECT name FROM employees WHERE name LIKE '_a%';   -- 2nd letter is a
```

| name        |
| ----------- |
| Rahul Verma |
| Sara Khan   |

**Dialect note:** in SQLite and MySQL, `LIKE` ignores upper/lower case for English letters (`'a%'` also finds "Asha"). PostgreSQL's `LIKE` is case-sensitive; use `ILIKE` there for case-insensitive matching.

### 3.6 NULL is special (the most important trap)

`NULL` means **"unknown" or "missing"**. It is **not** zero, and **not** empty text `''`.

Any normal comparison with NULL gives **unknown** (not true, not false). `WHERE` keeps only **true** rows, so unknown rows are dropped.

```sql
SELECT name FROM employees WHERE email = NULL;   -- returns NOTHING!
SELECT name FROM employees WHERE email IS NULL;  -- the right way
```

`email = NULL` gives an empty result. `email IS NULL` gives:

| name        |
| ----------- |
| Rahul Verma |
| Sara Khan   |
| Ananya Bose |

Rule: **always use `IS NULL` / `IS NOT NULL`** to check for missing values.

```
 Three-valued logic: a condition can be TRUE, FALSE or UNKNOWN

   NULL = NULL      -> UNKNOWN   (two unknowns are not known to be equal)
   NULL <> 1        -> UNKNOWN
   NULL IS NULL     -> TRUE
   1 + NULL         -> NULL

   WHERE keeps only TRUE. FALSE and UNKNOWN are both dropped.
```

### 3.7 The famous `<>` trap (interview favourite)

Question: "Employees **not** in department 1."

```sql
SELECT name, dept_id FROM employees WHERE dept_id <> 1;
```

| name        | dept_id |
| ----------- | ------- |
| Priya Nair  | 2       |
| Arjun Mehta | 2       |
| Sara Khan   | 2       |
| Kiran Das   | 3       |
| Meera Iyer  | 3       |
| Rohan Joshi | 4       |

**Ananya is missing!** Her dept_id is NULL, and `NULL <> 1` is unknown, so the row is silently dropped. To keep her:

```sql
SELECT name, dept_id FROM employees WHERE dept_id <> 1 OR dept_id IS NULL;
```

| name        | dept_id |
| ----------- | ------- |
| Priya Nair  | 2       |
| Arjun Mehta | 2       |
| Sara Khan   | 2       |
| Kiran Das   | 3       |
| Meera Iyer  | 3       |
| Rohan Joshi | 4       |
| Ananya Bose | NULL    |

Bonus trap: if a `NOT IN` list contains a NULL, the query returns **no rows at all**. `WHERE dept_id NOT IN (1, NULL)` returns nothing, because every comparison with that NULL is unknown.

### Common mistakes

- Writing `= NULL` instead of `IS NULL`.
- Forgetting `<>` and `NOT IN` drop NULL rows.
- Mixing AND and OR without brackets.
- Putting double quotes around text: use `'Sales'` (single quotes). In many databases double quotes mean a column name, not text.
- Thinking BETWEEN leaves out the end values. It includes both ends.
- Writing `WHERE dept_id = 2, 3`. Use `IN (2, 3)`.

---

## Lesson 4: ORDER BY and LIMIT

### The idea in simple words

- `ORDER BY` **sorts** the result.
- `LIMIT` keeps only the **first few** rows.
- `OFFSET` **skips** some rows first.

Important: without `ORDER BY`, the database may return rows in **any order it likes**, and that order can change from one run to the next. **If order matters, always write ORDER BY.**

### Syntax

```sql
SELECT columns
FROM table
WHERE condition
ORDER BY col1 [ASC|DESC], col2 [ASC|DESC]
LIMIT n OFFSET m;
```

- `ASC` = ascending, smallest first (A to Z, oldest date first). **This is the default.**
- `DESC` = descending, largest first.

### 4.1 Sort by one column

```sql
SELECT name, salary FROM employees ORDER BY salary DESC;
```

| name         | salary |
| ------------ | ------ |
| Asha Rao     | 250000 |
| Vikram Shah  | 180000 |
| Priya Nair   | 150000 |
| Dev Malhotra | 135000 |
| Neha Gupta   | 120000 |
| Rahul Verma  | 120000 |
| Kiran Das    | 110000 |
| Sara Khan    | 95000  |
| Arjun Mehta  | 90000  |
| Rohan Joshi  | 85000  |
| Meera Iyer   | 70000  |
| Ananya Bose  | 60000  |

### 4.2 Sort by several columns

```sql
SELECT name, dept_id, salary FROM employees
ORDER BY dept_id, salary DESC;
```

| name         | dept_id | salary |
| ------------ | ------- | ------ |
| Ananya Bose  | NULL    | 60000  |
| Asha Rao     | 1       | 250000 |
| Vikram Shah  | 1       | 180000 |
| Dev Malhotra | 1       | 135000 |
| Neha Gupta   | 1       | 120000 |
| Rahul Verma  | 1       | 120000 |
| Priya Nair   | 2       | 150000 |
| Sara Khan    | 2       | 95000  |
| Arjun Mehta  | 2       | 90000  |
| Kiran Das    | 3       | 110000 |
| Meera Iyer   | 3       | 70000  |
| Rohan Joshi  | 4       | 85000  |

First it sorts by `dept_id` (smallest first). **Only when two rows have the same dept_id** does it look at salary (highest first). The second column is a **tie-breaker**.

Notice `ASC`/`DESC` applies to **each column separately**. `dept_id` here is ASC (default), `salary` is DESC.

Also notice: the NULL dept_id came **first**. In SQLite and MySQL, NULLs sort first in ascending order. In PostgreSQL they sort last.

### 4.3 Sort by an alias or expression

```sql
SELECT name, salary * 12 AS annual FROM employees ORDER BY annual DESC LIMIT 3;
```

| name        | annual  |
| ----------- | ------- |
| Asha Rao    | 3000000 |
| Vikram Shah | 2160000 |
| Priya Nair  | 1800000 |

ORDER BY can use the alias `annual` because ORDER BY runs **after** SELECT (WHERE cannot; that comes in Lesson 8).

### 4.4 LIMIT: the top N

```sql
SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 3;
```

| name        | salary |
| ----------- | ------ |
| Asha Rao    | 250000 |
| Vikram Shah | 180000 |
| Priya Nair  | 150000 |

"Top 3 earners" = sort high to low, then keep 3. Always pair `LIMIT` with `ORDER BY`, otherwise "first 3" means "any 3".

### 4.5 OFFSET: skip some rows

`LIMIT 4 OFFSET 4` = skip the first 4 rows, then take the next 4.

```sql
SELECT emp_id, name FROM employees ORDER BY emp_id LIMIT 4 OFFSET 4;
```

| emp_id | name        |
| ------ | ----------- |
| 5      | Priya Nair  |
| 6      | Arjun Mehta |
| 7      | Sara Khan   |
| 8      | Kiran Das   |

```
 sorted rows:  1  2  3  4 | 5  6  7  8 | 9 10 11 12
               \_________/ \_________/
               OFFSET 4     LIMIT 4
               (skipped)    (returned)
```

Second-highest salary (a classic interview question):

```sql
SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

| name        | salary |
| ----------- | ------ |
| Vikram Shah | 180000 |

(This simple version works when there are no ties at the top. Later lessons show stronger ways.)

### 4.6 Pagination (showing results page by page)

Like the "Page 1, 2, 3" buttons on Amazon search results.

```
 page p, n rows per page  ->  LIMIT n OFFSET (p - 1) * n

 page 1 -> LIMIT 5 OFFSET 0
 page 2 -> LIMIT 5 OFFSET 5
 page 3 -> LIMIT 5 OFFSET 10
```

Page 2 of orders, 5 per page:

```sql
SELECT order_id, amount FROM orders ORDER BY order_id LIMIT 5 OFFSET 5;
```

| order_id | amount |
| -------- | ------ |
| 106      | 1500   |
| 107      | 800    |
| 108      | 60000  |
| 109      | 3000   |
| 110      | 16000  |

**Big apps don't use big OFFSETs.** `OFFSET 100000` is slow because the database still walks through all 100000 skipped rows. Large apps use **keyset pagination**: remember the last id you showed, and ask for rows after it.

```sql
SELECT * FROM orders
WHERE order_id > 110      -- last id seen on the previous page
ORDER BY order_id
LIMIT 5;
```

### Dialects

| Database                    | Top 3                                              |
| --------------------------- | -------------------------------------------------- |
| SQLite, MySQL, PostgreSQL   | `... ORDER BY salary DESC LIMIT 3`                 |
| SQL Server                  | `SELECT TOP 3 ... ORDER BY salary DESC`            |
| Standard SQL, Oracle (12c+) | `... ORDER BY salary DESC FETCH FIRST 3 ROWS ONLY` |

To control where NULLs go, add `NULLS FIRST` or `NULLS LAST`:

```sql
SELECT name, dept_id FROM employees ORDER BY dept_id NULLS LAST;
```

Now Ananya (NULL) comes at the end instead of the start.

### Common mistakes

- Using `LIMIT` without `ORDER BY` and expecting "the top" rows.
- Thinking `DESC` applies to every column. `ORDER BY a, b DESC` sorts `a` ascending and only `b` descending.
- Getting OFFSET off by one page: page 2 is `OFFSET 5`, not `OFFSET 10`.
- Expecting the same order every time without ORDER BY.
- Dates as text sort correctly **only** in `YYYY-MM-DD` form. `'15-01-2024'` style would sort wrongly.

---

## Lesson 5: Functions and CASE

### The idea in simple words

A **function** takes a value, does something to it, and gives back a new value. These functions run **once per row** (row by row), so 12 employees in means 12 results out.

```
 name         --> UPPER( ) -->  NAME
 'Asha Rao'                     'ASHA RAO'
 'Neha Gupta'                   'NEHA GUPTA'   (one output per row)
```

(Functions that squash many rows into one number, like SUM, are "aggregate functions" in Lesson 6.)

### 5.1 Text functions

| Function                | What it does                        | Example                                | Result      |
| ----------------------- | ----------------------------------- | -------------------------------------- | ----------- |
| `UPPER(s)`              | capital letters                     | `UPPER('Asha')`                        | `ASHA`      |
| `LOWER(s)`              | small letters                       | `LOWER('Asha')`                        | `asha`      |
| `LENGTH(s)`             | number of characters                | `LENGTH('Asha Rao')`                   | `8`         |
| `TRIM(s)`               | removes spaces at both ends         | `TRIM('  hi  ')`                       | `hi`        |
| `REPLACE(s, a, b)`      | replaces a with b                   | `REPLACE('Desk Chair','Chair','Lamp')` | `Desk Lamp` |
| `SUBSTR(s, start, len)` | piece of text (start counts from 1) | `SUBSTR('Asha Rao', 1, 4)`             | `Asha`      |
| `INSTR(s, x)`           | position of x inside s              | `INSTR('Asha Rao', ' ')`               | `5`         |
| `a \|\| b`              | joins text                          | `'Asha' \|\| ' ' \|\| 'Rao'`           | `Asha Rao`  |

MySQL joins text with `CONCAT('Asha', ' ', 'Rao')` instead of `||`.

```sql
SELECT name, UPPER(name) AS shout, LOWER(name) AS small,
       LENGTH(name) AS letters,
       SUBSTR(name, 1, INSTR(name, ' ') - 1) AS first_name
FROM employees;
```

| name        | shout       | small       | letters | first_name |
| ----------- | ----------- | ----------- | ------- | ---------- |
| Asha Rao    | ASHA RAO    | asha rao    | 8       | Asha       |
| Vikram Shah | VIKRAM SHAH | vikram shah | 11      | Vikram     |
| Neha Gupta  | NEHA GUPTA  | neha gupta  | 10      | Neha       |
| Rahul Verma | RAHUL VERMA | rahul verma | 11      | Rahul      |
| ...         | ...         | ...         | ...     | ...        |

How the first-name trick works, for "Asha Rao":

```
  A  s  h  a     R  a  o
  1  2  3  4  5  6  7  8      <- positions
              ^
     INSTR(name, ' ') = 5     (the space is at position 5)
     5 - 1 = 4                (first name has 4 letters)
     SUBSTR(name, 1, 4) = 'Asha'
```

### 5.2 Number functions

| Function          | What it does              | Example               | Result |
| ----------------- | ------------------------- | --------------------- | ------ |
| `ROUND(x, d)`     | round to d decimal places | `ROUND(10.0 / 3, 2)`  | `3.33` |
| `ABS(x)`          | remove the minus sign     | `ABS(-7)`             | `7`    |
| `CAST(x AS REAL)` | change the type           | `CAST(5 AS REAL) / 2` | `2.5`  |

**The integer division trap:**

```sql
SELECT 5 / 2 AS int_div, 5 * 1.0 / 2 AS real_div,
       ROUND(10.0 / 3, 2) AS rounded, CAST(5 AS REAL) / 2 AS cast_div;
```

| int_div | real_div | rounded | cast_div |
| ------- | -------- | ------- | -------- |
| 2       | 2.5      | 3.33    | 2.5      |

`5 / 2` gives **2**, not 2.5! When both sides are whole numbers (integers), SQLite, PostgreSQL and SQL Server throw away the decimal part. Fix: make one side a decimal, `5 * 1.0 / 2` or `CAST(5 AS REAL) / 2`. (MySQL is different: there `5 / 2` gives 2.5000.)

This matters for things like percentages: `delivered / total * 100` can give 0 if both are integers.

### 5.3 Date functions (SQLite)

In this database dates are text in `YYYY-MM-DD` form.

| Function                      | What it does           | Example                           | Result         |
| ----------------------------- | ---------------------- | --------------------------------- | -------------- |
| `date('now')`                 | today's date           | `date('now')`                     | today          |
| `strftime('%Y-%m', d)`        | format a date          | `strftime('%Y-%m', '2024-01-10')` | `2024-01`      |
| `date(d, '+7 days')`          | add/subtract time      | `date('2024-01-10', '+7 days')`   | `2024-01-17`   |
| `julianday(b) - julianday(a)` | days between two dates |                                   | number of days |

Useful `strftime` codes: `%Y` year, `%m` month, `%d` day.

```sql
SELECT order_id, order_date,
       strftime('%Y-%m', order_date) AS month,
       date(order_date, '+7 days') AS due,
       CAST(julianday('2024-06-01') - julianday(order_date) AS INTEGER) AS days_ago
FROM orders;
```

| order_id | order_date | month   | due        | days_ago |
| -------- | ---------- | ------- | ---------- | -------- |
| 101      | 2024-01-10 | 2024-01 | 2024-01-17 | 143      |
| 102      | 2024-01-12 | 2024-01 | 2024-01-19 | 141      |
| 103      | 2024-02-14 | 2024-02 | 2024-02-21 | 108      |
| 104      | 2024-02-25 | 2024-02 | 2024-03-03 | 97       |
| ...      | ...        | ...     | ...        | ...      |

### 5.4 Handling missing values: COALESCE and NULLIF

**COALESCE(a, b, c, ...)** returns the **first value that is not NULL**. Use it to fill gaps.

```sql
SELECT name, email, COALESCE(email, 'no email') AS contact FROM employees;
```

| name        | email        | contact      |
| ----------- | ------------ | ------------ |
| Neha Gupta  | neha@corp.in | neha@corp.in |
| Rahul Verma | NULL         | no email     |
| Sara Khan   | NULL         | no email     |
| Ananya Bose | NULL         | no email     |
| ...         | ...          | ...          |

`IFNULL(email, 'no email')` does the same in SQLite and MySQL (only two arguments).

**NULLIF(a, b)** returns **NULL when a = b**, otherwise returns a. Its main use is to **avoid dividing by zero**:

```sql
SELECT 10 / NULLIF(0, 0) AS safe_div, NULLIF(5, 3) AS not_equal;
```

| safe_div | not_equal |
| -------- | --------- |
| NULL     | 5         |

`x / NULLIF(y, 0)`: if y is 0, it becomes `x / NULL` = NULL instead of an error.

**Trap:** joining text with NULL gives NULL. `'x' || NULL` is NULL. So `first_name || ' ' || last_name` becomes NULL if either part is missing. Wrap with `COALESCE`.

### 5.5 CASE: if-then-else inside SQL

CASE lets you make decisions per row, like an `if / else if / else` in code.

```sql
CASE
  WHEN condition1 THEN result1
  WHEN condition2 THEN result2
  ELSE default_result
END
```

```sql
SELECT name, salary,
  CASE WHEN salary >= 150000 THEN 'High'
       WHEN salary >= 100000 THEN 'Mid'
       ELSE 'Low' END AS band
FROM employees;
```

| name         | salary | band |
| ------------ | ------ | ---- |
| Asha Rao     | 250000 | High |
| Vikram Shah  | 180000 | High |
| Neha Gupta   | 120000 | Mid  |
| Rahul Verma  | 120000 | Mid  |
| Priya Nair   | 150000 | High |
| Arjun Mehta  | 90000  | Low  |
| Sara Khan    | 95000  | Low  |
| Kiran Das    | 110000 | Mid  |
| Meera Iyer   | 70000  | Low  |
| Rohan Joshi  | 85000  | Low  |
| Ananya Bose  | 60000  | Low  |
| Dev Malhotra | 135000 | Mid  |

How one row flows through CASE:

```
 Vikram, salary 180000
   WHEN salary >= 150000 ?  yes -> 'High'   STOP (first true wins)

 Neha, salary 120000
   WHEN salary >= 150000 ?  no
   WHEN salary >= 100000 ?  yes -> 'Mid'    STOP

 Meera, salary 70000
   no, no -> ELSE 'Low'
```

Rules to remember:

1. Conditions are checked **top to bottom**; the **first true one wins**, the rest are skipped.
2. So put the **strictest test first**. If you write the order wrong:

   ```sql
   CASE WHEN salary >= 100000 THEN 'Mid'
        WHEN salary >= 150000 THEN 'High' ...
   ```

   Asha (250000) gets 'Mid', because `>= 100000` is already true. 'High' is never reached.

3. **Without ELSE, unmatched rows get NULL.**
4. CASE can be used in `SELECT`, `WHERE`, `ORDER BY`, and inside aggregates like `SUM` (Lesson 6).

There is also a short form when you compare one column to fixed values:

```sql
SELECT name,
  CASE dept_id WHEN 1 THEN 'Engineering' WHEN 2 THEN 'Sales' END AS dept
FROM employees;
```

| name        | dept        |
| ----------- | ----------- |
| Asha Rao    | Engineering |
| Priya Nair  | Sales       |
| Kiran Das   | NULL        |
| Ananya Bose | NULL        |

(Kiran's dept 3 has no WHEN and there is no ELSE, so it's NULL.)

**Real world example:** Swiggy tagging restaurants as "Budget / Mid / Premium" by average cost for two is a CASE expression.

### Common mistakes

- `5 / 2 = 2` integer division.
- Putting a looser CASE condition before a stricter one.
- Forgetting `END` at the end of CASE.
- Forgetting ELSE and getting NULLs.
- Joining text with a NULL and getting NULL.
- `SUBSTR` starts counting at **1**, not 0.

---

## Lesson 6: Aggregate functions

### The idea in simple words

Lesson 5 functions work **row by row** (12 rows in, 12 rows out). **Aggregate functions** read **many rows and return one value** (12 rows in, 1 row out).

```
 salary
 250000 \
 180000  \
 120000   \
 ...       >---- SUM(salary) ----> 1465000   (one number)
 60000    /
 135000  /
```

### The five aggregates

| Function              | What it gives                            | NULLs?                                       |
| --------------------- | ---------------------------------------- | -------------------------------------------- |
| `COUNT(*)`            | number of **rows**                       | counts every row, NULL or not                |
| `COUNT(col)`          | number of rows where col is **not NULL** | skips NULLs                                  |
| `COUNT(DISTINCT col)` | number of **different** non-NULL values  | skips NULLs                                  |
| `SUM(col)`            | total                                    | ignores NULLs                                |
| `AVG(col)`            | average                                  | ignores NULLs                                |
| `MIN(col)`            | smallest                                 | ignores NULLs; works on numbers, text, dates |
| `MAX(col)`            | largest                                  | ignores NULLs; works on numbers, text, dates |

### 6.1 Three kinds of COUNT (interview favourite)

```sql
SELECT COUNT(*)                AS all_rows,
       COUNT(email)            AS with_email,
       COUNT(dept_id)          AS with_dept,
       COUNT(DISTINCT dept_id) AS departments_used
FROM employees;
```

| all_rows | with_email | with_dept | departments_used |
| -------- | ---------- | --------- | ---------------- |
| 12       | 9          | 11        | 4                |

- `COUNT(*)` = 12: every employee row.
- `COUNT(email)` = 9: three people have NULL email, so they are skipped.
- `COUNT(dept_id)` = 11: Ananya's NULL dept is skipped.
- `COUNT(DISTINCT dept_id)` = 4: the different values are 1, 2, 3, 4 (NULL is not counted here, even though `SELECT DISTINCT` showed it as a row in Lesson 2).

### 6.2 SUM, AVG, MIN, MAX

```sql
SELECT SUM(salary)            AS payroll,
       ROUND(AVG(salary), 2)  AS avg_salary,
       MIN(salary)            AS lowest,
       MAX(salary)            AS highest
FROM employees;
```

| payroll | avg_salary | lowest | highest |
| ------- | ---------- | ------ | ------- |
| 1465000 | 122083.33  | 60000  | 250000  |

MIN and MAX also work on dates and text:

```sql
SELECT MIN(hire_date) AS first_hire, MAX(hire_date) AS latest_hire,
       MIN(name) AS first_name_az
FROM employees;
```

| first_hire | latest_hire | first_name_az |
| ---------- | ----------- | ------------- |
| 2018-03-12 | 2024-01-08  | Ananya Bose   |

`MIN(name)` = the name that comes first alphabetically.

### 6.3 AVG ignores NULLs (a subtle trap)

Imagine three values: 100, NULL, 200.

| What               | Calculation             | Result |
| ------------------ | ----------------------- | ------ |
| `AVG(x)`           | (100 + 200) / **2**     | 150.0  |
| treating NULL as 0 | (100 + 0 + 200) / **3** | 100.0  |

AVG divides by the number of **non-NULL** values, not by the number of rows. If you want missing values to count as zero, write `AVG(COALESCE(x, 0))`.

### 6.4 Aggregates with WHERE

WHERE filters rows **first**, then the aggregate runs on what is left.

```sql
SELECT SUM(amount) FROM orders WHERE status = 'delivered';
```

| SUM(amount) |
| ----------- |
| 246500      |

### 6.5 Conditional aggregation (CASE inside SUM)

Want several different counts in **one row, one query**? Put CASE inside SUM.

```sql
SELECT SUM(CASE WHEN status = 'delivered' THEN amount ELSE 0 END) AS delivered_revenue,
       SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END)      AS cancelled_orders
FROM orders;
```

| delivered_revenue | cancelled_orders |
| ----------------- | ---------------- |
| 246500            | 2                |

How it works:

```
 order  status      CASE ... THEN 1 ELSE 0   (for cancelled_orders)
 101    delivered   0
 104    cancelled   1
 111    cancelled   1
 ...    ...         0
                    -----
          SUM  =    2
```

Each row becomes a 1 or a 0, and SUM adds them up: that's a count of only the rows you care about. This is the basis of **pivot** reports (turning rows into columns).

PostgreSQL has a shorter way: `COUNT(*) FILTER (WHERE status = 'delivered')`.

### 6.6 Empty input

If no rows match, `COUNT` gives 0 but `SUM`, `AVG`, `MIN`, `MAX` give **NULL**:

```sql
SELECT COUNT(*) AS n, SUM(salary) AS s FROM employees WHERE salary > 999999;
```

| n   | s    |
| --- | ---- |
| 0   | NULL |

Use `COALESCE(SUM(salary), 0)` if you want 0.

**Real world example:** a Swiggy dashboard tile like "Orders today: 1,24,560, average bill ₹412" is one aggregate query over the orders table.

### Common mistakes

- Confusing `COUNT(*)` and `COUNT(column)`. The second skips NULLs.
- Forgetting AVG skips NULLs.
- Mixing a normal column with an aggregate without GROUP BY: `SELECT name, MAX(salary) FROM employees` is an **error** in most databases (which name?). SQLite allows it, but don't rely on it. Use `ORDER BY salary DESC LIMIT 1` instead to get the person.
- Putting an aggregate in WHERE: `WHERE SUM(amount) > 1000` is an error. That's what HAVING is for (Lesson 7).
- Expecting SUM of nothing to be 0. It is NULL.

---

## Lesson 7: GROUP BY and HAVING

### The idea in simple words

In Lesson 6, aggregates turned **the whole table into one row**. Often you want **one summary row per group** instead: "employees **per department**", "revenue **per customer**".

`GROUP BY dept_id` puts rows into **buckets**, one bucket per department. Then every aggregate runs **once per bucket**. You get one output row per bucket.

```
 employees                         buckets by dept_id               result
 ------------------------          -------------------              ---------------------
 Asha    dept 1  250000            [dept 1] Asha, Vikram,     ->    1 | 5 people | avg 161000
 Vikram  dept 1  180000                     Neha, Rahul, Dev
 Neha    dept 1  120000            [dept 2] Priya, Arjun,     ->    2 | 3 people | avg 111667
 Priya   dept 2  150000                     Sara
 Arjun   dept 2   90000            [dept 3] Kiran, Meera      ->    3 | 2 people | avg  90000
 Kiran   dept 3  110000            [dept 4] Rohan             ->    4 | 1 person | avg  85000
 ...                               [NULL]   Ananya            ->  NULL| 1 person | avg  60000
```

### Syntax

```sql
SELECT group_column, AGG(other_column)
FROM table
WHERE row_condition          -- filters ROWS (before grouping)
GROUP BY group_column
HAVING group_condition       -- filters GROUPS (after grouping)
ORDER BY ...
LIMIT ...;
```

### 7.1 Count and average per department

```sql
SELECT dept_id, COUNT(*) AS people, ROUND(AVG(salary)) AS avg_salary
FROM employees
GROUP BY dept_id;
```

| dept_id | people | avg_salary |
| ------- | ------ | ---------- |
| NULL    | 1      | 60000.0    |
| 1       | 5      | 161000.0   |
| 2       | 3      | 111667.0   |
| 3       | 2      | 90000.0    |
| 4       | 1      | 85000.0    |

Notice: **NULL gets its own group** (Ananya). And department 5 (Legal) doesn't appear at all, because no employee has dept_id 5. GROUP BY only makes groups from rows that exist.

### 7.2 The golden rule of GROUP BY

> Every column in `SELECT` must either be **in the GROUP BY** or be **inside an aggregate**.

Why? Ask for `name` per department and the database says: **which name?** Department 1 has five names in its bucket.

```sql
-- WRONG (error in most databases)
SELECT dept_id, name, COUNT(*) FROM employees GROUP BY dept_id;

-- RIGHT
SELECT dept_id, COUNT(*) FROM employees GROUP BY dept_id;
```

(SQLite and old MySQL let the wrong one run and pick some random name. Don't rely on it.)

### 7.3 More examples

Products per category:

```sql
SELECT category, COUNT(*) AS products, MAX(price) AS max_price
FROM products
GROUP BY category;
```

| category    | products | max_price |
| ----------- | -------- | --------- |
| Electronics | 3        | 60000     |
| Furniture   | 2        | 12000     |
| Kitchen     | 1        | 400       |
| Stationery  | 1        | 150       |

Orders per status, most common first:

```sql
SELECT status, COUNT(*) AS n FROM orders GROUP BY status ORDER BY n DESC;
```

| status    | n   |
| --------- | --- |
| delivered | 10  |
| shipped   | 2   |
| cancelled | 2   |
| pending   | 1   |

Total spent per customer, biggest spender first:

```sql
SELECT customer_id, SUM(amount) AS total
FROM orders
GROUP BY customer_id
ORDER BY total DESC;
```

| customer_id | total |
| ----------- | ----- |
| 5           | 90000 |
| 1           | 81800 |
| 3           | 64600 |
| 2           | 26000 |
| 4           | 20500 |

### 7.4 Group by several columns

Several columns make **smaller buckets**: one bucket per **combination**.

```sql
SELECT customer_id, status, COUNT(*) AS orders, SUM(amount) AS total
FROM orders
GROUP BY customer_id, status
ORDER BY customer_id;
```

| customer_id | status    | orders | total |
| ----------- | --------- | ------ | ----- |
| 1           | delivered | 2      | 66000 |
| 1           | pending   | 1      | 15000 |
| 1           | shipped   | 1      | 800   |
| 2           | cancelled | 1      | 3000  |
| 2           | delivered | 2      | 23000 |
| 3           | cancelled | 1      | 1600  |
| 3           | delivered | 2      | 63000 |
| 4           | delivered | 2      | 4500  |
| 4           | shipped   | 1      | 16000 |
| 5           | delivered | 2      | 90000 |

Each (customer, status) pair is one bucket.

### 7.5 Group by an expression (orders per month)

You can group by a calculated value, like the month of a date.

```sql
SELECT strftime('%Y-%m', order_date) AS month, COUNT(*) AS orders
FROM orders
GROUP BY month
ORDER BY month;
```

| month   | orders |
| ------- | ------ |
| 2024-01 | 2      |
| 2024-02 | 2      |
| 2024-03 | 4      |
| 2024-04 | 4      |
| 2024-05 | 3      |

SQLite, MySQL and PostgreSQL let you write the alias `month` in GROUP BY. SQL Server doesn't, so there you repeat the full expression in GROUP BY. Repeating the expression is the safe, portable way.

### 7.6 HAVING: filter the groups

`WHERE` can't use aggregates, because when WHERE runs, the groups don't exist yet. `HAVING` runs **after** grouping, so it can.

```sql
SELECT dept_id, ROUND(AVG(salary)) AS avg_salary
FROM employees
GROUP BY dept_id
HAVING AVG(salary) > 100000;
```

| dept_id | avg_salary |
| ------- | ---------- |
| 1       | 161000.0   |
| 2       | 111667.0   |

Departments 3, 4 and NULL were grouped, then thrown away because their average was not above 100000.

Groups with exactly one person:

```sql
SELECT dept_id, COUNT(*) FROM employees GROUP BY dept_id HAVING COUNT(*) = 1;
```

| dept_id | COUNT(\*) |
| ------- | --------- |
| NULL    | 1         |
| 4       | 1         |

### 7.7 WHERE vs HAVING (interview favourite)

|                                         | WHERE                             | HAVING                 |
| --------------------------------------- | --------------------------------- | ---------------------- |
| Filters                                 | **rows**                          | **groups**             |
| Runs                                    | **before** GROUP BY               | **after** GROUP BY     |
| Can use aggregates (COUNT, SUM, AVG...) | **No**                            | **Yes**                |
| Example                                 | `WHERE hire_date >= '2021-01-01'` | `HAVING COUNT(*) >= 2` |

Using both together:

"Departments that hired at least 2 people since 2021."

- "hired since 2021" is about **each person** (a row) → WHERE
- "at least 2" is about **the department** (a group) → HAVING

```sql
SELECT dept_id, COUNT(*) AS recent_hires
FROM employees
WHERE hire_date >= '2021-01-01'   -- rows first
GROUP BY dept_id
HAVING COUNT(*) >= 2;             -- then groups
```

| dept_id | recent_hires |
| ------- | ------------ |
| 1       | 3            |
| 2       | 2            |

Step by step:

```
 12 employees
     |
     v   WHERE hire_date >= '2021-01-01'
 Neha(1), Rahul(1), Dev(1), Arjun(2), Sara(2), Meera(3), Ananya(NULL)    -> 7 rows
     |
     v   GROUP BY dept_id
 [1]: Neha, Rahul, Dev   [2]: Arjun, Sara   [3]: Meera   [NULL]: Ananya
     |
     v   HAVING COUNT(*) >= 2
 [1]: 3    [2]: 2                                                          -> 2 groups
```

Another one: "Customers with more than 2 orders that were not cancelled."

```sql
SELECT customer_id, COUNT(*) AS orders
FROM orders
WHERE status <> 'cancelled'
GROUP BY customer_id
HAVING COUNT(*) > 2;
```

| customer_id | orders |
| ----------- | ------ |
| 1           | 4      |
| 4           | 3      |

**Interview answer:** "WHERE filters rows before aggregation, HAVING filters groups after it. Filtering in WHERE whenever you can is faster, because fewer rows have to be grouped."

### 7.8 Where all the clauses fit (a peek at how a query runs)

You **write** the clauses in one order, but the database **runs** them in another. Lessons 1 to 7 already explain most of it:

```
 You WRITE:      SELECT -> FROM -> WHERE -> GROUP BY -> HAVING -> ORDER BY -> LIMIT

 Database RUNS:
   1. FROM        pick the table               (Lesson 1)
   2. WHERE       drop rows that fail          (Lesson 3)
   3. GROUP BY    make buckets                 (Lesson 7)
   4. HAVING      drop buckets that fail       (Lesson 7)
   5. SELECT      compute columns and aliases  (Lessons 2, 5, 6)
   6. DISTINCT    remove duplicate rows        (Lesson 2)
   7. ORDER BY    sort                         (Lesson 4)
   8. LIMIT       cut                          (Lesson 4)
```

This is why:

- WHERE can't use aggregates (groups don't exist yet at step 2).
- ORDER BY **can** use an alias made in SELECT (step 7 is after step 5).
- WHERE **can't** use an alias made in SELECT in most databases (step 2 is before step 5).

(The full story is Lesson 8, "How a query runs".)

**Real world example:** "Revenue by city", "orders per day", "top categories this month": almost every business report is a GROUP BY.

### Common mistakes

- Selecting a column that is neither grouped nor aggregated (`SELECT dept_id, name ... GROUP BY dept_id`).
- Using an aggregate in WHERE instead of HAVING.
- Putting a plain row test in HAVING when it could go in WHERE (works, but slower).
- Forgetting that NULL makes its own group.
- Expecting groups with zero rows to appear (Legal, dept 5, never shows up from `employees` alone).
- Expecting GROUP BY to sort the result. It doesn't promise any order; add ORDER BY.

---

## Lesson 8: How a query runs

### The idea in simple words

You **write** a query in one order, but the database **runs** it in a different order.

Once you know the real order, many rules that felt random suddenly make sense.

### The two orders side by side

```
   How you WRITE it              How the database RUNS it
   ----------------              ------------------------
   1. SELECT                     1. FROM / JOIN   gather the rows
   2. FROM                       2. WHERE         drop rows that fail
   3. WHERE                      3. GROUP BY      put the rest into buckets
   4. GROUP BY                   4. HAVING        drop buckets that fail
   5. HAVING                     5. SELECT        compute output columns and aliases
   6. ORDER BY                   6. DISTINCT      remove duplicate output rows
   7. LIMIT / OFFSET             7. ORDER BY      sort
                                 8. LIMIT/OFFSET  cut
```

Memory trick for the running order: **"Fresh Water Gives Healthy Swimmers Delicious Orange Lemonade"** = **F**ROM, **W**HERE, **G**ROUP BY, **H**AVING, **S**ELECT, **D**ISTINCT, **O**RDER BY, **L**IMIT.

What each step hands to the next:

```
 FROM employees            12 rows (the whole table)
      |
      v
 WHERE ...                 fewer rows (failed rows are gone for good)
      |
      v
 GROUP BY ...              buckets (one per group)
      |
      v
 HAVING ...                fewer buckets
      |
      v
 SELECT ...                the output columns now exist (aliases are born here)
      |
      v
 DISTINCT                  duplicate output rows removed
      |
      v
 ORDER BY ...              sorted
      |
      v
 LIMIT / OFFSET            cut to size  -->  final result
```

### Why this matters: the rules it explains

| Rule                                                             | Why (look at the running order)                                                               |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| An alias made in SELECT **can't** be used in WHERE               | WHERE (step 2) runs **before** SELECT (step 5), so the alias doesn't exist yet                |
| An alias made in SELECT **can** be used in ORDER BY              | ORDER BY (step 7) runs **after** SELECT (step 5)                                              |
| Aggregates (COUNT, SUM, AVG...) **can't** go in WHERE            | WHERE (step 2) runs **before** GROUP BY (step 3), so groups don't exist yet. Use HAVING.      |
| Window functions (a later lesson) **can't** be filtered in WHERE | They are computed in SELECT (step 5). Wrap the query in a subquery or CTE and filter outside. |

**Dialect note:** SQLite and MySQL bend the first rule and quietly let you use a SELECT alias in WHERE. PostgreSQL and SQL Server don't: PostgreSQL gives an error like `column "annual" does not exist`. So for code that works everywhere, don't rely on it.

### 8.1 Alias in ORDER BY works everywhere

```sql
SELECT name, salary * 12 AS annual
FROM employees
ORDER BY annual DESC;
```

| name         | annual  |
| ------------ | ------- |
| Asha Rao     | 3000000 |
| Vikram Shah  | 2160000 |
| Priya Nair   | 1800000 |
| Dev Malhotra | 1620000 |
| Neha Gupta   | 1440000 |
| Rahul Verma  | 1440000 |
| Kiran Das    | 1320000 |
| Sara Khan    | 1140000 |
| Arjun Mehta  | 1080000 |
| Rohan Joshi  | 1020000 |
| Meera Iyer   | 840000  |
| Ananya Bose  | 720000  |

By the time ORDER BY runs, SELECT has already created `annual`, so this is safe in every database.

### 8.2 Filtering on a computed column: the portable ways

Goal: employees whose annual salary is over 15 lakh (1500000).

**Not portable** (works in SQLite and MySQL only):

```sql
SELECT name, salary * 12 AS annual
FROM employees
WHERE annual > 1500000;      -- error in PostgreSQL / SQL Server
```

**Way 1: repeat the expression in WHERE**

```sql
SELECT name, salary * 12 AS annual
FROM employees
WHERE salary * 12 > 1500000;
```

**Way 2: wrap it in a subquery** (the inner query runs first, so its alias exists for the outer WHERE)

```sql
SELECT * FROM (
  SELECT name, salary * 12 AS annual FROM employees
) AS t
WHERE annual > 1500000;
```

Both give the same result:

| name         | annual  |
| ------------ | ------- |
| Asha Rao     | 3000000 |
| Vikram Shah  | 2160000 |
| Priya Nair   | 1800000 |
| Dev Malhotra | 1620000 |

```
 Subquery idea:

 +--------------------------------------------+
 | inner query: SELECT name, salary*12 AS     |   runs first, makes a small
 |              annual FROM employees         |   temporary table "t" that
 +--------------------------------------------+   already has an "annual" column
                     |
                     v
 outer query: SELECT * FROM t WHERE annual > 1500000
```

(Subqueries and CTEs get their own lessons later. For now, just remember this trick.)

### 8.3 Every stage in one query

```sql
SELECT dept_id, COUNT(*) AS n, AVG(salary) AS avg_sal
FROM employees
WHERE salary > 80000
GROUP BY dept_id
HAVING COUNT(*) >= 2
ORDER BY avg_sal DESC
LIMIT 2;
```

Final result:

| dept_id | n   | avg_sal            |
| ------- | --- | ------------------ |
| 1       | 5   | 161000.0           |
| 2       | 3   | 111666.66666666667 |

Now walk through it the way the database does:

**Step 1, FROM employees:** all 12 rows.

**Step 2, WHERE salary > 80000:** Meera (70000) and Ananya (60000) are dropped. 10 rows left:

| dept_id | name         | salary |
| ------- | ------------ | ------ |
| 1       | Asha Rao     | 250000 |
| 1       | Vikram Shah  | 180000 |
| 1       | Neha Gupta   | 120000 |
| 1       | Rahul Verma  | 120000 |
| 1       | Dev Malhotra | 135000 |
| 2       | Priya Nair   | 150000 |
| 2       | Arjun Mehta  | 90000  |
| 2       | Sara Khan    | 95000  |
| 3       | Kiran Das    | 110000 |
| 4       | Rohan Joshi  | 85000  |

**Step 3, GROUP BY dept_id:** 4 buckets, and the aggregates are worked out per bucket:

| dept_id | n   | avg_sal   |
| ------- | --- | --------- |
| 1       | 5   | 161000.0  |
| 2       | 3   | 111666.67 |
| 3       | 1   | 110000.0  |
| 4       | 1   | 85000.0   |

(Notice department 3 now has only 1 person, because Meera was already removed in step 2. WHERE changes what HAVING sees.)

**Step 4, HAVING COUNT(\*) >= 2:** departments 3 and 4 are dropped. Departments 1 and 2 are left.

**Step 5, SELECT:** the columns `dept_id`, `n` and `avg_sal` are produced, and the alias `avg_sal` is born.

**Step 6, DISTINCT:** not used here, so nothing happens.

**Step 7, ORDER BY avg_sal DESC:** department 1 (161000) before department 2 (111667). This works because `avg_sal` already exists.

**Step 8, LIMIT 2:** keep at most 2 rows. Both stay.

### 8.4 A small puzzle: "group, total, sort, cut"

"Which single department has the highest total salary?"

```sql
SELECT dept_id, SUM(salary) AS total
FROM employees
GROUP BY dept_id
ORDER BY total DESC
LIMIT 1;
```

| dept_id | total  |
| ------- | ------ |
| 1       | 805000 |

Read it in running order: FROM (all rows) → GROUP BY (buckets) → SELECT (total per bucket) → ORDER BY (biggest first) → LIMIT (keep 1). The pipeline does exactly what the question says.

### 8.5 Drawing it in an interview

Drawing the pipeline on a whiteboard is one of the fastest ways to show you **understand** SQL rather than memorised it. When stuck on any query, ask yourself: "At this step, which rows and columns exist yet?"

```
  FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT
  rows    rows     buckets     buckets   columns   rows        rows        rows
          filter              filter    + aliases  de-dupe     sort        cut
```

### Common mistakes

- Using a SELECT alias in WHERE and being surprised when PostgreSQL or SQL Server says the column doesn't exist.
- Putting an aggregate in WHERE (`WHERE COUNT(*) > 2`). Use HAVING.
- Thinking HAVING sees all the original rows. It only sees what survived WHERE.
- Thinking LIMIT runs before ORDER BY. It runs last, so `ORDER BY ... LIMIT 3` really gives the top 3.
- Thinking DISTINCT runs before WHERE. It runs on the final output rows, after SELECT.

---

## Lesson 9: JOINs

### The idea in simple words

Good databases **split data into separate tables** so nothing is stored twice. The `employees` table doesn't store "Engineering, Bengaluru" in every row; it only stores `dept_id = 1`, and the `departments` table says what 1 means.

That's tidy, but when you want "each employee **with their department name**", the data is in two places. **JOIN puts it back together.** You tell it which rows belong together using `ON`.

```
 employees                         departments
 +-------------+---------+         +---------+-------------+
 | name        | dept_id |         | dept_id | dept_name   |
 +-------------+---------+         +---------+-------------+
 | Asha Rao    |    1    | ------> |    1    | Engineering |
 | Priya Nair  |    2    | ------> |    2    | Sales       |
 | Kiran Das   |    3    | ------> |    3    | Marketing   |
 | Rohan Joshi |    4    | ------> |    4    | HR          |
 | Ananya Bose |  NULL   |  (none) |    5    | Legal       |  <- nobody points here
 +-------------+---------+         +---------+-------------+

          ON e.dept_id = d.dept_id   ("these rows go together")
```

Keep two "loners" in mind for this whole lesson:

- **Ananya** is an employee with **no department** (dept_id NULL).
- **Legal** is a department with **no employees**.

Each kind of JOIN is really just a rule about **what to do with the loners**.

### Syntax

```sql
SELECT a.col, b.col
FROM table_a a                      -- "a" is a short alias for table_a
[INNER | LEFT | RIGHT | FULL OUTER | CROSS] JOIN table_b b
  ON a.key = b.key;                 -- how rows match
```

- Aliases (`e`, `d`) save typing: `e.name` means "the name column of employees".
- When both tables call the column by the same name, you can write `USING (dept_id)` instead of `ON e.dept_id = d.dept_id`.

### The five joins in one picture

![The five joins as Venn diagrams: INNER keeps only the overlap, LEFT keeps all of the left circle, RIGHT keeps all of the right circle, FULL OUTER keeps both circles, and CROSS JOIN pairs every row with every row](images/joins-venn.svg)

The left circle is `employees`, the right circle is `departments`, and the overlap is the rows that match on `dept_id`. Shaded parts are kept in the result.

| Join                          | Keeps                                   | Loner columns                       |
| ----------------------------- | --------------------------------------- | ----------------------------------- |
| `INNER JOIN` (or just `JOIN`) | only pairs that match on **both** sides | loners are dropped                  |
| `LEFT JOIN`                   | **every row of the left** table         | right side's columns become NULL    |
| `RIGHT JOIN`                  | **every row of the right** table        | left side's columns become NULL     |
| `FULL OUTER JOIN`             | **everything from both** sides          | NULL on whichever side has no match |
| `CROSS JOIN`                  | every left row × every right row        | no matching at all                  |

### 9.1 INNER JOIN: only matching pairs

```sql
SELECT e.name, d.dept_name
FROM employees e
JOIN departments d ON e.dept_id = d.dept_id;
```

| name        | dept_name   |
| ----------- | ----------- |
| Asha Rao    | Engineering |
| Vikram Shah | Engineering |
| Neha Gupta  | Engineering |
| Rahul Verma | Engineering |
| Priya Nair  | Sales       |
| ...         | ...         |

11 rows. **Ananya is missing** (her NULL matches nothing) and **Legal is missing** (no employee points to it).

### 9.2 LEFT JOIN: keep every row of the left table

```sql
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.dept_id;
```

| name            | dept_name   |
| --------------- | ----------- |
| Asha Rao        | Engineering |
| Vikram Shah     | Engineering |
| ...             | ...         |
| Rohan Joshi     | HR          |
| **Ananya Bose** | **NULL**    |
| Dev Malhotra    | Engineering |

12 rows. Every employee is kept. Ananya has no department, so her `dept_name` is filled with NULL.

"Left" simply means **the table written first** (after FROM). LEFT JOIN is by far the most used outer join.

### 9.3 RIGHT JOIN: keep every row of the right table

```sql
SELECT e.name, d.dept_name
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.dept_id;
```

| name         | dept_name   |
| ------------ | ----------- |
| Asha Rao     | Engineering |
| ...          | ...         |
| Rohan Joshi  | HR          |
| Dev Malhotra | Engineering |
| **NULL**     | **Legal**   |

Every department is kept. Legal has nobody, so `name` is NULL. Ananya is gone.

A RIGHT JOIN is just a LEFT JOIN written the other way round. `A RIGHT JOIN B` = `B LEFT JOIN A`. Most people always write LEFT JOIN and put the "keep everything" table first.

(SQLite only added RIGHT and FULL joins in version 3.39. Older SQLite versions give an error.)

### 9.4 FULL OUTER JOIN: keep everything

```sql
SELECT e.name, d.dept_name
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.dept_id;
```

| name            | dept_name   |
| --------------- | ----------- |
| Asha Rao        | Engineering |
| ...             | ...         |
| **Ananya Bose** | **NULL**    |
| Dev Malhotra    | Engineering |
| **NULL**        | **Legal**   |

13 rows: 11 matches + Ananya + Legal.

**MySQL has no FULL OUTER JOIN.** You build it from a LEFT JOIN and a RIGHT JOIN glued with UNION (Lesson 11):

```sql
SELECT e.name, d.dept_name FROM employees e LEFT JOIN departments d ON e.dept_id = d.dept_id
UNION
SELECT e.name, d.dept_name FROM employees e RIGHT JOIN departments d ON e.dept_id = d.dept_id;
```

### 9.5 CROSS JOIN: every row with every row

No `ON`. Every left row is paired with every right row (also called a **Cartesian product**).

```
 rows in result = rows in A  ×  rows in B
 departments (5) CROSS JOIN products (7) = 35 rows
```

```sql
SELECT COUNT(*) FROM departments CROSS JOIN products;   -- 35
```

A small example: two departments × the 4 product categories.

```sql
SELECT d.dept_name, p.category
FROM departments d
CROSS JOIN (SELECT DISTINCT category FROM products) p
WHERE d.dept_id <= 2;
```

| dept_name   | category    |
| ----------- | ----------- |
| Engineering | Electronics |
| Engineering | Furniture   |
| Engineering | Kitchen     |
| Engineering | Stationery  |
| Sales       | Electronics |
| Sales       | Furniture   |
| Sales       | Kitchen     |
| Sales       | Stationery  |

When it's useful: building every combination, like every size × every colour of a T-shirt, or every store × every day for a report. When it's a bug: you forgot the `ON`, and a 1 lakh × 1 lakh join tries to make 1000 crore rows.

### 9.6 Joining three tables

Just add one JOIN per extra table.

```sql
SELECT o.order_id, c.name AS customer, p.name AS product, o.amount
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN products  p ON o.product_id  = p.product_id
ORDER BY o.order_id;
```

| order_id | customer      | product    | amount |
| -------- | ------------- | ---------- | ------ |
| 101      | Ravi Kumar    | Laptop     | 60000  |
| 102      | Ravi Kumar    | Headphones | 6000   |
| 103      | Fatima Sheikh | Desk Chair | 8000   |
| 104      | John Dsouza   | Coffee Mug | 1600   |
| 105      | Fatima Sheikh | Monitor    | 15000  |
| 106      | Lakshmi Menon | Notebook   | 1500   |
| 107      | Ravi Kumar    | Coffee Mug | 800    |
| 108      | Aman Singh    | Laptop     | 60000  |
| 109      | John Dsouza   | Headphones | 3000   |
| 110      | Lakshmi Menon | Desk Chair | 16000  |
| 111      | Fatima Sheikh | Headphones | 3000   |
| 112      | Aman Singh    | Monitor    | 30000  |
| 113      | Ravi Kumar    | Monitor    | 15000  |
| 114      | Lakshmi Menon | Headphones | 3000   |
| 115      | John Dsouza   | Laptop     | 60000  |

```
 orders --(customer_id)--> customers      gives the customer's name
   |
   +----(product_id)----> products        gives the product's name
```

Notice `c.name AS customer` and `p.name AS product`: both tables have a column called `name`, so you **must** say which one (`c.name` or `p.name`), and renaming them keeps the result readable.

**Real world example:** your Amazon "Your orders" page is orders JOIN products JOIN customers, filtered to you.

### 9.7 JOIN + WHERE + GROUP BY together

"Total amount of delivered orders per product category." The category lives in `products`, the amount and status live in `orders`.

```sql
SELECT p.category, SUM(o.amount) AS delivered_total
FROM orders o
JOIN products p ON o.product_id = p.product_id
WHERE o.status = 'delivered'
GROUP BY p.category;
```

| category    | delivered_total |
| ----------- | --------------- |
| Electronics | 237000          |
| Furniture   | 8000            |
| Stationery  | 1500            |

Running order (Lesson 8): FROM + JOIN (combine), WHERE (only delivered), GROUP BY (per category), SELECT (the sums).

### 9.8 Anti join preview: find what has no match

"Customers who have **never** placed an order."

```sql
SELECT c.*
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

| customer_id | name        | city      | signup_date |
| ----------- | ----------- | --------- | ----------- |
| 6           | Pooja Reddy | Hyderabad | 2024-04-01  |

The trick: LEFT JOIN keeps every customer. Customers with no order get NULL in every `o.` column. Then keep only those rows. This is called an **anti join**; Lesson 10 shows more ways to write it.

### 9.9 Trap 1: filtering a LEFT JOIN in WHERE (very common)

Goal: every customer with their number of **delivered** orders, **including customers with zero**.

**Right way: put the condition in ON**

```sql
SELECT c.name, COUNT(o.order_id) AS delivered
FROM customers c
LEFT JOIN orders o
  ON o.customer_id = c.customer_id AND o.status = 'delivered'
GROUP BY c.name;
```

| name            | delivered |
| --------------- | --------- |
| Aman Singh      | 2         |
| Fatima Sheikh   | 2         |
| John Dsouza     | 2         |
| Lakshmi Menon   | 2         |
| **Pooja Reddy** | **0**     |
| Ravi Kumar      | 2         |

**Wrong way: put it in WHERE**

```sql
SELECT c.name, COUNT(o.order_id) AS delivered
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'delivered'
GROUP BY c.name;
```

| name          | delivered |
| ------------- | --------- |
| Aman Singh    | 2         |
| Fatima Sheikh | 2         |
| John Dsouza   | 2         |
| Lakshmi Menon | 2         |
| Ravi Kumar    | 2         |

**Pooja disappeared.** Why? After the LEFT JOIN, Pooja's row has `o.status = NULL`. Then WHERE checks `NULL = 'delivered'`, which is unknown, so the row is dropped. Your LEFT JOIN quietly became an INNER JOIN.

```
 ON    = rules for MATCHING   -> a customer with no match is still kept (with NULLs)
 WHERE = rules for KEEPING    -> runs after the join, throws away the NULL rows
```

Rule of thumb: with a LEFT JOIN, conditions on the **right** table go in **ON** if you want to keep the left rows that don't match.

### 9.10 Trap 2: COUNT(\*) vs COUNT(column) after a LEFT JOIN

"Every department with its number of employees, including empty ones."

```sql
SELECT d.dept_name, COUNT(e.emp_id) AS cnt_emp, COUNT(*) AS cnt_star
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
GROUP BY d.dept_name;
```

| dept_name   | cnt_emp | cnt_star |
| ----------- | ------- | -------- |
| Engineering | 5       | 5        |
| HR          | 1       | 1        |
| **Legal**   | **0**   | **1**    |
| Marketing   | 2       | 2        |
| Sales       | 3       | 3        |

Legal still has one joined row (with NULL employee columns). `COUNT(*)` counts that row, giving the wrong answer 1. `COUNT(e.emp_id)` skips the NULL, giving the right answer 0. **After a LEFT JOIN, count a column from the right table.**

### 9.11 Trap 3: row multiplication

A join gives **one row per matching pair**. If Ravi has 4 orders, joining customers to orders gives Ravi **4 rows**:

```sql
SELECT c.name, c.city, o.order_id, o.amount
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE c.customer_id = 1;
```

| name       | city      | order_id | amount |
| ---------- | --------- | -------- | ------ |
| Ravi Kumar | Bengaluru | 101      | 60000  |
| Ravi Kumar | Bengaluru | 102      | 6000   |
| Ravi Kumar | Bengaluru | 107      | 800    |
| Ravi Kumar | Bengaluru | 113      | 15000  |

That's fine for showing orders. But if you then **sum or count a customer column** (say, a customer's credit limit), you'd add Ravi's number 4 times. To count customers after such a join, use `COUNT(DISTINCT c.customer_id)`, or aggregate the orders first and join afterwards.

### Common mistakes

- Forgetting `ON` (or getting the columns wrong) and producing a huge accidental cross join.
- Writing `name` when both tables have a `name` column: "ambiguous column name". Prefix it: `c.name`.
- Putting a right-table condition in WHERE after a LEFT JOIN (turns it into an INNER JOIN).
- Using `COUNT(*)` after a LEFT JOIN and getting 1 instead of 0.
- Being surprised that NULL keys never match. `NULL = NULL` is unknown, so Ananya matches no department, ever.
- Summing a column from the "one" side after joining to the "many" side (double counting).
- Expecting FULL OUTER JOIN in MySQL.

---

## Lesson 10: Self joins and anti joins

### The idea in simple words

This lesson has three tools:

1. **Self join:** join a table **to itself**, to compare rows of the same table (an employee with their manager).
2. **Anti join / semi join:** find rows that **have no match** (customers with no orders), or rows that **have at least one match**.
3. **Range join (non-equi join):** match rows when a value falls **inside a range**, not only when two values are equal.

### 10.1 Self join

The `employees` table has a `manager_id` column. That value is **another employee's `emp_id`**. So the boss of each employee is also in the same table.

To put "employee" and "manager" side by side, use the same table **twice** with two different aliases. Pretend you have two photocopies of the table: one called `e` (employee), one called `m` (manager).

```
   e (employee copy)                          m (manager copy)
 +--------+-------------+------------+       +--------+-------------+
 | emp_id | name        | manager_id |       | emp_id | name        |
 +--------+-------------+------------+       +--------+-------------+
 |   2    | Vikram Shah |     1      | ----> |   1    | Asha Rao    |
 |   3    | Neha Gupta  |     2      | ----> |   2    | Vikram Shah |
 |   1    | Asha Rao    |   NULL     |  ?    |        |             |
 +--------+-------------+------------+       +--------+-------------+

                ON e.manager_id = m.emp_id
```

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id;
```

| employee     | manager     |
| ------------ | ----------- |
| Asha Rao     | NULL        |
| Vikram Shah  | Asha Rao    |
| Neha Gupta   | Vikram Shah |
| Rahul Verma  | Vikram Shah |
| Priya Nair   | Asha Rao    |
| Arjun Mehta  | Priya Nair  |
| Sara Khan    | Arjun Mehta |
| Kiran Das    | Asha Rao    |
| Meera Iyer   | Kiran Das   |
| Rohan Joshi  | Asha Rao    |
| Ananya Bose  | Vikram Shah |
| Dev Malhotra | Neha Gupta  |

Asha is the top boss (manager_id NULL). We used **LEFT** JOIN so she still appears, with NULL as manager. With a plain JOIN she would vanish.

The org chart this table describes:

```
 Asha Rao
 ├── Vikram Shah
 │   ├── Neha Gupta
 │   │   └── Dev Malhotra
 │   ├── Rahul Verma
 │   └── Ananya Bose
 ├── Priya Nair
 │   └── Arjun Mehta
 │       └── Sara Khan
 ├── Kiran Das
 │   └── Meera Iyer
 └── Rohan Joshi
```

**Real world example:** LinkedIn's "people you may know" style features, Instagram's "who follows whom", and any org chart all store a link from a row to another row in the same table.

### 10.2 Classic: employees who earn more than their manager

After the self join, each row has **both salaries side by side**, so a plain WHERE can compare them. (This is a well-known LeetCode question.)

```sql
SELECT e.name AS employee, e.salary,
       m.name AS manager,  m.salary AS mgr_salary
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```

| employee     | salary | manager     | mgr_salary |
| ------------ | ------ | ----------- | ---------- |
| Sara Khan    | 95000  | Arjun Mehta | 90000      |
| Dev Malhotra | 135000 | Neha Gupta  | 120000     |

Here an INNER JOIN is right: someone with no manager can't earn more than their manager.

### 10.3 Self join + GROUP BY: managers with 2 or more reports

```sql
SELECT m.name, COUNT(*) AS reports
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
GROUP BY m.emp_id, m.name
HAVING COUNT(*) >= 2;
```

| name        | reports |
| ----------- | ------- |
| Asha Rao    | 4       |
| Vikram Shah | 3       |

Group by `m.emp_id` too (not only the name), so two managers who happen to share a name are not merged into one.

### 10.4 Pairs in the same table (the `a.id < b.id` trick)

"Pairs of employees in the same department with exactly the same salary."

First try, without the trick:

```sql
SELECT a.name, b.name
FROM employees a
JOIN employees b ON a.dept_id = b.dept_id AND a.salary = b.salary;
```

This returns 13 rows: everyone paired **with themselves** (Asha–Asha, ...), plus the real pair **twice** (Neha–Rahul **and** Rahul–Neha).

With the trick:

```sql
SELECT a.name, b.name
FROM employees a
JOIN employees b
  ON a.dept_id = b.dept_id
 AND a.salary  = b.salary
 AND a.emp_id  < b.emp_id;
```

| name       | name        |
| ---------- | ----------- |
| Neha Gupta | Rahul Verma |

`a.emp_id < b.emp_id` does two jobs at once:

- A person can't pair with themselves (3 < 3 is false).
- Each pair appears only once (3 < 4 is true, but 4 < 3 is false).

### 10.5 Anti join: find rows with NO match

"Departments that have no employees" or "customers who never ordered". There are three ways to write it.

**Way 1: LEFT JOIN ... IS NULL** (from Lesson 9)

```sql
SELECT d.dept_name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;
```

**Way 2: NOT EXISTS** (recommended)

```sql
SELECT d.dept_name
FROM departments d
WHERE NOT EXISTS (
  SELECT 1 FROM employees e WHERE e.dept_id = d.dept_id
);
```

| dept_name |
| --------- |
| Legal     |

How to read it: for **each department**, run the small inner query. "Is there **any** employee in this department?" If not, keep the department. `SELECT 1` just means "I only care whether a row exists, not what's in it."

```
 department      inner query finds an employee?    NOT EXISTS   keep?
 Engineering     yes (Asha, ...)                   false        no
 Sales           yes                               false        no
 Marketing       yes                               false        no
 HR              yes                               false        no
 Legal           no                                true         YES
```

**Way 3: NOT IN** (dangerous!)

```sql
-- employees.dept_id contains a NULL (Ananya), so this returns NOTHING:
SELECT dept_name FROM departments
WHERE dept_id NOT IN (SELECT dept_id FROM employees);
```

Result: **empty**, even though Legal clearly has no employees!

Why? The inner query returns `1, 1, 1, 1, 2, 2, 2, 3, 3, 4, NULL, 1`. For Legal, SQL checks `5 <> 1 AND 5 <> 2 AND ... AND 5 <> NULL`. That last part is **unknown** (Lesson 3), so the whole condition is unknown, and the row is dropped. One NULL ruins everything.

If you must use NOT IN, remove the NULLs yourself:

```sql
SELECT dept_name FROM departments
WHERE dept_id NOT IN (SELECT dept_id FROM employees WHERE dept_id IS NOT NULL);
```

| dept_name |
| --------- |
| Legal     |

**Rule: prefer NOT EXISTS.** It handles NULLs safely.

| Way                                    | Handles NULLs safely? | Notes                                      |
| -------------------------------------- | --------------------- | ------------------------------------------ |
| `LEFT JOIN ... WHERE right.id IS NULL` | Yes                   | Easy to read, works everywhere             |
| `NOT EXISTS (...)`                     | **Yes**               | Usually the best choice                    |
| `NOT IN (subquery)`                    | **No**                | Returns nothing if the subquery has a NULL |

### 10.6 Semi join: rows with AT LEAST ONE match

The opposite of an anti join: "customers who **have** placed at least one order".

```sql
SELECT c.name
FROM customers c
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

| name          |
| ------------- |
| Ravi Kumar    |
| Fatima Sheikh |
| John Dsouza   |
| Lakshmi Menon |
| Aman Singh    |

Why not just JOIN? A JOIN would give Ravi **4 rows** (one per order, Lesson 9 trap 3). EXISTS only asks "is there at least one?", so **each customer appears once**. No duplicates, no need for DISTINCT.

### 10.7 Range join (non-equi join)

`ON` doesn't have to use `=`. You can match rows when a value falls in a range. This is used for **tax slabs, salary bands, price tiers, discount levels and time windows**.

```sql
WITH bands(label, low, high) AS (
  VALUES ('L1', 0, 99999), ('L2', 100000, 159999), ('L3', 160000, 999999)
)
SELECT e.name, e.salary, b.label
FROM employees e
JOIN bands b ON e.salary BETWEEN b.low AND b.high;
```

| name         | salary | label |
| ------------ | ------ | ----- |
| Arjun Mehta  | 90000  | L1    |
| Sara Khan    | 95000  | L1    |
| Meera Iyer   | 70000  | L1    |
| Rohan Joshi  | 85000  | L1    |
| Ananya Bose  | 60000  | L1    |
| Neha Gupta   | 120000 | L2    |
| Rahul Verma  | 120000 | L2    |
| Priya Nair   | 150000 | L2    |
| Kiran Das    | 110000 | L2    |
| Dev Malhotra | 135000 | L2    |
| Asha Rao     | 250000 | L3    |
| Vikram Shah  | 180000 | L3    |

`WITH bands(...) AS (VALUES ...)` builds a tiny 3-row table on the fly (CTEs come in a later lesson). In real life, `bands` would be a proper table that HR can edit.

```
 bands:   L1  0 ....... 99999
          L2  100000 ... 159999
          L3  160000 ... 999999

 Priya, 150000  ->  falls between 100000 and 159999  ->  L2
```

**Real world example:** India's income tax slabs. A `tax_slabs` table with `low`, `high` and `rate`, and `JOIN tax_slabs t ON income BETWEEN t.low AND t.high`. When the slabs change in the budget, you update the table, not the query. (A CASE expression from Lesson 5 can do the same job, but the rules are then stuck inside the query.)

Watch out: the ranges must **not overlap** and **not have gaps**. If 100000 were in both L1 and L2, that employee would appear twice; if a salary fell in a gap, an INNER JOIN would drop the person.

### Common mistakes

- Forgetting the two aliases in a self join (`FROM employees JOIN employees` is ambiguous).
- Using INNER JOIN for "employee and manager" and losing the top boss.
- Joining the wrong way round: `e.emp_id = m.manager_id` gives each manager's reports, not each employee's manager. Read it out loud: "the employee's manager_id is the manager's emp_id".
- Forgetting `a.id < b.id` and getting self-pairs and every pair twice.
- Using `NOT IN` with a subquery that can return NULL.
- Using JOIN where you only need EXISTS, then fighting duplicates.
- Overlapping or gapped ranges in a range join.

---

## Lesson 11: UNION, INTERSECT, EXCEPT

### The idea in simple words

A **JOIN** puts tables **side by side** (more columns). **Set operators** stack two query results **on top of each other** (more rows).

```
   JOIN (side by side)                 UNION (on top of each other)

   +------+   +------+                 +------------------+
   | A    | + | B    |                 | result of query 1|
   +------+   +------+                 +------------------+
   wider rows                          | result of query 2|
                                       +------------------+
                                       longer list
```

If you remember Venn diagrams from school maths, these are exactly that:

![UNION, INTERSECT and EXCEPT as Venn diagrams: UNION keeps both circles, INTERSECT keeps only the overlap, and A EXCEPT B keeps the part of A outside B](images/set-operators-venn.svg)

Circle A is the customer cities and circle B is the department locations (the same data used in 11.1 to 11.5). Shaded parts are in the result; grey names are left out.

| Operator    | Gives you                                       | Duplicates        |
| ----------- | ----------------------------------------------- | ----------------- |
| `UNION`     | rows from **both** queries                      | **removed**       |
| `UNION ALL` | rows from **both** queries                      | **kept** (faster) |
| `INTERSECT` | rows that appear in **both**                    | removed           |
| `EXCEPT`    | rows in the **first** but **not in the second** | removed           |

Oracle calls `EXCEPT` **`MINUS`**. MySQL only added INTERSECT and EXCEPT in version 8.0.31.

### Syntax and the rules

```sql
SELECT col1, col2 FROM table_a
UNION | UNION ALL | INTERSECT | EXCEPT
SELECT col1, col2 FROM table_b
ORDER BY col1;               -- one ORDER BY, at the very end
```

Rules:

1. Both queries must return the **same number of columns**.
2. Matching columns must have **compatible types** (number with number, text with text).
3. Columns are matched **by position**, not by name (1st with 1st, 2nd with 2nd).
4. The result's **column names come from the first query**.
5. Only **one ORDER BY**, at the very end; it sorts the combined result.

### 11.1 UNION: combine and remove duplicates

"Every city we're connected to: department locations plus customer cities."

```sql
SELECT location AS city FROM departments
UNION
SELECT city FROM customers
ORDER BY city;
```

| city      |
| --------- |
| Bengaluru |
| Delhi     |
| Goa       |
| Hyderabad |
| Kochi     |
| Mumbai    |
| Pune      |

7 different cities. Bengaluru appears in departments twice (Engineering, HR) and in customers once, but UNION shows it **once**.

### 11.2 UNION ALL: combine and keep duplicates

```sql
SELECT location AS city FROM departments
UNION ALL
SELECT city FROM customers
ORDER BY city;
```

| city      |
| --------- |
| Bengaluru |
| Bengaluru |
| Bengaluru |
| Delhi     |
| Delhi     |
| Goa       |
| Hyderabad |
| Kochi     |
| Mumbai    |
| Mumbai    |
| Pune      |

11 rows = 5 departments + 6 customers. Bengaluru appears **three times**.

**UNION vs UNION ALL (interview favourite):** UNION has to find and remove duplicates, which means extra sorting or hashing work, so it is slower. UNION ALL just sticks the second list under the first. **Use UNION ALL when you know there are no duplicates, or when you want them** (for example, when you're going to count or sum afterwards).

### 11.3 Label where each row came from

Add a fixed text column so you know which query each row came from.

```sql
SELECT name, 'employee' AS kind FROM employees
UNION ALL
SELECT name, 'customer' FROM customers;
```

| name          | kind     |
| ------------- | -------- |
| Asha Rao      | employee |
| Vikram Shah   | employee |
| Neha Gupta    | employee |
| ...           | employee |
| Dev Malhotra  | employee |
| Ravi Kumar    | customer |
| Fatima Sheikh | customer |
| John Dsouza   | customer |
| Lakshmi Menon | customer |
| Aman Singh    | customer |
| Pooja Reddy   | customer |

The column is called `kind` because **the first query named it**. The second query's `'customer'` needs no alias.

**Real world example:** a "Recent activity" feed on a banking app that mixes UPI payments, card payments and refunds from three different tables: three SELECTs, each with a `'upi'` / `'card'` / `'refund'` label, glued with UNION ALL and sorted by time.

### 11.4 INTERSECT: only what both have

"Cities where we have both a customer and a department."

```sql
SELECT city FROM customers
INTERSECT
SELECT location FROM departments;
```

| city      |
| --------- |
| Bengaluru |
| Delhi     |
| Mumbai    |

A product example: "products that both customer 1 and customer 3 have ordered".

```sql
SELECT product_id FROM orders WHERE customer_id = 1
INTERSECT
SELECT product_id FROM orders WHERE customer_id = 3;
```

| product_id |
| ---------- |
| 1          |
| 2          |
| 4          |

Customer 1 ordered products 1, 2, 4, 6. Customer 3 ordered 4, 2, 1. Shared: 1, 2, 4 (Laptop, Headphones, Coffee Mug).

### 11.5 EXCEPT: in the first, not in the second

"Customer cities where we have **no** department."

```sql
SELECT city FROM customers
EXCEPT
SELECT location FROM departments;
```

| city      |
| --------- |
| Goa       |
| Hyderabad |
| Kochi     |

**Order matters with EXCEPT.** Flip it round and you get a different question, "department locations with no customers":

```sql
SELECT location FROM departments
EXCEPT
SELECT city FROM customers;
```

| location |
| -------- |
| Pune     |

(UNION and INTERSECT give the same answer either way round; EXCEPT does not, just like `10 - 3` is not `3 - 10`.)

### 11.6 JOIN or set operator? A quick guide

| You want                                                      | Use                    |
| ------------------------------------------------------------- | ---------------------- |
| More **columns**: facts from another table about the same row | JOIN                   |
| More **rows**: one list built from several similar lists      | UNION / UNION ALL      |
| What two lists **share**                                      | INTERSECT (or EXISTS)  |
| What one list has that the other **doesn't**                  | EXCEPT (or NOT EXISTS) |

### Common mistakes

- Different number of columns in the two queries: error.
- Putting columns in a different order in the second query: SQL matches by **position**, so names end up under the wrong heading with no error.
- Writing ORDER BY in the first query instead of only at the end.
- Using UNION when UNION ALL would do (slower, and it silently removes rows you may need for counting).
- Flipping the two sides of EXCEPT.
- Expecting the column names from the second query to be used. The first query names them.
