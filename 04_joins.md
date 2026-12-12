# 04 — JOINs

> **Database:** `college_db`, now with `courses` and `enrollments`. Continues from Files 01–03.
> **Format:** every example = **Question → Query → Output → Why**. Outputs were checked by running the queries.
> 🎯 = asked a lot in interviews. 💼 = habit for real jobs.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Setup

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

INSERT INTO courses (course_name, department_id, credits) VALUES
  ('Data Structures', 1, 4), ('Digital Electronics', 2, 3), ('DBMS', 1, 4), ('Robotics', 2, 3);

INSERT INTO enrollments (student_id, course_id, enrollment_date, grade) VALUES
  (1, 1, '2023-08-01', 'A'), (1, 3, '2023-08-01', 'A+'), (2, 2, '2023-08-02', 'B'),
  (3, 3, '2022-08-05', 'A'), (4, 1, '2023-08-03', 'B+');
```

| Table | Rows |
|---|---|
| `students` | Aditi(1, CSE, Hyderabad), Rahul(2, ECE, Chennai), Veeraj(3, CSE, Hyderabad), Sneha(4, CSE, Mumbai), Kiran(5, ECE, Delhi), Meera(6, CSE, Hyderabad) |
| `courses` | 1 Data Structures (CSE), 2 Digital Electronics (ECE), 3 DBMS (CSE), 4 Robotics (ECE) |
| `enrollments` | (Aditi, DS, A), (Aditi, DBMS, A+), (Rahul, DE, B), (Veeraj, DBMS, A), (Sneha, DS, B+) |

**Look for the unmatched rows:** Kiran and Meera have **no enrollment**. Robotics has **no student**. These are what separate one JOIN type from another.

---

## 1. The idea in 30 seconds

Data lives in separate tables so nothing is repeated. A **JOIN** puts rows from two tables side by side where a column matches (usually primary key = foreign key).

| Join | What you get |
|---|---|
| `INNER JOIN` | Only the rows that have a match on both sides. |
| `LEFT JOIN` | Every row from the left table, with NULLs where the right side has no match. |
| `RIGHT JOIN` | Every row from the right table, with NULLs where the left side has no match. |
| `CROSS JOIN` | Every row of one table paired with every row of the other, with no matching at all. |

---

## 2. 🎯 INNER JOIN — only matches

```sql
SELECT columns FROM table1 INNER JOIN table2 ON table1.col = table2.col;   -- INNER is optional
```

**Question:** Which student took which course, and what grade did they get?
```sql
SELECT s.name, c.course_name, e.grade
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c     ON e.course_id  = c.course_id
ORDER BY s.student_id, c.course_id;
```
| name | course_name | grade |
|---|---|---|
| Aditi | Data Structures | A |
| Aditi | DBMS | A+ |
| Rahul | Digital Electronics | B |
| Veeraj | DBMS | A |
| Sneha | Data Structures | B+ |

**Why:** 5 rows. Kiran, Meera and Robotics are gone because they have no match. Aditi appears twice because she has two enrollments. **One output row per matching pair.**

> `s` and `e` are table aliases. They keep the query short and are required in a self join (Section 6).

---

## 3. 🎯 LEFT JOIN — keep everything from the left

### Example 1 — all students, enrolled or not
**Question:** List every student with their courses. Show the students with no course too.
```sql
SELECT s.name, c.course_name, e.grade
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id
LEFT JOIN courses c     ON e.course_id  = c.course_id
ORDER BY s.student_id, c.course_id;
```
| name | course_name | grade |
|---|---|---|
| Aditi | Data Structures | A |
| Aditi | DBMS | A+ |
| Rahul | Digital Electronics | B |
| Veeraj | DBMS | A |
| Sneha | Data Structures | B+ |
| Kiran | NULL | NULL |
| Meera | NULL | NULL |

**Why:** 7 rows. Kiran and Meera are kept, with NULL for every right-side column.

### Example 2 — find rows with NO match (very common)
**Question:** Which students are not enrolled in anything?
```sql
SELECT s.name
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id
WHERE e.enroll_id IS NULL;
```
**Output:** Kiran, Meera

**Why:** after the LEFT JOIN, unmatched rows have NULL on the right side. `IS NULL` keeps only those. Same trick finds **courses nobody took** (swap the tables): the answer is Robotics.

### Example 3 — 🎯 the COUNT trap
**Question:** How many courses has each student taken?
```sql
SELECT s.name,
       COUNT(*)           AS wrong_count,
       COUNT(e.enroll_id) AS right_count
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id
GROUP BY s.student_id, s.name
ORDER BY s.student_id;
```
| name | wrong_count | right_count |
|---|---:|---:|
| Aditi | 2 | 2 |
| Rahul | 1 | 1 |
| Veeraj | 1 | 1 |
| Sneha | 1 | 1 |
| Kiran | **1** | **0** |
| Meera | **1** | **0** |

**Why:** Kiran's NULL-filled row still counts as a row, so `COUNT(*)` gives 1. `COUNT(e.enroll_id)` skips the NULL and gives the true 0.
> 💼 **At work:** after a LEFT JOIN, count a column from the **right** table, never `COUNT(*)`.

---

## 4. RIGHT JOIN — the mirror of LEFT

**Question:** List every course, even if nobody took it.
```sql
SELECT c.course_name, e.student_id
FROM enrollments e
RIGHT JOIN courses c ON e.course_id = c.course_id
ORDER BY c.course_id, e.student_id;
```
| course_name | student_id |
|---|---|
| Data Structures | 1 |
| Data Structures | 4 |
| Digital Electronics | 2 |
| DBMS | 1 |
| DBMS | 3 |
| Robotics | NULL |

**Why:** `a RIGHT JOIN b` is the same as `b LEFT JOIN a`.
> 💼 **At work:** almost everyone writes LEFT JOIN and just swaps the table order, so every query reads the same way.

---

## 5. 🎯 ON vs WHERE in a LEFT JOIN (the favourite gotcha)

**Question:** Show all students, with their grade only if it is an 'A'. A first attempt:
```sql
SELECT s.name, e.grade
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id
WHERE e.grade = 'A';
```
| name | grade |
|---|---|
| Aditi | A |
| Veeraj | A |

**Why it went wrong:** the LEFT JOIN did keep everyone, but `WHERE e.grade = 'A'` ran **after** and threw away every NULL and non-A row. It silently became an INNER JOIN.

**Fix — put the condition in `ON`:**
```sql
SELECT s.name, e.grade
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id AND e.grade = 'A'
ORDER BY s.student_id;
```
| name | grade |
|---|---|
| Aditi | A |
| Rahul | NULL |
| Veeraj | A |
| Sneha | NULL |
| Kiran | NULL |
| Meera | NULL |

**Rule:**
- `ON` decides **which rows match**, so the left rows always stay.
- `WHERE` filters the **final result**, so a filter on a right-side column removes the unmatched rows.
- For an INNER JOIN, both places give the same answer.

---

## 6. 🎯 SELF JOIN — a table joined to itself

**Question:** Which pairs of students live in the same city?
```sql
SELECT a.name AS student1, b.name AS student2, a.city
FROM students a
JOIN students b ON a.city = b.city AND a.student_id < b.student_id
ORDER BY a.student_id, b.student_id;
```
| student1 | student2 | city |
|---|---|---|
| Aditi | Veeraj | Hyderabad |
| Aditi | Meera | Hyderabad |
| Veeraj | Meera | Hyderabad |

**Why `<` and not `<>`:** `<>` gives both "Aditi–Veeraj" and "Veeraj–Aditi". `<` gives each pair once and never pairs a student with themselves. Aliases are required because the same table appears twice.
> Real uses: employee → manager in one table, or comparing a row with other rows of the same table.

---

## 7. CROSS JOIN — every combination

**Question:** Pair every department with every course.
```sql
SELECT d.department_name, c.course_name
FROM departments d
CROSS JOIN courses c;
```
**Output:** 8 rows (2 departments × 4 courses). CSE is even paired with Robotics, an ECE course.

**Why:** there is no `ON`, so nothing is matched.
> 💼 **At work:** `FROM a, b` with a forgotten `WHERE` is an accidental CROSS JOIN. 1,000 × 1,000 rows becomes 1,000,000 rows. If a query suddenly returns far too many rows, check the join condition first. Real uses: size × colour grids, date × store grids.

---

## 8. Join conditions that are not `=` (non-equi join)

**Question:** Give each student a grade label from a table of mark ranges.
```sql
CREATE TABLE grade_bands (grade CHAR(1), min_marks DECIMAL(5,2), max_marks DECIMAL(5,2));
INSERT INTO grade_bands VALUES ('A', 90, 101), ('B', 75, 90), ('C', 60, 75);

SELECT s.name, s.marks, b.grade
FROM students s
JOIN grade_bands b ON s.marks >= b.min_marks AND s.marks < b.max_marks
ORDER BY s.student_id;
```
| name | marks | grade |
|---|---:|---|
| Aditi | 91.50 | A |
| Rahul | 78.20 | B |
| Veeraj | 88.00 | B |
| Sneha | 95.75 | A |
| Kiran | 60.00 | C |

**Why:** `ON` can be any condition. Here a value is matched into a range. Meera has no marks, so she matches no band. Other uses: tax slabs, age groups, date-validity tables.
> Use `>= min AND < max` (not `BETWEEN`) so a mark like 89.99 never falls in a gap or into two bands.

---

## 9. 🎯 FULL OUTER JOIN — MySQL does not have it

MySQL has no `FULL OUTER JOIN`. Fake it: LEFT JOIN + `UNION` + RIGHT JOIN.

**Question:** Show all students and all enrollments, matched or not.
```sql
SELECT s.name, e.grade FROM students s LEFT JOIN enrollments e  ON s.student_id = e.student_id
UNION
SELECT s.name, e.grade FROM students s RIGHT JOIN enrollments e ON s.student_id = e.student_id;
```
**Output:** Aditi/A, Aditi/A+, Rahul/B, Veeraj/A, Sneha/B+, Kiran/NULL, Meera/NULL (7 rows)

**Why:** the first half keeps all students. The second half keeps all enrollments. `UNION` removes the duplicate matched rows. In our data every enrollment has a student, so the second half adds nothing new. An enrollment with a deleted student would show up with a NULL name.

---

## 10. 💼 The fan-out trap (wrong totals after a JOIN)

**Question:** What is the total of all students' marks? A first attempt using a JOIN:
```sql
SELECT SUM(s.marks) FROM students s JOIN enrollments e ON s.student_id = e.student_id;
```
**Output:** `444.95` ❌ (the true total is `413.45`)

**Why:** Aditi has 2 enrollments, so her 91.50 is added twice. The JOIN also dropped Kiran (60.00).
> 💼 **At work:** joining to a "many" table repeats the "one" row. Before using `SUM` or `COUNT` after a JOIN, ask: "does each row appear only once now?" If not, aggregate first (in a subquery or CTE), then join.

---

## 11. JOIN or subquery?

**Question:** Which students have at least one enrollment?
```sql
SELECT DISTINCT s.name FROM students s JOIN enrollments e ON s.student_id = e.student_id;   -- JOIN
SELECT name FROM students WHERE student_id IN (SELECT student_id FROM enrollments);        -- subquery
```
**Output (both):** Aditi, Rahul, Sneha, Veeraj

**Why:** without `DISTINCT`, the JOIN would list Aditi twice. The subquery never repeats rows.

| Use a JOIN when... | Use a subquery (`IN` / `EXISTS`) when... |
|---|---|
| You need columns from both tables in the output. | You only need to check whether a match exists. |
| A row can match many times and you want every match. | You do not want duplicate rows from the other table. |

---

## 12. Short notes

- **`USING (student_id)`** is a shortcut for `ON a.student_id = b.student_id` when both columns have the same name. The column then appears once in `SELECT *`.
- **Old comma style** `FROM students s, enrollments e WHERE s.student_id = e.student_id` is an INNER JOIN. You will see it in old code. Write `JOIN ... ON` yourself.
- **Joining 3+ tables** (Section 2) is just a chain: student → enrollment → course → department. Add one `JOIN` per table.

---

## 13. Practice

**Q1.** Which courses have no students?
**Q2.** How many courses has each student taken (0 for Kiran and Meera)?
**Q3.** Which students got an A or A+ in DBMS?

<details>
<summary>Answers</summary>

```sql
-- Q1 → Robotics
SELECT c.course_name FROM courses c
LEFT JOIN enrollments e ON c.course_id = e.course_id
WHERE e.enroll_id IS NULL;

-- Q2 → Aditi 2, Rahul 1, Veeraj 1, Sneha 1, Kiran 0, Meera 0
SELECT s.name, COUNT(e.enroll_id) AS courses_taken
FROM students s LEFT JOIN enrollments e ON s.student_id = e.student_id
GROUP BY s.student_id, s.name;

-- Q3 → Aditi (A+), Veeraj (A)
SELECT s.name FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c ON e.course_id = c.course_id
WHERE c.course_name = 'DBMS' AND e.grade IN ('A', 'A+');
```
</details>

---

## 🧠 Quick Revision

- **INNER** = matches only. **LEFT** = all left rows + NULLs. **RIGHT** = mirror of LEFT (use LEFT instead). **CROSS** = every combination.
- **Find unmatched rows:** `LEFT JOIN ... WHERE right.key IS NULL`.
- **After a LEFT JOIN:** count with `COUNT(right.col)`, not `COUNT(*)`.
- **Filter on the right table of a LEFT JOIN:** put it in `ON`, or the join turns into an INNER JOIN.
- **Self join:** use aliases and `a.id < b.id` to get each pair once.
- **Non-equi join:** `ON` can use `>=`, `<`, `BETWEEN`, for example to match a value into a range.
- **FULL OUTER JOIN:** not in MySQL, so use `LEFT JOIN ... UNION ... RIGHT JOIN`.
- **Fan-out:** joining to a "many" table repeats rows and inflates `SUM` and `COUNT`.

---

## 📝 Interview Q&A

**Q: INNER vs LEFT JOIN?**
INNER keeps only rows that match on both sides. LEFT keeps every left row and fills the right side with NULL when there is no match.

**Q: How do you find rows in A that have no match in B?**
`A LEFT JOIN B ON ... WHERE B.key IS NULL`. (Section 3, Example 2.)

**Q: A LEFT JOIN with a condition on the right table in `WHERE` — what changes?**
It behaves like an INNER JOIN, because the WHERE removes the NULL rows. Move the condition into `ON`. (Section 5.)

**Q: Why `a.id < b.id` in a self join?**
It gives each pair once and never pairs a row with itself. `<>` gives mirrored duplicates.

**Q: How do you do a FULL OUTER JOIN in MySQL?**
`LEFT JOIN ... UNION ... RIGHT JOIN` on the same tables. (Section 9.)

**Q: What is an accidental cartesian product?**
Joining two tables with no (or a wrong) join condition, so every row pairs with every row.

**Q: Why does `COUNT(*)` give 1 for a student with no enrollments?**
The LEFT JOIN creates one NULL-filled row for them, and `COUNT(*)` counts rows. `COUNT(e.enroll_id)` gives 0. (Section 3, Example 3.)

**Q: Name a non-equi join use case.**
Matching a value into a range table: tax slabs, grade bands, age groups. (Section 8.)

---

## 📎 Sources
- MySQL 8.0 Reference Manual — JOIN Clause — https://dev.mysql.com/doc/refman/8.0/en/join.html
- GeeksforGeeks SQL Joins — https://www.geeksforgeeks.org/sql-join-set-1-inner-left-right-and-full-joins/
