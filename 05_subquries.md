# 05 — Subqueries

> DB used: `college_db` (`departments`, `students`, `courses`, `enrollments`) — same data as File 04.
> A subquery is a `SELECT` nested inside another SQL statement. It can appear in `WHERE`, `SELECT`, `FROM`, or `HAVING`.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Recap of working data

**students:** Aditi(1,dept1,91.50,Hyd), Rahul(2,dept2,78.20,Chennai), Veeraj(3,dept1,88.00,Hyd), Sneha(4,dept1,95.75,Mumbai), Kiran(5,dept2,60.00,Delhi), Meera(6,dept1,NULL,Hyd)
**departments:** 1=CSE, 2=ECE
**courses:** 1=Data Structures(dept1,4cr), 2=Digital Electronics(dept2,3cr), 3=DBMS(dept1,4cr), 4=Robotics(dept2,3cr)
**enrollments:** (1,course1,A), (1,course3,A+), (2,course2,B), (3,course3,A), (4,course1,B+) — Kiran/Meera enrolled nowhere, Robotics has no students

---

## 1. Types of subqueries — quick map

| Type | Returns | Used in |
|------|---------|---------|
| Scalar subquery | A single value (1 row, 1 column) | WHERE, SELECT, HAVING |
| Column/row subquery | Multiple rows, 1 column | WHERE with IN/ANY/ALL |
| Table subquery (derived table) | Multiple rows, multiple columns | FROM |
| Correlated subquery | Re-runs once per outer row, references the outer query | WHERE, SELECT |

---

## 2. Subqueries in WHERE — 10 examples

### 2.1 Syntax
```sql
SELECT columns FROM table_name WHERE column operator (subquery);
```

### 2.2 Examples
```sql
-- 1. Scalar subquery with a comparison operator — students above the college average
SELECT name, marks FROM students WHERE marks > (SELECT AVG(marks) FROM students);

-- 2. Scalar subquery with equality — students matching the single lowest mark
SELECT name FROM students WHERE marks = (SELECT MIN(marks) FROM students);

-- 3. IN with a subquery — students enrolled in at least one course
SELECT name FROM students WHERE student_id IN (SELECT student_id FROM enrollments);

-- 4. NOT IN with a subquery — students enrolled nowhere (careful: NULL gotcha from File 02 applies)
SELECT name FROM students WHERE student_id NOT IN (SELECT student_id FROM enrollments WHERE student_id IS NOT NULL);

-- 5. Subquery filtering on a joined/derived condition — students in a department with more than 1 course
SELECT name FROM students
WHERE department_id IN (
    SELECT department_id FROM courses GROUP BY department_id HAVING COUNT(*) > 1
);

-- 6. Subquery inside a BETWEEN — students scoring within the range of the two lowest marks
SELECT name, marks FROM students
WHERE marks BETWEEN (SELECT MIN(marks) FROM students) AND (SELECT AVG(marks) FROM students);

-- 7. Nested subquery two levels deep — department(s) with the single highest-scoring student
SELECT department_name FROM departments
WHERE department_id = (
    SELECT department_id FROM students
    WHERE marks = (SELECT MAX(marks) FROM students)
);

-- 8. Subquery with IN driven by another WHERE-filtered subquery — students in courses worth 4 credits
SELECT name FROM students WHERE student_id IN (
    SELECT student_id FROM enrollments WHERE course_id IN (
        SELECT course_id FROM courses WHERE credits = 4
    )
);

-- 9. Subquery returning a list used with NOT IN — courses nobody has enrolled in
SELECT course_name FROM courses
WHERE course_id NOT IN (SELECT course_id FROM enrollments WHERE course_id IS NOT NULL);

-- 10. Subquery combined with an aggregate in the outer query — departments where average marks beat the college-wide average
SELECT department_id, AVG(marks) AS dept_avg
FROM students
GROUP BY department_id
HAVING AVG(marks) > (SELECT AVG(marks) FROM students);
```

### 2.3 Points to remember
- A **scalar** subquery (returns exactly one value) can be used with `=`, `>`, `<`, etc.
- A subquery returning **multiple rows** must be used with `IN`, `ANY`, `ALL`, or `EXISTS` — using it with `=` throws a runtime error ("Subquery returns more than 1 row").

---

## 3. Subqueries in SELECT (scalar subqueries as columns) — 10 examples

### 3.1 Syntax
```sql
SELECT column1, (SELECT ... ) AS alias FROM table_name;
```

### 3.2 Examples
```sql
-- 1. Attach the department name to each student without a JOIN
SELECT name,
       (SELECT department_name FROM departments d WHERE d.department_id = s.department_id) AS dept
FROM students s;

-- 2. Show each student's marks alongside the college average
SELECT name, marks, (SELECT AVG(marks) FROM students) AS college_avg FROM students;

-- 3. Difference from the average, computed inline
SELECT name, marks, marks - (SELECT AVG(marks) FROM students) AS diff_from_avg FROM students;

-- 4. Count of enrollments per student, shown as a column (correlated — see Section 5)
SELECT name, (SELECT COUNT(*) FROM enrollments e WHERE e.student_id = s.student_id) AS course_count
FROM students s;

-- 5. Show the highest mark in the student's own department
SELECT name, marks,
       (SELECT MAX(marks) FROM students s2 WHERE s2.department_id = s.department_id) AS dept_top_score
FROM students s;

-- 6. Show total number of courses offered by the student's department
SELECT name,
       (SELECT COUNT(*) FROM courses c WHERE c.department_id = s.department_id) AS dept_course_count
FROM students s;

-- 7. Rank-like column using a scalar subquery — how many students score higher (a manual rank preview)
SELECT name, marks,
       (SELECT COUNT(*) FROM students s2 WHERE s2.marks > s.marks) AS students_ahead
FROM students s;

-- 8. Boolean-style flag column via a subquery with EXISTS-like logic
SELECT name,
       (SELECT COUNT(*) FROM enrollments e WHERE e.student_id = s.student_id) > 0 AS is_enrolled
FROM students s;

-- 9. Latest enrollment date for each student
SELECT name,
       (SELECT MAX(enrollment_date) FROM enrollments e WHERE e.student_id = s.student_id) AS last_enrolled
FROM students s;

-- 10. Show department HOD alongside student — a lookup pattern
SELECT s.name,
       (SELECT hod_name FROM departments d WHERE d.department_id = s.department_id) AS hod
FROM students s;
```

### 3.3 Points to remember
- A subquery placed in the `SELECT` list **must return exactly one value per outer row** — if it can match more than one row, wrap it in an aggregate (`COUNT`, `MAX`, etc.) or it will error at runtime.
- These are functionally similar to a `LEFT JOIN`, but run **once per outer row** — for large tables, an equivalent JOIN is often faster than many small scalar subqueries (worth mentioning as a performance point in interviews).

---

## 4. Subqueries in FROM (derived tables) — a few key examples

### 4.1 Syntax
```sql
SELECT columns FROM (SELECT ... ) AS alias_name;
```
- The subquery must always be aliased in MySQL.

### 4.2 Examples
```sql
-- 1. Pre-aggregate, then filter the aggregated result
SELECT * FROM (
    SELECT department_id, AVG(marks) AS avg_marks FROM students GROUP BY department_id
) AS dept_avgs
WHERE avg_marks > 80;

-- 2. Derived table joined back to the original table
SELECT s.name, d.avg_marks
FROM students s
JOIN (SELECT department_id, AVG(marks) AS avg_marks FROM students GROUP BY department_id) d
  ON s.department_id = d.department_id;

-- 3. Two-step filtering — top scorer per department, computed via a derived max, then matched back
SELECT s.name, s.department_id, s.marks
FROM students s
JOIN (SELECT department_id, MAX(marks) AS top FROM students GROUP BY department_id) m
  ON s.department_id = m.department_id AND s.marks = m.top;
```

### 4.3 Points to remember
- A derived table is fully materialized (conceptually) before the outer query runs against it — useful for "aggregate, then filter the aggregate" logic that HAVING alone sometimes can't express as cleanly.

---

## 5. Correlated Subqueries — 10 examples

### 5.1 What makes a subquery "correlated"
- A **correlated subquery references a column from the outer query** — so it can't run once and be done; MySQL conceptually re-evaluates it for every row the outer query considers.
- Contrast with an **uncorrelated** subquery (everything in Section 2 mostly), which runs once, independent of the outer query.

### 5.2 Syntax
```sql
SELECT columns FROM outer_table o
WHERE condition (SELECT ... FROM inner_table i WHERE i.column = o.column);
```

### 5.3 Examples
```sql
-- 1. Students scoring above their OWN department's average (not the college-wide average)
SELECT name, marks, department_id FROM students s
WHERE marks > (SELECT AVG(marks) FROM students s2 WHERE s2.department_id = s.department_id);

-- 2. Students who are the top scorer within their own department
SELECT name FROM students s
WHERE marks = (SELECT MAX(marks) FROM students s2 WHERE s2.department_id = s.department_id);

-- 3. Courses with above-average enrollment count within their own department
SELECT course_name FROM courses c
WHERE (SELECT COUNT(*) FROM enrollments e WHERE e.course_id = c.course_id) >
      (SELECT AVG(cnt) FROM (
          SELECT COUNT(*) AS cnt FROM enrollments e2
          JOIN courses c2 ON e2.course_id = c2.course_id
          WHERE c2.department_id = c.department_id
          GROUP BY e2.course_id
      ) AS sub);

-- 4. Students with more than one enrollment (correlated COUNT)
SELECT name FROM students s
WHERE (SELECT COUNT(*) FROM enrollments e WHERE e.student_id = s.student_id) > 1;

-- 5. Departments where every course has at least one student (correlated NOT EXISTS pattern, preview of Section 6)
SELECT department_name FROM departments d
WHERE NOT EXISTS (
    SELECT 1 FROM courses c
    WHERE c.department_id = d.department_id
    AND NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.course_id = c.course_id)
);

-- 6. Students enrolled in the SAME course as Aditi (self-referencing correlated pattern)
SELECT DISTINCT s.name FROM students s
JOIN enrollments e ON s.student_id = e.student_id
WHERE e.course_id IN (
    SELECT course_id FROM enrollments e2
    JOIN students s2 ON e2.student_id = s2.student_id
    WHERE s2.name = 'Aditi'
) AND s.name <> 'Aditi';

-- 7. Second-highest mark per department (correlated with two conditions)
SELECT name, department_id, marks FROM students s
WHERE 1 = (
    SELECT COUNT(DISTINCT marks) FROM students s2
    WHERE s2.department_id = s.department_id AND s2.marks > s.marks
);

-- 8. Students whose marks are below the max marks of every OTHER department (correlated + ALL-style logic)
SELECT name FROM students s
WHERE marks < (
    SELECT MAX(marks) FROM students s2 WHERE s2.department_id <> s.department_id
);

-- 9. Courses with zero enrollments (correlated NOT EXISTS)
SELECT course_name FROM courses c
WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.course_id = c.course_id);

-- 10. Running comparison — each student vs the next higher student_id's marks
SELECT s.name, s.marks FROM students s
WHERE s.marks < (
    SELECT marks FROM students s2 WHERE s2.student_id = s.student_id + 1
);
```

### 5.4 Points to remember
- Correlated subqueries are powerful but can be **slow on large tables**, since conceptually they run once per outer row — window functions (File 07) often replace patterns like #7 (Nth highest per group) far more efficiently.
- Recognizing the correlated pattern (inner query referencing the outer alias) is a common "what does this query do" interview question.

---

## 6. EXISTS and NOT EXISTS — 10 examples

### 6.1 Syntax
```sql
SELECT columns FROM table_name o WHERE EXISTS (SELECT 1 FROM other_table i WHERE i.col = o.col);
SELECT columns FROM table_name o WHERE NOT EXISTS (SELECT 1 FROM other_table i WHERE i.col = o.col);
```
- `EXISTS` only cares whether the subquery returns **any rows at all** — it doesn't matter what columns/values are selected inside, which is why `SELECT 1` is the idiomatic convention.

### 6.2 Examples
```sql
-- 1. Students who have at least one enrollment
SELECT name FROM students s WHERE EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id);

-- 2. Students with NO enrollments (the NULL-safe alternative to NOT IN from File 02)
SELECT name FROM students s WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id);

-- 3. Departments that have at least one course
SELECT department_name FROM departments d WHERE EXISTS (SELECT 1 FROM courses c WHERE c.department_id = d.department_id);

-- 4. Courses with zero students (EXISTS version of the earlier example)
SELECT course_name FROM courses c WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.course_id = c.course_id);

-- 5. Students who scored an 'A' in ANY course
SELECT name FROM students s WHERE EXISTS (
    SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id AND e.grade IN ('A', 'A+')
);

-- 6. Departments where NOT every student has marks recorded
SELECT department_name FROM departments d WHERE EXISTS (
    SELECT 1 FROM students s WHERE s.department_id = d.department_id AND s.marks IS NULL
);

-- 7. Students who share a city with at least one other student
SELECT name FROM students s WHERE EXISTS (
    SELECT 1 FROM students s2 WHERE s2.city = s.city AND s2.student_id <> s.student_id
);

-- 8. Courses that belong to a department with more than 5 students (compound correlated condition)
SELECT course_name FROM courses c WHERE EXISTS (
    SELECT 1 FROM students s WHERE s.department_id = c.department_id
    GROUP BY s.department_id HAVING COUNT(*) > 5
);

-- 9. Combine EXISTS with a normal WHERE condition
SELECT name FROM students s
WHERE department_id = 1
AND EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id);

-- 10. Nested EXISTS / NOT EXISTS — the "division" pattern: departments where every course has enrollments
SELECT department_name FROM departments d
WHERE NOT EXISTS (
    SELECT 1 FROM courses c WHERE c.department_id = d.department_id
    AND NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.course_id = c.course_id)
);
```

### 6.3 EXISTS vs IN — why prefer EXISTS
| | IN | EXISTS |
|---|-----|--------|
| NULL in subquery result | `NOT IN` breaks silently (returns 0 rows) — see File 02 | Unaffected by NULLs in the subquery |
| What it checks | Compares actual values | Only checks row existence |
| Typical performance | Fine for small static lists | Often better for large, correlated existence checks — MySQL can stop at the first match |

### 6.4 Interview questions
- Why is `NOT EXISTS` generally safer than `NOT IN`?
- What does `SELECT 1` inside an EXISTS subquery actually do/return, and does the `1` matter?

---

## 7. ANY / SOME — 10 examples

### 7.1 Syntax
```sql
SELECT columns FROM table_name WHERE column operator ANY (subquery);
SELECT columns FROM table_name WHERE column operator SOME (subquery);   -- SOME is just an alias for ANY
```
- `= ANY (...)` behaves like `IN (...)`.
- `> ANY (...)` means "greater than **at least one** value in the list" (i.e., greater than the minimum).

### 7.2 Examples
```sql
-- 1. Equivalent to IN — students in department 1 or 2
SELECT name FROM students WHERE department_id = ANY (SELECT department_id FROM departments);

-- 2. Greater than at least one — students scoring more than at least one ECE student
SELECT name FROM students WHERE marks > ANY (SELECT marks FROM students WHERE department_id = 2);

-- 3. Less than at least one — students scoring less than at least one CSE student
SELECT name FROM students WHERE marks < ANY (SELECT marks FROM students WHERE department_id = 1);

-- 4. ANY with course credits — courses worth more credits than at least one other course
SELECT course_name FROM courses WHERE credits > ANY (SELECT credits FROM courses);

-- 5. Combine ANY with another condition
SELECT name FROM students WHERE department_id = 1 AND marks > ANY (SELECT marks FROM students WHERE department_id = 2);

-- 6. ANY used with <> (not equal to at least one — usually true unless list has exactly one repeated value)
SELECT name FROM students WHERE department_id <> ANY (SELECT department_id FROM departments);

-- 7. Students scoring higher than any Robotics-adjacent department's minimum
SELECT name FROM students WHERE marks > ANY (
    SELECT marks FROM students WHERE department_id IN (SELECT department_id FROM courses WHERE course_name = 'Robotics')
);

-- 8. ANY vs plain MIN — same result, different style
SELECT name FROM students WHERE marks > ANY (SELECT marks FROM students WHERE department_id = 2);
-- equivalent to:
SELECT name FROM students WHERE marks > (SELECT MIN(marks) FROM students WHERE department_id = 2);

-- 9. Courses with credits equal to ANY value in a specific list-producing subquery
SELECT course_name FROM courses WHERE credits = ANY (SELECT credits FROM courses WHERE department_id = 1);

-- 10. ANY combined with NOT — students NOT scoring more than any ECE student (i.e. scoring below everyone)
SELECT name FROM students WHERE NOT (marks > ANY (SELECT marks FROM students WHERE department_id = 2));
```

### 7.3 Points to remember
- `> ANY` = greater than the **minimum** of the list.
- `< ANY` = less than the **maximum** of the list.
- `SOME` and `ANY` are 100% interchangeable in MySQL — `SOME` exists purely as a readability alias.

---

## 8. ALL — 10 examples

### 8.1 Syntax
```sql
SELECT columns FROM table_name WHERE column operator ALL (subquery);
```
- `> ALL` means "greater than **every** value in the list" (i.e., greater than the maximum).

### 8.2 Examples
```sql
-- 1. Students scoring more than every ECE student (higher than the ECE max)
SELECT name FROM students WHERE marks > ALL (SELECT marks FROM students WHERE department_id = 2);

-- 2. Students scoring less than every CSE student (lower than the CSE min)
SELECT name FROM students WHERE marks < ALL (SELECT marks FROM students WHERE department_id = 1);

-- 3. The single top scorer overall, using ALL instead of MAX/subquery equality
SELECT name FROM students WHERE marks >= ALL (SELECT marks FROM students WHERE marks IS NOT NULL);

-- 4. Courses with more credits than every course in another department
SELECT course_name FROM courses WHERE credits > ALL (SELECT credits FROM courses WHERE department_id = 2);

-- 5. Students scoring higher than ALL students in a NOT IN department
SELECT name FROM students WHERE department_id = 1
AND marks > ALL (SELECT marks FROM students WHERE department_id = 2 AND marks IS NOT NULL);

-- 6. ALL vs MAX — same result, different style
SELECT name FROM students WHERE marks > ALL (SELECT marks FROM students WHERE department_id = 2 AND marks IS NOT NULL);
-- equivalent to:
SELECT name FROM students WHERE marks > (SELECT MAX(marks) FROM students WHERE department_id = 2);

-- 7. Departments where every enrolled grade is 'A' or better (a genuine "for all" business rule)
SELECT DISTINCT d.department_name FROM departments d
JOIN students s ON s.department_id = d.department_id
JOIN enrollments e ON e.student_id = s.student_id
WHERE 'A' = ALL (SELECT grade FROM enrollments e2
                  JOIN students s2 ON e2.student_id = s2.student_id
                  WHERE s2.department_id = d.department_id AND e2.grade NOT IN ('A','A+'));

-- 8. ALL with an empty subquery — returns TRUE for every row (a genuine gotcha worth knowing)
SELECT name FROM students WHERE marks > ALL (SELECT marks FROM students WHERE department_id = 99);
-- department 99 doesn't exist, subquery returns 0 rows, so "> ALL (empty set)" is TRUE for every row

-- 9. Combine ALL with IS NOT NULL to avoid NULL-comparison surprises
SELECT name FROM students WHERE marks > ALL (SELECT marks FROM students WHERE department_id = 2 AND marks IS NOT NULL);

-- 10. ALL used for a "strictly the best" check across departments
SELECT name, department_id FROM students s
WHERE marks >= ALL (SELECT marks FROM students s2 WHERE s2.department_id = s.department_id AND s2.marks IS NOT NULL);
```

### 8.3 Gotcha — ALL against an empty subquery is always TRUE
- If the subquery inside `ALL (...)` returns **zero rows**, the whole `ALL` condition evaluates to `TRUE` for every outer row — because "greater than every value in an empty set" is vacuously true. This is a genuinely common interview trick question.
- The mirror gotcha: `ANY (...)` against an empty subquery is always **FALSE**.

### 8.4 Interview questions
- What does `x > ALL (empty subquery)` evaluate to, and why?
- Rewrite `marks > ALL (SELECT marks FROM ... )` using MAX instead. *(`marks > (SELECT MAX(marks) FROM ...)`)*
- Rewrite `marks > ANY (SELECT marks FROM ...)` using MIN instead. *(`marks > (SELECT MIN(marks) FROM ...)`)*

---

## 9. Quick comparison — IN vs ANY vs EXISTS vs JOIN

| Goal | Best tool |
|------|-----------|
| Check membership in a static/small list | `IN` |
| Check "greater/less than at least one" | `ANY` |
| Check "greater/less than every value" | `ALL` |
| Check existence, NULL-safe, often fastest for correlated checks | `EXISTS` |
| Need actual columns from the other table in the output | `JOIN` |

---

## 🧠 Quick Revision

- **Scalar subquery** → 1 value, usable with `=`, `>`, etc. **Multi-row subquery** → must pair with `IN`/`ANY`/`ALL`/`EXISTS`.
- **Correlated subquery** references the outer query's alias — re-evaluated per outer row conceptually; can often be replaced by a window function for performance.
- **EXISTS/NOT EXISTS** — checks row existence only, NULL-safe, preferred over `NOT IN` when NULLs might be present.
- **ANY** — `> ANY` = greater than the minimum; `SOME` is an identical alias.
- **ALL** — `> ALL` = greater than the maximum; **`ALL` against an empty subquery is always TRUE**, `ANY` against an empty subquery is always FALSE.
- Derived tables (subqueries in `FROM`) must always be aliased.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Subqueries — https://dev.mysql.com/doc/refman/8.0/en/subqueries.html
- GeeksforGeeks SQL Subqueries — https://www.geeksforgeeks.org/sql-subquery/

---

## 📝 Interview Q&A — Answered

**Q: Why is `NOT EXISTS` generally safer than `NOT IN`?**
A: `NOT EXISTS` only checks whether any row exists, so it's unaffected by NULLs in the subquery result. `NOT IN` compares actual values with `<>`, and a NULL anywhere in that list silently makes the whole condition return zero rows.

**Q: What does `SELECT 1` inside an EXISTS subquery actually do/return, and does the `1` matter?**
A: `EXISTS` only cares whether the subquery returns *any* row at all — it never looks at the selected values. `SELECT 1` is just a cheap, conventional placeholder; `SELECT *` or any column would behave identically.

**Q: What does `x > ALL (empty subquery)` evaluate to, and why?**
A: `TRUE` for every row — "greater than every value in an empty set" is vacuously true, since there's nothing to fail the comparison against. The mirror case: `ANY` against an empty subquery is always `FALSE`.

**Q: Rewrite `marks > ALL (SELECT marks FROM ...)` using MAX instead.**
A: `marks > (SELECT MAX(marks) FROM ...)`.

**Q: Rewrite `marks > ANY (SELECT marks FROM ...)` using MIN instead.**
A: `marks > (SELECT MIN(marks) FROM ...)`.

**Q: What makes a subquery "correlated"?**
A: It references a column from the outer query, so it can't be evaluated once independently — conceptually, MySQL re-evaluates it for every row the outer query considers, unlike an uncorrelated subquery which runs once.

**Q: A subquery that returns multiple rows — why does using it with `=` throw an error?**
A: `=` expects exactly one value to compare against; a multi-row subquery must instead be paired with `IN`, `ANY`, `ALL`, or `EXISTS`.
