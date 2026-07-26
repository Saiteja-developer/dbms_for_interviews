# 06 — Common Table Expressions (CTEs)

> DB used: `college_db`, extended with a self-referencing `prerequisite_id` column on `courses` — needed to demonstrate recursive CTEs meaningfully.
> A CTE is a named, temporary result set defined with `WITH`, usable only within the query it's attached to.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Schema addition for this file

```sql
ALTER TABLE courses ADD prerequisite_id INT;
ALTER TABLE courses ADD FOREIGN KEY (prerequisite_id) REFERENCES courses(course_id);

INSERT INTO courses (course_name, department_id, credits, prerequisite_id) VALUES
  ('Advanced Databases', 1, 4, 3);   -- requires DBMS (course_id 3)

UPDATE courses SET prerequisite_id = 1 WHERE course_name = 'DBMS';               -- DBMS requires Data Structures
UPDATE courses SET prerequisite_id = 2 WHERE course_name = 'Robotics';           -- Robotics requires Digital Electronics
```

**courses (final state for this file)**
| course_id | course_name | department_id | credits | prerequisite_id |
|-----------|--------------|----------------|---------|-------------------|
| 1 | Data Structures | 1 | 4 | NULL |
| 2 | Digital Electronics | 2 | 3 | NULL |
| 3 | DBMS | 1 | 4 | 1 |
| 4 | Robotics | 2 | 3 | 2 |
| 5 | Advanced Databases | 1 | 4 | 3 |

- `Advanced Databases` → requires `DBMS` → requires `Data Structures` — a 2-level prerequisite chain, exactly the kind of hierarchy recursive CTEs are built for.

---

## 1. WITH (non-recursive CTE) — 8 examples

### 1.1 Syntax
```sql
WITH cte_name AS (
    SELECT ...
)
SELECT ... FROM cte_name;
```
- Think of it as a **named, temporary view** that only exists for the duration of the one query it's attached to.

### 1.2 Examples

**1. Basic CTE — simplify a query that would otherwise need a derived table:**
```sql
WITH dept_avg AS (
    SELECT department_id, AVG(marks) AS avg_marks FROM students GROUP BY department_id
)
SELECT * FROM dept_avg WHERE avg_marks > 80;
```
**Output:** `department_id = 1, avg_marks = 91.75` *(dept 2's 69.10 doesn't clear 80)*

**2. CTE joined back to the original table:**
```sql
WITH dept_avg AS (
    SELECT department_id, AVG(marks) AS avg_marks FROM students GROUP BY department_id
)
SELECT s.name, s.marks, d.avg_marks
FROM students s
JOIN dept_avg d ON s.department_id = d.department_id;
```
**Output:** every dept-1 student (Aditi, Veeraj, Sneha, Meera) paired with `avg_marks = 91.75`; every dept-2 student (Rahul, Kiran) paired with `avg_marks = 69.10`.

**3. Multiple CTEs in one query, defined together:**
```sql
WITH dept_avg AS (
    SELECT department_id, AVG(marks) AS avg_marks FROM students GROUP BY department_id
),
dept_count AS (
    SELECT department_id, COUNT(*) AS student_count FROM students GROUP BY department_id
)
SELECT a.department_id, a.avg_marks, c.student_count
FROM dept_avg a
JOIN dept_count c ON a.department_id = c.department_id;
```
**Output:**
| department_id | avg_marks | student_count |
|------------------|-----------|-------------------|
| 1 | 91.75 | 4 |
| 2 | 69.10 | 2 |

**4. A CTE referencing another CTE defined earlier in the same WITH block:**
```sql
WITH dept_avg AS (
    SELECT department_id, AVG(marks) AS avg_marks FROM students GROUP BY department_id
),
above_college_avg AS (
    SELECT * FROM dept_avg WHERE avg_marks > (SELECT AVG(marks) FROM students)
)
SELECT * FROM above_college_avg;
```
**Output:** `department_id = 1, avg_marks = 91.75` — dept 1 clears the college-wide average of 82.69; dept 2 doesn't.

**5. CTE built from a JOIN, then filtered in the outer query:**
```sql
WITH enrollment_details AS (
    SELECT s.name, c.course_name, e.grade
    FROM students s
    JOIN enrollments e ON s.student_id = e.student_id
    JOIN courses c ON e.course_id = c.course_id
)
SELECT * FROM enrollment_details WHERE grade IN ('A', 'A+');
```
**Output:**
| name | course_name | grade |
|------|--------------|-------|
| Aditi | Data Structures | A |
| Aditi | DBMS | A+ |
| Veeraj | DBMS | A |
*(Rahul's B and Sneha's B+ are filtered out by the outer WHERE.)*

**6. CTE used purely for readability — breaking a long query into named steps:**
```sql
WITH high_scorers AS (
    SELECT student_id, name, marks FROM students WHERE marks > 85
)
SELECT h.name, e.course_name
FROM high_scorers h
JOIN enrollments e ON h.student_id = e.student_id;
-- would be much harder to read as one big nested subquery
```
**Output:**
| name | course_name |
|------|--------------|
| Aditi | Data Structures |
| Aditi | DBMS |
| Veeraj | DBMS |
*(High scorers are Aditi 91.50, Veeraj 88.00, Sneha 95.75 — but Sneha has no enrollment record, so the JOIN drops her from this particular output; she'd still show up if this were a LEFT JOIN instead.)*

**7. CTE that pre-computes a rank-like column (preview of the Window Functions file):**
```sql
WITH ranked AS (
    SELECT name, marks, RANK() OVER (ORDER BY marks DESC) AS rnk FROM students WHERE marks IS NOT NULL
)
SELECT * FROM ranked WHERE rnk <= 3;
```
**Output:** Sneha (95.75, rank 1), Aditi (91.50, rank 2), Veeraj (88.00, rank 3)

**8. CTE used inside an UPDATE — bump marks for underperforming departments:**
```sql
WITH low_dept AS (
    SELECT department_id FROM students GROUP BY department_id HAVING AVG(marks) < 75
)
UPDATE students SET marks = marks + 5
WHERE department_id IN (SELECT department_id FROM low_dept);
```
**Output:** `2 rows affected` — dept 2 (average 69.10) is the only department under 75, so Rahul and Kiran each get +5: Rahul becomes 83.20, Kiran becomes 65.00. Dept 1's 91.75 average means it's untouched.

### 1.3 CTE vs Derived Table vs View
| | CTE | Derived table (subquery in FROM) | View |
|---|-----|-------------------------------------|------|
| Lifespan | One query only | One query only | Permanent, stored in the schema |
| Readability | High — named, can appear before it's used | Lower — nested inline | High, but adds a schema object |
| Can reference itself (recursion) | Yes | No | No |
| Reusable across queries | No | No | Yes |

### 1.4 Interview questions
- What's the main readability advantage of a CTE over a nested subquery?
- Can a CTE be reused across multiple separate queries? *(No — it only lives for the one statement it's attached to.)*
- Can one CTE reference another CTE defined earlier in the same `WITH` block? *(Yes.)*

---

## 2. Recursive CTEs — 8 examples

### 2.1 Syntax
```sql
WITH RECURSIVE cte_name AS (
    -- anchor member (the starting point — runs once)
    SELECT ...

    UNION ALL

    -- recursive member (references cte_name itself — runs repeatedly)
    SELECT ... FROM cte_name JOIN ... 
)
SELECT * FROM cte_name;
```
- The **anchor** query runs first and seeds the result.
- The **recursive** query then repeatedly runs, each time using the *previous* iteration's output as its input, until it produces zero new rows — at which point recursion stops.

### 2.2 Examples

```sql
-- 1. The simplest possible recursive CTE — generate numbers 1 to 10
WITH RECURSIVE numbers AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM numbers WHERE n < 10
)
SELECT * FROM numbers;
-- Output: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10

-- 2. Full prerequisite chain for one specific course (Advanced Databases)
WITH RECURSIVE prereq_chain AS (
    SELECT course_id, course_name, prerequisite_id, 1 AS level
    FROM courses WHERE course_name = 'Advanced Databases'

    UNION ALL

    SELECT c.course_id, c.course_name, c.prerequisite_id, pc.level + 1
    FROM courses c
    JOIN prereq_chain pc ON c.course_id = pc.prerequisite_id
)
SELECT * FROM prereq_chain;
```

**Output for example 2:**
| course_id | course_name | prerequisite_id | level |
|-----------|--------------|-------------------|-------|
| 5 | Advanced Databases | 3 | 1 |
| 3 | DBMS | 1 | 2 |
| 1 | Data Structures | NULL | 3 |

- Row 1 is the anchor (the course we started from).
- Row 2 comes from the first recursive pass (DBMS, because it's course 5's prerequisite).
- Row 3 comes from the second recursive pass (Data Structures, because it's course 3's prerequisite).
- Recursion stops on the third pass because `prerequisite_id` is `NULL` for Data Structures — the JOIN finds nothing more to add.

```sql
-- 3. Prerequisite chain for EVERY course at once (not just one)
WITH RECURSIVE prereq_chain AS (
    SELECT course_id, course_name, prerequisite_id, course_id AS root_course, 1 AS level
    FROM courses

    UNION ALL

    SELECT c.course_id, c.course_name, c.prerequisite_id, pc.root_course, pc.level + 1
    FROM courses c
    JOIN prereq_chain pc ON c.course_id = pc.prerequisite_id
)
SELECT * FROM prereq_chain ORDER BY root_course, level;
```
**Output:** 9 rows total —
- root_course 1 (Data Structures): just itself, level 1 (no prerequisite).
- root_course 2 (Digital Electronics): just itself, level 1.
- root_course 3 (DBMS): DBMS at level 1, Data Structures at level 2.
- root_course 4 (Robotics): Robotics at level 1, Digital Electronics at level 2.
- root_course 5 (Advanced Databases): itself at level 1, DBMS at level 2, Data Structures at level 3.

```sql
-- 4. Count how many levels deep each course's prerequisite chain goes
WITH RECURSIVE depth_calc AS (
    SELECT course_id, course_name, prerequisite_id, 1 AS depth
    FROM courses

    UNION ALL

    SELECT c.course_id, c.course_name, c.prerequisite_id, d.depth + 1
    FROM courses c
    JOIN depth_calc d ON c.prerequisite_id = d.course_id
)
SELECT course_id, MAX(depth) AS chain_depth FROM depth_calc GROUP BY course_id;
```
**Output:**
| course_id | chain_depth |
|-----------|-----------------|
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 2 |
| 5 | 3 |
*(course 5, Advanced Databases, correctly comes out as the deepest at 3 — matching the Advanced Databases → DBMS → Data Structures chain we traced in Example 2. Note this query walks the relationship in the opposite direction from Example 3 — starting from each course and following what depends on it, rather than what it depends on.)*

```sql
-- 5. Generate a sequence of dates (a very common real-world recursive CTE use — a "date spine")
WITH RECURSIVE date_range AS (
    SELECT DATE('2023-06-01') AS d
    UNION ALL
    SELECT d + INTERVAL 1 DAY FROM date_range WHERE d < '2023-06-10'
)
SELECT * FROM date_range;
```
**Output:** 2023-06-01, 2023-06-02, 2023-06-03, ... through 2023-06-10 (10 rows total).

```sql
-- 6. Running total using a recursive CTE over a small row set (illustrative — window functions do this better, see File 07)
WITH RECURSIVE running AS (
    SELECT student_id, marks, marks AS running_total, 1 AS rn
    FROM students WHERE student_id = 1

    UNION ALL

    SELECT s.student_id, s.marks, r.running_total + s.marks, r.rn + 1
    FROM students s
    JOIN running r ON s.student_id = r.student_id + 1
    WHERE s.student_id <= 4
)
SELECT * FROM running;
```
**Output:**
| student_id | marks | running_total | rn |
|---------------|-------|-------------------|----|
| 1 | 91.50 | 91.50 | 1 |
| 2 | 78.20 | 169.70 | 2 |
| 3 | 88.00 | 257.70 | 3 |
| 4 | 95.75 | 353.45 | 4 |
*(A working proof-of-concept, but File 07's `SUM(marks) OVER (ORDER BY student_id)` produces the identical running total in one line, without hand-rolling the recursion — that's the "window functions do this better" point being made here.)*

```sql
-- 7. Building a multiplication table (classic recursive CTE practice pattern)
WITH RECURSIVE mult_table AS (
    SELECT 1 AS n, 5 AS multiplier, 5 AS result
    UNION ALL
    SELECT n + 1, multiplier, (n + 1) * multiplier FROM mult_table WHERE n < 10
)
SELECT * FROM mult_table;
```
**Output:** 10 rows — the 5-times table from 5×1=5 up to 5×10=50 (5, 10, 15, 20, 25, 30, 35, 40, 45, 50).

```sql
-- 8. Guarding against infinite recursion with an explicit level cap (best practice for real code)
WITH RECURSIVE prereq_chain AS (
    SELECT course_id, course_name, prerequisite_id, 1 AS level
    FROM courses WHERE course_name = 'Advanced Databases'

    UNION ALL

    SELECT c.course_id, c.course_name, c.prerequisite_id, pc.level + 1
    FROM courses c
    JOIN prereq_chain pc ON c.course_id = pc.prerequisite_id
    WHERE pc.level < 10   -- safety cap, in case of a circular reference bug in the data
)
SELECT * FROM prereq_chain;
```
**Output:** identical to Example 2's 3-row result (Advanced Databases → DBMS → Data Structures) — the `level < 10` cap never actually triggers here since the real chain is only 3 levels deep. Its value is purely defensive: if the data ever had a circular reference (course A requiring B requiring A), this cap is what stops the query from erroring out at MySQL's much-larger `cte_max_recursion_depth` limit instead.

### 2.3 Points to remember
- The anchor and recursive parts must produce the **same number and type of columns**.
- `UNION ALL` (not `UNION`) is standard here — recursion naturally shouldn't produce duplicate rows in a well-formed hierarchy, and `UNION ALL` avoids the extra de-duplication overhead.
- MySQL has a safety limit, `cte_max_recursion_depth` (default 1000), that stops runaway recursion — this exists specifically to catch accidental infinite loops (e.g. a circular `prerequisite_id` reference).
- Always include a stopping condition (`WHERE ... < some_limit`, or a natural NULL/boundary check) — an infinite/circular hierarchy in real data (a data bug) can otherwise spin until it hits the recursion limit and errors out.

### 2.4 Interview questions
- What are the two parts of a recursive CTE, and what does each do?
- Why is `UNION ALL` typically used instead of `UNION` in a recursive CTE?
- What happens if the recursive part never produces a stopping condition (circular data)?
- Give a real-world use case for a recursive CTE. *(Org charts/manager hierarchies, course prerequisite chains, bill-of-materials/parts-within-parts, generating date/number sequences.)*

---

## 🧠 Quick Revision

- **CTE (`WITH`)** — named temporary result set, scoped to one query; improves readability over deeply nested subqueries; can reference an earlier CTE in the same block.
- CTE vs derived table: same lifespan, but CTEs are named upfront and (uniquely) support recursion.
- CTE vs view: CTE is single-query-only and unstored; a view is permanent and reusable.
- **Recursive CTE** = anchor query + `UNION ALL` + recursive query referencing itself; stops when the recursive part returns zero new rows.
- Real uses: hierarchies (prerequisites, org charts), generating number/date sequences, running totals (though window functions are usually a better fit).
- Always give a recursive CTE a stopping condition — MySQL's `cte_max_recursion_depth` (default 1000) is a safety net, not a substitute for one.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — WITH (Common Table Expressions) — https://dev.mysql.com/doc/refman/8.0/en/with.html
- GeeksforGeeks SQL CTE — https://www.geeksforgeeks.org/cte-in-sql/

---

## 📝 Interview Q&A — Answered

**Q: What's the main readability advantage of a CTE over a nested subquery?**
A: A CTE is named upfront and read top-to-bottom, like a sequence of labeled steps — a deeply nested subquery has to be read inside-out, which gets hard to trace as complexity grows.

**Q: Can a CTE be reused across multiple separate queries?**
A: No — it only lives for the single statement it's attached to, unlike a VIEW, which is a permanent, reusable schema object.

**Q: Can one CTE reference another CTE defined earlier in the same `WITH` block?**
A: Yes.

**Q: What are the two parts of a recursive CTE, and what does each do?**
A: The anchor member seeds the initial result (runs once); the recursive member references the CTE itself and re-runs repeatedly, using the previous iteration's output as input, until it returns zero new rows.

**Q: Why is `UNION ALL` typically used instead of `UNION` in a recursive CTE?**
A: A well-formed hierarchy naturally shouldn't produce duplicate rows during recursion, so `UNION ALL` avoids the unnecessary de-duplication overhead that plain `UNION` would add.

**Q: What happens if the recursive part never produces a stopping condition (circular data)?**
A: It keeps recursing until MySQL's `cte_max_recursion_depth` safety limit (default 1000) is hit, at which point it errors out rather than looping forever.

**Q: Give a real-world use case for a recursive CTE.**
A: Org charts/manager hierarchies, course prerequisite chains, bill-of-materials (parts within parts), or generating a sequence of numbers/dates.
