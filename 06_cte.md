# 07 — Window Functions

> **Database:** `college_db`. We add one student, **Arjun**, whose marks tie with Veeraj, so ranking functions visibly differ.
> **A window function** calculates a value across a set of related rows **without collapsing them**. `GROUP BY` squashes rows into one. A window function keeps every row and adds a new column.
> **Format:** every example = **Question → Query → Output → Why**. Outputs were checked by running the queries.
> 🎯 = asked a lot in interviews. 💼 = habit for real jobs.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Setup

```sql
INSERT INTO students (name, age, department_id, marks, city, email, admission_date)
VALUES ('Arjun', 17, 2, 88.00, 'Bangalore', 'arjun@college.edu', '2023-06-02');
```

Students who have marks, highest first (Meera is left out in most examples because her marks are NULL):

| student_id | name | department_id | marks |
|---:|---|---:|---:|
| 4 | Sneha | 1 | 95.75 |
| 1 | Aditi | 1 | 91.50 |
| 3 | Veeraj | 1 | 88.00 |
| 7 | Arjun | 2 | 88.00 |
| 2 | Rahul | 2 | 78.20 |
| 5 | Kiran | 2 | 60.00 |

**The tie:** Veeraj and Arjun both have 88.00.

---

## 1. The shape of every window function

```sql
function() OVER (
    [PARTITION BY column]      -- restart the calculation for each group (rows are NOT collapsed)
    [ORDER BY column]          -- the order inside the window
)
```
- `PARTITION BY` is like `GROUP BY` without collapsing rows. Leave it out and the whole result is one group.
- `ORDER BY` inside `OVER` sets the order for ranking, `LAG`/`LEAD` and running totals.

---

## 2. 🎯 ROW_NUMBER, RANK, DENSE_RANK — the tie question

**Question:** Rank students by marks and show how the three functions treat the tie.
```sql
SELECT name, marks,
       ROW_NUMBER() OVER (ORDER BY marks DESC, student_id) AS row_num,
       RANK()       OVER (ORDER BY marks DESC)             AS rnk,
       DENSE_RANK() OVER (ORDER BY marks DESC)             AS dense_rnk
FROM students
WHERE marks IS NOT NULL;
```
| name | marks | row_num | rnk | dense_rnk |
|---|---:|---:|---:|---:|
| Sneha | 95.75 | 1 | 1 | 1 |
| Aditi | 91.50 | 2 | 2 | 2 |
| Veeraj | 88.00 | 3 | 3 | 3 |
| Arjun | 88.00 | 4 | 3 | 3 |
| Rahul | 78.20 | 5 | **5** | **4** |
| Kiran | 60.00 | 6 | 6 | 5 |

| Function | How it handles a tie |
|---|---|
| `ROW_NUMBER` | Never repeats, so tied rows still get different numbers (1, 2, 3, 4, 5, 6). |
| `RANK` | Tied rows share a rank, then it **skips** numbers (3, 3, then 5). |
| `DENSE_RANK` | Tied rows share a rank, and the next rank follows with **no gap** (3, 3, then 4). |

> `, student_id` in the `ROW_NUMBER` order is a **tie-breaker**. Without it, the order between Veeraj and Arjun is not guaranteed.

### Example 2 — 🎯 top 1 per group
**Question:** Who is the top scorer in each department?
```sql
SELECT name, department_id, marks
FROM (
    SELECT name, department_id, marks,
           ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY marks DESC) AS rn
    FROM students WHERE marks IS NOT NULL
) ranked
WHERE rn = 1;
```
| name | department_id | marks |
|---|---:|---:|
| Sneha | 1 | 95.75 |
| Arjun | 2 | 88.00 |

**Why:** `PARTITION BY` restarts the numbering for each department, so rank 1 is the top of each. Change `rn = 1` to `rn <= 3` for "top 3 per department".
> **Why the subquery?** `WHERE` runs *before* window functions, so you cannot write `WHERE ROW_NUMBER() ... = 1` directly. Wrap the query (or use a CTE) and filter outside.

### Example 3 — 🎯 "top N **distinct** scores" and "second highest"
**Question:** Show the students with the top 2 *distinct* scores.
```sql
SELECT name, marks
FROM (SELECT name, marks, DENSE_RANK() OVER (ORDER BY marks DESC) AS dr
      FROM students WHERE marks IS NOT NULL) d
WHERE dr <= 2;
```
| name | marks |
|---|---:|
| Sneha | 95.75 |
| Aditi | 91.50 |

**Why:** `DENSE_RANK` has no gaps, so `dr <= 2` means two score *values*. The second-highest value is the row where `dr = 2` (91.50). This is the cleanest answer to "second highest salary/marks" in interviews.

**Which one when?**
- Unique ids, pagination, removing duplicates → `ROW_NUMBER`.
- Olympic-style ranking (1, 2, 2, 4) → `RANK`.
- Top N distinct values → `DENSE_RANK`.

---

## 3. LAG and LEAD — look at the previous or next row

```sql
LAG(column  [, offset [, default]]) OVER (...)    -- value from the row BEFORE
LEAD(column [, offset [, default]]) OVER (...)    -- value from the row AFTER
```
`offset` defaults to 1. `default` is what to show when no such row exists (otherwise NULL).

**Question:** For each student, show the marks of the person just above and just below.
```sql
SELECT name, marks,
       LAG(marks)  OVER (ORDER BY marks DESC, student_id) AS above,
       LEAD(marks) OVER (ORDER BY marks DESC, student_id) AS below
FROM students WHERE marks IS NOT NULL;
```
| name | marks | above | below |
|---|---:|---:|---:|
| Sneha | 95.75 | NULL | 91.50 |
| Aditi | 91.50 | 95.75 | 88.00 |
| Veeraj | 88.00 | 91.50 | 88.00 |
| Arjun | 88.00 | 88.00 | 78.20 |
| Rahul | 78.20 | 88.00 | 60.00 |
| Kiran | 60.00 | 78.20 | NULL |

**Why:** the first row has nothing above it, and the last has nothing below, so both show NULL. Use `LAG(marks, 1, 0)` to show 0 instead.
> 💼 **At work:** `current − LAG(current)` gives change from the previous row. This is how you do "month-over-month growth" or "days since last order". Add `PARTITION BY` to do it per customer.

---

## 4. NTILE — split into equal buckets

**Question:** Split the six graded students into 3 performance tiers.
```sql
SELECT name, marks, NTILE(3) OVER (ORDER BY marks DESC, student_id) AS tier
FROM students WHERE marks IS NOT NULL;
```
| name | marks | tier |
|---|---:|---:|
| Sneha | 95.75 | 1 |
| Aditi | 91.50 | 1 |
| Veeraj | 88.00 | 2 |
| Arjun | 88.00 | 2 |
| Rahul | 78.20 | 3 |
| Kiran | 60.00 | 3 |

**Why:** 6 rows ÷ 3 = 2 per tier. If rows do not divide evenly, the **earlier** tiers get the extra rows: `NTILE(4)` on these 6 rows gives sizes 2, 2, 1, 1.
> Use `NTILE(4)` for quartiles and `NTILE(100)` for percentiles.

---

## 5. 🎯 Aggregates as window functions

Same `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` from File 03, but with `OVER` they **keep every row**.

### Example 1 — compare each row to its group
**Question:** Show each student's marks, their department average, and their share of the department total.
```sql
SELECT name, department_id, marks,
       ROUND(AVG(marks) OVER (PARTITION BY department_id), 2)              AS dept_avg,
       ROUND(marks * 100.0 / SUM(marks) OVER (PARTITION BY department_id), 1) AS pct_of_dept
FROM students WHERE marks IS NOT NULL
ORDER BY department_id, marks DESC;
```
| name | department_id | marks | dept_avg | pct_of_dept |
|---|---:|---:|---:|---:|
| Sneha | 1 | 95.75 | 91.75 | 34.8 |
| Aditi | 1 | 91.50 | 91.75 | 33.2 |
| Veeraj | 1 | 88.00 | 91.75 | 32.0 |
| Arjun | 2 | 88.00 | 75.40 | 38.9 |
| Rahul | 2 | 78.20 | 75.40 | 34.6 |
| Kiran | 2 | 60.00 | 75.40 | 26.5 |

**Why:** with `GROUP BY` you would lose the individual rows. Here every student stays, and the department numbers sit next to them. This replaces the correlated subqueries of File 05.

### Example 2 — 🎯 running total, and the tie trap
**Question:** Show a running total of marks, highest first.
```sql
SELECT name, marks,
       SUM(marks) OVER (ORDER BY marks DESC)               AS running_default,
       SUM(marks) OVER (ORDER BY marks DESC, student_id)   AS running_with_tiebreak
FROM students WHERE marks IS NOT NULL;
```
| name | marks | running_default | running_with_tiebreak |
|---|---:|---:|---:|
| Sneha | 95.75 | 95.75 | 95.75 |
| Aditi | 91.50 | 187.25 | 187.25 |
| Veeraj | 88.00 | **363.25** | 275.25 |
| Arjun | 88.00 | 363.25 | 363.25 |
| Rahul | 78.20 | 441.45 | 441.45 |
| Kiran | 60.00 | 501.45 | 501.45 |

**Why:** with only `ORDER BY`, the default window counts all **tied** rows together. Veeraj and Arjun are peers, so both jump straight to 363.25. A running count (`COUNT(*) OVER (ORDER BY marks DESC)`) has the same issue: 1, 2, 4, 4, 5, 6.
**Fix:** add a unique tie-breaker (`, student_id`) or write the frame yourself: `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.
> Without `ORDER BY` inside `OVER`, `SUM(marks) OVER ()` is the flat total (501.45) on every row.

### Frames in one line
`AVG(marks) OVER (ORDER BY student_id ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING)` is a **moving average** of the previous, current and next row. `ROWS` counts physical rows, which avoids the tie trap above.

---

## 6. 🎯 Interview drill — "What does this return?"

**D1.** With marks 95.75, 91.50, 88.00, 88.00, 78.20, 60.00, what is `RANK()` for 78.20? And `DENSE_RANK()`?
**D2.** Why does `WHERE ROW_NUMBER() OVER (...) = 1` give an error?
**D3.** What does `LAG(marks)` return on the first row?
**D4.** `NTILE(4)` on 6 rows: how many rows per group?

<details>
<summary>Answers</summary>

| # | Answer | Why |
|---|---|---|
| D1 | **5** and **4** | `RANK` skips the spot used up by the tie. `DENSE_RANK` does not. |
| D2 | `WHERE` runs before window functions | The row number does not exist yet. Put the query in a subquery or CTE and filter outside. |
| D3 | **NULL** | There is no previous row. Give a third argument to change that. |
| D4 | **2, 2, 1, 1** | The earlier groups take the leftover rows. |

</details>

---

## 7. Practice

**Q1.** Show each student's rank inside their own department (with ties sharing a rank, no gaps).
**Q2.** Show the second-highest marks in each department.
**Q3.** Show each student's marks and how far they are from the college top score.

<details>
<summary>Answers</summary>

```sql
-- Q1
SELECT name, department_id, marks,
       DENSE_RANK() OVER (PARTITION BY department_id ORDER BY marks DESC) AS dept_rank
FROM students WHERE marks IS NOT NULL;

-- Q2 → Aditi (dept 1, 91.50), Rahul (dept 2, 78.20)
SELECT name, department_id, marks FROM (
    SELECT name, department_id, marks,
           DENSE_RANK() OVER (PARTITION BY department_id ORDER BY marks DESC) AS dr
    FROM students WHERE marks IS NOT NULL
) x WHERE dr = 2;

-- Q3
SELECT name, marks, MAX(marks) OVER () - marks AS gap_from_top
FROM students WHERE marks IS NOT NULL;
```
</details>

---

## 🧠 Quick Revision

- Window functions **keep every row** and add a calculated column. `GROUP BY` collapses rows.
- `PARTITION BY` = groups. `ORDER BY` inside `OVER` = order for ranking, `LAG`/`LEAD` and running totals.
- **ROW_NUMBER** = always unique. **RANK** = ties share, then skip. **DENSE_RANK** = ties share, no skip.
- Top N distinct values → `DENSE_RANK`. Top N per group → `ROW_NUMBER` or `RANK` with `PARTITION BY`.
- **LAG / LEAD** = previous / next row. NULL at the edge unless you give a default.
- **NTILE(n)** = n equal buckets, earlier buckets get the leftovers.
- **Running totals** need `ORDER BY`. Tied rows get the same total unless you add a tie-breaker or `ROWS`.
- You cannot filter on a window function in the same `WHERE`. Use a subquery or CTE.

---

## 📝 Interview Q&A

**Q: ROW_NUMBER vs RANK vs DENSE_RANK?**
For two rows tied for 3rd: `ROW_NUMBER` gives 3 and 4. `RANK` gives 3 and 3, then the next row gets 5. `DENSE_RANK` gives 3 and 3, then the next row gets 4.

**Q: Which function for "top 2 distinct scores"?**
`DENSE_RANK`, then filter `dense_rnk <= 2`.

**Q: Why can't I filter on `ROW_NUMBER() = 1` in WHERE?**
`WHERE` runs before window functions. Wrap the query in a subquery or CTE and filter in the outer query.

**Q: PARTITION BY vs GROUP BY?**
`PARTITION BY` restarts the calculation per group but keeps every row. `GROUP BY` collapses each group into one row.

**Q: How do you get the previous row's value?**
`LAG(column) OVER (ORDER BY ...)`. `LEAD` gets the next row.

**Q: How are 6 rows split by `NTILE(4)`?**
2, 2, 1, 1.

**Q: Why do two tied rows get the same running total?**
The default frame treats tied rows as peers and includes all of them. Add a unique tie-breaker or use `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Window Functions — https://dev.mysql.com/doc/refman/8.0/en/window-functions.html
- GeeksforGeeks Window Functions in SQL — https://www.geeksforgeeks.org/window-functions-in-sql/
