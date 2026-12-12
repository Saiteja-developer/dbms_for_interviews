# 06 — Common Table Expressions (CTEs)

> **Database:** `college_db`. We add a course with a prerequisite so recursive CTEs have something real to walk through.
> **A CTE** is a named, temporary result defined with `WITH`. It lives only for the one query it is attached to. Needs **MySQL 8.0+**.
> **Format:** every example = **Question → Query → Output → Why**. Outputs were checked by running the queries.
> 🎯 = asked a lot in interviews. 💼 = habit for real jobs.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Setup

```sql
ALTER TABLE courses ADD prerequisite_id INT;
ALTER TABLE courses ADD FOREIGN KEY (prerequisite_id) REFERENCES courses(course_id);

INSERT INTO courses (course_name, department_id, credits, prerequisite_id)
VALUES ('Advanced Databases', 1, 4, 3);                       -- needs DBMS

UPDATE courses SET prerequisite_id = 1 WHERE course_name = 'DBMS';       -- DBMS needs Data Structures
UPDATE courses SET prerequisite_id = 2 WHERE course_name = 'Robotics';   -- Robotics needs Digital Electronics
```

| course_id | course_name | prerequisite_id |
|---:|---|---:|
| 1 | Data Structures | NULL |
| 2 | Digital Electronics | NULL |
| 3 | DBMS | 1 |
| 4 | Robotics | 2 |
| 5 | Advanced Databases | 3 |

Chain: **Advanced Databases → DBMS → Data Structures**. A table that points to itself like this is exactly what recursive CTEs are for.
The `students` and `enrollments` data is the same as in File 04.

---

## 1. WITH — a normal (non-recursive) CTE

```sql
WITH cte_name AS (
    SELECT ...
)
SELECT ... FROM cte_name;
```
Think of it as **a name you give to a sub-result**, so the main query reads top to bottom instead of inside-out.

### Example 1 — the basic idea
**Question:** Which departments have an average above 80?
```sql
WITH dept_avg AS (
    SELECT department_id, AVG(marks) AS avg_marks
    FROM students
    GROUP BY department_id
)
SELECT * FROM dept_avg WHERE avg_marks > 80;
```
**Output:** `department_id = 1`, `avg_marks = 91.75`

**Why:** the CTE builds one row per department. The final query filters it. A derived table in `FROM` gives the same result, but the CTE is easier to read.

### Example 2 — two CTEs in one query
**Question:** For each department, show the average marks and the student count.
```sql
WITH dept_avg AS (
    SELECT department_id, AVG(marks) AS avg_marks FROM students GROUP BY department_id
),
dept_count AS (
    SELECT department_id, COUNT(*) AS student_count FROM students GROUP BY department_id
)
SELECT a.department_id, ROUND(a.avg_marks, 2) AS avg_marks, c.student_count
FROM dept_avg a
JOIN dept_count c ON a.department_id = c.department_id
ORDER BY a.department_id;
```
| department_id | avg_marks | student_count |
|---:|---:|---:|
| 1 | 91.75 | 4 |
| 2 | 69.10 | 2 |

**Why:** write `WITH` once, then separate the CTEs with a comma.

### Example 3 — one CTE using an earlier one
**Question:** Which departments beat the college-wide average?
```sql
WITH dept_avg AS (
    SELECT department_id, AVG(marks) AS avg_marks FROM students GROUP BY department_id
),
above_college AS (
    SELECT * FROM dept_avg WHERE avg_marks > (SELECT AVG(marks) FROM students)
)
SELECT * FROM above_college;
```
**Output:** `department_id = 1`, `avg_marks = 91.75`

**Why:** a CTE can use any CTE written **before** it in the same `WITH`. Steps read like a recipe: build, then filter.

### Example 4 — 💼 CTE to make a long query readable
**Question:** Who got an A or A+, and in which course?
```sql
WITH enrollment_details AS (
    SELECT s.name, c.course_name, e.grade
    FROM students s
    JOIN enrollments e ON s.student_id = e.student_id
    JOIN courses c     ON e.course_id  = c.course_id
)
SELECT * FROM enrollment_details
WHERE grade IN ('A', 'A+')
ORDER BY name, grade;
```
| name | course_name | grade |
|---|---|---|
| Aditi | Data Structures | A |
| Aditi | DBMS | A+ |
| Veeraj | DBMS | A |

**Why:** the messy 3-table join is named once. The main query is then one simple filter.

> 💼 **At work:** use CTEs to split a big report query into named steps ("clean data", "totals", "final"). The next person can read each step on its own.

### CTE, derived table, view

| Thing | How it differs |
|---|---|
| **CTE** | A named result that lives for one query only, and the only one of the three that can call itself (recursion). |
| **Derived table** | An unnamed subquery written inside `FROM`, it also lives for one query only and cannot call itself. |
| **View** | A saved query stored in the database that any query can reuse later (File 10). |

---

## 2. 🎯 Recursive CTE — a query that calls itself

```sql
WITH RECURSIVE cte_name AS (
    SELECT ...                          -- 1. ANCHOR: the starting rows (runs once)
    UNION ALL
    SELECT ... FROM cte_name ...        -- 2. RECURSIVE part: uses the previous round's rows
)
SELECT * FROM cte_name;
```
**How it runs:** the anchor makes the first rows. The recursive part runs again and again, each time on the rows from the previous round. It **stops when a round returns no rows at all**.

### Example 1 — the simplest one: count 1 to 5
**Question:** Generate the numbers 1 to 5.
```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS n                              -- anchor
    UNION ALL
    SELECT n + 1 FROM numbers WHERE n < 5      -- recursive part, stops at 5
)
SELECT * FROM numbers;
```
**Output:** 1, 2, 3, 4, 5

**Why:** round 1 gives 1 → round 2 gives 2 → ... → at n = 5 the `WHERE n < 5` finds nothing, so it stops.

### Example 2 — 🎯 follow a chain (prerequisites)
**Question:** What must a student finish before taking Advanced Databases?
```sql
WITH RECURSIVE chain AS (
    SELECT course_id, course_name, prerequisite_id, 1 AS level
    FROM courses WHERE course_name = 'Advanced Databases'

    UNION ALL

    SELECT c.course_id, c.course_name, c.prerequisite_id, ch.level + 1
    FROM courses c
    JOIN chain ch ON c.course_id = ch.prerequisite_id
)
SELECT * FROM chain;
```
| course_id | course_name | prerequisite_id | level |
|---:|---|---:|---:|
| 5 | Advanced Databases | 3 | 1 |
| 3 | DBMS | 1 | 2 |
| 1 | Data Structures | NULL | 3 |

**Why:**
- The anchor gives course 5.
- Round 2 finds the course whose id equals course 5's `prerequisite_id` → DBMS.
- Round 3 finds the one after that → Data Structures.
- Data Structures has `NULL` as its prerequisite, so the join finds nothing and it stops.

> Real uses: org charts (employee → manager → manager's manager), category trees, parts inside parts (bill of materials).

### Example 3 — how deep is each course's chain?
**Question:** How many levels does each course's prerequisite chain have (counting the course itself)?
```sql
WITH RECURSIVE chain AS (
    SELECT course_id AS root, course_id, prerequisite_id, 1 AS level
    FROM courses

    UNION ALL

    SELECT ch.root, c.course_id, c.prerequisite_id, ch.level + 1
    FROM courses c
    JOIN chain ch ON c.course_id = ch.prerequisite_id
)
SELECT root AS course_id, MAX(level) AS chain_levels
FROM chain GROUP BY root ORDER BY root;
```
| course_id | chain_levels |
|---:|---:|
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 2 |
| 5 | 3 |

**Why:** `root` remembers which course we started from. The same walk as Example 2 runs for every course at once.

### Example 4 — 💼 a date list (a "date spine")
**Question:** Give me one row for each day from 1 to 5 June 2023, even for days with no data.
```sql
WITH RECURSIVE days AS (
    SELECT DATE('2023-06-01') AS d
    UNION ALL
    SELECT d + INTERVAL 1 DAY FROM days WHERE d < '2023-06-05'
)
SELECT * FROM days;
```
**Output:** 2023-06-01, 2023-06-02, 2023-06-03, 2023-06-04, 2023-06-05

**Why:** LEFT JOIN this list to your sales or attendance table to show days with zero activity. A plain `GROUP BY` would skip those days.

### Rules for recursive CTEs
- The anchor and the recursive part must return the **same number of columns** with matching types.
- Use `UNION ALL`. It skips the extra duplicate check, and a healthy hierarchy has no duplicates anyway.
- 🎯 **Always add a stop.** Without one, circular data (A needs B, B needs A) loops until MySQL hits `cte_max_recursion_depth` (default **1000**) and raises an error. Add a limit such as `WHERE level < 10`.

---

## 3. Practice

**Q1.** For students scoring above the class average, show how many courses each is enrolled in (use a CTE).
**Q2.** Generate the numbers 1 to 10 and keep only the even ones.

<details>
<summary>Answers</summary>

```sql
-- Q1 → Aditi 2, Veeraj 1, Sneha 1
WITH above_avg AS (
    SELECT student_id, name FROM students
    WHERE marks > (SELECT AVG(marks) FROM students)
)
SELECT a.name, COUNT(e.enroll_id) AS courses
FROM above_avg a
LEFT JOIN enrollments e ON a.student_id = e.student_id
GROUP BY a.student_id, a.name
ORDER BY a.student_id;

-- Q2 → 2, 4, 6, 8, 10
WITH RECURSIVE n AS (
    SELECT 1 AS x UNION ALL SELECT x + 1 FROM n WHERE x < 10
)
SELECT x FROM n WHERE x % 2 = 0;
```
</details>

---

## 🧠 Quick Revision

- **CTE** = `WITH name AS (query)`. A named temporary result for one statement, used to make queries readable.
- Several CTEs: one `WITH`, separated by commas. A CTE can use earlier ones.
- **Recursive CTE** = anchor + `UNION ALL` + a part that refers to the CTE itself. It stops when a round returns no rows.
- Typical uses: hierarchies (prerequisites, org charts), number and date lists.
- Always limit recursion (`WHERE level < N`). The default safety cap is `cte_max_recursion_depth = 1000`.

---

## 📝 Interview Q&A

**Q: Why use a CTE instead of a nested subquery?**
It is named and read top to bottom, like steps in a recipe. A nested subquery has to be read inside-out.

**Q: Can a CTE be reused in another query?**
No. It exists only for the one statement it belongs to. A view is the reusable version.

**Q: What are the two parts of a recursive CTE?**
The anchor gives the starting rows. The recursive part refers to the CTE itself and runs again on the previous round's rows until a round returns no rows.

**Q: Why `UNION ALL` and not `UNION`?**
A normal hierarchy has no duplicate rows, so `UNION ALL` avoids the extra de-duplication work.

**Q: What if the data is circular?**
The recursion never ends on its own. MySQL stops it with an error at `cte_max_recursion_depth` (default 1000). A level cap in the query avoids this.

**Q: Real use case for a recursive CTE?**
Org charts, category trees, course prerequisites, bill of materials, and generating number or date lists.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — WITH (Common Table Expressions) — https://dev.mysql.com/doc/refman/8.0/en/with.html
- GeeksforGeeks CTE in SQL — https://www.geeksforgeeks.org/cte-in-sql/
