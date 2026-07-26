# 04 — JOINs

> DB used: `college_db`, now extended with `courses` and `enrollments` — this is where multi-table queries actually start mattering.
> Every JOIN type below shows the exact SQL, then the exact resulting output table, computed by hand from our sample data — so you can see precisely what each JOIN does, row by row.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Extending the schema

```sql
CREATE TABLE courses (
    course_id     INT PRIMARY KEY AUTO_INCREMENT,
    course_name   VARCHAR(50) NOT NULL,
    department_id INT,
    credits       INT,
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);

CREATE TABLE enrollments (
    enroll_id       INT PRIMARY KEY AUTO_INCREMENT,
    student_id      INT,
    course_id       INT,
    enrollment_date DATE,
    grade           VARCHAR(2),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id)  REFERENCES courses(course_id)
);
```

```sql
INSERT INTO courses (course_name, department_id, credits) VALUES
  ('Data Structures', 1, 4),
  ('Digital Electronics', 2, 3),
  ('DBMS', 1, 4),
  ('Robotics', 2, 3);

INSERT INTO enrollments (student_id, course_id, enrollment_date, grade) VALUES
  (1, 1, '2023-08-01', 'A'),
  (1, 3, '2023-08-01', 'A+'),
  (2, 2, '2023-08-02', 'B'),
  (3, 3, '2022-08-05', 'A'),
  (4, 1, '2023-08-03', 'B+');
```

## 0.1 All base tables, for reference

**departments**
| department_id | department_name |
|----------------|------------------|
| 1 | CSE |
| 2 | ECE |

**students**
| student_id | name | department_id | marks | city |
|-----------:|------|----------------|-------|------|
| 1 | Aditi | 1 | 91.50 | Hyderabad |
| 2 | Rahul | 2 | 78.20 | Chennai |
| 3 | Veeraj | 1 | 88.00 | Hyderabad |
| 4 | Sneha | 1 | 95.75 | Mumbai |
| 5 | Kiran | 2 | 60.00 | Delhi |
| 6 | Meera | 1 | NULL | Hyderabad |

**courses**
| course_id | course_name | department_id | credits |
|-----------|--------------|----------------|---------|
| 1 | Data Structures | 1 | 4 |
| 2 | Digital Electronics | 2 | 3 |
| 3 | DBMS | 1 | 4 |
| 4 | Robotics | 2 | 3 |

**enrollments**
| enroll_id | student_id | course_id | enrollment_date | grade |
|-----------|------------|-----------|-------------------|-------|
| 1 | 1 | 1 | 2023-08-01 | A |
| 2 | 1 | 3 | 2023-08-01 | A+ |
| 3 | 2 | 2 | 2023-08-02 | B |
| 4 | 3 | 3 | 2022-08-05 | A |
| 5 | 4 | 1 | 2023-08-03 | B+ |

**Notice, before we even write a JOIN:**
- Kiran (5) and Meera (6) have **no rows** in `enrollments`.
- Robotics (course_id 4) has **no rows** in `enrollments` either.
- These "unmatched" rows are exactly what tells INNER JOIN apart from LEFT/RIGHT JOIN below.

---

## 1. Why JOINs exist

- Data is split across tables on purpose (this is **normalization**, covered fully in the DBMS file) — a student's name shouldn't be repeated in every enrollment row.
- A JOIN temporarily stitches rows from two (or more) tables together, matching them on a shared column — usually a foreign key.
- Without JOIN, you'd need subqueries and multiple round-trips to combine related data — JOIN does it in one query, one pass.

---

## 2. INNER JOIN — only matching rows from both sides

### 2.1 Syntax
```sql
SELECT columns
FROM table1
INNER JOIN table2 ON table1.column = table2.column;
```
- `INNER` is optional — plain `JOIN` means `INNER JOIN` in MySQL.

### 2.2 Example
```sql
SELECT s.name, c.course_name, e.grade
FROM students s
INNER JOIN enrollments e ON s.student_id = e.student_id
INNER JOIN courses c ON e.course_id = c.course_id;
```

### 2.3 Output
| name | course_name | grade |
|------|--------------|-------|
| Aditi | Data Structures | A |
| Aditi | DBMS | A+ |
| Rahul | Digital Electronics | B |
| Veeraj | DBMS | A |
| Sneha | Data Structures | B+ |

- **5 rows** — only students who have an actual enrollment, only courses that have an actual student.
- **Kiran, Meera, and Robotics are completely absent** — INNER JOIN drops anything without a match on both sides.
- Aditi appears **twice** because she has two enrollment rows — a JOIN naturally produces one output row per matching pair, so a student with multiple enrollments will repeat.

---

## 3. LEFT JOIN (LEFT OUTER JOIN) — everything from the left, matched or not

### 3.1 Syntax
```sql
SELECT columns
FROM table1
LEFT JOIN table2 ON table1.column = table2.column;
```
- `OUTER` is optional — `LEFT JOIN` and `LEFT OUTER JOIN` are identical in MySQL.

### 3.2 Example — every student, whether enrolled or not
```sql
SELECT s.name, c.course_name, e.grade
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id
LEFT JOIN courses c ON e.course_id = c.course_id;
```

### 3.3 Output
| name | course_name | grade |
|------|--------------|-------|
| Aditi | Data Structures | A |
| Aditi | DBMS | A+ |
| Rahul | Digital Electronics | B |
| Veeraj | DBMS | A |
| Sneha | Data Structures | B+ |
| Kiran | NULL | NULL |
| Meera | NULL | NULL |

- **7 rows** — all 6 students are represented, even Kiran and Meera who have no enrollments.
- For unmatched rows, every column coming from the right-hand tables (`courses`, `enrollments`) is filled with `NULL`.
- **This is the JOIN you reach for whenever you need "all of X, with details attached if they exist."**

### 3.4 A very common practical use — finding "no match" rows
```sql
-- Which students are enrolled in nothing?
SELECT s.name
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id
WHERE e.enroll_id IS NULL;
```
| name |
|------|
| Kiran |
| Meera |

- The `WHERE ... IS NULL` after a LEFT JOIN is a classic, very reusable pattern for "find rows in A that have no match in B."

---

## 4. RIGHT JOIN (RIGHT OUTER JOIN) — everything from the right, matched or not

### 4.1 Syntax
```sql
SELECT columns
FROM table1
RIGHT JOIN table2 ON table1.column = table2.column;
```

### 4.2 Example — every course, whether it has enrollments or not
```sql
SELECT c.course_name, e.student_id
FROM enrollments e
RIGHT JOIN courses c ON e.course_id = c.course_id;
```

### 4.3 Output
| course_name | student_id |
|--------------|------------|
| Data Structures | 1 |
| Data Structures | 4 |
| Digital Electronics | 2 |
| DBMS | 1 |
| DBMS | 3 |
| Robotics | NULL |

- **6 rows** — every course is represented, including Robotics, which has no enrollments at all (`student_id` is NULL for it).
- RIGHT JOIN is functionally identical to a LEFT JOIN with the two tables swapped: `enrollments e RIGHT JOIN courses c` gives the exact same result as `courses c LEFT JOIN enrollments e`.
- **In practice, most people avoid RIGHT JOIN entirely** and just rewrite it as a LEFT JOIN with tables in the other order — it reads more consistently in longer queries with several joins. Still worth knowing the syntax; it does come up in interviews.

---

## 5. CROSS JOIN — every combination of both tables

### 5.1 Syntax
```sql
SELECT columns FROM table1 CROSS JOIN table2;
```
- No `ON` clause — there's nothing to match, every row of table1 pairs with every row of table2.

### 5.2 Example
```sql
SELECT d.department_name, c.course_name
FROM departments d
CROSS JOIN courses c;
```

### 5.3 Output
| department_name | course_name |
|-------------------|--------------|
| CSE | Data Structures |
| CSE | Digital Electronics |
| CSE | DBMS |
| CSE | Robotics |
| ECE | Data Structures |
| ECE | Digital Electronics |
| ECE | DBMS |
| ECE | Robotics |

- **8 rows** = 2 departments × 4 courses — every possible pairing, regardless of whether they're actually related.
- Notice this ignores the real `department_id` relationship entirely — CSE gets paired with Robotics (an ECE course) too. CROSS JOIN doesn't care about relationships, only combinations.
- Real uses: generating all possible combinations for a schedule grid, a "pair every size with every color" product matrix, or as a base for date-spine/calendar generation queries.
- **Gotcha:** writing `SELECT * FROM table1, table2` (comma-separated, no WHERE) is old-style implicit syntax for the exact same CROSS JOIN — easy to do by accident and a common source of unexpectedly huge result sets ("accidental cartesian product") when someone forgets a JOIN condition.

---

## 6. SELF JOIN — joining a table to itself

### 6.1 Syntax
```sql
SELECT a.columns, b.columns
FROM table_name a
JOIN table_name b ON a.some_column = b.some_column AND a.id <> b.id;
```
- Table aliases (`a`, `b`) are **mandatory** here — you can't reference the same table twice unambiguously without them.

### 6.2 Example — pair up students who share the same city
```sql
SELECT a.name AS student1, b.name AS student2, a.city
FROM students a
JOIN students b ON a.city = b.city AND a.student_id < b.student_id;
```

### 6.3 Output
| student1 | student2 | city |
|----------|----------|------|
| Aditi | Veeraj | Hyderabad |
| Aditi | Meera | Hyderabad |
| Veeraj | Meera | Hyderabad |

- **3 rows** — Aditi, Veeraj, and Meera are all in Hyderabad, so every unique pair among them shows up once.
- Rahul, Sneha, and Kiran each live in a city with no other student, so they produce no pairs.
- `a.student_id < b.student_id` (instead of `<>`) is deliberate — it avoids both duplicate mirror pairs (Aditi-Veeraj AND Veeraj-Aditi) and self-pairing (Aditi-Aditi). This is a genuinely common interview gotcha.

---

## 7. USING — a shortcut when column names match exactly

### 7.1 Syntax
```sql
SELECT columns FROM table1 JOIN table2 USING (column_name);
```

### 7.2 Example
```sql
-- Identical result to: ON s.student_id = e.student_id
SELECT s.name, e.grade
FROM students s
JOIN enrollments e USING (student_id);
```
- Only works when the joining column has the **exact same name** in both tables (`student_id` in both `students` and `enrollments`).
- Small bonus: with `USING`, the shared column appears only once in `SELECT *` output, whereas `ON` would show it twice (once per table).

---

## 8. Joining 3+ tables together

```sql
SELECT s.name, c.course_name, d.department_name, e.grade
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c      ON e.course_id = c.course_id
JOIN departments d   ON c.department_id = d.department_id;
```
| name | course_name | department_name | grade |
|------|--------------|-------------------|-------|
| Aditi | Data Structures | CSE | A |
| Aditi | DBMS | CSE | A+ |
| Rahul | Digital Electronics | ECE | B |
| Veeraj | DBMS | CSE | A |
| Sneha | Data Structures | CSE | B+ |

- Note `department_id` here comes from `courses`, not `students` — this shows the department that *owns the course*, which happens to match the student's own department in every row of our data, but wouldn't necessarily if a student took a course from a different department.
- Chaining JOINs like this (student → enrollment → course → department) is exactly how you navigate a normalized schema — this is the single most important practical skill this file teaches.

---

## 9. JOIN + WHERE + GROUP BY, all together

```sql
-- Number of students enrolled in each course, only counting grade 'A' or above
SELECT c.course_name, COUNT(*) AS top_grade_count
FROM enrollments e
JOIN courses c ON e.course_id = c.course_id
WHERE e.grade IN ('A', 'A+')
GROUP BY c.course_name;
```
| course_name | top_grade_count |
|--------------|-------------------|
| Data Structures | 1 |
| DBMS | 2 |

- This is the realistic shape of most "real" interview SQL questions — JOIN to connect tables, WHERE to filter rows, GROUP BY to summarize.

---

## 10. Old-style implicit JOIN (recognize it, don't write it)

```sql
-- Same result as an INNER JOIN, written the old way
SELECT s.name, e.grade
FROM students s, enrollments e
WHERE s.student_id = e.student_id;
```
**Output:** identical to Section 2's INNER JOIN result — 5 rows (Aditi ×2, Rahul, Veeraj, Sneha) — since this comma syntax with a matching WHERE condition IS an inner join, just written the old way.
- This comma-based syntax still works in MySQL but is considered outdated — the explicit `JOIN ... ON` syntax is clearer, less error-prone (forgetting the WHERE condition here silently turns it into a CROSS JOIN), and is what you should always write. Recognizing this old style matters mainly for reading legacy code.

---

## 11. FULL OUTER JOIN — not natively supported in MySQL

### 11.1 The problem
- Standard SQL has `FULL OUTER JOIN` (all rows from both tables, matched or not), but **MySQL does not implement it** — attempting `FULL OUTER JOIN` in MySQL throws a syntax error. This is a very common interview gotcha question: *"How do you do a FULL OUTER JOIN in MySQL?"*

### 11.2 Simulating it with LEFT JOIN + UNION + RIGHT JOIN
```sql
SELECT s.name, e.grade
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id

UNION

SELECT s.name, e.grade
FROM students s
RIGHT JOIN enrollments e ON s.student_id = e.student_id;
```

### 11.3 Output
| name | grade |
|------|-------|
| Aditi | A |
| Aditi | A+ |
| Rahul | B |
| Veeraj | A |
| Sneha | B+ |
| Kiran | NULL |
| Meera | NULL |

- **7 rows** — every student (matched or not) **and** every enrollment (matched or not) is represented. In our data every enrollment already has a valid student, so the RIGHT JOIN half doesn't add anything new here — but if an enrollment ever pointed to a deleted/nonexistent student, that row would appear too, with a NULL name.
- `UNION` (not `UNION ALL`) is used deliberately — it removes the exact-duplicate rows that both halves would otherwise both produce for every matched pair. (`UNION` vs `UNION ALL` gets covered in full in the Advanced SQL file.)

### 11.4 Interview questions
- Why doesn't MySQL support FULL OUTER JOIN natively?
- How would you simulate one? *(LEFT JOIN UNION RIGHT JOIN.)*

---

## 12. JOIN vs Subquery — when to use which

### 12.1 Two ways to answer the same question
```sql
-- Using JOIN
SELECT DISTINCT s.name
FROM students s
JOIN enrollments e ON s.student_id = e.student_id;

-- Using a subquery
SELECT name FROM students
WHERE student_id IN (SELECT student_id FROM enrollments);
```
Both return the same 4 names (Aditi, Rahul, Veeraj, Sneha) — students who have at least one enrollment.

### 12.2 How to choose
| Situation | Prefer |
|---|---|
| You need columns from **both** tables in the output | JOIN (a subquery in WHERE can't pull columns into the main SELECT) |
| You only need to filter one table based on existence/values in another | Subquery (often reads more simply) |
| A row might match multiple times and you want every combination | JOIN |
| You want to check existence without caring about duplicates/multiplicity | Subquery with `EXISTS`/`IN` (covered fully in File 05) |
| Performance on large tables | JOIN is often optimized better by MySQL's planner than a correlated subquery, but for a simple `IN` subquery like above, MySQL frequently rewrites it into a semi-join internally anyway — so the difference isn't always meaningful in modern MySQL versions |

### 12.3 Interview question
- Rewrite `SELECT name FROM students WHERE student_id IN (SELECT student_id FROM enrollments)` using a JOIN instead. When would the two NOT produce equivalent results? *(If a student has multiple enrollments, the JOIN version produces duplicate name rows unless DISTINCT is added — the subquery version never duplicates, since IN just checks membership.)*

---

## 13. Non-equi joins — JOIN conditions that aren't `=`

### 13.1 Syntax
```sql
SELECT columns FROM table1 JOIN table2 ON table1.column > table2.column;
```
- Most joins use `=` (an **equi-join**), but the `ON` condition can be any boolean expression — `>`, `<`, `BETWEEN`, etc.

### 13.2 Example — pair students with courses that have fewer credits than their current department's course load
```sql
SELECT s.name, c.course_name, c.credits
FROM students s
JOIN courses c ON c.credits < 4 AND c.department_id = s.department_id;
```
### 13.3 Output
| name | course_name | credits |
|------|--------------|---------|
*(no rows — every CSE course in our data has exactly 4 credits, so nothing satisfies `credits < 4` within department 1; this correctly demonstrates that a non-equi join can legitimately return zero rows when no pairing satisfies the condition)*

### 13.4 A non-equi join that does return rows
```sql
-- Students paired with any course that costs strictly fewer credits than 4
SELECT s.name, c.course_name, c.credits
FROM students s
JOIN courses c ON c.credits < 4
WHERE s.department_id = 1
LIMIT 5;
```
| name | course_name | credits |
|------|--------------|---------|
| Aditi | Digital Electronics | 3 |
| Aditi | Robotics | 3 |
| Veeraj | Digital Electronics | 3 |
| Veeraj | Robotics | 3 |
| Sneha | Digital Electronics | 3 |

- Non-equi joins are uncommon in everyday queries but show up in specific patterns: matching a value into a range/bucket (e.g. joining a price to a "tax bracket" table on `price BETWEEN bracket_min AND bracket_max`), or comparing timestamps across two event tables.

### 13.5 Interview question
- Give a real-world example where a non-equi join (not `=`) would be necessary. *(Bucketing a value into a range table, e.g. tax brackets, age groups, or date-range validity tables.)*

---

## 14. ON vs WHERE for outer joins — the highest-value gotcha in this file

### 14.1 The setup
- With an **INNER JOIN**, putting a condition in `ON` versus `WHERE` makes no difference to the result.
- With an **OUTER JOIN (LEFT/RIGHT)**, it makes a *huge* difference — and this is one of the most reliable ways interviewers separate people who've memorized JOIN syntax from people who actually understand it.

### 14.2 Filter in WHERE — silently becomes an INNER JOIN
```sql
SELECT s.name, e.grade
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id
WHERE e.grade = 'A';
```
| name | grade |
|------|-------|
| Aditi | A |
| Veeraj | A |

- Even though we wrote `LEFT JOIN`, Kiran and Meera (and every non-'A' student) are **gone**. Here's why: LEFT JOIN first produces all 7 rows (as in Section 3), filling unmatched rows with NULL for `grade`. **Then** `WHERE e.grade = 'A'` runs — and `NULL = 'A'` is never true, so every unmatched/non-A row gets filtered out, same as an INNER JOIN would.

### 14.3 Same filter moved into ON — LEFT JOIN behavior is preserved
```sql
SELECT s.name, e.grade
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id AND e.grade = 'A';
```
| name | grade |
|------|-------|
| Aditi | A |
| Rahul | NULL |
| Veeraj | A |
| Sneha | NULL |
| Kiran | NULL |
| Meera | NULL |

- Now the `grade = 'A'` condition is applied **during the matching step itself**, before NULLs get filled in for non-matches — so every student still appears, but the `grade` column only shows `'A'` where that specific condition was true at match time; everyone else correctly gets NULL instead of being dropped.

### 14.4 The rule of thumb
- **WHERE filters happen after the outer join has already filled in NULLs** — so filtering on a nullable (right-side) column in WHERE quietly turns your LEFT JOIN back into an INNER JOIN.
- **ON conditions are applied during the matching step** — put filters on the "outer" (right) table's columns here if you want to keep all rows from the left table regardless of whether they matched.
- Filters on the **left** table's own columns are safe in either place, since the left table's rows are always present at the WHERE stage anyway — this gotcha is specifically about filtering on columns from the "optional" side of the join.

### 14.5 Interview question
- Given a LEFT JOIN with a condition on the right table placed in WHERE instead of ON, what silently changes about the result? *(It behaves like an INNER JOIN — unmatched left-side rows disappear.)*

---

## 🧠 Quick Revision

- **INNER JOIN** — only rows matching on both sides; unmatched rows from either table vanish entirely.
- **LEFT JOIN** — all rows from the left table, NULLs filling in where there's no right-side match. `WHERE right.key IS NULL` after a LEFT JOIN = "find unmatched rows" pattern.
- **RIGHT JOIN** — mirror of LEFT JOIN; rarely used in practice since flipping table order + LEFT JOIN reads more consistently.
- **CROSS JOIN** — every combination of both tables, no relationship needed; watch out for accidental cartesian products from a missing JOIN condition.
- **SELF JOIN** — same table twice with aliases; use `<` (not `<>`) on the ID to avoid duplicate mirrored pairs.
- **USING(column)** — shortcut for `ON` when column names match exactly on both sides.
- A student/row can appear **multiple times** in JOIN output if it has multiple matches on the other side — this is expected behavior, not a bug.
- **FULL OUTER JOIN** isn't native to MySQL — simulate with `LEFT JOIN ... UNION ... RIGHT JOIN`.
- **JOIN vs subquery** — JOIN when you need columns from both tables or expect multiple matches; subquery (`IN`/`EXISTS`) when you're just checking existence/membership.
- **Non-equi joins** — `ON` can use `>`, `<`, `BETWEEN`, not just `=`; useful for bucketing values into ranges.
- **ON vs WHERE on outer joins** — filtering the right-side table in `WHERE` silently turns a LEFT JOIN into an INNER JOIN (NULL never satisfies a WHERE condition); put such filters in `ON` instead to preserve all left-side rows.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — JOIN Syntax — https://dev.mysql.com/doc/refman/8.0/en/join.html
- GeeksforGeeks SQL Joins — https://www.geeksforgeeks.org/sql-join-set-1-inner-left-right-and-full-joins/

---

## 📝 Interview Q&A — Answered

**Q: Why doesn't MySQL support FULL OUTER JOIN natively?**
A: It was simply never implemented in MySQL's SQL engine — standard SQL defines it, but MySQL only ships LEFT/RIGHT/INNER/CROSS JOIN directly.

**Q: How would you simulate a FULL OUTER JOIN?**
A: `LEFT JOIN ... UNION ... RIGHT JOIN` on the same two tables — UNION removes the duplicate rows both halves would otherwise produce for matched pairs.

**Q: Rewrite `SELECT name FROM students WHERE student_id IN (SELECT student_id FROM enrollments)` using a JOIN instead. When would the two NOT produce equivalent results?**
A: `SELECT DISTINCT s.name FROM students s JOIN enrollments e ON s.student_id = e.student_id;` — they diverge if a student has multiple enrollments: the JOIN version produces duplicate name rows unless `DISTINCT` is added, while the subquery version never duplicates since `IN` only checks membership.

**Q: Give a real-world example where a non-equi join (not `=`) would be necessary.**
A: Bucketing a value into a range table — e.g. joining a price to a "tax bracket" table `ON price BETWEEN bracket_min AND bracket_max`, or matching a date into a validity-period table.

**Q: Given a LEFT JOIN with a condition on the right table placed in WHERE instead of ON, what silently changes about the result?**
A: It behaves like an INNER JOIN — WHERE runs after the join has already filled unmatched rows with NULL, and `NULL = value` is never TRUE, so unmatched left-side rows get filtered out entirely.

**Q: In a self-join, why use `a.id < b.id` instead of `a.id <> b.id`?**
A: `<>` produces both mirrored pairs (A-B and B-A) plus lets a row pair with itself if not excluded separately; `<` on a unique/ID column gives each unique pair exactly once, with no self-pairing.

**Q: JOIN vs subquery — when would you prefer each?**
A: JOIN when you need columns from both tables in the output or expect multiple matches per row; a subquery (IN/EXISTS) when you're only checking existence/membership and don't need columns from the other table.
