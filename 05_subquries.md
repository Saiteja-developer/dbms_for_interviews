# 05 — Subqueries

> **Database:** `college_db` (`departments`, `students`, `courses`, `enrollments`), same data as File 04.
> **A subquery** is a `SELECT` inside another statement. It can sit in `WHERE`, `SELECT`, `FROM` or `HAVING`.
> **Format:** every example = **Question → Query → Output → Why**. Outputs were checked by running the queries.
> 🎯 = asked a lot in interviews. 💼 = habit for real jobs.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Data reminder

| Table | Rows |
|---|---|
| `students` | Aditi(dept 1, 91.50, Hyd), Rahul(2, 78.20, Chennai), Veeraj(1, 88.00, Hyd), Sneha(1, 95.75, Mumbai), Kiran(2, 60.00, Delhi), Meera(1, **NULL**, Hyd) |
| `departments` | 1 = CSE, 2 = ECE |
| `courses` | 1 Data Structures (dept 1), 2 Digital Electronics (dept 2), 3 DBMS (dept 1), 4 Robotics (dept 2) |
| `enrollments` | (Aditi, DS, A), (Aditi, DBMS, A+), (Rahul, DE, B), (Veeraj, DBMS, A), (Sneha, DS, B+) |

## 1. Types of subquery

| Type | What it returns and where it is used |
|---|---|
| Scalar subquery | One value (1 row, 1 column), used with `=`, `>`, `<` in WHERE, SELECT or HAVING. |
| Multi-row subquery | One column with many rows, used with `IN`, `ANY`, `ALL` or `EXISTS`. |
| Derived table | A full table (many rows and columns), used in the `FROM` clause and always given an alias. |
| Correlated subquery | A subquery that uses a column of the outer query, so it is re-evaluated for each outer row. |

---

## 2. Subquery in WHERE

### Example 1 — scalar subquery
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

**Why:** the inner query runs once and gives 82.69. The outer query then uses it as a plain number.
> A scalar subquery must return **one** value. If it returns more, MySQL gives `ERROR 1242: Subquery returns more than 1 row`. Use `IN` / `ANY` / `ALL` for many rows.

### Example 2 — IN
**Question:** Which students are enrolled in at least one course?
```sql
SELECT name FROM students
WHERE student_id IN (SELECT student_id FROM enrollments);
```
**Output:** Aditi, Rahul, Veeraj, Sneha

### Example 3 — a subquery inside a subquery
**Question:** Which department has the top-scoring student?
```sql
SELECT department_name FROM departments
WHERE department_id = (
    SELECT department_id FROM students
    WHERE marks = (SELECT MAX(marks) FROM students)
);
```
**Output:** CSE

**Why:** read it inside-out. Highest marks is 95.75 → that student is Sneha → her department is 1 → CSE.
> If two students tied for the top in different departments, the middle query would return 2 rows and cause the error from Example 1. Use `IN` instead of `=` when that can happen.

---

## 3. Subquery in SELECT (one value per row)

**Question:** Show each student with the number of courses they have taken.
```sql
SELECT name,
       (SELECT COUNT(*) FROM enrollments e WHERE e.student_id = s.student_id) AS course_count
FROM students s
ORDER BY student_id;
```
| name | course_count |
|---|---:|
| Aditi | 2 |
| Rahul | 1 |
| Veeraj | 1 |
| Sneha | 1 |
| Kiran | 0 |
| Meera | 0 |

**Why:** the inner query runs for each student. It uses `s.student_id` from the outer query, so it is a **correlated** subquery. Kiran and Meera get a real 0 (a LEFT JOIN with `COUNT(*)` would give 1, see File 04).
> 💼 **At work:** a subquery in SELECT runs once per row. On big tables a JOIN with `GROUP BY` is usually faster. A SELECT subquery must return **exactly one value** per row.

---

## 4. Subquery in FROM (derived table)

**Question:** Show every student next to their department's average marks.
```sql
SELECT s.name, s.marks, ROUND(d.avg_marks, 2) AS dept_avg
FROM students s
JOIN (SELECT department_id, AVG(marks) AS avg_marks
      FROM students GROUP BY department_id) d
  ON s.department_id = d.department_id
ORDER BY s.student_id;
```
| name | marks | dept_avg |
|---|---:|---:|
| Aditi | 91.50 | 91.75 |
| Rahul | 78.20 | 69.10 |
| Veeraj | 88.00 | 91.75 |
| Sneha | 95.75 | 91.75 |
| Kiran | 60.00 | 69.10 |
| Meera | NULL | 91.75 |

**Why:** the inner query builds a small table first (one row per department). Then it is joined like any other table.
> A derived table **must have an alias** (`d` here), or MySQL gives an error. (File 06 shows the cleaner `WITH` version.)

---

## 5. 🎯 Correlated subqueries

**Idea:** the inner query uses a column of the outer query (`s.department_id`), so it is re-run for every outer row.

### Example 1 — compare with your own group
**Question:** Which students scored above their own department's average?
```sql
SELECT name, marks FROM students s
WHERE marks > (SELECT AVG(marks) FROM students s2 WHERE s2.department_id = s.department_id)
ORDER BY student_id;
```
| name | marks |
|---|---:|
| Rahul | 78.20 |
| Sneha | 95.75 |

**Why:** CSE average is 91.75, so only Sneha beats it. ECE average is 69.10, so Rahul beats it. Aditi (91.50) beats the college average but not her own department's.

### Example 2 — top scorer in each department
**Question:** Who is the top scorer in each department?
```sql
SELECT name, department_id FROM students s
WHERE marks = (SELECT MAX(marks) FROM students s2 WHERE s2.department_id = s.department_id)
ORDER BY student_id;
```
**Output:** Rahul (dept 2), Sneha (dept 1)

### Example 3 — 🎯 second-highest marks in each department
**Question:** Who has the second-highest marks in each department?
```sql
SELECT name, department_id, marks FROM students s
WHERE 1 = (SELECT COUNT(DISTINCT marks) FROM students s2
           WHERE s2.department_id = s.department_id AND s2.marks > s.marks)
ORDER BY student_id;
```
| name | department_id | marks |
|---|---:|---:|
| Aditi | 1 | 91.50 |
| Kiran | 2 | 60.00 |

**Why:** for each student, count the **distinct** marks higher than theirs in the same department. If exactly 1 is higher, they are second. Use `N-1` for the Nth highest.
> 💼 **At work:** correlated subqueries run once per row, so they are slow on big tables. Window functions (File 07) do "top N per group" better.

---

## 6. 🎯 EXISTS and NOT EXISTS

**Idea:** `EXISTS (subquery)` is TRUE if the subquery returns **at least one row**. It never looks at the values, so `SELECT 1` is just a convention.

### Example 1 — EXISTS
**Question:** Which students got an A or A+ in any course?
```sql
SELECT name FROM students s
WHERE EXISTS (SELECT 1 FROM enrollments e
              WHERE e.student_id = s.student_id AND e.grade IN ('A', 'A+'));
```
**Output:** Aditi, Veeraj

### Example 2 — NOT EXISTS (the safe way to say "has none")
**Question:** Which students are enrolled in nothing?
```sql
SELECT name FROM students s
WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id);
```
**Output:** Kiran, Meera

**Why:** `NOT EXISTS` is never fooled by NULLs, unlike `NOT IN` (File 02). Courses nobody took: same pattern on `courses` gives Robotics.

### Example 3 — 🎯 "for every" (the double NOT EXISTS)
**Question:** Which departments have students enrolled in **every** one of their courses?
```sql
SELECT department_name FROM departments d
WHERE NOT EXISTS (
    SELECT 1 FROM courses c
    WHERE c.department_id = d.department_id
      AND NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.course_id = c.course_id)
);
```
**Output:** CSE

**Why:** read it as "no course of this department exists that has no enrollment".
- CSE: Data Structures and DBMS both have students → CSE passes.
- ECE: Robotics has none → ECE is dropped.

| IN | EXISTS |
|---|---|
| `NOT IN` returns nothing at all if the subquery list contains a NULL. | `NOT EXISTS` is not affected by NULLs in the subquery. |
| `IN` compares actual values, so it suits small fixed lists. | `EXISTS` only checks that a row exists, so MySQL can stop at the first match. |

---

## 7. ANY and ALL

| Written as | Means the same as |
|---|---|
| `x > ANY (subquery)` | `x > (SELECT MIN(...))` : bigger than **at least one** value. |
| `x < ANY (subquery)` | `x < (SELECT MAX(...))` : smaller than **at least one** value. |
| `x > ALL (subquery)` | `x > (SELECT MAX(...))` : bigger than **every** value. |
| `x < ALL (subquery)` | `x < (SELECT MIN(...))` : smaller than **every** value. |
| `x = ANY (subquery)` | the same as `x IN (subquery)`. |
| `x <> ALL (subquery)` | the same as `x NOT IN (subquery)`. |

`SOME` is another name for `ANY`.

### Example 1 — ANY
**Question:** Which students scored more than at least one ECE student?
```sql
SELECT name FROM students
WHERE marks > ANY (SELECT marks FROM students WHERE department_id = 2);
```
**Output:** Aditi, Rahul, Veeraj, Sneha

**Why:** the lowest ECE mark is 60.00 (Kiran), so anyone above 60 qualifies.

### Example 2 — ALL
**Question:** Which students scored more than every ECE student?
```sql
SELECT name FROM students
WHERE marks > ALL (SELECT marks FROM students WHERE department_id = 2);
```
**Output:** Aditi, Veeraj, Sneha

**Why:** they must beat the highest ECE mark, 78.20 (Rahul).

### Example 3 — 🎯 ALL and NULL
**Question:** Who scored at least as much as every CSE student (the CSE topper)?
```sql
SELECT name FROM students
WHERE marks >= ALL (SELECT marks FROM students WHERE department_id = 1);
```
**Output:** *(0 rows)* ❌ — we expected Sneha.

**Why:** the CSE list contains Meera's NULL. `95.75 >= NULL` is UNKNOWN, so no row can be TRUE. Fix: filter the NULL out.
```sql
SELECT name FROM students
WHERE marks >= ALL (SELECT marks FROM students WHERE department_id = 1 AND marks IS NOT NULL);
```
**Output:** Sneha

### Example 4 — 🎯 ALL on an empty list
**Question:** What does `marks > ALL (...)` return when the subquery finds no rows?
```sql
SELECT name FROM students
WHERE marks > ALL (SELECT marks FROM students WHERE department_id = 99);   -- no such department
```
**Output:** every row

**Why:** "bigger than every value in an empty list" is TRUE, because nothing can fail the test. The mirror case: `ANY` over an empty list is always FALSE.

---

## 8. Which tool to use?

| Goal | Best choice |
|---|---|
| Compare with one calculated value | Scalar subquery (`marks > (SELECT AVG(...))`) |
| Match against a small list | `IN` |
| Check "has / has no matching row" | `EXISTS` / `NOT EXISTS` |
| Compare with "at least one" or "every" value | `ANY` / `ALL` |
| Compare each row with its own group | Correlated subquery (or a window function) |
| Need columns from the other table in the output | `JOIN` |

---

## 9. 🎯 Interview drill — "What does this return?"

**D1.** `SELECT name FROM students WHERE marks > (SELECT marks FROM students WHERE department_id = 2);`
**D2.** `SELECT name FROM students WHERE student_id NOT IN (SELECT student_id FROM enrollments);` — what if one enrollment row had `student_id = NULL`?
**D3.** `SELECT (SELECT MAX(marks) FROM students WHERE department_id = 99);`
**D4.** `SELECT name FROM students WHERE marks > ALL (SELECT marks FROM students WHERE department_id = 99);`

<details>
<summary>Answers</summary>

| # | Answer | Why |
|---|---|---|
| D1 | **Error 1242** | The subquery returns 2 rows (Rahul and Kiran), but `>` needs one value. |
| D2 | Normally Kiran, Meera. With a NULL `student_id` in `enrollments`: **0 rows** | The NULL makes every `NOT IN` check UNKNOWN. Use `NOT EXISTS`. |
| D3 | **NULL** | A scalar subquery that finds no rows returns NULL, not an error. |
| D4 | **Every row** | `ALL` over an empty list is TRUE. |

</details>

---

## 10. Practice

**Q1.** Which courses have more than 1 enrollment?
**Q2.** Which students scored more than Rahul?
**Q3.** Who has the second-highest marks in the whole class?

<details>
<summary>Answers</summary>

```sql
-- Q1 → Data Structures, DBMS
SELECT course_name FROM courses c
WHERE (SELECT COUNT(*) FROM enrollments e WHERE e.course_id = c.course_id) > 1;

-- Q2 → Aditi, Veeraj, Sneha
SELECT name FROM students WHERE marks > (SELECT marks FROM students WHERE name = 'Rahul');

-- Q3 → Aditi
SELECT name FROM students
WHERE marks = (SELECT MAX(marks) FROM students
               WHERE marks < (SELECT MAX(marks) FROM students));
```
</details>

---

## 🧠 Quick Revision

- **Scalar** subquery returns 1 value. A multi-row result needs `IN` / `ANY` / `ALL` / `EXISTS`, or you get error 1242.
- **Derived table** (subquery in `FROM`) must have an alias.
- **Correlated** subquery uses the outer row's column and runs once per row. It is slow on big tables, so prefer window functions or JOINs.
- **`EXISTS` / `NOT EXISTS`** only check that a row exists. They are NULL-safe, so use `NOT EXISTS` instead of `NOT IN`.
- **`> ANY`** = more than the minimum. **`> ALL`** = more than the maximum.
- **ALL traps:** a NULL in the list makes it never TRUE. An empty list makes it always TRUE.

---

## 📝 Interview Q&A

**Q: Why is `NOT EXISTS` safer than `NOT IN`?**
A NULL in the `NOT IN` list makes the whole check UNKNOWN, so you get no rows. `NOT EXISTS` only checks whether a row exists, so NULLs cannot break it.

**Q: What makes a subquery correlated?**
It uses a column from the outer query, so it must be re-evaluated for every outer row. An uncorrelated one runs once.

**Q: Why does `=` with a multi-row subquery fail?**
`=` needs exactly one value. Use `IN`, `ANY`, `ALL` or `EXISTS`.

**Q: What does `x > ALL (empty subquery)` return?**
TRUE for every row, because nothing in an empty list can make the comparison fail. `ANY` over an empty list is FALSE.

**Q: Rewrite `marks > ALL (...)` and `marks > ANY (...)` using MAX / MIN.**
`marks > (SELECT MAX(marks) ...)` and `marks > (SELECT MIN(marks) ...)`.

**Q: Why must a derived table have an alias?**
MySQL needs a name to refer to its columns in the outer query.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Subqueries — https://dev.mysql.com/doc/refman/8.0/en/subqueries.html
- GeeksforGeeks SQL Subquery — https://www.geeksforgeeks.org/sql-subquery/
