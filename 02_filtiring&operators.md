# 02 — Filtering & Operators

> DB used: `college_db` (`departments`, `students`), continuing from File 01.
> We extend `students` with two more columns here so LIKE and BETWEEN have realistic data to filter on.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Extending the schema for this file

```sql
ALTER TABLE students ADD email VARCHAR(100);
ALTER TABLE students ADD admission_date DATE;
```

```sql
UPDATE students SET email = 'aditi@college.edu', admission_date = '2023-06-01' WHERE student_id = 1;
UPDATE students SET email = 'rahul@college.edu', admission_date = '2023-06-03' WHERE student_id = 2;
UPDATE students SET email = 'veeraj@college.edu', admission_date = '2022-06-05' WHERE student_id = 3;

INSERT INTO students (name, age, department_id, marks, city, email, admission_date)
VALUES
  ('Sneha', 17, 1, 95.75, 'Mumbai', 'sneha@college.edu', '2023-06-01'),
  ('Kiran', 16, 2, 60.00, 'Delhi',  'kiran@gmail.com',   '2023-07-10'),
  ('Meera', NULL, 1, NULL, 'Hyderabad', NULL, '2023-06-01');
```

Working data for this file:

| student_id | name | age | department_id | marks | city | email | admission_date |
|-----------:|------|----|----------------|-------|------|-------|-----------------|
| 1 | Aditi | 17 | 1 | 91.50 | Hyderabad | aditi@college.edu | 2023-06-01 |
| 2 | Rahul | 16 | 2 | 78.20 | Chennai | rahul@college.edu | 2023-06-03 |
| 3 | Veeraj | 18 | 1 | 88.00 | Hyderabad | veeraj@college.edu | 2022-06-05 |
| 4 | Sneha | 17 | 1 | 95.75 | Mumbai | sneha@college.edu | 2023-06-01 |
| 5 | Kiran | 16 | 2 | 60.00 | Delhi | kiran@gmail.com | 2023-07-10 |
| 6 | Meera | NULL | 1 | NULL | Hyderabad | NULL | 2023-06-01 |

---

## 1. Logical Operators — AND, OR, NOT

### 1.1 Syntax
```sql
SELECT columns FROM table_name WHERE condition1 AND condition2;
SELECT columns FROM table_name WHERE condition1 OR condition2;
SELECT columns FROM table_name WHERE NOT condition;
```

### 1.2 Examples
```sql
-- Both conditions must be true
SELECT name, marks FROM students WHERE department_id = 1 AND marks > 85;

-- Either condition can be true
SELECT name, city FROM students WHERE city = 'Delhi' OR city = 'Chennai';

-- Negation
SELECT name FROM students WHERE NOT department_id = 2;

-- Combining all three
SELECT name, marks FROM students
WHERE department_id = 1 AND (marks > 90 OR city = 'Hyderabad');

-- NOT with a more complex condition
SELECT name FROM students WHERE NOT (marks > 80 AND department_id = 1);

-- Three ANDs chained
SELECT name FROM students
WHERE department_id = 1 AND marks > 80 AND city = 'Hyderabad';

-- Mixing AND/OR across three conditions
SELECT name FROM students
WHERE (department_id = 1 OR department_id = 2) AND marks IS NOT NULL;
```

### 1.3 Operator precedence — the classic gotcha
- `NOT` binds tightest, then `AND`, then `OR` binds loosest.
- `WHERE department_id = 1 OR department_id = 2 AND marks > 90` really means `WHERE department_id = 1 OR (department_id = 2 AND marks > 90)` — **not** what most people expect at first glance.
- **Always use parentheses** when mixing AND/OR in real queries — don't rely on memorized precedence, for your own and your reviewer's sanity.

### 1.4 Interview questions
- What is operator precedence between AND, OR, NOT?
- Rewrite `WHERE a = 1 OR a = 2 AND b > 5` to make the intended logic explicit.

---

## 2. IN and NOT IN — matching against a list

### 2.1 Syntax
```sql
SELECT columns FROM table_name WHERE column IN (value1, value2, ...);
SELECT columns FROM table_name WHERE column NOT IN (value1, value2, ...);
SELECT columns FROM table_name WHERE column IN (SELECT column FROM other_table WHERE condition);
```

### 2.2 Examples
```sql
-- Instead of city = 'Delhi' OR city = 'Chennai' OR city = 'Mumbai'
SELECT name, city FROM students WHERE city IN ('Delhi', 'Chennai', 'Mumbai');

-- Excluding specific values
SELECT name, city FROM students WHERE city NOT IN ('Hyderabad', 'Delhi');

-- IN with numbers
SELECT name FROM students WHERE department_id IN (1, 2);

-- IN driven by a subquery — students in departments whose HOD is known (a list built dynamically)
SELECT name FROM students
WHERE department_id IN (SELECT department_id FROM departments WHERE hod_name IS NOT NULL);

-- NOT IN driven by a subquery — students not enrolled in a course (preview, useful once JOINs/subqueries arrive)
-- SELECT name FROM students WHERE student_id NOT IN (SELECT student_id FROM enrollments);
```

### 2.3 Gotcha — NOT IN with NULLs (very common interview trap)
```sql
-- If department_id ever contains a NULL row in the subquery result, this returns ZERO rows —
-- not "students not in departments 1 or 2" as expected.
SELECT name FROM students WHERE department_id NOT IN (1, 2, NULL);
```
- `NOT IN` internally compares against every item using `<>`; comparing anything to `NULL` gives `UNKNOWN`, not `TRUE`, which silently breaks the whole condition.
- Safer alternative when NULLs might be present: use `NOT EXISTS` (covered in the Subqueries file) instead of `NOT IN`.

### 2.4 Interview questions
- Why can `NOT IN` silently return zero rows if the list contains a NULL?
- How is `IN (...)` different from chaining multiple `OR` conditions? *(Same result, cleaner syntax — and MySQL can optimize IN better in many cases.)*

---

## 3. BETWEEN and NOT BETWEEN — range filtering

### 3.1 Syntax
```sql
SELECT columns FROM table_name WHERE column BETWEEN value1 AND value2;
SELECT columns FROM table_name WHERE column NOT BETWEEN value1 AND value2;
```

### 3.2 Examples
```sql
-- Numeric range (both endpoints INCLUDED)
SELECT name, marks FROM students WHERE marks BETWEEN 70 AND 90;

-- Same as above written with comparison operators, for comparison
SELECT name, marks FROM students WHERE marks >= 70 AND marks <= 90;

-- Date range — students admitted in June 2023
SELECT name, admission_date FROM students
WHERE admission_date BETWEEN '2023-06-01' AND '2023-06-30';

-- NOT BETWEEN — students outside the "average" band
SELECT name, marks FROM students WHERE marks NOT BETWEEN 70 AND 90;

-- BETWEEN on an ID range
SELECT name FROM students WHERE student_id BETWEEN 2 AND 4;
```

### 3.3 Points to remember
- BETWEEN is **inclusive** on both ends — `BETWEEN 70 AND 90` includes both 70 and 90.
- Works on numbers, dates, and even strings (alphabetical range) — e.g. `WHERE name BETWEEN 'A' AND 'M'`.
- `value1` must be less than or equal to `value2`; if reversed (`BETWEEN 90 AND 70`), it silently returns zero rows instead of erroring.

### 3.4 Interview questions
- Is BETWEEN inclusive or exclusive of its endpoints?
- What happens if you write `BETWEEN 90 AND 70` (values reversed)?

---

## 4. LIKE and NOT LIKE — pattern matching

### 4.1 Syntax
```sql
SELECT columns FROM table_name WHERE column LIKE 'pattern';
SELECT columns FROM table_name WHERE column NOT LIKE 'pattern';
```

### 4.2 Wildcards
| Wildcard | Meaning |
|----------|---------|
| `%` | Any sequence of zero or more characters |
| `_` | Exactly one character |

### 4.3 Examples
```sql
-- Starts with 'A'
SELECT name FROM students WHERE name LIKE 'A%';

-- Ends with 'a'
SELECT name FROM students WHERE name LIKE '%a';

-- Contains 'ee' anywhere
SELECT name FROM students WHERE name LIKE '%ee%';

-- Exactly 5 characters long, starting with 'R'
SELECT name FROM students WHERE name LIKE 'R____';   -- R + 4 underscores = 5 chars total

-- Email domain filtering — only college.edu addresses
SELECT name, email FROM students WHERE email LIKE '%@college.edu';

-- Second letter is 'a' (any first character, 'a' second, anything after)
SELECT name FROM students WHERE name LIKE '_a%';

-- Negation — names that do NOT start with 'A'
SELECT name FROM students WHERE name NOT LIKE 'A%';

-- Escaping a literal wildcard character (e.g. searching for an actual '%' in data)
SELECT name FROM students WHERE name LIKE '50\%' ESCAPE '\\';
```

### 4.4 Points to remember
- LIKE is case-insensitive by default under MySQL's common default collation (`utf8mb4_general_ci`/`_0900_ai_ci`) — `'a%'` and `'A%'` typically match the same rows. For case-sensitive matching, use `LIKE BINARY 'A%'` or `REGEXP` with a `BINARY` cast.
- `LIKE` with no wildcards at all behaves just like `=`.
- A leading `%` (e.g. `'%ee%'`) prevents MySQL from using a normal index efficiently — it has to scan every row. Worth mentioning in interviews as a query-optimization point.
- `REGEXP` is MySQL's more powerful pattern-matching alternative for complex patterns beyond what `%`/`_` can express — e.g. `WHERE name REGEXP '^[AR]'` (starts with A or R).

### 4.5 Interview questions
- Difference between `%` and `_` wildcards?
- Why can a leading `%` in a LIKE pattern hurt performance?
- Is LIKE case-sensitive in MySQL by default?

---

## 5. IS NULL and IS NOT NULL

### 5.1 Syntax
```sql
SELECT columns FROM table_name WHERE column IS NULL;
SELECT columns FROM table_name WHERE column IS NOT NULL;
```

### 5.2 Examples
```sql
-- Students with marks not yet entered
SELECT name FROM students WHERE marks IS NULL;

-- Students with a complete profile (marks present)
SELECT name FROM students WHERE marks IS NOT NULL;

-- Multiple NULL checks together
SELECT name FROM students WHERE age IS NULL OR email IS NULL;

-- NULL-safe equality operator (rarely used, but a good interview fact) —
-- <=> treats NULL as a comparable value instead of "unknown"
SELECT name FROM students WHERE marks <=> NULL;   -- equivalent to marks IS NULL
```

### 5.3 Points to remember
- `= NULL` and `<> NULL` **always** return no rows — NULL is "unknown," not a comparable value with standard operators.
- `<=>` (NULL-safe equal) is a MySQL-specific operator that *does* work with NULL directly — `a <=> b` is TRUE even when both `a` and `b` are NULL, unlike `a = b`.
- `COUNT(column)` skips NULLs; `COUNT(*)` counts every row regardless.

### 5.4 Interview questions
- Why does `WHERE column = NULL` never return rows?
- What does the `<=>` operator do differently from `=`?

---

## 6. CASE — conditional logic inside a query

### 6.1 Syntax — simple CASE
```sql
CASE column
    WHEN value1 THEN result1
    WHEN value2 THEN result2
    ...
    [ELSE default_result]
END
```

### 6.2 Syntax — searched CASE (more flexible, used more often)
```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ...
    [ELSE default_result]
END
```

### 6.3 Examples
```sql
-- Simple CASE — map a department_id to a readable label
SELECT name,
       CASE department_id
           WHEN 1 THEN 'CSE'
           WHEN 2 THEN 'ECE'
           ELSE 'Other'
       END AS department_label
FROM students;

-- Searched CASE — grade bucketing from marks (very common real pattern)
SELECT name, marks,
       CASE
           WHEN marks IS NULL THEN 'Not Graded'
           WHEN marks >= 90 THEN 'A'
           WHEN marks >= 75 THEN 'B'
           WHEN marks >= 60 THEN 'C'
           ELSE 'D'
       END AS grade
FROM students;

-- CASE used inside WHERE (less common, but valid)
SELECT name FROM students
WHERE CASE WHEN department_id = 1 THEN marks > 90 ELSE marks > 70 END;

-- CASE used inside ORDER BY — custom sort order not matching natural sort
SELECT name, city FROM students
ORDER BY CASE city
             WHEN 'Hyderabad' THEN 1
             WHEN 'Chennai' THEN 2
             ELSE 3
         END;

-- CASE combined with aggregate functions — a pattern you'll reuse constantly later
-- (counting how many students fall into each grade bucket)
SELECT
    SUM(CASE WHEN marks >= 90 THEN 1 ELSE 0 END) AS a_grade_count,
    SUM(CASE WHEN marks < 90 THEN 1 ELSE 0 END) AS below_a_count
FROM students;
```

### 6.4 Points to remember
- CASE evaluates top to bottom and **stops at the first matching WHEN** — order your conditions from most specific to least specific.
- Without an `ELSE`, unmatched rows return `NULL`.
- The "CASE + SUM" pattern above (conditional aggregation) is extremely common in real interview questions and dashboards — worth memorizing this shape early, it reappears heavily in the Aggregate Functions file.

### 6.5 Interview questions
- Difference between simple CASE and searched CASE?
- What happens if no WHEN matches and there's no ELSE?
- How would you count rows matching different conditions in a single query without multiple queries? *(CASE + SUM/COUNT pattern.)*

---

## 7. Putting operators together — realistic combined example

```sql
SELECT name, marks, city,
       CASE
           WHEN marks IS NULL THEN 'Pending'
           WHEN marks >= 90 THEN 'Excellent'
           ELSE 'Needs Improvement'
       END AS status
FROM students
WHERE department_id IN (1, 2)
  AND (city LIKE 'H%' OR city LIKE 'C%')
  AND admission_date BETWEEN '2022-01-01' AND '2023-12-31'
  AND marks IS NOT NULL
ORDER BY marks DESC;
```
- Reads as: CSE or ECE students, from a city starting with H or C, admitted sometime in 2022-2023, with marks recorded — sorted best-to-worst, each row labeled with a status.
- This combined pattern (IN + LIKE + BETWEEN + IS NOT NULL + CASE, all together) is exactly the shape of a realistic "write this query" interview question.

---

## 🧠 Quick Revision

- **AND/OR/NOT** — `NOT` binds tightest, `OR` loosest; always parenthesize when mixing.
- **IN / NOT IN** — cleaner than chained ORs; **NOT IN silently breaks if the list contains NULL** — use `NOT EXISTS` instead when unsure.
- **BETWEEN** — inclusive both ends; reversed bounds silently return zero rows.
- **LIKE** — `%` = any length, `_` = exactly one char; case-insensitive by default; leading `%` hurts index usage.
- **IS NULL / IS NOT NULL** — never use `=`/`<>` with NULL; `<=>` is MySQL's NULL-safe equality operator.
- **CASE** — simple (matches exact values) vs searched (matches conditions); stops at first match; CASE+SUM is a reusable pattern for conditional counting.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Operators & CASE — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks SQL Operators — https://www.geeksforgeeks.org/sql-tutorial/