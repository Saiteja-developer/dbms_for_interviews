# 03 — Aggregate Functions

> DB used: `college_db` (`departments`, `students`), continuing from Files 01-02.
> Aggregate functions collapse many rows into a single summary value (or one value per group, when combined with GROUP BY).
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Working data (same as File 02)

| student_id | name | age | department_id | marks | city | email | admission_date |
|-----------:|------|----|----------------|-------|------|-------|-----------------|
| 1 | Aditi | 17 | 1 | 91.50 | Hyderabad | aditi@college.edu | 2023-06-01 |
| 2 | Rahul | 16 | 2 | 78.20 | Chennai | rahul@college.edu | 2023-06-03 |
| 3 | Veeraj | 18 | 1 | 88.00 | Hyderabad | veeraj@college.edu | 2022-06-05 |
| 4 | Sneha | 17 | 1 | 95.75 | Mumbai | sneha@college.edu | 2023-06-01 |
| 5 | Kiran | 16 | 2 | 60.00 | Delhi | kiran@gmail.com | 2023-07-10 |
| 6 | Meera | NULL | 1 | NULL | Hyderabad | NULL | 2023-06-01 |

- `departments`: (1, CSE), (2, ECE)

---

## 1. COUNT — counting rows

### 1.1 Syntax
```sql
SELECT COUNT(*) FROM table_name;
SELECT COUNT(column_name) FROM table_name;
SELECT COUNT(DISTINCT column_name) FROM table_name;
```

### 1.2 Examples
```sql
-- Total number of rows, including NULLs
SELECT COUNT(*) AS total_students FROM students;         -- 6

-- Counts only non-NULL values in that column
SELECT COUNT(marks) AS students_with_marks FROM students; -- 5 (Meera's NULL is skipped)

-- Counts unique non-NULL values
SELECT COUNT(DISTINCT city) AS unique_cities FROM students; -- 4

-- COUNT with a WHERE filter first
SELECT COUNT(*) AS cse_students FROM students WHERE department_id = 1;

-- COUNT combined with a condition using CASE (conditional counting — reused constantly)
SELECT
    COUNT(*) AS total,
    SUM(CASE WHEN marks >= 90 THEN 1 ELSE 0 END) AS above_90,
    SUM(CASE WHEN marks < 90 THEN 1 ELSE 0 END) AS below_90
FROM students;

-- Counting how many students have an email on file
SELECT COUNT(email) AS students_with_email FROM students;  -- 5
```

### 1.3 Points to remember
- `COUNT(*)` counts every row, NULLs included.
- `COUNT(column)` skips rows where that column is NULL.
- `COUNT(DISTINCT column)` counts unique non-NULL values only.
- `COUNT(*)` is generally the fastest form in InnoDB for a full table count (no column NULL-checking needed).

### 1.4 Interview questions
- Difference between `COUNT(*)` and `COUNT(column_name)`?
- Does `COUNT(DISTINCT column)` count NULL as a distinct value? *(No — NULLs are excluded entirely.)*

---

## 2. SUM — adding values up

### 2.1 Syntax
```sql
SELECT SUM(column_name) FROM table_name;
```

### 2.2 Examples
```sql
-- Total of all marks (NULLs ignored automatically)
SELECT SUM(marks) AS total_marks FROM students;   -- 413.45

-- SUM after filtering
SELECT SUM(marks) AS cse_total_marks FROM students WHERE department_id = 1;

-- SUM with CASE — total marks scored only by students above 16 years old
SELECT SUM(CASE WHEN age > 16 THEN marks ELSE 0 END) AS marks_of_older_students
FROM students;

-- SUM on an empty result set
SELECT SUM(marks) FROM students WHERE department_id = 99;   -- returns NULL, not 0
```

### 2.3 Points to remember
- `SUM()` automatically ignores NULL values (treats them as if they weren't there, not as 0).
- If **every** row going into SUM is NULL, or there are no rows at all, `SUM()` returns `NULL`, not `0` — a common gotcha worth wrapping with `COALESCE(SUM(marks), 0)` if you need a guaranteed number.

### 2.4 Interview questions
- What does `SUM()` return when there are no matching rows?
- How would you make SUM return 0 instead of NULL when there's no data? *(`COALESCE(SUM(col), 0)`)*

---

## 3. AVG — average value

### 3.1 Syntax
```sql
SELECT AVG(column_name) FROM table_name;
```

### 3.2 Examples
```sql
-- Average marks across all students with marks recorded
SELECT AVG(marks) AS average_marks FROM students;   -- 82.69 (NULL row excluded)

-- Average marks per department (paired with GROUP BY — see Section 6)
SELECT department_id, AVG(marks) AS dept_avg FROM students GROUP BY department_id;

-- Rounding an average to 2 decimal places
SELECT ROUND(AVG(marks), 2) AS average_marks FROM students;

-- Finding students scoring above the overall average (AVG used inside WHERE via subquery)
SELECT name, marks FROM students
WHERE marks > (SELECT AVG(marks) FROM students);
```

### 3.3 Points to remember
- `AVG()` ignores NULL rows both in the sum **and** in the row count used for dividing — it's `SUM(non-null values) / COUNT(non-null values)`, not divided by total row count.
- Because of this, `AVG(marks)` here is `413.45 / 5`, not `413.45 / 6`.

### 3.4 Interview questions
- Does AVG divide by the total row count or only the non-NULL row count?
- How would you compute an average that treats NULL as 0 instead of ignoring it? *(`AVG(COALESCE(marks, 0))`)*

---

## 4. MIN and MAX

### 4.1 Syntax
```sql
SELECT MIN(column_name) FROM table_name;
SELECT MAX(column_name) FROM table_name;
```

### 4.2 Examples
```sql
-- Lowest and highest marks
SELECT MIN(marks) AS lowest, MAX(marks) AS highest FROM students;

-- MIN/MAX work on dates too — earliest and latest admission
SELECT MIN(admission_date) AS first_admitted, MAX(admission_date) AS last_admitted FROM students;

-- MIN/MAX work on strings too — alphabetically first/last name
SELECT MIN(name) AS alphabetically_first, MAX(name) AS alphabetically_last FROM students;

-- Per department, using GROUP BY
SELECT department_id, MIN(marks) AS dept_min, MAX(marks) AS dept_max
FROM students GROUP BY department_id;

-- Finding the actual row with the max value (MIN/MAX alone only gives the value, not the whole row)
SELECT name, marks FROM students ORDER BY marks DESC LIMIT 1;
```

### 4.3 Points to remember
- MIN/MAX also ignore NULLs automatically.
- MIN/MAX work on numbers, dates, and strings (alphabetical comparison) — not just numeric columns.
- To get the **row** with the max value (not just the value itself), MIN/MAX alone isn't enough — use `ORDER BY ... LIMIT 1`, or a subquery/window function for more complex "top-per-group" needs (covered in the Window Functions file).

### 4.4 Interview questions
- Can MIN/MAX be used on VARCHAR or DATE columns?
- How would you get the full row containing the maximum value, not just the value?

---

## 5. Combining multiple aggregates in one query

```sql
SELECT
    COUNT(*)               AS total_students,
    COUNT(marks)            AS students_graded,
    SUM(marks)               AS total_marks,
    AVG(marks)                AS average_marks,
    MIN(marks)                 AS lowest_marks,
    MAX(marks)                  AS highest_marks
FROM students;
```
- All aggregate functions can run together in a single SELECT — MySQL computes them all in one pass over the table.

---

## 6. GROUP BY — aggregating per category

### 6.1 Syntax
```sql
SELECT column1, AGG_FUNC(column2)
FROM table_name
[WHERE condition]
GROUP BY column1 [, column2, ...];
```

### 6.2 Examples
```sql
-- Number of students per department
SELECT department_id, COUNT(*) AS student_count
FROM students
GROUP BY department_id;

-- Average marks per department
SELECT department_id, AVG(marks) AS avg_marks
FROM students
GROUP BY department_id;

-- Multiple aggregates per group, in one query
SELECT department_id,
       COUNT(*) AS total,
       AVG(marks) AS avg_marks,
       MAX(marks) AS top_score
FROM students
GROUP BY department_id;

-- GROUP BY multiple columns — students per (department, city) combination
SELECT department_id, city, COUNT(*) AS count_in_city
FROM students
GROUP BY department_id, city;

-- WHERE applied BEFORE grouping — only count students with marks recorded, per department
SELECT department_id, COUNT(*) AS graded_count
FROM students
WHERE marks IS NOT NULL
GROUP BY department_id;

-- GROUP BY combined with JOIN-free lookups — department name instead of raw ID (subquery preview)
SELECT
    (SELECT department_name FROM departments d WHERE d.department_id = s.department_id) AS dept_name,
    COUNT(*) AS student_count
FROM students s
GROUP BY s.department_id;
```

### 6.3 Points to remember
- Every column in the SELECT list that is **not** wrapped in an aggregate function must appear in `GROUP BY` (MySQL is lenient about this by default, but relying on that is bad practice and breaks under `ONLY_FULL_GROUP_BY` sql_mode, which is MySQL's default since 5.7).
- `NULL` is treated as its own group in `GROUP BY` — rows with `NULL` in the grouped column form a separate "NULL" group rather than being dropped.
- `GROUP BY` runs **after** `WHERE` and **before** `HAVING`/`SELECT` in logical execution order.

### 6.4 Interview questions
- What is `ONLY_FULL_GROUP_BY` and why does it matter?
- Does GROUP BY drop rows with NULL in the grouping column, or group them together?

---

## 7. HAVING — filtering groups (not rows)

### 7.1 Syntax
```sql
SELECT column1, AGG_FUNC(column2)
FROM table_name
[WHERE condition]
GROUP BY column1
HAVING aggregate_condition;
```

### 7.2 Examples
```sql
-- Departments with more than 2 students
SELECT department_id, COUNT(*) AS student_count
FROM students
GROUP BY department_id
HAVING COUNT(*) > 2;

-- Departments where average marks exceed 80
SELECT department_id, AVG(marks) AS avg_marks
FROM students
GROUP BY department_id
HAVING AVG(marks) > 80;

-- WHERE and HAVING together — filter rows first, then filter the resulting groups
SELECT department_id, COUNT(*) AS graded_count
FROM students
WHERE marks IS NOT NULL
GROUP BY department_id
HAVING COUNT(*) >= 2;

-- HAVING with multiple aggregate conditions
SELECT department_id, COUNT(*) AS total, AVG(marks) AS avg_marks
FROM students
GROUP BY department_id
HAVING COUNT(*) > 1 AND AVG(marks) > 75;

-- HAVING referencing a SELECT alias (allowed here, unlike in WHERE)
SELECT department_id, AVG(marks) AS avg_marks
FROM students
GROUP BY department_id
HAVING avg_marks > 80;
```

### 7.3 WHERE vs HAVING — the core distinction
| | WHERE | HAVING |
|---|-------|--------|
| Filters | Individual rows | Groups (after aggregation) |
| Runs | Before GROUP BY | After GROUP BY |
| Can use aggregate functions? | No | Yes |
| Can use a SELECT alias? | No | Yes (since it runs after SELECT in most practical MySQL usage, though technically HAVING can reference the aggregate expression directly too) |

### 7.4 Interview questions
- Why can't WHERE use `COUNT(*) > 5` but HAVING can?
- Write a query: departments with more than 2 students AND average marks above 80. *(Combine WHERE for row-level filters if any, GROUP BY, then HAVING for the two aggregate conditions.)*

---

## 8. Full combined example — realistic interview-style query

```sql
SELECT department_id,
       COUNT(*) AS total_students,
       ROUND(AVG(marks), 2) AS avg_marks,
       MAX(marks) AS top_score,
       MIN(marks) AS lowest_score
FROM students
WHERE admission_date >= '2022-01-01'
GROUP BY department_id
HAVING COUNT(*) >= 2 AND AVG(marks) > 70
ORDER BY avg_marks DESC;
```
- Reads as: among students admitted since 2022, group by department, keep only departments with at least 2 such students averaging above 70, sorted best-performing department first.
- This shape — WHERE + GROUP BY + HAVING + ORDER BY all together — is one of the most frequently asked "write this query" interview prompts.

---

## 🧠 Quick Revision

- **COUNT(\*)** counts all rows; **COUNT(column)** skips NULLs; **COUNT(DISTINCT column)** counts unique non-NULLs.
- **SUM/AVG/MIN/MAX** all ignore NULLs automatically; **SUM/AVG return NULL (not 0)** when there's no data to aggregate — use `COALESCE` if you need a guaranteed number.
- **AVG** divides by the count of non-NULL values, not total rows.
- **MIN/MAX** work on numbers, dates, and strings.
- **GROUP BY** groups rows into buckets before aggregating; NULL forms its own group.
- **HAVING** filters groups (post-aggregation); **WHERE** filters rows (pre-aggregation) and cannot use aggregate functions.
- Typical query shape: `WHERE → GROUP BY → HAVING → ORDER BY`.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Aggregate Functions — https://dev.mysql.com/doc/refman/8.0/en/aggregate-functions.html
- GeeksforGeeks SQL Aggregate Functions — https://www.geeksforgeeks.org/sql-aggregate-functions/

---

## 📝 Interview Q&A — Answered

**Q: Difference between `COUNT(*)` and `COUNT(column_name)`?**
A: `COUNT(*)` counts every row, NULLs included. `COUNT(column_name)` only counts rows where that column is non-NULL.

**Q: Does `COUNT(DISTINCT column)` count NULL as a distinct value?**
A: No — NULLs are excluded entirely from a `COUNT(DISTINCT ...)`.

**Q: What does `SUM()` return when there are no matching rows?**
A: `NULL`, not `0`.

**Q: How would you make SUM return 0 instead of NULL when there's no data?**
A: Wrap it: `COALESCE(SUM(col), 0)`.

**Q: Does AVG divide by the total row count or only the non-NULL row count?**
A: Only the non-NULL row count — both the sum and the divisor exclude NULLs.

**Q: How would you compute an average that treats NULL as 0 instead of ignoring it?**
A: `AVG(COALESCE(marks, 0))` — converts NULLs to 0 before averaging, changing both the sum and the effective divisor.

**Q: Can MIN/MAX be used on VARCHAR or DATE columns?**
A: Yes — MIN/MAX work on any comparable type: alphabetical order for strings, chronological order for dates, not just numeric columns.

**Q: How would you get the full row containing the maximum value, not just the value?**
A: `ORDER BY column DESC LIMIT 1` for a single overall max, or a window function (`RANK()`/`ROW_NUMBER()` partitioned by group) for a "max per group" case.

**Q: What is `ONLY_FULL_GROUP_BY` and why does it matter?**
A: A MySQL `sql_mode` (the default since 5.7) that requires every non-aggregated column in the SELECT list to also appear in GROUP BY — it prevents ambiguous results where MySQL would otherwise have to arbitrarily pick a value for an ungrouped column.

**Q: Does GROUP BY drop rows with NULL in the grouping column, or group them together?**
A: It groups them together — NULL forms its own distinct group rather than being dropped.

**Q: Why can't WHERE use `COUNT(*) > 5` but HAVING can?**
A: WHERE runs before GROUP BY/aggregation in logical execution order, so aggregate results don't exist yet at that stage. HAVING runs after GROUP BY, once aggregates have been computed.

**Q: Write a query: departments with more than 2 students AND average marks above 80.**
A: `SELECT department_id, COUNT(*), AVG(marks) FROM students GROUP BY department_id HAVING COUNT(*) > 2 AND AVG(marks) > 80;`
