# 18 — Query Optimization

> DB used: `college_db`. This file covers optimization *technique* — File 23 goes deep on reading `EXPLAIN` output specifically.
> Sources: MySQL 8.0 Reference Manual — Optimization, GeeksforGeeks

---

## 1. How MySQL's query optimizer works (conceptually)

### 1.1 Cost-based optimization
- MySQL doesn't run your SQL literally as written — it's **declarative** (File 01, Section 1): you say *what* you want, and the **optimizer** decides *how* to get it.
- The optimizer considers multiple possible execution plans (which index to use, which join order, whether to sort in memory or on disk) and estimates a **cost** for each, based on statistics (row counts, index cardinality) — then picks the cheapest plan it can find.
- This is why the same query can perform differently as table sizes change — the optimizer might switch strategies (e.g., stop using an index once a table grows large enough that a full scan becomes relatively cheaper).

### 1.2 Statistics matter
```sql
ANALYZE TABLE students;
```
- MySQL keeps internal statistics (approximate row counts, index selectivity) to make these cost estimates. If statistics are stale (e.g., after a huge bulk insert), the optimizer can make poor choices — `ANALYZE TABLE` refreshes them.

---

## 2. Common optimization techniques — 10 examples

```sql
-- 1. Avoid SELECT * — pull only the columns you actually need
-- Bad:
SELECT * FROM students WHERE department_id = 1;
-- Better:
SELECT name, marks FROM students WHERE department_id = 1;
-- Fewer columns can mean a covering index (File 17) becomes possible, and less data transferred overall.

-- 2. Don't wrap an indexed column in a function inside WHERE
-- Bad — index on admission_date can't be used, MySQL must compute YEAR() for every row:
SELECT * FROM students WHERE YEAR(admission_date) = 2023;
-- Better — a range condition CAN use the index:
SELECT * FROM students WHERE admission_date BETWEEN '2023-01-01' AND '2023-12-31';

-- 3. Avoid leading wildcards in LIKE (recap from File 02)
-- Bad — can't use an index, forces a full scan:
SELECT * FROM students WHERE name LIKE '%eeraj';
-- Better, if possible:
SELECT * FROM students WHERE name LIKE 'Veeraj%';

-- 4. Use LIMIT when you only need a few rows
SELECT name, marks FROM students ORDER BY marks DESC LIMIT 5;
-- MySQL can sometimes stop early once it has enough sorted rows, rather than sorting the entire table.

-- 5. Prefer JOIN over a correlated subquery when pulling data from both tables
-- Slower for large tables (subquery re-evaluated per row, conceptually):
SELECT name, (SELECT COUNT(*) FROM enrollments e WHERE e.student_id = s.student_id) AS cnt FROM students s;
-- Often faster:
SELECT s.name, COUNT(e.enroll_id) AS cnt
FROM students s LEFT JOIN enrollments e ON s.student_id = e.student_id
GROUP BY s.name;

-- 6. Index columns used in JOIN conditions and WHERE filters
CREATE INDEX idx_enrollments_student ON enrollments(student_id);

-- 7. Avoid unnecessary DISTINCT / ORDER BY when not needed — both add sorting cost
-- If the JOIN itself can't produce duplicates, DISTINCT is pure overhead

-- 8. Filter as early as possible — WHERE before JOIN-then-filter where semantically equivalent
-- (the optimizer often does this automatically, but writing it explicitly is safer and clearer)

-- 9. Use EXISTS instead of IN for large/correlated existence checks (recap from File 05)
SELECT name FROM students s WHERE EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id);

-- 10. Batch large INSERT/UPDATE operations instead of one row at a time
-- Bad — 1000 separate round trips:
-- (looped single-row INSERTs from application code)
-- Better — one statement:
INSERT INTO students (name, age, department_id, marks, city) VALUES
  ('A', 17, 1, 80, 'X'), ('B', 17, 1, 82, 'Y'), ('C', 17, 1, 85, 'Z');
```

---

## 3. The "N+1 query problem" — a very common real-world interview scenario

### 3.1 The problem
```sql
-- Application code loop (pseudocode):
students = SELECT * FROM students;              -- 1 query
for each student:
    enrollments = SELECT * FROM enrollments WHERE student_id = student.id;   -- N more queries
```
- For 100 students, this runs **1 + 100 = 101** separate queries — mostly network round-trip overhead, not actual DB work.

### 3.2 The fix
```sql
-- One query instead of 101
SELECT s.name, e.course_id, e.grade
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id;
```
- A single JOIN retrieves everything needed in one round trip.

### 3.3 Interview question
- What is the "N+1 query problem," and how do you fix it? *(Looping and issuing a separate query per row instead of one JOIN — fixed by combining into a single query.)*

---

## 4. Reading query cost — a first look at EXPLAIN

```sql
EXPLAIN SELECT name, marks FROM students WHERE department_id = 1;
```
- Shows the plan MySQL *would* use, without actually running the query — full column-by-column breakdown is covered in File 23.
- The quick things to check right away:
  - **type = ALL** → full table scan (bad on large tables, worth investigating).
  - **key = NULL** → no index was used for this query.
  - **rows** → estimated number of rows MySQL expects to examine — lower is generally better.

---

## 5. Other optimization tools worth knowing by name

- **Slow Query Log** — MySQL can log queries taking longer than a configured threshold, letting you find real problem queries in a live system rather than guessing.
```sql
SHOW VARIABLES LIKE 'slow_query_log%';
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 2;   -- log queries taking longer than 2 seconds
```
- **`ANALYZE TABLE`** — refreshes the optimizer's statistics (Section 1.2).
- **Query cache** — existed in older MySQL versions but was **removed entirely in MySQL 8.0** — worth knowing if asked, since older material/tutorials still mention it as if it exists.

---

## 🧠 Quick Revision

- MySQL's optimizer is **cost-based** — it estimates the cost of multiple possible plans and picks the cheapest, using statistics (`ANALYZE TABLE` refreshes these).
- Avoid `SELECT *`, avoid wrapping indexed WHERE columns in functions, avoid leading-wildcard `LIKE`.
- Prefer `JOIN` over correlated subqueries for large multi-table pulls; prefer `EXISTS` over `IN` for large existence checks.
- **N+1 query problem** — looping one-query-per-row instead of a single JOIN; a very common real interview/code-review scenario.
- `EXPLAIN` — check `type = ALL` (full scan) and `key = NULL` (no index used) as quick red flags; full breakdown in File 23.
- MySQL 8.0 has **no query cache** — it was removed; don't reference it as current behavior.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Optimization — https://dev.mysql.com/doc/refman/8.0/en/optimization.html
- GeeksforGeeks — Query Optimization in DBMS — https://www.geeksforgeeks.org/query-optimization-in-relational-algebra/

---

## 📝 Interview Q&A — Answered

**Q: What is the "N+1 query problem," and how do you fix it?**
A: Looping and issuing a separate query per row (1 query for the list + N more for each row's related data) instead of one JOIN that retrieves everything in a single round trip. Fixed by combining into one JOIN query.

**Q: Why avoid wrapping an indexed column in a function inside WHERE?**
A: It forces MySQL to compute the function for every single row, which blocks index usage. A range condition (e.g. a date range instead of `YEAR(col) = ...`) achieves the same filter while staying index-friendly.

**Q: What does the MySQL query optimizer actually do?**
A: It's cost-based — it estimates the cost of several possible execution plans (which index to use, join order, sort strategy) using internal statistics, and picks the cheapest one it finds; `ANALYZE TABLE` refreshes those statistics when they go stale.

**Q: Does MySQL 8.0 have a query cache?**
A: No — the query cache was removed entirely in MySQL 8.0; don't reference it as current behavior even though older tutorials still describe it.
