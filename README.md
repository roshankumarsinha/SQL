# SQL Notes: Lessons 1 to 16

| #   | Lesson                                                                                 | One-line idea                                                                                  |
| --- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 1   | [Databases and tables](#lesson-1-databases-and-tables)                                 | Data lives in tables made of rows and columns                                                  |
| 2   | [SELECT: picking columns](#lesson-2-select-picking-columns)                            | Choose, rename, calculate and de-duplicate columns                                             |
| 3   | [WHERE: filtering rows](#lesson-3-where-filtering-rows)                                | Keep only the rows you want                                                                    |
| 4   | [ORDER BY and LIMIT](#lesson-4-order-by-and-limit)                                     | Sort the rows and take only some of them                                                       |
| 5   | [Functions and CASE](#lesson-5-functions-and-case)                                     | Change values row by row, and write if-then logic                                              |
| 6   | [Aggregate functions](#lesson-6-aggregate-functions)                                   | Turn many rows into one number                                                                 |
| 7   | [GROUP BY and HAVING](#lesson-7-group-by-and-having)                                   | One summary row per group, and filter the groups                                               |
| 8   | [How a query runs](#lesson-8-how-a-query-runs)                                         | The order you write clauses in is not the order they run in                                    |
| 9   | [JOINs](#lesson-9-joins)                                                               | Combine rows from two tables: INNER, LEFT, RIGHT, FULL and CROSS                               |
| 10  | [Self joins and anti joins](#lesson-10-self-joins-and-anti-joins)                      | Join a table to itself, find what is missing, join on ranges                                   |
| 11  | [UNION, INTERSECT, EXCEPT](#lesson-11-union-intersect-except)                          | Stack results on top of each other, or find what they share or don't                           |
| 12  | [Subqueries](#lesson-12-subqueries)                                                    | Queries inside queries: single values, lists, derived tables, EXISTS and correlated subqueries |
| 13  | [Changing data: INSERT, UPDATE, DELETE](#lesson-13-changing-data-insert-update-delete) | Add, change and remove rows safely, plus upserts and RETURNING                                 |
| 14  | [Tables, keys and constraints](#lesson-14-tables-keys-and-constraints)                 | Create and change tables, choose types and keys, and let constraints guard your data           |
| 15  | [Indexes and query performance](#lesson-15-indexes-and-query-performance)              | Why some queries are instant and some crawl, and how to read a query plan                      |
| 16  | [Transactions, ACID, locks and MVCC](#lesson-16-transactions-acid-locks-and-mvcc)      | All-or-nothing changes, what COMMIT does, read and write locks, 2PC, 3PC, Saga and MVCC        |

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

(This simple version works only when there are no ties at the top.)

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

| Rule                                                                  | Why (look at the running order)                                                               |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| An alias made in SELECT **can't** be used in WHERE                    | WHERE (step 2) runs **before** SELECT (step 5), so the alias doesn't exist yet                |
| An alias made in SELECT **can** be used in ORDER BY                   | ORDER BY (step 7) runs **after** SELECT (step 5)                                              |
| Aggregates (COUNT, SUM, AVG...) **can't** go in WHERE                 | WHERE (step 2) runs **before** GROUP BY (step 3), so groups don't exist yet. Use HAVING.      |
| Window functions (like `ROW_NUMBER()`) **can't** be filtered in WHERE | They are computed in SELECT (step 5). Wrap the query in a subquery or CTE and filter outside. |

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

(Subqueries are covered fully in Lesson 12. For now, just remember this trick.)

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

`WITH bands(...) AS (VALUES ...)` builds a tiny 3-row table on the fly (this is called a CTE: a temporary, named result used only by this query). In real life, `bands` would be a proper table that HR can edit.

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

---

## Lesson 12: Subqueries

### The idea in simple words

A **subquery** is a query **inside** another query, written in brackets `( )`. The inner query runs first (in idea), and its answer is used by the outer query.

Think of it like asking a friend a small question before you answer the big one:

> "Who earns more than average?"
> First find out: "What **is** the average?" (inner query)
> Then: "Who earns more than **that number**?" (outer query)

```
   SELECT name FROM employees
   WHERE salary > ( SELECT AVG(salary) FROM employees )
                  \_______________________________/
                     inner query runs first
                     and turns into one number: 122083.33
```

The kind of subquery depends on **what it gives back**:

| Kind                      | What it returns                    | Where you usually put it        | Example                                              |
| ------------------------- | ---------------------------------- | ------------------------------- | ---------------------------------------------------- |
| **Scalar**                | one single value (1 row, 1 column) | `WHERE x > (...)`, or in SELECT | `(SELECT AVG(salary) FROM employees)`                |
| **List**                  | one column, many rows              | `WHERE x IN (...)`              | `(SELECT dept_id FROM departments WHERE ...)`        |
| **Table** (derived table) | many rows and columns              | `FROM (...) AS t`               | `(SELECT customer_id, SUM(amount) ... GROUP BY ...)` |
| **EXISTS**                | just "is there at least one row?"  | `WHERE EXISTS (...)`            | `EXISTS (SELECT 1 FROM orders WHERE ...)`            |

### Syntax and the rules

```sql
-- 1. Scalar: compare with one value
SELECT ... FROM t WHERE col > (SELECT one_value FROM ...);

-- 2. List: is my value in this list?
SELECT ... FROM t WHERE col IN (SELECT one_column FROM ...);

-- 3. Derived table: use a query's result like a table
SELECT ... FROM (SELECT ... FROM ... GROUP BY ...) AS alias;

-- 4. EXISTS: is there at least one matching row?
SELECT ... FROM t WHERE EXISTS (SELECT 1 FROM other WHERE other.k = t.k);
```

Rules to remember:

- A subquery always goes in **brackets**.
- A scalar subquery must return **at most one row and one column**.
- A list subquery for `IN` must return **one column**.
- A derived table in FROM should get an **alias** (`AS t`). MySQL and older PostgreSQL give an error without one.
- `ORDER BY` inside a subquery usually means nothing (only the outer ORDER BY decides the final order).

### 12.1 Scalar subquery: compare with one number

"Who earns more than the company average?"

First, the inner query on its own:

```sql
SELECT AVG(salary) FROM employees;
```

| AVG(salary)        |
| ------------------ |
| 122083.33333333333 |

Now put it inside the outer query:

```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

| name         | salary |
| ------------ | ------ |
| Asha Rao     | 250000 |
| Vikram Shah  | 180000 |
| Priya Nair   | 150000 |
| Dev Malhotra | 135000 |

**Why do we need a subquery here?** You might try `WHERE salary > AVG(salary)`. That's an error: WHERE works on one row at a time (lesson 8), and an aggregate needs all rows. The subquery works out the average first and hands WHERE a plain number.

The same trick finds the top earner:

```sql
SELECT name, salary
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
```

| name     | salary |
| -------- | ------ |
| Asha Rao | 250000 |

And a subquery can sit inside a subquery. The **second highest** salary is "the biggest salary that is less than the biggest salary":

```sql
SELECT name, salary
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees
                WHERE salary < (SELECT MAX(salary) FROM employees));
```

| name        | salary |
| ----------- | ------ |
| Vikram Shah | 180000 |

This version also handles ties better than `LIMIT 1 OFFSET 1`: if two people shared the top salary, OFFSET 1 would give you the top salary again.

### 12.2 List subquery with IN

"Who works in a Bengaluru department?" The employees table has no location, only dept_id. So first get the Bengaluru department ids:

```sql
SELECT dept_id FROM departments WHERE location = 'Bengaluru';
```

| dept_id |
| ------- |
| 1       |
| 4       |

Then use that list with IN:

```sql
SELECT name
FROM employees
WHERE dept_id IN (SELECT dept_id FROM departments WHERE location = 'Bengaluru');
```

| name         |
| ------------ |
| Asha Rao     |
| Vikram Shah  |
| Neha Gupta   |
| Rahul Verma  |
| Rohan Joshi  |
| Dev Malhotra |

It is exactly the same as writing `WHERE dept_id IN (1, 4)` by hand, except that the database finds the list for you. If HR moves to Pune tomorrow, the subquery version still gives the right answer.

Another one: customers who placed at least one big order (30,000 or more):

```sql
SELECT name
FROM customers
WHERE customer_id IN (SELECT customer_id FROM orders WHERE amount >= 30000);
```

| name        |
| ----------- |
| Ravi Kumar  |
| John Dsouza |
| Aman Singh  |

Notice each customer shows **once**, even if they had several big orders. IN only asks "is it in the list?". A JOIN would have repeated the customer once per matching order.

### 12.3 Derived table: a query used as a table (in FROM)

Sometimes you want to work with a **summary** as if it were a table. Put the summary query in FROM and give it a name.

Step 1, the summary on its own (total spent per customer):

```sql
SELECT customer_id, SUM(amount) AS total
FROM orders
GROUP BY customer_id;
```

| customer_id | total |
| ----------- | ----- |
| 1           | 81800 |
| 2           | 26000 |
| 3           | 64600 |
| 4           | 20500 |
| 5           | 90000 |

Step 2, treat it as a table called `t` and join it to customers to get names:

```sql
SELECT c.name, t.total
FROM (SELECT customer_id, SUM(amount) AS total
      FROM orders
      GROUP BY customer_id) AS t
JOIN customers c ON c.customer_id = t.customer_id
ORDER BY t.total DESC;
```

| name          | total |
| ------------- | ----- |
| Aman Singh    | 90000 |
| Ravi Kumar    | 81800 |
| John Dsouza   | 64600 |
| Fatima Sheikh | 26000 |
| Lakshmi Menon | 20500 |

```
   orders (15 rows)
        |
        |  GROUP BY customer_id, SUM(amount)
        v
   t (5 rows: customer_id, total)  ---JOIN--->  customers (names)
                                                    |
                                                    v
                                          name + total, biggest first
```

A derived table is also the fix for "**I can't use my alias in WHERE**" (lesson 8). The alias is born inside the inner query, so the outer query can filter on it:

```sql
SELECT dept_id, avg_sal
FROM (SELECT dept_id, AVG(salary) AS avg_sal
      FROM employees
      GROUP BY dept_id) AS d
WHERE avg_sal > 100000;
```

| dept_id | avg_sal            |
| ------- | ------------------ |
| 1       | 161000.0           |
| 2       | 111666.66666666667 |

(You could also write this with HAVING. Both are fine.)

### 12.4 EXISTS and NOT EXISTS

`EXISTS (subquery)` is true if the subquery returns **at least one row**. It doesn't care what the row contains, which is why people write `SELECT 1` inside.

Customers who have at least one cancelled order:

```sql
SELECT c.name
FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o
              WHERE o.customer_id = c.customer_id
                AND o.status = 'cancelled');
```

| name          |
| ------------- |
| Fatima Sheikh |
| John Dsouza   |

Products that have **never** been ordered:

```sql
SELECT p.name
FROM products p
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.product_id = p.product_id);
```

| name      |
| --------- |
| Bookshelf |

EXISTS can stop looking as soon as it finds one row, so it is often quick. You met it already in lesson 10 as the "semi join" and "anti join".

### 12.5 Subquery in SELECT: one extra value per row

A scalar subquery can also be a **column**. Here it counts each customer's orders:

```sql
SELECT c.name,
       (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.customer_id) AS order_count
FROM customers c;
```

| name          | order_count |
| ------------- | ----------- |
| Ravi Kumar    | 4           |
| Fatima Sheikh | 3           |
| John Dsouza   | 3           |
| Lakshmi Menon | 3           |
| Aman Singh    | 2           |
| Pooja Reddy   | 0           |

Nice detail: Pooja has no orders and still shows up, with **0**. That's because COUNT(\*) of no rows is 0. (With an INNER JOIN and GROUP BY, Pooja would vanish. You'd need a LEFT JOIN and `COUNT(o.order_id)`.)

The same idea for departments:

```sql
SELECT d.dept_name,
       (SELECT COUNT(*) FROM employees e WHERE e.dept_id = d.dept_id) AS headcount
FROM departments d;
```

| dept_name   | headcount |
| ----------- | --------- |
| Engineering | 5         |
| Sales       | 3         |
| Marketing   | 2         |
| HR          | 1         |
| Legal       | 0         |

Careful: if the subquery is **SUM** or **MAX** instead of COUNT, "no rows" gives **NULL**, not 0. Wrap it in `COALESCE(..., 0)` if you want 0.

### 12.6 NULL and empty-result traps

These are the subquery questions interviewers love.

**Trap 1: NOT IN with a NULL in the list returns nothing.**

"Which departments have no employees?" Legal should be the answer. But:

```sql
SELECT dept_name FROM departments
WHERE dept_id NOT IN (SELECT dept_id FROM employees);
```

| dept_name |
| --------- |

**Empty!** Ananya's dept_id is NULL, so the list is `(1, 1, ..., 4, NULL)`. For Legal, SQL asks "is 5 different from 1 AND from 2 AND ... AND from NULL?". "5 <> NULL" is unknown, so the whole thing is unknown, and the row is dropped. Every row is dropped the same way.

Two fixes:

```sql
-- Fix A: remove NULLs from the list
SELECT dept_name FROM departments
WHERE dept_id NOT IN (SELECT dept_id FROM employees WHERE dept_id IS NOT NULL);

-- Fix B (better habit): NOT EXISTS, which never has this problem
SELECT d.dept_name FROM departments d
WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.dept_id);
```

Both give:

| dept_name |
| --------- |
| Legal     |

(`IN` with a NULL in the list is fine. Only `NOT IN` breaks.)

**Trap 2: a scalar subquery that finds no rows gives NULL.**

Legal (dept 5) has nobody, so this inner query returns no rows:

```sql
SELECT name FROM employees
WHERE salary > (SELECT salary FROM employees WHERE dept_id = 5);
```

| name |
| ---- |

No error, just nothing back, because `salary > NULL` is unknown for everyone.

**Trap 3: a scalar subquery that finds more than one row.**

Dept 1 has 5 people, so this "single value" is really 5 values:

```sql
SELECT name FROM employees
WHERE salary = (SELECT salary FROM employees WHERE dept_id = 1);
```

| name     |
| -------- |
| Asha Rao |

- **SQLite** quietly uses the **first** row it finds and carries on (that's why we got Asha). Dangerous, because you get no warning.
- **PostgreSQL, MySQL, SQL Server, Oracle** stop with an error like _"more than one row returned by a subquery used as an expression"_.

Fix: use `IN` if you meant "any of them", or make the inner query return one value with `MAX`, `MIN`, `AVG` or a tighter WHERE.

### 12.7 Correlated subqueries: the inner query looks at the outer row

#### The idea

A **normal** subquery runs **once**. It doesn't need anything from the outer query.

A **correlated** subquery uses a value from the outer query's **current row**. So, in idea, it runs **again for every row**.

Think of a teacher checking marks:

- "Who scored above the **class** average?" Work out one average, then compare everyone with it. (normal)
- "Who scored above **their own section's** average?" For each student, look up the average of **that student's** section. (correlated)

#### Example: who earns more than their own department's average?

```sql
SELECT e.name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(x.salary)
                  FROM employees x
                  WHERE x.dept_id = e.dept_id);   -- e.dept_id comes from the outer row
```

| name        | dept_id | salary |
| ----------- | ------- | ------ |
| Asha Rao    | 1       | 250000 |
| Vikram Shah | 1       | 180000 |
| Priya Nair  | 2       | 150000 |
| Kiran Das   | 3       | 110000 |

The same table is used twice, so it needs two names. Read them like this:

- `e` = the employee I'm checking **now**
- `x` = **everyone** in that employee's department

#### How it runs, row by row

| Outer row (`e`)          | Inner query finds          | Is the salary higher? | Result   |
| ------------------------ | -------------------------- | --------------------- | -------- |
| Asha, dept 1, 250000     | average of dept 1 = 161000 | yes                   | **keep** |
| Neha, dept 1, 120000     | average of dept 1 = 161000 | no                    | drop     |
| Priya, dept 2, 150000    | average of dept 2 = 111667 | yes                   | **keep** |
| Meera, dept 3, 70000     | average of dept 3 = 90000  | no                    | drop     |
| Ananya, dept NULL, 60000 | NULL (nothing matches)     | unknown               | drop     |

```
   take one outer row  --->  give its dept_id to the inner query
          ^                              |
          |                              v
      next row  <--- keep or drop <--- inner query returns that
                                       department's average
```

#### When to use it

**1. Compare a row with its own group.** That was the example above. Another one is the top earner of each department:

```sql
SELECT e.dept_id, e.name, e.salary
FROM employees e
WHERE e.salary = (SELECT MAX(x.salary)
                  FROM employees x
                  WHERE x.dept_id = e.dept_id);
```

| dept_id | name        | salary |
| ------- | ----------- | ------ |
| 1       | Asha Rao    | 250000 |
| 2       | Priya Nair  | 150000 |
| 3       | Kiran Das   | 110000 |
| 4       | Rohan Joshi | 85000  |

**2. Check whether a match exists.** The `EXISTS` and `NOT EXISTS` queries in 12.4 are correlated: `o.customer_id = c.customer_id` uses the outer customer.

**3. Add one value to each row.** The order count in 12.5 is correlated too: it counts the orders of **that** customer.

### 12.8 Which tool when?

| You want                                                 | Good choice                                                     |
| -------------------------------------------------------- | --------------------------------------------------------------- |
| Compare each row with one overall number (average, max)  | Scalar subquery in WHERE                                        |
| Compare each row with **its own group**                  | Correlated subquery (12.7), or a JOIN to a derived table        |
| "Is my value in that other table's list?"                | `IN (subquery)` or `EXISTS`                                     |
| "Is it **not** in that list?"                            | `NOT EXISTS` (safe with NULLs)                                  |
| Filter or join on a summary (totals, averages per group) | Derived table in FROM                                           |
| An extra count or value per row, keeping rows with zero  | Subquery in SELECT, or LEFT JOIN + GROUP BY                     |
| Columns from both tables side by side                    | JOIN (a subquery in WHERE can't show the other table's columns) |

### Common mistakes

- Forgetting the brackets around the subquery.
- Writing `WHERE salary > AVG(salary)` instead of using a subquery. Aggregates aren't allowed in WHERE.
- Using `=` when the subquery can return many rows. Use `IN`, or make it return one value.
- Using `NOT IN` when the subquery's column can be NULL. Use `NOT EXISTS`.
- Forgetting the alias on a derived table (`FROM (...) AS t`). Some databases refuse to run.
- Leaving out the link in a correlated subquery (`x.dept_id = e.dept_id`). No error, but it answers a different question.
- Expecting a SUM or MAX subquery to return 0 when there are no rows. It returns NULL.
- Trying to show columns from the inner query in the outer SELECT. With `IN` or `EXISTS` you can't; use a JOIN or a derived table.

---

## Lesson 13: Changing data: INSERT, UPDATE, DELETE

### The idea in simple words

So far every query only **read** data. This lesson **changes** it. There are three commands, and they belong to the **DML** family from lesson 1 (Data Manipulation Language):

| Command  | What it does                                  | Everyday example            |
| -------- | --------------------------------------------- | --------------------------- |
| `INSERT` | adds new rows                                 | a new customer signs up     |
| `UPDATE` | changes values in rows that are already there | someone gets a raise        |
| `DELETE` | removes rows                                  | throw away cancelled orders |

```
   INSERT                 UPDATE                   DELETE
   +--------+             +--------+               +--------+
   | row 1  |             | row 1  |               | row 1  |
   | row 2  |             | row 2* |  <- changed   | ~~~~~~ |  <- gone
   | row 3  |             | row 3  |               | row 3  |
   | row 4  | <- new      +--------+               +--------+
   +--------+
```

The big danger in this lesson: **UPDATE and DELETE without WHERE hit every row.** There is no "are you sure?" box.

> Every example below starts again from the original sample data, the same way the course's sandbox does. So a DELETE in one example doesn't affect the next.

### Syntax

```sql
-- Add rows
INSERT INTO table (col1, col2, ...) VALUES (v1, v2, ...);
INSERT INTO table (col1, col2) VALUES (a, b), (c, d);       -- several rows at once
INSERT INTO table (col1, col2) SELECT x, y FROM other ...;  -- copy rows from a query

-- Change rows
UPDATE table SET col1 = new_value, col2 = new_value WHERE condition;

-- Remove rows
DELETE FROM table WHERE condition;
```

### 13.1 INSERT: adding rows

Products before:

| product_id | name       | category    | price |
| ---------- | ---------- | ----------- | ----- |
| 1          | Laptop     | Electronics | 60000 |
| 2          | Headphones | Electronics | 3000  |
| 3          | Desk Chair | Furniture   | 8000  |
| 4          | Coffee Mug | Kitchen     | 400   |
| 5          | Notebook   | Stationery  | 150   |
| 6          | Monitor    | Electronics | 15000 |
| 7          | Bookshelf  | Furniture   | 12000 |

Add two products in one go, then look:

```sql
INSERT INTO products (product_id, name, category, price)
VALUES (8, 'Pen', 'Stationery', 20),
       (9, 'Lamp', 'Furniture', 1800);

SELECT * FROM products;
```

| product_id | name       | category    | price |
| ---------- | ---------- | ----------- | ----- |
| 1          | Laptop     | Electronics | 60000 |
| 2          | Headphones | Electronics | 3000  |
| 3          | Desk Chair | Furniture   | 8000  |
| 4          | Coffee Mug | Kitchen     | 400   |
| 5          | Notebook   | Stationery  | 150   |
| 6          | Monitor    | Electronics | 15000 |
| 7          | Bookshelf  | Furniture   | 12000 |
| 8          | Pen        | Stationery  | 20    |
| 9          | Lamp       | Furniture   | 1800  |

How to read it: the **column list** and the **values** line up by position.

```
   (product_id, name,   category,     price)
        |        |          |            |
   (    8,     'Pen', 'Stationery',     20 )
```

**Leave out a column and it gets NULL** (or its DEFAULT, see lesson 14):

```sql
INSERT INTO products (product_id, name) VALUES (9, 'Stapler');
```

| product_id | name    | category | price |
| ---------- | ------- | -------- | ----- |
| 9          | Stapler | NULL     | NULL  |

**Skipping the column list** works if you give a value for every column, in the table's order:

```sql
INSERT INTO products VALUES (8, 'Keyboard', 'Electronics', 2500);
```

It works, but it's fragile. If someone adds a column to the table later, this line breaks. Always writing the column list is the better habit.

**Copy rows from a query** (great for archiving):

```sql
CREATE TABLE orders_archive AS SELECT * FROM orders WHERE 0;   -- empty copy of the structure
INSERT INTO orders_archive SELECT * FROM orders WHERE status = 'cancelled';
SELECT order_id, status FROM orders_archive;
```

| order_id | status    |
| -------- | --------- |
| 104      | cancelled |
| 111      | cancelled |

(`WHERE 0` is always false, so the first line copies the columns but no rows.)

### 13.2 UPDATE: changing rows

Give HR (dept 4) a 5,000 raise. Before:

| name        | salary |
| ----------- | ------ |
| Rohan Joshi | 85000  |

```sql
UPDATE employees SET salary = salary + 5000 WHERE dept_id = 4;
SELECT name, salary FROM employees WHERE dept_id = 4;
```

| name        | salary |
| ----------- | ------ |
| Rohan Joshi | 90000  |

`SET salary = salary + 5000` means "take the **old** salary, add 5000, store it". The right side always uses the old value.

**Change several columns at once** with commas. Move Ananya (emp 11) into Sales with a new salary:

```sql
UPDATE employees
SET dept_id = 2, salary = 100000
WHERE emp_id = 11
RETURNING emp_id, name, dept_id, salary;
```

| emp_id | name        | dept_id | salary |
| ------ | ----------- | ------- | ------ |
| 11     | Ananya Bose | 2       | 100000 |

**Update using another table.** Everyone in a Bengaluru department gets 10,000 more. The WHERE uses a subquery from lesson 12:

```sql
UPDATE employees
SET salary = salary + 10000
WHERE dept_id IN (SELECT dept_id FROM departments WHERE location = 'Bengaluru')
RETURNING name, salary;
```

| name         | salary |
| ------------ | ------ |
| Asha Rao     | 260000 |
| Vikram Shah  | 190000 |
| Neha Gupta   | 130000 |
| Rahul Verma  | 130000 |
| Rohan Joshi  | 95000  |
| Dev Malhotra | 145000 |

**The value itself can come from a subquery.** Set Asha's salary equal to Vikram's:

```sql
UPDATE employees
SET salary = (SELECT salary FROM employees WHERE emp_id = 2)
WHERE emp_id = 1;
```

| name        | salary |
| ----------- | ------ |
| Asha Rao    | 180000 |
| Vikram Shah | 180000 |

**Filling in NULLs.** Give every employee with no email a placeholder. Remember lesson 3: use `IS NULL`.

```sql
UPDATE employees SET email = 'unknown@corp.in' WHERE email = NULL;   -- changes 0 rows!
UPDATE employees SET email = 'unknown@corp.in' WHERE email IS NULL;  -- changes 3 rows
SELECT emp_id, name, email FROM employees WHERE email = 'unknown@corp.in';
```

| emp_id | name        | email           |
| ------ | ----------- | --------------- |
| 4      | Rahul Verma | unknown@corp.in |
| 7      | Sara Khan   | unknown@corp.in |
| 11     | Ananya Bose | unknown@corp.in |

The `= NULL` version doesn't give an error. It just quietly changes nothing, which is worse.

### 13.3 The "percent raise" trap: decimals sneak in

Give department 3 a 10% raise:

```sql
UPDATE employees SET salary = salary * 1.1 WHERE dept_id = 3;
SELECT emp_id, name, salary FROM employees WHERE dept_id = 3;
```

| emp_id | name       | salary             |
| ------ | ---------- | ------------------ |
| 8      | Kiran Das  | 121000.00000000001 |
| 9      | Meera Iyer | 77000              |

Kiran's salary is now `121000.00000000001`. The computer can't store 1.1 exactly (more on this in lesson 14), so tiny errors creep in. Two common fixes:

```sql
UPDATE employees SET salary = salary * 11 / 10 WHERE dept_id = 3;      -- whole-number maths
UPDATE employees SET salary = ROUND(salary * 1.1) WHERE dept_id = 3;   -- round it off
```

With the first fix:

| emp_id | name       | salary |
| ------ | ---------- | ------ |
| 8      | Kiran Das  | 121000 |
| 9      | Meera Iyer | 77000  |

(Careful with the first fix on numbers that don't divide evenly: integer division drops the remainder, as in lesson 5. For money, real systems use a DECIMAL column, see lesson 14.)

### 13.4 DELETE: removing rows

The safe way: **look first, then delete.**

Step 1, run the WHERE as a SELECT and check what you'd hit:

```sql
SELECT order_id, customer_id, status FROM orders WHERE status = 'cancelled';
```

| order_id | customer_id | status    |
| -------- | ----------- | --------- |
| 104      | 3           | cancelled |
| 111      | 2           | cancelled |

Step 2, happy with that? Change `SELECT ...` into `DELETE` and keep the same WHERE:

```sql
DELETE FROM orders WHERE status = 'cancelled';
SELECT COUNT(*) AS orders_left FROM orders;
```

| orders_left |
| ----------- |
| 13          |

15 orders before, 2 deleted, 13 left.

With `RETURNING` you can see exactly what was removed:

```sql
DELETE FROM orders WHERE status = 'cancelled' RETURNING order_id, amount;
```

| order_id | amount |
| -------- | ------ |
| 104      | 1600   |
| 111      | 3000   |

**DELETE vs TRUNCATE vs DROP** (you'll be asked this):

| Command                   | Removes                           | Can use WHERE?   | Table still exists? |
| ------------------------- | --------------------------------- | ---------------- | ------------------- |
| `DELETE FROM t WHERE ...` | the matching rows                 | yes              | yes                 |
| `DELETE FROM t`           | all rows, one by one              | (no WHERE = all) | yes                 |
| `TRUNCATE TABLE t`        | all rows, very fast               | no               | yes                 |
| `DROP TABLE t`            | the rows **and** the table itself | no               | **no**              |

SQLite has no TRUNCATE. PostgreSQL, MySQL, SQL Server and Oracle do.

**Deleting a row that other rows point to.** Ravi (customer 1) has 4 orders. What happens if you delete Ravi?

- In SQLite with foreign key checks **off** (its default), the delete just works, and the 4 orders are left pointing at a customer who no longer exists. These are called **orphan rows**.
- With `PRAGMA foreign_keys = ON;` the same delete fails: `FOREIGN KEY constraint failed`. The database protects you.

Lesson 14 explains foreign keys properly.

### 13.5 The disaster: UPDATE or DELETE without WHERE

```sql
UPDATE employees SET salary = salary + 1000;
SELECT changes();
```

| changes() |
| --------- |
| 12        |

All 12 employees got the raise, not just the one you meant. `DELETE FROM orders;` would wipe every order. Both run instantly with no warning.

```
   UPDATE employees SET salary = 0              <- forgot WHERE
   -------------------------------------------
   every single row: salary = 0     (no undo button)
```

Habits that save you:

1. Write the WHERE **first**, as a SELECT. Check the row count.
2. Then turn it into UPDATE or DELETE, keeping the same WHERE.
3. For risky changes, use a **transaction**: `BEGIN;` ... check the result ... then `COMMIT;` to keep it or `ROLLBACK;` to undo it.
4. Many tools (like MySQL Workbench's "safe updates" mode) refuse an UPDATE or DELETE without a WHERE on a key column. Leave that switched on.

### 13.7 RETURNING: see what you changed

`RETURNING` (SQLite 3.35+, PostgreSQL) makes INSERT, UPDATE and DELETE hand back rows like a SELECT:

```sql
DELETE FROM customers WHERE customer_id = 6 RETURNING *;
```

| customer_id | name        | city      | signup_date |
| ----------- | ----------- | --------- | ----------- |
| 6           | Pooja Reddy | Hyderabad | 2024-04-01  |

Very useful in apps: after inserting a row, `RETURNING id` gives you the new id without a second query. SQL Server has a similar `OUTPUT` clause. MySQL has no RETURNING.

### Common mistakes

- **UPDATE or DELETE without WHERE.** Every row changes.
- Writing `WHERE col = NULL` in an UPDATE or DELETE. Nothing matches; use `IS NULL`.
- Values in a different order from the column list (or a different count: `4 values for 3 columns`).
- Multiplying an integer column by a decimal like 1.1 and getting `121000.00000000001`.
- Deleting a parent row (a customer) and leaving orphan child rows (their orders).
- Thinking `DELETE FROM t` removes the table. It only empties it; `DROP TABLE` removes it.

---

## Lesson 14: Tables, keys and constraints

### The idea in simple words

Until now the tables already existed. This lesson is about **building** them and setting **rules** for what may go inside. These commands are the **DDL** family from lesson 1 (Data Definition Language).

| Command        | What it does                                               |
| -------------- | ---------------------------------------------------------- |
| `CREATE TABLE` | make a new table: its columns, types and rules             |
| `ALTER TABLE`  | change a table: add a column, rename it                    |
| `DROP TABLE`   | delete the whole table                                     |
| `CREATE VIEW`  | save a query under a name, and select from it like a table |

A **constraint** is a rule the database checks on every INSERT and UPDATE. If the new data breaks the rule, the database **refuses** it with an error. Think of it as a strict security guard at the door of your table:

```
   INSERT a review with rating 9
            |
            v
   +----------------------------------+
   | guard: CHECK (rating 1 to 5)     |  --> "No! CHECK constraint failed"
   +----------------------------------+
            | (only good data passes)
            v
        reviews table
```

Why bother? Because an app has bugs, and people make typos. If the rule lives in the database, bad data can't get in, no matter which app or person writes it.

The six rules you need:

| Constraint                   | Rule                                                | Example                                              |
| ---------------------------- | --------------------------------------------------- | ---------------------------------------------------- |
| `PRIMARY KEY`                | unique and never NULL; identifies each row          | `review_id INTEGER PRIMARY KEY`                      |
| `FOREIGN KEY` (`REFERENCES`) | the value must exist in another table               | `product_id INTEGER REFERENCES products(product_id)` |
| `UNIQUE`                     | no two rows may have the same value (NULLs allowed) | `email TEXT UNIQUE`                                  |
| `NOT NULL`                   | must have a value                                   | `name TEXT NOT NULL`                                 |
| `CHECK`                      | must pass a condition                               | `CHECK (rating BETWEEN 1 AND 5)`                     |
| `DEFAULT`                    | value to use when you don't give one                | `created TEXT DEFAULT CURRENT_DATE`                  |

(DEFAULT doesn't refuse anything. It just fills in a value, so it's usually listed with the others.)

### Syntax

```sql
CREATE TABLE table_name (
  column_name  TYPE  [constraints],
  column_name  TYPE  [constraints],
  ...
  [table constraints, e.g. PRIMARY KEY (a, b)]
);

ALTER TABLE table_name ADD COLUMN column_name TYPE [DEFAULT ...];
ALTER TABLE table_name RENAME TO new_name;
ALTER TABLE table_name RENAME COLUMN old TO new;

DROP TABLE table_name;               -- error if it doesn't exist
DROP TABLE IF EXISTS table_name;     -- no error

CREATE VIEW view_name AS SELECT ...;
```

### 14.1 Create a table and fill it

A `reviews` table where every review belongs to a real product and has a rating from 1 to 5:

```sql
CREATE TABLE reviews (
  review_id  INTEGER PRIMARY KEY,
  product_id INTEGER NOT NULL REFERENCES products(product_id),
  rating     INTEGER CHECK (rating BETWEEN 1 AND 5),
  comment    TEXT,
  created    TEXT DEFAULT CURRENT_DATE
);

INSERT INTO reviews (product_id, rating, comment)
VALUES (1, 5, 'Fast'), (2, 4, 'Good bass');

SELECT * FROM reviews;
```

| review_id | product_id | rating | comment   | created    |
| --------- | ---------- | ------ | --------- | ---------- |
| 1         | 1          | 5      | Fast      | 2026-12-16 |
| 2         | 2          | 4      | Good bass | 2026-12-16 |

(`created` shows whatever today's date is when you run it.)

Notice what we **didn't** type:

- **review_id**: In SQLite, an `INTEGER PRIMARY KEY` fills itself with the next number (1, 2, 3...). Other databases write this as `SERIAL` or `GENERATED ALWAYS AS IDENTITY` (PostgreSQL), `AUTO_INCREMENT` (MySQL) or `IDENTITY(1,1)` (SQL Server).
- **created**: `DEFAULT CURRENT_DATE` filled in today's date.

Reading the column line by line:

```
   product_id  INTEGER  NOT NULL  REFERENCES products(product_id)
   ----------  -------  --------  ---------------------------------
   name        type     rule 1    rule 2: must exist in products
```

### 14.2 Constraints saying "no"

Each of these is refused. The error message tells you which rule was broken.

**CHECK:** rating 6 is outside 1 to 5.

```sql
INSERT INTO reviews (product_id, rating) VALUES (3, 6);
```

`Error: CHECK constraint failed: rating BETWEEN 1 AND 5`

**NOT NULL:** no product given.

```sql
INSERT INTO reviews (rating, comment) VALUES (4, 'No product');
```

`Error: NOT NULL constraint failed: reviews.product_id`

**PRIMARY KEY:** review 1 already exists.

```sql
INSERT INTO reviews (review_id, product_id, rating) VALUES (1, 4, 3);
```

`Error: UNIQUE constraint failed: reviews.review_id`

**UNIQUE and NOT NULL together**, the classic "email must be unique and present" rule:

```sql
CREATE TABLE users (
  user_id INTEGER PRIMARY KEY,
  email   TEXT NOT NULL UNIQUE,
  name    TEXT
);
INSERT INTO users (email, name) VALUES ('a@x.in', 'A');   -- OK
INSERT INTO users (email, name) VALUES ('a@x.in', 'B');   -- Error: UNIQUE constraint failed: users.email
INSERT INTO users (name) VALUES ('C');                    -- Error: NOT NULL constraint failed: users.email
```

**The NULL trap with CHECK:** this one is **allowed**:

```sql
INSERT INTO reviews (product_id, rating, comment) VALUES (3, NULL, 'No rating given');
```

| review_id | product_id | rating | comment         | created    |
| --------- | ---------- | ------ | --------------- | ---------- |
| 3         | 3          | NULL   | No rating given | 2026-12-16 |

`NULL BETWEEN 1 AND 5` is **unknown**, not false. A CHECK only refuses a row when the result is **false**, so NULL slips through. (WHERE is the opposite: it keeps only true. Same three-valued logic as lesson 3.) If a rating is required, add `NOT NULL` as well.

### 14.3 PRIMARY KEY and composite keys

A **primary key** is the column (or columns) that tells one row from every other row. Every table should have one.

- Unique: no two rows share it.
- Not NULL: every row has one.
- Only **one** primary key per table (but it can be made of several columns).

A **composite key** uses two or more columns together. Think of an order with several products in it: the same order can appear many times, and the same product can appear many times, but the **pair** (order, product) should appear only once.

```sql
CREATE TABLE order_items (
  order_id   INTEGER,
  product_id INTEGER,
  qty        INTEGER NOT NULL DEFAULT 1,
  PRIMARY KEY (order_id, product_id)
);
INSERT INTO order_items (order_id, product_id) VALUES (101, 1), (101, 2), (102, 1);
SELECT * FROM order_items;
```

| order_id | product_id | qty |
| -------- | ---------- | --- |
| 101      | 1          | 1   |
| 101      | 2          | 1   |
| 102      | 1          | 1   |

Order 101 appears twice and product 1 appears twice. That's fine, because each **pair** is different. But adding (101, 1) again fails:

```sql
INSERT INTO order_items VALUES (101, 1, 3);
```

`Error: UNIQUE constraint failed: order_items.order_id, order_items.product_id`

(If you want to change the quantity instead, that's a job for an UPDATE or an upsert from lesson 13.)

**Surrogate key vs natural key:**

|                | Surrogate key                       | Natural key                           |
| -------------- | ----------------------------------- | ------------------------------------- |
| What it is     | a meaningless id: 1, 2, 3 or a UUID | a real-world value: PAN, email, phone |
| Example        | `emp_id`                            | `email`                               |
| Can it change? | never                               | yes (people change emails and phones) |
| Verdict        | **the safer default**               | keep it as a `UNIQUE` column instead  |

If email were the primary key, every order, review and log row that points to a user would need fixing when that user changes their email. With a surrogate id, you change one cell.

### 14.4 Foreign keys: links between tables

A **foreign key** says "this value must exist in that other table". `employees.dept_id REFERENCES departments(dept_id)` means every employee's dept_id must be a real department (or NULL).

```
   departments                      employees
   +---------+-------------+        +--------+------------+---------+
   | dept_id | dept_name   |        | emp_id | name       | dept_id |
   +---------+-------------+        +--------+------------+---------+
   |    1    | Engineering | <----- |   1    | Asha Rao   |    1    |
   |    2    | Sales       | <----- |   6    | Priya Nair |    2    |
   |    5    | Legal       |        |   50   | Test       |   99    |  <- no dept 99: refused
   +---------+-------------+        +--------+------------+---------+
     parent table                     child table (has the foreign key)
```

**What happens to the children when the parent is deleted?** You choose when you create the foreign key:

| Option                             | Delete a customer, and their orders...       |
| ---------------------------------- | -------------------------------------------- |
| (default) `NO ACTION` / `RESTRICT` | the delete is **blocked** while orders exist |
| `ON DELETE CASCADE`                | are **deleted too**                          |
| `ON DELETE SET NULL`               | stay, but their customer_id becomes **NULL** |

Tested with a small parent table holding Ravi (1) and Fatima (2):

```sql
CREATE TABLE parent  (id INTEGER PRIMARY KEY, name TEXT);
CREATE TABLE child_c (id INTEGER PRIMARY KEY,
                      parent_id INTEGER REFERENCES parent(id) ON DELETE CASCADE);
CREATE TABLE child_n (id INTEGER PRIMARY KEY,
                      parent_id INTEGER REFERENCES parent(id) ON DELETE SET NULL);
INSERT INTO parent  VALUES (1, 'Ravi'), (2, 'Fatima');
INSERT INTO child_c VALUES (10, 1), (11, 1), (12, 2);
INSERT INTO child_n VALUES (20, 1), (21, 2);

DELETE FROM parent WHERE id = 1;
```

`child_c` (CASCADE) afterwards: rows 10 and 11 went with Ravi.

| id  | parent_id |
| --- | --------- |
| 12  | 2         |

`child_n` (SET NULL) afterwards: row 20 stayed, but lost its parent.

| id  | parent_id |
| --- | --------- |
| 20  | NULL      |
| 21  | 2         |

And with the default (no ON DELETE), deleting a parent that still has children gives `FOREIGN KEY constraint failed`. That's the same thing that blocks deleting Ravi from the real customers table while his orders exist.

**Real world:** delete a user, and CASCADE removes their saved addresses and cart (they're meaningless alone). For orders and invoices, block the delete (or mark the user inactive instead), because you must keep financial records.

### 14.5 Choosing types (and why never FLOAT for money)

| Kind of data          | Common type                       | Notes                                 |
| --------------------- | --------------------------------- | ------------------------------------- |
| whole numbers         | `INTEGER`, `BIGINT`               | BIGINT for very large ids or counts   |
| money, exact decimals | `DECIMAL(10,2)` / `NUMERIC(10,2)` | 10 digits in total, 2 after the point |
| short text            | `VARCHAR(n)`                      | up to n characters                    |
| long text             | `TEXT`                            |                                       |
| dates and times       | `DATE`, `TIMESTAMP`               |                                       |
| yes/no                | `BOOLEAN`                         | MySQL uses TINYINT(1) underneath      |
| approximate decimals  | `FLOAT`, `REAL`, `DOUBLE`         | scientific values, **never money**    |

Why never FLOAT for money? A float stores a very close **approximation**, not the exact number:

```sql
SELECT 0.1 + 0.2 AS total, 0.1 + 0.2 = 0.3 AS is_equal;
```

| total               | is_equal |
| ------------------- | -------- |
| 0.30000000000000004 | 0        |

`0` means false. Add up a million payments like this and the paise stop matching. That's the same thing that turned Kiran's raise into `121000.00000000001` in lesson 13. `DECIMAL(10,2)` stores the digits exactly. (Some systems store money as a whole number of paise in an INTEGER instead, which is exact too.)

### 14.6 ALTER TABLE: changing a table

Add a column. Old rows get the DEFAULT (or NULL if there is none):

```sql
ALTER TABLE customers ADD COLUMN tier TEXT DEFAULT 'silver';
SELECT name, tier FROM customers;
```

| name          | tier   |
| ------------- | ------ |
| Ravi Kumar    | silver |
| Fatima Sheikh | silver |
| John Dsouza   | silver |
| Lakshmi Menon | silver |
| Aman Singh    | silver |
| Pooja Reddy   | silver |

Add a column with no default, then fill one value with a normal UPDATE:

```sql
ALTER TABLE customers ADD COLUMN phone TEXT;
UPDATE customers SET phone = '98450 00000' WHERE customer_id = 1;
SELECT customer_id, name, phone FROM customers;
```

| customer_id | name          | phone       |
| ----------- | ------------- | ----------- |
| 1           | Ravi Kumar    | 98450 00000 |
| 2           | Fatima Sheikh | NULL        |
| 3           | John Dsouza   | NULL        |
| 4           | Lakshmi Menon | NULL        |
| 5           | Aman Singh    | NULL        |
| 6           | Pooja Reddy   | NULL        |

(Phone numbers are stored as TEXT, not INTEGER: they can start with 0 or +, contain spaces, and you never do maths on them.)

Rename a table. Every query that uses the old name now fails:

```sql
ALTER TABLE customers RENAME TO clients;
SELECT COUNT(*) FROM clients;     -- 6
SELECT COUNT(*) FROM customers;   -- Error: no such table: customers
```

### 14.7 DROP TABLE vs DELETE

```sql
CREATE TABLE tmp AS SELECT * FROM products;
DELETE FROM tmp;              -- table empty, still there
SELECT COUNT(*) FROM tmp;     -- 0
DROP TABLE tmp;               -- table gone
SELECT COUNT(*) FROM tmp;     -- Error: no such table: tmp
```

Two safety words for scripts you run more than once:

```sql
DROP TABLE IF EXISTS reviews;                              -- no error if it's not there
CREATE TABLE IF NOT EXISTS reviews (id INTEGER PRIMARY KEY); -- no error if it's already there
CREATE TABLE products (x INTEGER);                          -- Error: table products already exists
```

### 14.8 Views: a saved query

A **view** stores the **query**, not the data. Every time you select from it, the query runs again, so the numbers are always current.

```sql
CREATE VIEW dept_pay AS
SELECT d.dept_name, COUNT(e.emp_id) AS people, SUM(e.salary) AS payroll
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
GROUP BY d.dept_name;

SELECT * FROM dept_pay ORDER BY payroll DESC;
```

| dept_name   | people | payroll |
| ----------- | ------ | ------- |
| Engineering | 5      | 805000  |
| Sales       | 3      | 335000  |
| Marketing   | 2      | 180000  |
| HR          | 1      | 85000   |
| Legal       | 0      | NULL    |

Now move Ananya (who had no department) into Legal, and select from the view again. No need to recreate it:

```sql
UPDATE employees SET dept_id = 5 WHERE emp_id = 11;
SELECT * FROM dept_pay ORDER BY payroll DESC;
```

| dept_name   | people | payroll |
| ----------- | ------ | ------- |
| Engineering | 5      | 805000  |
| Sales       | 3      | 335000  |
| Marketing   | 2      | 180000  |
| HR          | 1      | 85000   |
| Legal       | 1      | 60000   |

Things to notice:

- `COUNT(e.emp_id)` (not `COUNT(*)`) so Legal shows 0 instead of 1. Same trick as lessons 6 and 9.
- Legal's payroll was **NULL**, not 0, because SUM of nothing is NULL. Wrap it as `COALESCE(SUM(e.salary), 0)` if you want 0.

Why use views?

- **Reuse:** write a long join once, select from it everywhere.
- **Simplicity:** analysts query `dept_pay` without knowing the joins.
- **Security:** give someone access to a view that hides the salary column, not to the whole table.

(A **materialized view**, in PostgreSQL and Oracle, does store the result, so it's fast but must be refreshed. A normal view is always live.)

### Common mistakes

- Forgetting that SQLite ignores foreign keys until `PRAGMA foreign_keys = ON;`.
- Thinking CHECK blocks NULL. It doesn't; add `NOT NULL` too.
- Using FLOAT or REAL for money. Use `DECIMAL(10,2)` (or whole paise in an INTEGER).
- Using a natural value that can change (email, phone) as the primary key.
- Storing phone numbers or PIN codes as INTEGER. Leading zeros vanish; use TEXT.
- Mixing up `DELETE FROM t` (empties it) and `DROP TABLE t` (removes it).
- Expecting a view to hold a frozen copy of the data. It reruns the query each time.
- Adding `ON DELETE CASCADE` without thinking, then deleting one customer and silently losing all their orders.
- Renaming a table and forgetting about the queries and views that use the old name.

---

## Lesson 15: Indexes and query performance

### The idea in simple words

Imagine a 900-page textbook and someone asks, "Which pages talk about JOINs?"

- **Without the index at the back**, you flip through all 900 pages. That's a **full table scan**: the database reads every row.
- **With the index**, you look up "JOIN" (it's in alphabetical order), see "pages 212, 230", and jump straight there.

A database **index** is exactly that: a separate, **sorted** list of a column's values, each pointing to where its row lives.

```
   orders table (in the order rows were added)        index on customer_id (sorted)
   +----------+-------------+                          +-------------+-------------+
   | order_id | customer_id |                          | customer_id | points to   |
   +----------+-------------+                          +-------------+-------------+
   |   101    |      1      |                          |      1      | 101,102,... |
   |   102    |      1      |                          |      2      | 105,111,... |
   |   103    |      2      |    <--- jump here ---    |      3      | ...         |
   |   ...    |     ...     |                          |     ...     |             |
   +----------+-------------+                          +-------------+-------------+
```

For 15 rows it makes no difference. For 15 crore rows it's the difference between milliseconds and minutes. Most databases store an index as a **B-tree**, a balanced tree where each step cuts the search down hugely. Finding one value among a crore of rows takes only a handful of steps (about log n, in O-notation terms).

```
                         [ 50 ]                    <- root
                  /                \
          [ 20 | 35 ]            [ 70 | 85 ]       <- branches
          /    |    \            /    |    \
      [..]   [..]   [..]      [..]   [..]   [..]   <- leaves point to the rows
```

**The price you pay:**

- Every INSERT, UPDATE and DELETE must also update **every index** on that table. More indexes means slower writes.
- Each index takes disk space.

So: **index what you search on, not everything.**

### Syntax

```sql
CREATE INDEX index_name ON table_name (column);
CREATE INDEX index_name ON table_name (col1, col2);        -- composite
CREATE UNIQUE INDEX index_name ON table_name (column);     -- also forbids duplicates
DROP INDEX index_name;

EXPLAIN QUERY PLAN SELECT ...;     -- SQLite: how will this query run?
EXPLAIN SELECT ...;                -- MySQL
EXPLAIN ANALYZE SELECT ...;        -- PostgreSQL (actually runs it and times it)
```

Index names are up to you. A common habit: `idx_<table>_<columns>`.

### 15.1 Reading a query plan: SCAN vs SEARCH

`EXPLAIN QUERY PLAN` doesn't run the query. It tells you **how** the database plans to run it. The two words to look for:

| Word in the plan         | Meaning                             | Speed on big tables |
| ------------------------ | ----------------------------------- | ------------------- |
| `SCAN`                   | reads **every** row                 | slow                |
| `SEARCH ... USING INDEX` | jumps straight to the matching rows | fast                |

Without an index:

```sql
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE customer_id = 1;
```

| detail      |
| ----------- |
| SCAN orders |

Add an index and ask again:

```sql
CREATE INDEX idx_orders_customer ON orders(customer_id);
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE customer_id = 1;
```

| detail                                                        |
| ------------------------------------------------------------- |
| SEARCH orders USING INDEX idx_orders_customer (customer_id=?) |

(SQLite's plan has a few more columns, `id`, `parent` and `notused`. Only `detail` matters, so these notes show just that.)

**The primary key is already indexed.** You never need to index it yourself:

```sql
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE order_id = 105;
```

| detail                                            |
| ------------------------------------------------- |
| SEARCH orders USING INTEGER PRIMARY KEY (rowid=?) |

The same is true for UNIQUE columns: the database creates an index behind the scenes to check uniqueness quickly.

### 15.2 What's worth indexing?

Good candidates are columns that appear in:

- `WHERE` filters, like `WHERE customer_id = 1`
- `JOIN ... ON`, especially foreign keys like `orders.customer_id` (most databases do **not** index foreign keys for you; MySQL InnoDB is the exception)
- `ORDER BY` and `GROUP BY`

The best ones are **selective**: lots of different values, so each lookup finds only a few rows. An email column is very selective. A yes/no column where half the rows are "yes" isn't: the database would still read half the table, so the index barely helps.

An index can also save a **sort**. Without one, ORDER BY needs an extra sorting step:

```sql
EXPLAIN QUERY PLAN SELECT * FROM orders ORDER BY customer_id;
```

| detail                       |
| ---------------------------- |
| SCAN orders                  |
| USE TEMP B-TREE FOR ORDER BY |

With `idx_orders_customer` in place, the rows can be read in index order, already sorted:

| detail                                      |
| ------------------------------------------- |
| SCAN orders USING INDEX idx_orders_customer |

### 15.3 Composite indexes and the leftmost prefix rule

A **composite index** covers several columns, sorted by the first, then by the second inside it. Think of a **phone book** sorted by surname, then first name:

- Find "Sharma" → easy (first column).
- Find "Sharma, Priya" → easy (first, then second).
- Find everyone called "Priya" → useless! The Priyas are scattered across every surname.

### 15.4 Things that stop an index being used

A query that **can** use an index is called **sargable** (from "Search ARGument ABLE"). These common habits make a query non-sargable:

**1. A function wrapped around the column.** The index is sorted by `hire_date`, not by `strftime('%Y', hire_date)`, so the database has to calculate the function for every row.

```sql
CREATE INDEX idx_hire ON employees(hire_date);

EXPLAIN QUERY PLAN
SELECT name FROM employees WHERE strftime('%Y', hire_date) = '2021';
```

| detail         |
| -------------- |
| SCAN employees |

Rewrite it as a **range on the bare column**:

```sql
EXPLAIN QUERY PLAN
SELECT name FROM employees WHERE hire_date >= '2021-01-01' AND hire_date < '2022-01-01';
```

| detail                                                              |
| ------------------------------------------------------------------- |
| SEARCH employees USING INDEX idx_hire (hire_date>? AND hire_date<?) |

Both versions return the same people:

| name        | hire_date  |
| ----------- | ---------- |
| Neha Gupta  | 2021-01-15 |
| Arjun Mehta | 2021-09-10 |

The same goes for `UPPER(name) = 'RAVI KUMAR'`, `salary * 12 > 1000000` (write `salary > 1000000 / 12` instead) and so on. If you really must search on a function, many databases let you index the expression itself:

```sql
CREATE INDEX idx_upper ON customers(UPPER(name));
EXPLAIN QUERY PLAN SELECT * FROM customers WHERE UPPER(name) = 'RAVI KUMAR';
```

| detail                                                  |
| ------------------------------------------------------- |
| SEARCH customers USING INDEX idx_upper (&lt;expr&gt;=?) |

**2. LIKE starting with a wildcard.** `LIKE '%Kumar'` could match anywhere, so the sorted order is no help. `LIKE 'Ravi%'` fixes the start, so it **can** use an index.

| Filter                | With an index on name                  |
| --------------------- | -------------------------------------- |
| `name = 'Ravi Kumar'` | `SEARCH ... USING INDEX`               |
| `name LIKE 'Ravi%'`   | can use the index (see the note below) |
| `name LIKE '%Kumar'`  | `SCAN customers`, always               |

SQLite note: SQLite's LIKE ignores upper and lower case, so a plain index on `name` gave `SCAN` even for `LIKE 'Ravi%'`. It switched to `SEARCH ... USING INDEX` once the index was made case-insensitive (`ON customers(name COLLATE NOCASE)`). PostgreSQL and MySQL have their own versions of this detail, so always check the plan.

For "contains this word" searches on big text, databases offer **full-text search** instead.

### 15.5 A simple checklist for a slow query

1. Run `EXPLAIN` (or `EXPLAIN QUERY PLAN`, or `EXPLAIN ANALYZE`). Look for `SCAN` on a big table.
2. Is the filter or join column indexed? If not, add an index.
3. Is the column wrapped in a function, or is there a leading `%`? Rewrite it to be sargable.
4. Are you selecting only the columns you need? That may allow a covering index.

**Real world:** a "My orders" page runs `WHERE customer_id = ? ORDER BY order_date DESC`. One composite index on `(customer_id, order_date)` handles the filter **and** the sort.

### Common mistakes

- Indexing every column "just in case". Writes get slower and space fills up.
- Indexing a column with very few different values (yes/no, gender, status with 3 values) and expecting a big speed-up.
- Creating `(status, customer_id)` when the queries filter on `customer_id` alone. Leftmost prefix rule.
- Wrapping an indexed column in a function: `WHERE YEAR(order_date) = 2024`, `WHERE LOWER(email) = ...`.
- `LIKE '%text%'` on a big table and wondering why it's slow.
- Forgetting to index foreign key columns used in JOINs.
- Adding the primary key to an index of its own. It's already indexed.
- Never checking the plan, and guessing instead.

---

## Lesson 16: Transactions, ACID, locks and MVCC

This lesson is one story. Each section ends with a problem, and the next section solves it.

```
 16.1 Transaction         group steps into one unit
   |                      "what exactly does the database promise?"
   v
 16.2 ACID                the four promises
   |                      "how does it keep all-or-nothing, even in a crash?"
   v
 16.3 COMMIT / ROLLBACK   logs: save the plan before doing the work
   |                      "what if two transactions run at the same time?"
   v
 16.4 Isolation           what goes wrong when transactions overlap
   |                      "how do we stop that?"
   v
 16.5 Locks               read lock, write lock, deadlock
   |                      "what if the data is in several databases?"
   v
 16.6 2PC  ->  16.7 3PC   make many databases commit together
   |                      "they hold locks and can fail badly. Is there another way?"
   v
 16.8 Saga                commit step by step, undo if a step fails
   |                      "back to one database: must readers wait for locks?"
   v
 16.9 MVCC                keep old versions, so readers never wait
```

Jump to: [Transaction](#161-what-is-a-transaction) · [ACID](#162-acid-the-four-promises) · [COMMIT and ROLLBACK](#163-what-actually-happens-on-commit-and-rollback) · [Isolation](#164-isolation-what-goes-wrong-when-transactions-overlap) · [Locks](#165-locks-read-lock-and-write-lock) · [2PC](#166-two-phase-commit-2pc) · [3PC](#167-three-phase-commit-3pc) · [Saga](#168-saga-commit-step-by-step-and-undo-if-needed) · [MVCC](#169-mvcc-readers-and-writers-dont-block-each-other) · [Interview answers](#1610-quick-interview-answers)

**One example is used all the way through.** Ravi sends ₹5,000 to Fatima:

| id  | name   | balance |
| --- | ------ | ------- |
| 1   | Ravi   | 10000   |
| 2   | Fatima | 2000    |

This is a small `accounts` table made up for this lesson. Every example starts again from these two balances.

### 16.1 What is a transaction?

A **transaction** is a group of steps treated as **one single action**. Either all the steps happen, or none of them do.

Sending money is really two steps:

```
 Step 1: take 5,000 out of Ravi's account
 Step 2: put 5,000 into Fatima's account
```

Now imagine the power goes out between them:

```
                     Ravi      Fatima     Total
 Before              10,000    2,000      12,000
 After step 1         5,000    2,000       7,000
 *** power cut ***
 Step 2 never runs                         5,000 has vanished!
```

A transaction prevents this:

```sql
BEGIN;                                                           -- start the unit
UPDATE accounts SET balance = balance - 5000 WHERE id = 1;       -- Ravi
UPDATE accounts SET balance = balance + 5000 WHERE id = 2;       -- Fatima
COMMIT;                                                          -- save both, for good
```

| id  | name   | balance |
| --- | ------ | ------- |
| 1   | Ravi   | 5000    |
| 2   | Fatima | 7000    |

The total is still 12,000. The money moved; none of it vanished.

| Command    | Meaning                               |
| ---------- | ------------------------------------- |
| `BEGIN`    | start the transaction                 |
| `COMMIT`   | save everything since BEGIN, for good |
| `ROLLBACK` | cancel everything since BEGIN         |

If you don't write `BEGIN`, most databases treat **each statement as its own transaction** and save it straight away. This is called **autocommit**. Example is below, internally both updates are separate transactions something like this:

```sql
BEGIN;  -- transaction 1, started
UPDATE ... Ravi;
COMMIT;    -- transaction 1, saved
BEGIN;  -- transaction 2, started
UPDATE ... Fatima;
COMMIT;    -- transaction 2, saved
```

**It's not only about SQL.** The same idea is everywhere:

- **Booking a flight:** reserve the seat **and** charge the card.
- **Ordering on Swiggy:** create the order **and** take the payment.
- **Withdrawing from an ATM:** give the cash **and** reduce the balance.

> **Next:** we want "all or nothing". But what exactly does the database promise us? Four things, called **ACID**.

### 16.2 ACID: the four promises

```
  A  Atomicity     all or nothing
  C  Consistency   the rules are never broken
  I  Isolation     transactions don't disturb each other
  D  Durability    once saved, it stays saved
```

#### A = Atomicity: all or nothing

A transaction never stops halfway. It finishes completely, or it leaves no trace.

**Example:** the ATM takes ₹5,000 from your account, but the cash gets stuck. The balance must go back, as if nothing happened.

```
 BEGIN
   step 1   done
   step 2   FAILED
      |
      v
 ROLLBACK  ->  step 1 is undone too
```

#### C = Consistency: the rules are never broken

The data is valid before the transaction, and still valid after it.

**Examples of rules:**

- A balance can't go below 0 (`CHECK`).
- Every order belongs to a real customer (`FOREIGN KEY`).
- No two users share an email (`UNIQUE`).
- A transfer never changes the total amount of money.

```
 Before:  10,000 + 2,000 = 12,000
 After:    5,000 + 7,000 = 12,000    still valid
```

**Who keeps this promise? Both of you.** The database checks the rules you declared (the first three). It doesn't know the last one, because that is a business rule. If your code adds money to Fatima and forgets to take it from Ravi, the database won't complain.

#### I = Isolation: transactions don't disturb each other

Thousands of people use the database at once, but each transaction should feel as if it is **running alone**.

**Example:** you and a stranger both tap "Book" on the **last seat** at the same moment. Only one of you should get it.

#### D = Durability: once saved, it stays saved

After the database says "COMMIT successful", the data survives a crash, a power cut or a restart.

**Example:** you see "Payment successful", and one second later the bank's server crashes. When it comes back, your payment must still be there.

#### How each promise is kept

| Promise         | Kept by                                       | Explained in                                                                                                |
| --------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Atomicity**   | keeping the old values, so work can be undone | [16.3](#163-what-actually-happens-on-commit-and-rollback)                                                   |
| **Consistency** | constraints + correct app code                | above                                                                                                       |
| **Isolation**   | locks and MVCC                                | [16.5](#165-locks-read-lock-and-write-lock) and [16.9](#169-mvcc-readers-and-writers-dont-block-each-other) |
| **Durability**  | a log saved to disk before COMMIT returns     | [16.3](#163-what-actually-happens-on-commit-and-rollback)                                                   |

> **Next:** atomicity and durability sound like magic. How can a database undo work, or remember it after a power cut? Let's look inside `COMMIT` and `ROLLBACK`.

### 16.3 What actually happens on COMMIT and ROLLBACK

The secret is a **log**: a file where the database writes down what it is doing.

**Think of a shopkeeper.** During the day, they quickly write every sale in a small notebook. At night, they copy it neatly into the big account book. If the big book is ruined, they rebuild it from the notebook. The notebook is the log; the big book is the real table.

While the transaction runs, the database keeps two things:

```
 Change: Ravi 10,000 -> 5,000

   OLD value (10,000)   kept, so the change can be UNDONE    -> atomicity
   NEW value (5,000)    written to the log, so it can be
                        REDONE after a crash                 -> durability
```

Then one of two things happens:

```
                          BEGIN
                            |
               the changes are only a "draft"
               (the changed rows are locked)
                            |
            +---------------+---------------+
            |                               |
         COMMIT                         ROLLBACK
            |                               |
   1. write "committed" in the log    1. go back to the old values
   2. force the log onto the disk     2. release the locks
   3. release the locks               3. it's as if nothing happened
   4. tell the user "OK"
            |
   the real table files are
   updated later, in the background
```

The log is always written **before** the real table files. That is why it's called the **write-ahead log (WAL)**.

**Why not write to the table files straight away?** They are big, and the changes are scattered all over the disk, which is slow. Adding a line to the end of a log is fast.

#### What if the database crashes?

When it restarts, it reads the log and asks one question about each transaction: **did it commit?**

```
 Crash BEFORE the commit was saved          Crash AFTER the commit was saved
 ---------------------------------          --------------------------------
 log: Ravi -5,000                           log: Ravi -5,000
      (no "committed")                           Fatima +5,000
                                                 "committed"
        |                                           |
        v                                           v
 throw the changes away                     apply the changes again (redo)
 Ravi 10,000, Fatima 2,000                  Ravi 5,000, Fatima 7,000
        = ATOMICITY                                 = DURABILITY
```

So one log helps to keep two promises.

**Trap: an error doesn't always cancel the whole transaction.** In MySQL and SQLite, if one statement breaks a constraint, usually only **that statement** is undone, and the next ones still run. Your app must notice the error and run `ROLLBACK`. (PostgreSQL is stricter: after an error it refuses everything until you roll back.)

> **Next:** so far, only one transaction was running. What happens when two run **at the same time** on the same data?

### 16.4 Isolation: what goes wrong when transactions overlap

In all four problems below, T1 and T2 are two transactions running at the same time. Read from top to bottom.

#### Problem 1: Dirty read (reading a draft)

T1 reads a value that was **never saved**.

```
 T1 (bank report)                  T2 (transfer)
 ----------------                  -------------
                                   Ravi = 5,000  (not committed)
 reads Ravi = 5,000
                                   ROLLBACK      (Ravi is 10,000 again)
 report says 5,000   <- WRONG, this was never true
```

**Like:** reading a message over someone's shoulder that they then delete without sending.

#### Problem 2: Non-repeatable read (same row, new value)

T1 reads the **same row** twice and gets two different answers.

```
 T1                                T2
 --                                --
 reads Ravi = 10,000
                                   Ravi = 5,000, COMMIT
 reads Ravi = 5,000   <- changed while T1 was still working
```

**Like:** checking a price, adding the item to your cart, and finding a different price at checkout.

#### Problem 3: Phantom read (new rows appear)

T1 runs the **same query** twice and gets **extra or missing rows**.

```
 T1                                T2
 --                                --
 COUNT(*) of accounts = 2
                                   INSERT a new account, COMMIT
 COUNT(*) of accounts = 3   <- a "phantom" row appeared
```

**Like:** counting the guests in a room, and someone walks in before you count again.

#### Problem 4: Lost update (one change disappears)

Both read the old value, and the second write **wipes out** the first.

```
 T1 (deposit 1,000)                T2 (deposit 500)
 ------------------                ----------------
 reads 10,000
                                   reads 10,000
 writes 11,000, COMMIT
                                   writes 10,500, COMMIT   <- T1's 1,000 is gone!

 Correct answer: 11,500
```

**Like:** two people editing their own copy of a file, and the last one to upload replaces the other's work.

#### Isolation levels: how much safety do you want?

You choose how many of these problems the database must stop:

| Level            | Dirty read | Non-repeatable read | Phantom read | Default in                     |
| ---------------- | ---------- | ------------------- | ------------ | ------------------------------ |
| READ UNCOMMITTED | possible   | possible            | possible     | (rarely used)                  |
| READ COMMITTED   | stopped    | possible            | possible     | PostgreSQL, Oracle, SQL Server |
| REPEATABLE READ  | stopped    | stopped             | possible\*   | MySQL (InnoDB)                 |
| SERIALIZABLE     | stopped    | stopped             | stopped      | SQLite works this way          |

\*PostgreSQL stops phantoms at this level too, and MySQL stops most of them.

```
 READ UNCOMMITTED ---> READ COMMITTED ---> REPEATABLE READ ---> SERIALIZABLE
 least safe                                                     safest
 fastest                                                        slowest
```

**SERIALIZABLE** means the result is the same as if the transactions had run **one after another**.

**Lost updates are not in the table on purpose.** At the default level, they can still happen when your app reads a value, calculates, and writes it back. You stop them yourself with a lock (next section) or a version check ([16.9](#169-mvcc-readers-and-writers-dont-block-each-other)).

> **Next:** we know what can go wrong. The oldest way to stop it is simple: make the other person **wait**. That is a lock.

### 16.5 Locks: read lock and write lock

A **lock** is a "do not disturb" sign that a transaction puts on a row (or a whole table) while using it. There are two kinds:

| Lock           | Also called        | Meaning                                                       |
| -------------- | ------------------ | ------------------------------------------------------------- |
| **Read lock**  | shared lock (S)    | "I'm reading this. You can read it too, but don't change it." |
| **Write lock** | exclusive lock (X) | "I'm changing this. Everyone else must wait."                 |

#### The notice board example

**Read lock:** many students can read a notice together. Nobody may change it while they read.

```
   Student A --+
   Student B --+-->  [ NOTICE: Exam on Monday ]     all read together: OK
   Student C --+
   Teacher  ------>  wants to change it             WAITS
```

**Write lock:** while the teacher is rewriting the notice, nobody else can use it.

```
   Teacher  ------>  [ NOTICE: Exam on Tue... ]     changing it
   Student A ----->                                 WAITS
   Teacher 2 ----->                                 WAITS
```

#### The one table to remember

| I want a...    | Someone has a READ lock | Someone has a WRITE lock |
| -------------- | ----------------------- | ------------------------ |
| **READ lock**  | go ahead                | wait                     |
| **WRITE lock** | wait                    | wait                     |

**Read + read is fine. Anything with a write must wait.**

#### How to take a lock in SQL

```sql
SELECT balance FROM accounts WHERE id = 1 FOR SHARE;     -- read lock
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;    -- write lock, taken while reading
UPDATE accounts SET balance = 5000 WHERE id = 1;         -- takes a write lock by itself
```

(`FOR SHARE` and `FOR UPDATE` work in PostgreSQL and MySQL 8. SQLite doesn't have them: it lets only one transaction write at a time.)

#### A write lock fixes the lost update

This is Problem 4 again, now with `FOR UPDATE`:

```
 T1 (deposit 1,000)                T2 (deposit 500)
 ------------------                ----------------
 SELECT ... FOR UPDATE
   gets the write lock
   reads 10,000
                                   SELECT ... FOR UPDATE
                                     WAITS
 writes 11,000                       ...
 COMMIT (lock released)              ...
                                     gets the write lock
                                     reads 11,000   <- the new value
                                   writes 11,500, COMMIT   CORRECT
```

#### When is a lock released?

A write lock is kept until **COMMIT or ROLLBACK**, not just until the UPDATE finishes. Otherwise, someone could build on a change that is later cancelled.

This is why the steps in [16.3](#163-what-actually-happens-on-commit-and-rollback) include "release the locks", and why transactions should be **short**: the longer yours runs, the longer others wait.

> **Next:** logs and locks work well inside **one** database. But what if Ravi's account is in one database and Fatima's is in another?

### 16.6 Two-phase commit (2PC)

#### The problem

Ravi uses Bank A and Fatima uses Bank B. These are two separate databases, each with its own `COMMIT`:

```
   Bank A database                  Bank B database
   Ravi -5,000                      Fatima +5,000
   COMMIT   done                    CRASH before COMMIT

   Ravi has paid, and Fatima got nothing. Atomicity is broken.
```

Microservices have the same problem: Orders, Payments and Inventory often have their own databases.

#### The idea: ask first, then decide

One program becomes the **coordinator**. The databases are the **participants**. It works like a wedding:

```
 Priest: "Do you?"        Bride: "I do"     Groom: "I do"       <- phase 1: ask
 Priest: "You are now married."                                 <- phase 2: decide

 If either one says no, there is no wedding.
```

#### The two phases

```
 Coordinator                     Bank A                  Bank B
      |                             |                       |
      |        PHASE 1: PREPARE ("can you commit?")         |
      |---------------------------->|                       |
      |---------------------------------------------------->|
      |                             |  do the work,         |
      |                             |  save it in the log,  |
      |                             |  KEEP the locks       |
      |<----------- YES ------------|                       |
      |<----------------------- YES ------------------------|
      |                             |                       |
  all said YES:                     |                       |
  write "COMMIT"                    |                       |
  in its own log                    |                       |
      |                             |                       |
      |        PHASE 2: COMMIT                              |
      |---------------------------->|  commit, unlock       |
      |---------------------------------------------------->|  commit, unlock
      |<----------- done -----------|                       |
      |<----------------------- done -----------------------|
```

If **anyone says NO** or doesn't answer, phase 2 becomes ABORT, and everyone rolls back.

**A YES is a promise.** After saying YES, a participant can't change its mind. It saved its work in the log (the same trick as [16.3](#163-what-actually-happens-on-commit-and-rollback)), so it can keep the promise even if it crashes and restarts.

#### What can go wrong?

| What happens                                         | Result                                                      |
| ---------------------------------------------------- | ----------------------------------------------------------- |
| A participant says NO, or crashes before voting      | Everyone aborts. Safe.                                      |
| A participant crashes **after** voting YES           | It restarts, reads its log and asks for the decision. Safe. |
| The **coordinator** crashes after everyone voted YES | **Everyone is stuck.** See below.                           |

```
 Coordinator:   CRASHED (nobody heard the decision)

 Bank A:  voted YES ... waiting ... locks still held
 Bank B:  voted YES ... waiting ... locks still held
```

- They can't commit: maybe someone else voted NO.
- They can't abort: maybe the decision was COMMIT, and another bank already did it.

So they wait, **holding their locks** ([16.5](#165-locks-read-lock-and-write-lock)), and everyone who needs those rows waits too. This is the famous weakness: **2PC can block**.

> **Next:** can we change 2PC so that nobody gets stuck when the coordinator dies? That is what 3PC tries to do.

### 16.7 Three-phase commit (3PC)

#### The idea: tell everyone the result of the vote first

In 2PC, a stuck bank doesn't know how the others voted. 3PC adds a step in the middle that tells them:

```
 PHASE 1: CAN COMMIT?    "Can you commit?"                        YES / NO
 PHASE 2: PRE-COMMIT     "Everyone said YES. Get ready."          OK        <- new
 PHASE 3: DO COMMIT      "Commit now."                            done
```

```
 Coordinator                     Bank A                  Bank B
      |------- can commit? -------->|                       |
      |------- can commit? -------------------------------->|
      |<----------- YES ------------|                       |
      |<----------------------- YES ------------------------|
      |------- pre-commit --------->|                       |
      |------- pre-commit --------------------------------->|
      |<----------- OK -------------|                       |
      |<----------------------- OK -------------------------|
      |------- do commit ---------->|                       |
      |------- do commit ---------------------------------->|
```

#### Why this helps

If the coordinator goes silent, each bank waits for a fixed time (a **timeout**) and then decides by itself:

```
 Did I receive PRE-COMMIT?

   NO   ->  maybe someone voted NO       ->  ABORT
   YES  ->  I know everyone voted YES    ->  COMMIT
```

Nobody waits forever.

**Like:** a group planning a trip. In 2PC, everyone tells the organiser "I'm in", then the organiser's phone dies and nobody knows whether the trip is on. In 3PC, the organiser first messages "everyone is in, get ready", so people can go even if the phone dies later.

#### Why almost nobody uses it

A computer can't tell "the coordinator is dead" from "the network is broken". If the network splits at the wrong moment:

```
   Bank A                    X  network cut  X                  Bank B
   got PRE-COMMIT                                      did not get PRE-COMMIT
   timeout -> COMMIT                                   timeout -> ABORT

   Ravi paid, Fatima got nothing. The data is WRONG.
```

2PC would have made them wait, which is annoying but correct. 3PC can give a wrong answer, and it needs an extra round of messages.

> **Next:** 2PC can get stuck, and 3PC can give a wrong answer. Both also hold locks while the databases talk to each other. Most microservices avoid all this with a different idea: the **Saga**.

### 16.8 Saga: commit step by step, and undo if needed

#### The idea

A **Saga** splits one big transaction into a chain of **small, normal transactions**, one per service. Each one commits **straight away**. If a later step fails, you run an **undo step** for each step that was already done.

**Like booking a trip.** You book the flight, then the hotel. If the hotel is full, you **cancel the flight** and get a refund. You don't ask the airline to hold everything while you search for a hotel.

The undo step is called a **compensating transaction**:

| Step                        | Undo step        |
| --------------------------- | ---------------- |
| Orders: create the order    | cancel the order |
| Payments: charge ₹5,000     | refund ₹5,000    |
| Inventory: reserve the item | release the item |

#### When everything works

```
 Orders                  Payments               Inventory
 create order (PENDING)
 COMMIT  --------------> charge 5,000
                         COMMIT  -------------> reserve the item
                                                COMMIT
 order = CONFIRMED <----------------------------+
```

#### When a step fails

```
 1. Orders:     create the order     COMMIT
 2. Payments:   charge 5,000         COMMIT
 3. Inventory:  reserve the item     FAILED (out of stock)
        |
        v   undo the finished steps, last one first
 2. Payments:   refund 5,000         COMMIT
 1. Orders:     order = CANCELLED    COMMIT
```

**An undo step is not a `ROLLBACK`.** The payment was already committed, so it can't be rolled back ([16.3](#163-what-actually-happens-on-commit-and-rollback)). The refund is a **new** transaction. Ravi's bank statement shows both the charge and the refund.

#### Who tells each service what to do?

| Way               | How it works                                                            | Good for                 |
| ----------------- | ----------------------------------------------------------------------- | ------------------------ |
| **Choreography**  | No boss. Each service sends an event, and the next one reacts to it     | short chains (2-3 steps) |
| **Orchestration** | One **orchestrator** tells each service what to do, and starts the undo | longer chains            |

```
 Choreography (like dancers who know their steps):

   Orders --"order created"--> Payments --"payment done"--> Inventory


 Orchestration (like an orchestra with a conductor):

                 Orchestrator
                /     |      \
          Orders  Payments  Inventory
```

#### What you must be careful about

1. **Others can see the half-finished state.** Each step commits at once, so there is no isolation between the steps. Use a status such as `PENDING`, so everyone knows the order isn't final yet.
2. **The same message can arrive twice.** Each step must be safe to repeat, which is called **idempotent**. For example, give every payment a unique id, and ignore an id you have already charged.
3. **An undo step can fail too.** Keep retrying it until it works.
4. **Some things can't be undone**, like an email or a delivered parcel. Do those steps **last**.

#### 2PC vs Saga

|                      | 2PC                                    | Saga                                             |
| -------------------- | -------------------------------------- | ------------------------------------------------ |
| When does it commit? | all together, at the end               | each step by itself, straight away               |
| Locks                | held until everyone has decided        | held only during each small step                 |
| If something fails   | everyone rolls back                    | undo steps run                                   |
| Is the data correct? | always                                 | after a short while (**eventual consistency**)   |
| Can it get stuck?    | yes, if the coordinator crashes        | no locks are stuck, but the Saga must be resumed |
| Extra work for you   | little                                 | you write an undo for every step                 |
| Use it for           | a few databases that must always agree | microservices, long processes                    |

> **Next:** let's go back to a single database. Locks ([16.5](#165-locks-read-lock-and-write-lock)) keep data safe, but they make people **wait**. Most transactions only want to **read**. Must they wait too?

### 16.9 MVCC: readers and writers don't block each other

#### The problem with locks

Suppose a bank report reads every account, and takes 10 minutes:

```
 With only read and write locks:

   Report reads all accounts (read locks)   ->  every transfer WAITS 10 minutes
   A transfer changes Ravi (write lock)     ->  the report WAITS for it
```

#### The idea: keep the old version

**MVCC** means **Multi-Version Concurrency Control**. When a row changes, the database **keeps the old version** for a while. Readers use the old version while the writer makes the new one.

**Think of a newspaper.** You are reading today's edition while the editors write tomorrow's. You don't wait for them, they don't wait for you, and you never see a half-written page.

```
 UPDATE Ravi from 10,000 to 5,000:

   version 1:  Ravi 10,000   committed        <- readers use this one
   version 2:  Ravi  5,000   not committed    <- only the writer sees this one
```

#### Snapshots: which version do I see?

Each reader gets a **snapshot**, like a photo of the data. The rule is:

> You see the newest version that was **already committed when your photo was taken** (plus your own changes).

```
 T1 (bank report)                  T2 (transfer)
 ----------------                  -------------
 BEGIN
 reads Ravi = 10,000
                                   BEGIN
                                   UPDATE Ravi to 5,000
 reads Ravi = 10,000
   no waiting
   no dirty read
                                   COMMIT
 reads Ravi = ???
```

The last answer depends on the isolation level from [16.4](#164-isolation-what-goes-wrong-when-transactions-overlap):

| Level           | When is the photo taken?      | T1's last read                      |
| --------------- | ----------------------------- | ----------------------------------- |
| READ COMMITTED  | again for **every statement** | **5,000** (a non-repeatable read)   |
| REPEATABLE READ | **once** for the transaction  | **10,000** (same photo all the way) |

This is how PostgreSQL, Oracle and MySQL (InnoDB) work by default. So in these databases, a **plain `SELECT` doesn't wait** for a write lock. Read locks are only used when you ask for them, with `FOR SHARE`.

#### Writers still lock

MVCC helps **readers**. Two people **changing the same row** still need a write lock:

|            | Another reader | Another writer (same row) |
| ---------- | -------------- | ------------------------- |
| **Reader** | no waiting     | no waiting                |
| **Writer** | no waiting     | **waits**                 |

#### What does it cost?

- Old versions take up space, so a cleaner removes them later (**VACUUM** in PostgreSQL, **purge** in MySQL).
- A transaction left open for hours stops the cleaning, because it may still need those old versions.

#### Is MVCC the same as optimistic locking?

**No.** This is a favourite interview question.

**Optimistic locking** is something **you** write in your app. You don't lock the row; you check that nobody changed it before you save. It needs a `version` column:

```sql
-- you read the product earlier, when its version was 7
UPDATE products SET price = 950, version = version + 1
WHERE product_id = 1 AND version = 7;

-- 1 row changed  -> saved
-- 0 rows changed -> someone else saved first: reload and try again
```

(The opposite, locking first with `FOR UPDATE` as in [16.5](#165-locks-read-lock-and-write-lock), is called **pessimistic locking**.)

|                        | MVCC                                    | Optimistic locking                        |
| ---------------------- | --------------------------------------- | ----------------------------------------- |
| Where is it?           | inside the database                     | in your app                               |
| Who does it?           | the database, automatically             | you, with a `version` column              |
| What does it solve?    | readers and writers blocking each other | lost updates                              |
| What is a "version"?   | a full old **copy** of the row          | just a **number** in the row              |
| Two writers, same row? | the second one waits                    | the second one changes 0 rows and retries |

**Why do you need both?** On a website, opening a page and saving it are **two separate transactions**:

```
 Ravi opens the edit page        version 7     (transaction 1 ends)
 Fatima opens the edit page      version 7
 Fatima saves price 900          version is now 8
 Ravi saves price 950            WHERE version = 7  ->  0 rows
                                 "Someone changed this. Please reload."
```

A snapshot only lasts for one transaction, so MVCC can't notice this. The version check does.

### Common mistakes

- Running related steps (take money, give money) without a transaction.
- Thinking any error cancels the whole transaction. In MySQL and SQLite, your app must run `ROLLBACK`.
- Keeping a transaction open while waiting for a user or a slow API. Locks are held the whole time.
- Reading a value, calculating in the app and writing it back with no lock or version check. That is the lost update.
- Mixing up the read problems: dirty = not committed, non-repeatable = same row changed, phantom = rows appeared or disappeared.
- Mixing up **2PL** (locks) and **2PC** (many databases).
- Saying "MVCC has no locks". Two writers on the same row still wait.
- Thinking 3PC is simply better than 2PC. It doesn't get stuck, but it can give a wrong result.
- Calling a Saga's undo step a `ROLLBACK`. The earlier step was already committed, so the undo is a new transaction.
