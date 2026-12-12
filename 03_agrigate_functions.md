# 03 — Aggregate Functions

> **Database:** `college_db` (`departments`, `students`), continuing from Files 01–02.
> **What is an aggregate function?** It takes many rows and gives back **one summary value** (a count, a total, an average...). With `GROUP BY`, it gives one summary value **per group**.
>
> **How to read this file:** every example has 4 parts:
> 1. **Question** — what we want, in plain English
> 2. **Query** — the SQL that answers it
> 3. **Output** — the exact result (checked by running every query on the data in Section 0)
> 4. **Why** — one line on how the answer comes out
>
> **Who this is for:** freshers preparing for SQL interviews, and juniors writing reports in a real job.
> - 🎯 = **interviewers ask this a lot.**
> - 💼 **At work** = a habit that saves you from wrong numbers in real reports.
>
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. The data used everywhere (same as File 02)

| student_id | name | age | department_id | marks | city | email | admission_date |
|---:|---|---|---:|---:|---|---|---|
| 1 | Aditi | 17 | 1 | 91.50 | Hyderabad | aditi@college.edu | 2023-06-01 |
| 2 | Rahul | 16 | 2 | 78.20 | Chennai | rahul@college.edu | 2023-06-03 |
| 3 | Veeraj | 18 | 1 | 88.00 | Hyderabad | veeraj@college.edu | 2022-06-05 |
| 4 | Sneha | 17 | 1 | 95.75 | Mumbai | sneha@college.edu | 2023-06-01 |
| 5 | Kiran | 16 | 2 | 60.00 | Delhi | kiran@gmail.com | 2023-07-10 |
| 6 | Meera | **NULL** | 1 | **NULL** | Hyderabad | **NULL** | 2023-06-01 |

`departments`: (1, CSE), (2, ECE)

---

## The 3 rules that explain almost every aggregate result (read first)

1. **Aggregates skip NULL.** `SUM`, `AVG`, `MIN`, `MAX` and `COUNT(column)` act as if NULL rows were not there. Meera's NULL marks is never added, never averaged, never counted.
2. **The one exception is `COUNT(*)`.** It counts rows, not values, so NULL rows are included.
3. **If there are no rows to work on:** `COUNT` gives `0`. `SUM`, `AVG`, `MIN`, `MAX` give `NULL`.

**Quick map of the functions:**

| Function | What it gives you |
|---|---|
| `COUNT(*)` | number of rows |
| `COUNT(col)` | number of rows where `col` is not NULL |
| `SUM(col)` | total of the values |
| `AVG(col)` | total ÷ number of non-NULL values |
| `MIN(col)` / `MAX(col)` | smallest / largest value (numbers, dates and text) |

---

## 1. 🎯 COUNT — counting rows

```sql
SELECT COUNT(*)                    FROM table_name;   -- all rows
SELECT COUNT(column_name)          FROM table_name;   -- rows where column is not NULL
SELECT COUNT(DISTINCT column_name) FROM table_name;   -- different non-NULL values
```

### Example 1 — the three kinds of COUNT, side by side
**Question:** How many students are there, how many have marks, how many different cities, and how many have an email?
```sql
SELECT COUNT(*)             AS total_students,
       COUNT(marks)         AS with_marks,
       COUNT(DISTINCT city) AS unique_cities,
       COUNT(email)         AS with_email
FROM students;
```
| total_students | with_marks | unique_cities | with_email |
|---:|---:|---:|---:|
| 6 | 5 | 4 | 5 |

**Why:**
- `COUNT(*)` counts all 6 rows.
- `COUNT(marks)` and `COUNT(email)` skip Meera's NULLs, so 5.
- `COUNT(DISTINCT city)` counts Hyderabad once (it appears 3 times), plus Chennai, Mumbai, Delhi = 4.

### Example 2 — COUNT after a filter
**Question:** How many students are in CSE (department 1)?
```sql
SELECT COUNT(*) AS cse_students FROM students WHERE department_id = 1;
```
**Output:** `4` (Aditi, Veeraj, Sneha, Meera)

**Why:** `WHERE` removes rows first. `COUNT` then counts what is left.

### Example 3 — COUNT on nothing
**Question:** How many students are in department 99 (which does not exist)?
```sql
SELECT COUNT(*) AS n FROM students WHERE department_id = 99;
```
**Output:** `0`

**Why:** `COUNT` returns 0 for no rows. Compare this with `SUM` on no rows in Section 2, Example 3, which returns NULL.

> 🎯 **Interview answer — `COUNT(*)` vs `COUNT(column)`:** `COUNT(*)` counts rows. `COUNT(column)` counts only the rows where that column is not NULL. In Example 1 that is 6 vs 5.
> `COUNT(1)` and `COUNT(*)` give the same result. `COUNT(DISTINCT col)` never counts NULL as a value.

---

## 2. SUM — adding values up

```sql
SELECT SUM(column_name) FROM table_name;
```

### Example 1 — total, with NULLs ignored
**Question:** What is the total of all marks?
```sql
SELECT SUM(marks) AS total_marks FROM students;
```
**Output:** `413.45`

**Why:** 91.50 + 78.20 + 88.00 + 95.75 + 60.00. Meera's NULL is skipped, not treated as an error.

### Example 2 — SUM after a filter
**Question:** What is the total marks of CSE students?
```sql
SELECT SUM(marks) AS cse_total FROM students WHERE department_id = 1;
```
**Output:** `275.25`

**Why:** 91.50 + 88.00 + 95.75. Meera is in CSE too, but her NULL adds nothing.

### Example 3 — 🎯 SUM on nothing returns NULL, not 0
**Question:** What is the total marks in department 99?
```sql
SELECT SUM(marks) AS total FROM students WHERE department_id = 99;
```
**Output:** `NULL`

**Fix when you need a number:**
```sql
SELECT COALESCE(SUM(marks), 0) AS total FROM students WHERE department_id = 99;
```
**Output:** `0`

> 💼 **At work:** a dashboard that shows "NULL" or a blank instead of 0 looks broken. Wrap `SUM` in `COALESCE(..., 0)` whenever "no data" should display as 0.

### Example 4 — SUM with a condition inside (CASE)
**Question:** What is the total marks of students older than 16?
```sql
SELECT SUM(CASE WHEN age > 16 THEN marks ELSE 0 END) AS marks_of_older_students
FROM students;
```
**Output:** `275.25`

**Why:** Aditi (17), Veeraj (18) and Sneha (17) pass the check. Rahul and Kiran are 16, so they add 0. Meera's age is NULL, so `age > 16` is unknown and she also falls to `ELSE 0`.

---

## 3. 🎯 AVG — average

```sql
SELECT AVG(column_name) FROM table_name;
```
`AVG(col)` = `SUM(col)` ÷ `COUNT(col)`. Both skip NULL, so **the divisor is the number of non-NULL values, not the number of rows.**

### Example 1 — average marks
**Question:** What is the average marks of all students? Show 2 decimal places.
```sql
SELECT ROUND(AVG(marks), 2) AS average_marks FROM students;
```
**Output:** `82.69`

**Why:** 413.45 ÷ **5**, not ÷ 6. Meera is not in the sum and not in the divisor.

### Example 2 — treating NULL as 0 changes the answer
**Question:** What would the average be if a missing mark counted as 0?
```sql
SELECT ROUND(AVG(COALESCE(marks, 0)), 2) AS average_if_missing_is_zero FROM students;
```
**Output:** `68.91`

**Why:** `COALESCE` turns Meera's NULL into 0 first, so now the divisor is 6: 413.45 ÷ 6.

> 💼 **At work:** the two answers (82.69 vs 68.91) are both "correct", but they answer different questions: *"average of graded students"* vs *"average if ungraded counts as zero"*. Decide which one the report needs, and say so in its title.

### Example 3 — students above the average
**Question:** Which students scored above the class average?
```sql
SELECT name, marks FROM students
WHERE marks > (SELECT AVG(marks) FROM students);
```
| name | marks |
|---|---:|
| Aditi | 91.50 |
| Veeraj | 88.00 |
| Sneha | 95.75 |

**Why:** the inner query gives 82.69. Rahul (78.20) and Kiran (60.00) are below it. Meera has no marks to compare.

> You cannot write `WHERE marks > AVG(marks)` directly. `WHERE` runs before any aggregate exists, so the average has to come from a subquery (or from `HAVING`, Section 7).

---

## 4. MIN and MAX

```sql
SELECT MIN(column_name), MAX(column_name) FROM table_name;
```
They work on **numbers, dates and text**, and skip NULL.

### Example 1 — numbers
**Question:** What are the lowest and highest marks?
```sql
SELECT MIN(marks) AS lowest, MAX(marks) AS highest FROM students;
```
**Output:** `lowest = 60.00`, `highest = 95.75`

### Example 2 — dates and text
**Question:** Who was admitted first and last, and which names come first and last alphabetically?
```sql
SELECT MIN(admission_date) AS first_admitted, MAX(admission_date) AS last_admitted,
       MIN(name)           AS first_name,     MAX(name)           AS last_name
FROM students;
```
| first_admitted | last_admitted | first_name | last_name |
|---|---|---|---|
| 2022-06-05 | 2023-07-10 | Aditi | Veeraj |

**Why:** dates compare by time, text compares alphabetically.

### Example 3 — 🎯 the full row with the highest marks
**Question:** Who has the highest marks? (`MAX` alone gives only the number, not the name.)
```sql
SELECT name, marks FROM students
WHERE marks = (SELECT MAX(marks) FROM students);
```
**Output:** `Sneha, 95.75`

**Why:** the inner query finds 95.75. The outer query finds every row with that value, so **ties are handled**.

The shorter version is `ORDER BY marks DESC LIMIT 1`. It returns exactly one row, so if two students tie for the top, only one of them shows up.

> ⚠️ A common beginner mistake is `SELECT name, MAX(marks) FROM students;`. MySQL's default mode rejects this, because `name` is not aggregated and there is no `GROUP BY` to say which name goes with the maximum. (See Section 6, Example 7.)

### Example 4 — 🎯 the second-highest marks (a classic interview question)
**Question:** What is the second-highest marks?
```sql
SELECT MAX(marks) AS second_highest
FROM students
WHERE marks < (SELECT MAX(marks) FROM students);
```
**Output:** `91.50`

**Why:** the inner query finds the top (95.75). The outer query takes the maximum of everything below it. This works even when two students tie for first, which is where `LIMIT 1 OFFSET 1` goes wrong.

---

## 5. Combining aggregates in one query

### Example 1 — a summary row
**Question:** Give me a one-row summary of the marks.
```sql
SELECT COUNT(*)              AS total_students,
       COUNT(marks)          AS students_graded,
       SUM(marks)            AS total_marks,
       ROUND(AVG(marks), 2)  AS average_marks,
       MIN(marks)            AS lowest_marks,
       MAX(marks)            AS highest_marks
FROM students;
```
| total_students | students_graded | total_marks | average_marks | lowest_marks | highest_marks |
|---:|---:|---:|---:|---:|---:|
| 6 | 5 | 413.45 | 82.69 | 60.00 | 95.75 |

**Why:** MySQL computes all of them in one pass over the table.

### Example 2 — 💼 a percentage (and why the denominator matters)
**Question:** What percentage of students scored 90 or more?
```sql
SELECT ROUND(SUM(CASE WHEN marks >= 90 THEN 1 ELSE 0 END) * 100.0 / COUNT(*),     2) AS pct_of_all_students,
       ROUND(SUM(CASE WHEN marks >= 90 THEN 1 ELSE 0 END) * 100.0 / COUNT(marks), 2) AS pct_of_graded_students
FROM students;
```
| pct_of_all_students | pct_of_graded_students |
|---:|---:|
| 33.33 | 40.00 |

**Why:** 2 students (Aditi, Sneha) scored 90+. Divided by 6 gives 33.33%, divided by the 5 graded gives 40.00%.

> 💼 **At work:** always ask "percentage of *what*?" Use `COUNT(*)` for all rows and `COUNT(col)` for rows that actually have a value. Mixing them up is a very common reporting bug.

---

## 6. 🎯 GROUP BY — one result per category

**Idea:** split the rows into buckets (one per value of the grouped column), then run the aggregate **inside each bucket**.

```sql
SELECT column1, AGG_FUNC(column2)
FROM table_name
[WHERE condition]
GROUP BY column1 [, column2, ...];
```
**Rule:** every column in `SELECT` must be either **inside an aggregate** or **listed in `GROUP BY`**.

### Example 1 — count per group
**Question:** How many students are in each department?
```sql
SELECT department_id, COUNT(*) AS student_count
FROM students
GROUP BY department_id
ORDER BY department_id;
```
| department_id | student_count |
|---:|---:|
| 1 | 4 |
| 2 | 2 |

**Why:** dept 1 = Aditi, Veeraj, Sneha, Meera. Dept 2 = Rahul, Kiran.

> 💼 **Add `ORDER BY` when you need a fixed order.** Since MySQL 8.0, `GROUP BY` no longer sorts the result for you.

### Example 2 — several aggregates per group
**Question:** For each department: total students, how many have marks, average marks and top score.
```sql
SELECT department_id,
       COUNT(*)                AS total,
       COUNT(marks)            AS graded,
       ROUND(AVG(marks), 2)    AS avg_marks,
       MAX(marks)              AS top_score
FROM students
GROUP BY department_id
ORDER BY department_id;
```
| department_id | total | graded | avg_marks | top_score |
|---:|---:|---:|---:|---:|
| 1 | 4 | 3 | 91.75 | 95.75 |
| 2 | 2 | 2 | 69.10 | 78.20 |

**Why:** dept 1 has 4 students, but only 3 graded. Its average is (91.50 + 88.00 + 95.75) ÷ 3 = 91.75. Dept 2: (78.20 + 60.00) ÷ 2 = 69.10.

### Example 3 — group by two columns
**Question:** How many students are in each (department, city) combination?
```sql
SELECT department_id, city, COUNT(*) AS students
FROM students
GROUP BY department_id, city
ORDER BY department_id, city;
```
| department_id | city | students |
|---:|---|---:|
| 1 | Hyderabad | 3 |
| 1 | Mumbai | 1 |
| 2 | Chennai | 1 |
| 2 | Delhi | 1 |

**Why:** a group is one unique *pair*. Dept 1 + Hyderabad holds Aditi, Veeraj and Meera.

### Example 4 — WHERE runs before grouping
**Question:** How many students **with marks** are in each department?
```sql
SELECT department_id, COUNT(*) AS graded_count
FROM students
WHERE marks IS NOT NULL
GROUP BY department_id
ORDER BY department_id;
```
| department_id | graded_count |
|---:|---:|
| 1 | 3 |
| 2 | 2 |

**Why:** `WHERE` removes Meera **before** the groups are made, so dept 1 drops from 4 to 3.

### Example 5 — 🎯 NULL gets its own group
**Question:** How many students are there for each age?
```sql
SELECT age, COUNT(*) AS students
FROM students
GROUP BY age
ORDER BY age;
```
| age | students |
|---:|---:|
| NULL | 1 |
| 16 | 2 |
| 17 | 2 |
| 18 | 1 |

**Why:** `GROUP BY` does not drop NULL rows. It puts all NULLs together in one group. (This is the opposite of `WHERE age = ...`, which never matches NULL.)

### Example 6 — 💼 list the names in each group (MySQL: `GROUP_CONCAT`)
**Question:** For each department, show all student names in one cell.
```sql
SELECT department_id,
       GROUP_CONCAT(name ORDER BY name SEPARATOR ', ') AS students
FROM students
GROUP BY department_id
ORDER BY department_id;
```
| department_id | students |
|---:|---|
| 1 | Aditi, Meera, Sneha, Veeraj |
| 2 | Kiran, Rahul |

**Why:** `GROUP_CONCAT` joins the values of each group into one text. It is handy for reports. Note it is MySQL's own function. Other databases use `STRING_AGG`.

### Example 7 — 🎯 the classic GROUP BY mistake
**Question:** Show each student's name next to their department's student count. What goes wrong?
```sql
SELECT department_id, name, COUNT(*) FROM students GROUP BY department_id;
```
**Result:** ❌ **Error 1055** (`ONLY_FULL_GROUP_BY`). It says `name` is not in `GROUP BY` and not inside an aggregate.

**Why:** each department group holds several names. MySQL cannot know which one to show. Fix it by deciding what you really want:
- one row per student with a count → this is a different question (needs a window function, later file), or
- one row per department → use `GROUP_CONCAT(name)` as in Example 6, or `MAX(name)` if any one name will do.

> 🎯 `ONLY_FULL_GROUP_BY` is a MySQL `sql_mode`, **on by default since 5.7**. It stops MySQL from guessing a value for a column that is not grouped. Never turn it off to "fix" this error, because the guess it would make may be a wrong number in your report.

### Example 8 — 💼 group by a name from another table (preview of JOIN)
**Question:** Show the department *name* instead of the number.
```sql
SELECT d.department_name, COUNT(*) AS student_count
FROM students s
JOIN departments d ON d.department_id = s.department_id
GROUP BY d.department_name
ORDER BY d.department_name;
```
| department_name | student_count |
|---|---:|
| CSE | 4 |
| ECE | 2 |

**Why:** `JOIN` attaches each student's department name (fully covered in the JOIN file). Real reports almost always group by a readable name, not an id.

---

## 7. 🎯 HAVING — filtering groups

**Idea:** `WHERE` filters **rows** before grouping. `HAVING` filters **groups** after the aggregate is calculated.

```sql
SELECT column1, AGG_FUNC(column2)
FROM table_name
[WHERE row_condition]
GROUP BY column1
HAVING aggregate_condition;
```

### Example 1 — 🎯 the mistake: aggregate in WHERE
**Question:** Which departments have more than 2 students? A first attempt:
```sql
SELECT department_id, COUNT(*) FROM students
WHERE COUNT(*) > 2
GROUP BY department_id;
```
**Result:** ❌ **Error 1111: Invalid use of group function.**

**Why:** `WHERE` runs *before* the groups exist, so there is no `COUNT(*)` to compare yet. Use `HAVING`:
```sql
SELECT department_id, COUNT(*) AS student_count
FROM students
GROUP BY department_id
HAVING COUNT(*) > 2;
```
| department_id | student_count |
|---:|---:|
| 1 | 4 |

Dept 2 has only 2 students, so `2 > 2` is false and the group is dropped.

### Example 2 — a condition on the average
**Question:** Which departments have an average above 80?
```sql
SELECT department_id, ROUND(AVG(marks), 2) AS avg_marks
FROM students
GROUP BY department_id
HAVING AVG(marks) > 80;
```
| department_id | avg_marks |
|---:|---:|
| 1 | 91.75 |

**Why:** dept 2's average is 69.10, which does not clear 80.

### Example 3 — 🎯 WHERE and HAVING together
**Question:** Among students who have marks, which departments have at least 3 of them?
```sql
SELECT department_id, COUNT(*) AS graded_count
FROM students
WHERE marks IS NOT NULL
GROUP BY department_id
HAVING COUNT(*) >= 3;
```
| department_id | graded_count |
|---:|---:|
| 1 | 3 |

**Why, step by step:**
1. `WHERE` removes Meera (row filter).
2. `GROUP BY` builds the groups: dept 1 has 3 rows, dept 2 has 2.
3. `HAVING` keeps only groups with 3 or more, so dept 2 is dropped.

### Example 4 — two group conditions
**Question:** Which departments have more than 1 student **and** an average above 75?
```sql
SELECT department_id, COUNT(*) AS total, ROUND(AVG(marks), 2) AS avg_marks
FROM students
GROUP BY department_id
HAVING COUNT(*) > 1 AND AVG(marks) > 75;
```
| department_id | total | avg_marks |
|---:|---:|---:|
| 1 | 4 | 91.75 |

**Why:** dept 2 passes the count check (2 > 1) but fails the average check (69.10 is not above 75). Both must be true.

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| `WHERE` filters individual rows, so it decides which rows go into the groups. | `HAVING` filters whole groups, so it decides which groups appear in the result. |
| `WHERE` runs before `GROUP BY`, so aggregate results do not exist yet and cannot be used. | `HAVING` runs after `GROUP BY`, so it can use `COUNT`, `SUM`, `AVG` and the rest. |
| Put row-level conditions here (`city = 'Hyderabad'`), because filtering early means less data to group. | Put only conditions about aggregates here (`COUNT(*) > 2`). |

> 🎯 **Order in which SQL actually runs a query:**
> `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`
> This explains almost every "why does this error?" question: a clause cannot use something that is created *later* in this list.
>
> MySQL is relaxed and lets `HAVING` use a `SELECT` alias (`HAVING avg_marks > 80`). Many other databases do not, so repeat the expression (`HAVING AVG(marks) > 80`) if your code must work everywhere.

---

## 8. Everything together

**Question:** For students admitted before July 2023, show each department with at least 2 such students and an average above 80. Include the count, the average (2 decimals), the top and the lowest score. Highest average first.

```sql
SELECT department_id,
       COUNT(*)              AS total_students,
       ROUND(AVG(marks), 2)  AS avg_marks,
       MAX(marks)            AS top_score,
       MIN(marks)            AS lowest_score
FROM students
WHERE admission_date < '2023-07-01'
GROUP BY department_id
HAVING COUNT(*) >= 2 AND AVG(marks) > 80
ORDER BY avg_marks DESC;
```
| department_id | total_students | avg_marks | top_score | lowest_score |
|---:|---:|---:|---:|---:|
| 1 | 4 | 91.75 | 95.75 | 88.00 |

**How each clause shrinks the result:**

| Step | What is left | What was dropped |
|---|---|---|
| `WHERE admission_date < '2023-07-01'` | 5 students | Kiran (admitted July 2023) |
| `GROUP BY department_id` | dept 1: 4 students, dept 2: 1 student (Rahul) | — |
| `HAVING COUNT(*) >= 2 AND AVG(marks) > 80` | dept 1 only | dept 2 (only 1 student, so it fails the count) |
| `ORDER BY avg_marks DESC` | dept 1 | (one row, nothing to sort) |

This shape (`WHERE` → `GROUP BY` → `HAVING` → `ORDER BY`) is one of the most common "write this query" prompts in interviews.

---

## 9. 🎯 Interview drill — "What does this return?"

Work out the answer on paper first, then open the answers.

**D1.** `SELECT COUNT(*), COUNT(age), COUNT(DISTINCT age) FROM students;`
**D2.** `SELECT AVG(age) FROM students;`
**D3.** `SELECT SUM(marks) FROM students WHERE city = 'Pune';`
**D4.** `SELECT department_id, COUNT(*) FROM students GROUP BY department_id HAVING COUNT(marks) = COUNT(*);`
**D5.** `SELECT MAX(marks) - MIN(marks) FROM students;`

<details>
<summary>Answers</summary>

| # | Answer | Why |
|---|---|---|
| D1 | **6, 5, 3** | 6 rows. 5 non-NULL ages. The distinct ages are 16, 17 and 18. |
| D2 | **16.8** | (17 + 16 + 18 + 17 + 16) ÷ **5**. Meera's NULL age is not counted in the divisor. |
| D3 | **NULL** | No student lives in Pune, so there are no rows to add. `SUM` of nothing is NULL, not 0. |
| D4 | **Department 2, count 2** | The condition means "no NULL marks in the group". Dept 1 has 3 marks but 4 rows (Meera), so it fails. |
| D5 | **35.75** | 95.75 − 60.00. Meera's NULL is ignored by both. |

</details>

---

## 10. Practice — try before you look

**Q1.** Show each city that has at least 2 students, with its student count.
**Q2.** Show the highest marks in each department.
**Q3.** How many CSE students scored above the class average?
**Q4.** What percentage of students have an email on file? (2 decimals)

<details>
<summary>Answers</summary>

```sql
-- Q1  → Hyderabad, 3
SELECT city, COUNT(*) AS students
FROM students
GROUP BY city
HAVING COUNT(*) >= 2;

-- Q2  → dept 1: 95.75, dept 2: 78.20
SELECT department_id, MAX(marks) AS top_score
FROM students
GROUP BY department_id;

-- Q3  → 3  (Aditi, Veeraj, Sneha)
SELECT COUNT(*) FROM students
WHERE department_id = 1 AND marks > (SELECT AVG(marks) FROM students);

-- Q4  → 83.33   (5 of 6 have an email)
SELECT ROUND(COUNT(email) * 100.0 / COUNT(*), 2) AS pct_with_email FROM students;
```
</details>

---

## 🧠 Quick Revision

- **Skip-NULL rule:** `SUM / AVG / MIN / MAX / COUNT(col)` ignore NULL. Only `COUNT(*)` counts every row.
- **On no rows:** `COUNT` → 0. `SUM / AVG / MIN / MAX` → NULL. Use `COALESCE(SUM(x), 0)` when you need a number.
- **AVG** divides by the non-NULL count. `AVG(COALESCE(x, 0))` makes NULL count as 0.
- **MIN / MAX** work on numbers, dates and text. For the whole row with the max, use `WHERE col = (SELECT MAX(col) ...)`.
- **GROUP BY** makes one bucket per value. NULL gets its own bucket. Every non-aggregated `SELECT` column must be in `GROUP BY` (`ONLY_FULL_GROUP_BY`).
- **WHERE vs HAVING:** `WHERE` filters rows (before grouping, no aggregates). `HAVING` filters groups (after grouping, aggregates allowed).
- **Run order:** `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.
- **Habit:** for any percentage or average, say which rows are in the denominator, and add `ORDER BY` after `GROUP BY` if order matters.

---

## 📝 Interview Q&A

**Q: Difference between `COUNT(*)` and `COUNT(column)`?**
`COUNT(*)` counts every row. `COUNT(column)` counts only rows where that column is not NULL. (Section 1, Example 1: 6 vs 5.)

**Q: Does `COUNT(DISTINCT col)` count NULL?**
No. NULLs are left out completely.

**Q: What does `SUM()` return when there are no rows? How do you get 0 instead?**
NULL. Use `COALESCE(SUM(col), 0)`. (Section 2, Example 3.)

**Q: Does `AVG` divide by all rows or only non-NULL rows?**
Only non-NULL rows. 413.45 ÷ 5, not ÷ 6. (Section 3, Example 1.)

**Q: How do you make `AVG` treat NULL as 0?**
`AVG(COALESCE(col, 0))`. It changes both the sum and the divisor. (Section 3, Example 2.)

**Q: Can `MIN` / `MAX` be used on text or dates?**
Yes. Text compares alphabetically, dates chronologically. (Section 4, Example 2.)

**Q: How do you get the whole row that has the maximum value?**
`WHERE col = (SELECT MAX(col) FROM table)`, which keeps ties. `ORDER BY col DESC LIMIT 1` returns just one row. For "max per group", use a window function (later file).

**Q: How do you find the second-highest value?**
`SELECT MAX(col) FROM t WHERE col < (SELECT MAX(col) FROM t)`. (Section 4, Example 4.)

**Q: What is `ONLY_FULL_GROUP_BY`?**
A MySQL `sql_mode`, on by default since 5.7. It rejects a query when a `SELECT` column is neither grouped nor inside an aggregate, because MySQL would otherwise have to guess its value. (Section 6, Example 7.)

**Q: Does `GROUP BY` drop NULL rows?**
No. All NULLs form one group. (Section 6, Example 5.)

**Q: Why can't `WHERE` use `COUNT(*) > 5`, but `HAVING` can?**
`WHERE` runs before `GROUP BY`, so aggregate values do not exist yet. `HAVING` runs after grouping. (Section 7, Example 1.)

**Q: In what order does SQL execute a query?**
`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.

**Q: Write a query: departments with more than 2 students and average marks above 80.**
```sql
SELECT department_id, COUNT(*), AVG(marks)
FROM students
GROUP BY department_id
HAVING COUNT(*) > 2 AND AVG(marks) > 80;
```

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Aggregate Functions — https://dev.mysql.com/doc/refman/8.0/en/aggregate-functions.html
- MySQL 8.0 Reference Manual — GROUP BY and MySQL Handling of GROUP BY — https://dev.mysql.com/doc/refman/8.0/en/group-by-handling.html
- GeeksforGeeks SQL Aggregate Functions — https://www.geeksforgeeks.org/sql-aggregate-functions/
