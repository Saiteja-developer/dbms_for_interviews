# 03 — Aggregate Functions

> DB used: `college_db` (`departments`, `students`), continuing from Files 01-02.
> Aggregate functions collapse many rows into a single summary value (or one value per group, when combined with GROUP BY).
> Every example is numbered, with its exact computed output shown right after — check your own mental math against these.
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

**Example 1 — total number of rows, including NULLs:**
```sql
SELECT COUNT(*) AS total_students FROM students;
```
**Output:** `total_students = 6`

**Example 2 — counts only non-NULL values in that column:**
```sql
SELECT COUNT(marks) AS students_with_marks FROM students;
```
**Output:** `students_with_marks = 5` *(Meera's NULL marks is skipped, so only 5 of the 6 rows count)*

**Example 3 — counts unique non-NULL values:**
```sql
SELECT COUNT(DISTINCT city) AS unique_cities FROM students;
```
**Output:** `unique_cities = 4` *(Hyderabad, Chennai, Mumbai, Delhi — Hyderabad appears 3 times but counts once)*

**Example 4 — COUNT with a WHERE filter first:**
```sql
SELECT COUNT(*) AS cse_students FROM students WHERE department_id = 1;
```
**Output:** `cse_students = 4` *(Aditi, Veeraj, Sneha, Meera)*

**Example 5 — COUNT combined with a condition using CASE (conditional counting — reused constantly):**
```sql
SELECT
    COUNT(*) AS total,
    SUM(CASE WHEN marks >= 90 THEN 1 ELSE 0 END) AS above_90,
    SUM(CASE WHEN marks < 90 THEN 1 ELSE 0 END) AS below_90
FROM students;
```
**Output:**
| total | above_90 | below_90 |
|-------|----------|----------|
| 6 | 2 | 3 |
*(above_90 = Aditi + Sneha. below_90 = Rahul + Veeraj + Kiran. Meera contributes to neither, since `NULL >= 90` and `NULL < 90` are both unknown — that's why `above_90 + below_90 = 5`, not 6.)*

**Example 6 — counting how many students have an email on file:**
```sql
SELECT COUNT(email) AS students_with_email FROM students;
```
**Output:** `students_with_email = 5` *(Meera's NULL email is skipped)*

### 1.3 Points to remember
- `COUNT(*)` counts every row, NULLs included (Example 1).
- `COUNT(column)` skips rows where that column is NULL (Examples 2 and 6).
- `COUNT(DISTINCT column)` counts unique non-NULL values only (Example 3).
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

**Example 1 — total of all marks (NULLs ignored automatically):**
```sql
SELECT SUM(marks) AS total_marks FROM students;
```
**Output:** `total_marks = 413.45` *(91.50 + 78.20 + 88.00 + 95.75 + 60.00 — Meera's NULL simply isn't added)*

**Example 2 — SUM after filtering:**
```sql
SELECT SUM(marks) AS cse_total_marks FROM students WHERE department_id = 1;
```
**Output:** `cse_total_marks = 275.25` *(91.50 + 88.00 + 95.75; Meera's row is dept 1 too, but her NULL marks contributes nothing)*

**Example 3 — SUM with CASE, total marks scored only by students above 16 years old:**
```sql
SELECT SUM(CASE WHEN age > 16 THEN marks ELSE 0 END) AS marks_of_older_students
FROM students;
```
**Output:** `marks_of_older_students = 275.25` *(Aditi(17)+Veeraj(18)+Sneha(17) qualify → 91.50+88.00+95.75. Rahul and Kiran are 16, so they contribute 0. Meera's age is NULL, so `age > 16` is unknown, falling to `ELSE 0` too.)*

**Example 4 — SUM on an empty result set:**
```sql
SELECT SUM(marks) FROM students WHERE department_id = 99;
```
**Output:** `NULL` *(no department 99 exists, so zero rows match — SUM of nothing is NULL, not 0)*

### 2.3 Points to remember
- `SUM()` automatically ignores NULL values (treats them as if they weren't there, not as 0) — see Examples 1-3.
- If **every** row going into SUM is NULL, or there are no rows at all (Example 4), `SUM()` returns `NULL`, not `0` — a common gotcha worth wrapping with `COALESCE(SUM(marks), 0)` if you need a guaranteed number.

### 2.4 Interview questions
- What does `SUM()` return when there are no matching rows? *(See Example 4.)*
- How would you make SUM return 0 instead of NULL when there's no data? *(`COALESCE(SUM(col), 0)`)*

---

## 3. AVG — average value

### 3.1 Syntax
```sql
SELECT AVG(column_name) FROM table_name;
```

### 3.2 Examples

**Example 1 — average marks across all students with marks recorded:**
```sql
SELECT AVG(marks) AS average_marks FROM students;
```
**Output:** `average_marks = 82.69` *(413.45 ÷ 5 — divided by 5 non-NULL rows, NOT by 6 total rows)*

**Example 2 — average marks per department (paired with GROUP BY — see Section 6):**
```sql
SELECT department_id, AVG(marks) AS dept_avg FROM students GROUP BY department_id;
```
**Output:**
| department_id | dept_avg |
|----------------|-----------|
| 1 | 91.75 |
| 2 | 69.10 |
*(dept 1: (91.50+88.00+95.75)/3 = 91.75, Meera excluded from both sum and count. dept 2: (78.20+60.00)/2 = 69.10.)*

**Example 3 — rounding an average to 2 decimal places:**
```sql
SELECT ROUND(AVG(marks), 2) AS average_marks FROM students;
```
**Output:** `average_marks = 82.69` *(same value as Example 1 — already 2 decimal places here, but ROUND guarantees it regardless of the underlying precision)*

**Example 4 — finding students scoring above the overall average (AVG used inside WHERE via subquery):**
```sql
SELECT name, marks FROM students
WHERE marks > (SELECT AVG(marks) FROM students);
```
**Output:**
| name | marks |
|------|-------|
| Aditi | 91.50 |
| Veeraj | 88.00 |
| Sneha | 95.75 |
*(All three beat the 82.69 average. Rahul's 78.20 and Kiran's 60.00 don't; Meera has no marks to compare.)*

### 3.3 Points to remember
- `AVG()` ignores NULL rows both in the sum **and** in the row count used for dividing — it's `SUM(non-null values) / COUNT(non-null values)`, not divided by total row count.
- Because of this, `AVG(marks)` in Example 1 is `413.45 / 5`, not `413.45 / 6`.

### 3.4 Interview questions
- Does AVG divide by the total row count or only the non-NULL row count? *(See Example 1's note.)*
- How would you compute an average that treats NULL as 0 instead of ignoring it? *(`AVG(COALESCE(marks, 0))`)*

---

## 4. MIN and MAX

### 4.1 Syntax
```sql
SELECT MIN(column_name) FROM table_name;
SELECT MAX(column_name) FROM table_name;
```

### 4.2 Examples

**Example 1 — lowest and highest marks:**
```sql
SELECT MIN(marks) AS lowest, MAX(marks) AS highest FROM students;
```
**Output:** `lowest = 60.00`, `highest = 95.75`

**Example 2 — MIN/MAX work on dates too, earliest and latest admission:**
```sql
SELECT MIN(admission_date) AS first_admitted, MAX(admission_date) AS last_admitted FROM students;
```
**Output:** `first_admitted = 2022-06-05` (Veeraj), `last_admitted = 2023-07-10` (Kiran)

**Example 3 — MIN/MAX work on strings too, alphabetically first/last name:**
```sql
SELECT MIN(name) AS alphabetically_first, MAX(name) AS alphabetically_last FROM students;
```
**Output:** `alphabetically_first = Aditi`, `alphabetically_last = Veeraj`
*(Alphabetical order of all 6 names: Aditi, Kiran, Meera, Rahul, Sneha, Veeraj.)*

**Example 4 — per department, using GROUP BY:**
```sql
SELECT department_id, MIN(marks) AS dept_min, MAX(marks) AS dept_max
FROM students GROUP BY department_id;
```
**Output:**
| department_id | dept_min | dept_max |
|----------------|-----------|-----------|
| 1 | 88.00 | 95.75 |
| 2 | 60.00 | 78.20 |
*(dept 1's Meera is excluded from both, since her marks is NULL — MIN/MAX ignore NULLs just like SUM/AVG.)*

**Example 5 — finding the actual row with the max value (MIN/MAX alone only gives the value, not the whole row):**
```sql
SELECT name, marks FROM students ORDER BY marks DESC LIMIT 1;
```
**Output:** `name = Sneha`, `marks = 95.75`

### 4.3 Points to remember
- MIN/MAX also ignore NULLs automatically (Example 4, Meera excluded).
- MIN/MAX work on numbers (Example 1), dates (Example 2), and strings — alphabetical comparison (Example 3) — not just numeric columns.
- To get the **row** with the max value (not just the value itself, Example 5), MIN/MAX alone isn't enough — use `ORDER BY ... LIMIT 1`, or a subquery/window function for more complex "top-per-group" needs (covered in the Window Functions file).

### 4.4 Interview questions
- Can MIN/MAX be used on VARCHAR or DATE columns? *(See Examples 2 and 3.)*
- How would you get the full row containing the maximum value, not just the value? *(See Example 5.)*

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
**Output:**
| total_students | students_graded | total_marks | average_marks | lowest_marks | highest_marks |
|------------------|--------------------|---------------|------------------|-----------------|------------------|
| 6 | 5 | 413.45 | 82.69 | 60.00 | 95.75 |

- All aggregate functions can run together in a single SELECT — MySQL computes them all in one pass over the table. Every value above matches its respective single-function example from Sections 1-4.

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

**Example 1 — number of students per department:**
```sql
SELECT department_id, COUNT(*) AS student_count
FROM students
GROUP BY department_id;
```
**Output:**
| department_id | student_count |
|----------------|-----------------|
| 1 | 4 |
| 2 | 2 |

**Example 2 — average marks per department:**
```sql
SELECT department_id, AVG(marks) AS avg_marks
FROM students
GROUP BY department_id;
```
**Output:** same as Section 3, Example 2 — dept 1: 91.75, dept 2: 69.10.

**Example 3 — multiple aggregates per group, in one query:**
```sql
SELECT department_id,
       COUNT(*) AS total,
       AVG(marks) AS avg_marks,
       MAX(marks) AS top_score
FROM students
GROUP BY department_id;
```
**Output:**
| department_id | total | avg_marks | top_score |
|----------------|-------|-----------|------------|
| 1 | 4 | 91.75 | 95.75 |
| 2 | 2 | 69.10 | 78.20 |

**Example 4 — GROUP BY multiple columns, students per (department, city) combination:**
```sql
SELECT department_id, city, COUNT(*) AS count_in_city
FROM students
GROUP BY department_id, city;
```
**Output:**
| department_id | city | count_in_city |
|----------------|------|-----------------|
| 1 | Hyderabad | 3 |
| 1 | Mumbai | 1 |
| 2 | Chennai | 1 |
| 2 | Delhi | 1 |
*(dept 1 + Hyderabad covers Aditi, Veeraj, and Meera together.)*

**Example 5 — WHERE applied BEFORE grouping, only count students with marks recorded, per department:**
```sql
SELECT department_id, COUNT(*) AS graded_count
FROM students
WHERE marks IS NOT NULL
GROUP BY department_id;
```
**Output:**
| department_id | graded_count |
|----------------|-----------------|
| 1 | 3 |
| 2 | 2 |
*(dept 1 drops from 4 to 3 once Meera is filtered out by WHERE before grouping even happens.)*

**Example 6 — GROUP BY combined with a JOIN-free lookup (subquery preview):**
```sql
SELECT
    (SELECT department_name FROM departments d WHERE d.department_id = s.department_id) AS dept_name,
    COUNT(*) AS student_count
FROM students s
GROUP BY s.department_id;
```
**Output:**
| dept_name | student_count |
|-----------|------------------|
| CSE | 4 |
| ECE | 2 |

### 6.3 Points to remember
- Every column in the SELECT list that is **not** wrapped in an aggregate function must appear in `GROUP BY` (MySQL is lenient about this by default, but relying on that is bad practice and breaks under `ONLY_FULL_GROUP_BY` sql_mode, which is MySQL's default since 5.7).
- `NULL` is treated as its own group in `GROUP BY` — rows with `NULL` in the grouped column form a separate "NULL" group rather than being dropped. *(Not directly visible in Examples 1-6 above since `department_id` never happens to be NULL in our data — but it would show as its own group if it were.)*
- `GROUP BY` runs **after** `WHERE` and **before** `HAVING`/`SELECT` in logical execution order — Example 5 demonstrates WHERE trimming the group *before* COUNT runs on it.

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

**Example 1 — departments with more than 2 students:**
```sql
SELECT department_id, COUNT(*) AS student_count
FROM students
GROUP BY department_id
HAVING COUNT(*) > 2;
```
**Output:**
| department_id | student_count |
|----------------|-----------------|
| 1 | 4 |
*(dept 2's count of 2 doesn't satisfy `> 2`, so it's dropped after grouping.)*

**Example 2 — departments where average marks exceed 80:**
```sql
SELECT department_id, AVG(marks) AS avg_marks
FROM students
GROUP BY department_id
HAVING AVG(marks) > 80;
```
**Output:**
| department_id | avg_marks |
|----------------|-----------|
| 1 | 91.75 |
*(dept 2's average of 69.10 doesn't clear 80.)*

**Example 3 — WHERE and HAVING together, filter rows first, then filter the resulting groups:**
```sql
SELECT department_id, COUNT(*) AS graded_count
FROM students
WHERE marks IS NOT NULL
GROUP BY department_id
HAVING COUNT(*) >= 2;
```
**Output:**
| department_id | graded_count |
|----------------|-----------------|
| 1 | 3 |
| 2 | 2 |
*(Both groups clear `>= 2` this time — unlike Section 6 Example 5, which had no HAVING filter at all.)*

**Example 4 — HAVING with multiple aggregate conditions:**
```sql
SELECT department_id, COUNT(*) AS total, AVG(marks) AS avg_marks
FROM students
GROUP BY department_id
HAVING COUNT(*) > 1 AND AVG(marks) > 75;
```
**Output:**
| department_id | total | avg_marks |
|----------------|-------|-----------|
| 1 | 4 | 91.75 |
*(dept 2 passes `COUNT(*) > 1` (it's 2) but fails `AVG(marks) > 75` (69.10 doesn't clear 75) — both conditions must hold, so dept 2 is dropped.)*

**Example 5 — HAVING referencing a SELECT alias (allowed here, unlike in WHERE):**
```sql
SELECT department_id, AVG(marks) AS avg_marks
FROM students
GROUP BY department_id
HAVING avg_marks > 80;
```
**Output:** identical to Example 2 — dept 1, avg_marks = 91.75. *(Same filter, just referencing the alias `avg_marks` directly instead of repeating `AVG(marks)`.)*

### 7.3 WHERE vs HAVING — the core distinction
| | WHERE | HAVING |
|---|-------|--------|
| Filters | Individual rows | Groups (after aggregation) |
| Runs | Before GROUP BY | After GROUP BY |
| Can use aggregate functions? | No | Yes |
| Can use a SELECT alias? | No | Yes (since it runs after SELECT in most practical MySQL usage, though technically HAVING can reference the aggregate expression directly too) |

### 7.4 Interview questions
- Why can't WHERE use `COUNT(*) > 5` but HAVING can?
- Write a query: departments with more than 2 students AND average marks above 80. *(Combine WHERE for row-level filters if any, GROUP BY, then HAVING for the two aggregate conditions — see Example 4's pattern.)*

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

**Output:**
| department_id | total_students | avg_marks | top_score | lowest_score |
|----------------|-------------------|-----------|-----------|-----------------|
| 1 | 4 | 91.75 | 95.75 | 88.00 |

**How each clause narrowed it down:**
- `WHERE admission_date >= '2022-01-01'` — every student qualifies (even Veeraj's 2022-06-05 admission clears this).
- `GROUP BY department_id` — produces two groups: dept 1 (4 students) and dept 2 (2 students).
- `HAVING COUNT(*) >= 2 AND AVG(marks) > 70` — dept 1 passes both (4 students, 91.75 average). Dept 2 passes the count check (2 students) but fails the average check (69.10 is not > 70) — so it's dropped entirely.
- `ORDER BY avg_marks DESC` — only one row survives, so this has nothing left to do here, but would matter with more qualifying departments.

This shape — WHERE + GROUP BY + HAVING + ORDER BY all together — is one of the most frequently asked "write this query" interview prompts.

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
A: `COUNT(*)` counts every row, NULLs included. `COUNT(column_name)` only counts rows where that column is non-NULL. (Section 1, Examples 1 vs 2: 6 vs 5.)

**Q: Does `COUNT(DISTINCT column)` count NULL as a distinct value?**
A: No — NULLs are excluded entirely from a `COUNT(DISTINCT ...)`. (Section 1, Example 3.)

**Q: What does `SUM()` return when there are no matching rows?**
A: `NULL`, not `0`. (Section 2, Example 4.)

**Q: How would you make SUM return 0 instead of NULL when there's no data?**
A: Wrap it: `COALESCE(SUM(col), 0)`.

**Q: Does AVG divide by the total row count or only the non-NULL row count?**
A: Only the non-NULL row count — both the sum and the divisor exclude NULLs. (Section 3, Example 1: 413.45 ÷ 5, not ÷ 6.)

**Q: How would you compute an average that treats NULL as 0 instead of ignoring it?**
A: `AVG(COALESCE(marks, 0))` — converts NULLs to 0 before averaging, changing both the sum and the effective divisor.

**Q: Can MIN/MAX be used on VARCHAR or DATE columns?**
A: Yes — MIN/MAX work on any comparable type: alphabetical order for strings, chronological order for dates, not just numeric columns. (Section 4, Examples 2 and 3.)

**Q: How would you get the full row containing the maximum value, not just the value?**
A: `ORDER BY column DESC LIMIT 1` for a single overall max (Section 4, Example 5), or a window function (`RANK()`/`ROW_NUMBER()` partitioned by group) for a "max per group" case.

**Q: What is `ONLY_FULL_GROUP_BY` and why does it matter?**
A: A MySQL `sql_mode` (the default since 5.7) that requires every non-aggregated column in the SELECT list to also appear in GROUP BY — it prevents ambiguous results where MySQL would otherwise have to arbitrarily pick a value for an ungrouped column.

**Q: Does GROUP BY drop rows with NULL in the grouping column, or group them together?**
A: It groups them together — NULL forms its own distinct group rather than being dropped.

**Q: Why can't WHERE use `COUNT(*) > 5` but HAVING can?**
A: WHERE runs before GROUP BY/aggregation in logical execution order, so aggregate results don't exist yet at that stage. HAVING runs after GROUP BY, once aggregates have been computed. (Compare Section 6, Example 5's WHERE with Section 7, Example 3's added HAVING.)

**Q: Write a query: departments with more than 2 students AND average marks above 80.**
A: `SELECT department_id, COUNT(*), AVG(marks) FROM students GROUP BY department_id HAVING COUNT(*) > 2 AND AVG(marks) > 80;` — following the same shape as Section 7, Example 4.
