# 23 — EXPLAIN & Execution Plans

> DB used: `college_db`. This is the practical payoff of Files 17 (Indexing) and 18 (Query Optimization) — reading what MySQL actually decided to do.
> Sources: MySQL 8.0 Reference Manual — EXPLAIN Output, GeeksforGeeks

---

## 1. Syntax

```sql
EXPLAIN SELECT ...;
EXPLAIN FORMAT=JSON SELECT ...;    -- more detailed, machine-readable output
EXPLAIN ANALYZE SELECT ...;        -- actually RUNS the query and shows real timing (MySQL 8.0.18+)
```
- `EXPLAIN` alone shows the **planned** execution strategy without running the query.
- `EXPLAIN ANALYZE` actually executes it and reports real row counts and timing — more accurate, but has the real cost of running the query.

---

## 2. The key output columns

```sql
EXPLAIN SELECT s.name, c.course_name
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c ON e.course_id = c.course_id
WHERE s.department_id = 1;
```

**A representative output might look like this** (exact numbers vary by table size, index cardinality, and MySQL version — but the shape is realistic):

| id | select_type | table | type | possible_keys | key | key_len | rows | filtered | Extra |
|----|----------------|-------|------|-------------------|------|-----------|------|-------------|-------|
| 1 | SIMPLE | s | ALL | PRIMARY | NULL | NULL | 6 | 16.67 | Using where |
| 1 | SIMPLE | e | ref | student_id | student_id | 5 | 1 | 100.00 | NULL |
| 1 | SIMPLE | c | eq_ref | PRIMARY | PRIMARY | 4 | 1 | 100.00 | NULL |

- One row per table involved in the query (here, `s`, `e`, `c` — matching the three tables joined).
- `s` shows `type: ALL, key: NULL` — no index on `department_id` yet, so it's a full scan of the `students` table (worth adding an index, per File 17).
- `e` and `c` show `ref`/`eq_ref` — these joins already use indexes efficiently (the foreign key and primary key columns), which is why they don't appear as red flags.

| Column | Meaning |
|--------|---------|
| `id` | Query block number (subqueries/unions get different IDs) |
| `select_type` | SIMPLE, PRIMARY, SUBQUERY, DERIVED, UNION, etc. |
| `table` | Which table this row of the plan refers to |
| `type` | **The most important column** — access method used (see Section 3) |
| `possible_keys` | Indexes MySQL *could* have used |
| `key` | The index MySQL *actually* chose (NULL = none used) |
| `key_len` | How many bytes of the index were actually used — useful for checking composite index usage |
| `rows` | Estimated number of rows MySQL expects to examine |
| `filtered` | Estimated % of those rows that survive the WHERE filter |
| `Extra` | Additional info — often where the real red flags show up (Section 4) |

---

## 3. The `type` column — access methods, worst to best

| type | Meaning | Verdict |
|------|---------|---------|
| `ALL` | Full table scan — checks every row | 🚩 Usually bad on large tables |
| `index` | Full scan, but of an index instead of the table | ⚠️ Better than ALL, still scans everything |
| `range` | Uses an index to scan a bounded range (`BETWEEN`, `>`, `IN`) | ✅ Good |
| `ref` | Uses a non-unique index to find matching rows | ✅ Good |
| `eq_ref` | Uses a unique/primary key index, exactly one match expected — typical for JOINs on a PK | ✅✅ Very good |
| `const` | At most one row, resolved essentially instantly (e.g., filtering by PRIMARY KEY `=`) | ✅✅✅ Best possible |

### 3.1 Examples of each

```sql
-- ALL — no usable index on 'city', full scan
EXPLAIN SELECT * FROM students WHERE city = 'Hyderabad';

-- range — using an index on marks with a range condition
EXPLAIN SELECT * FROM students WHERE marks BETWEEN 70 AND 90;   -- assuming an index on marks exists

-- ref — using the non-unique idx_students_dept index
EXPLAIN SELECT * FROM students WHERE department_id = 1;

-- eq_ref — joining on a primary/unique key, exactly one row expected per outer row
EXPLAIN SELECT s.name, d.department_name
FROM students s JOIN departments d ON s.department_id = d.department_id;

-- const — filtering directly by primary key
EXPLAIN SELECT * FROM students WHERE student_id = 1;
```

---

## 4. The `Extra` column — where real problems show up

| Extra value | Meaning | Verdict |
|--------------|---------|---------|
| `Using index` | Query fully answered from the index alone (a covering index, File 17) | ✅ Great |
| `Using where` | An additional filter is applied after the initial row lookup | Normal, not inherently bad |
| `Using temporary` | MySQL had to create a temporary table (often for GROUP BY/DISTINCT on non-indexed columns) | 🚩 Investigate — can be slow |
| `Using filesort` | MySQL had to sort results outside of index order (often for ORDER BY on a non-indexed column) | 🚩 Investigate — can be slow |
| `Using join buffer` | No usable index for a JOIN condition, MySQL buffers rows to compare | 🚩 Usually means a missing index on the join column |

### 4.1 Example — spotting a filesort problem
```sql
EXPLAIN SELECT * FROM students ORDER BY city;
-- Extra: Using filesort   (no index on 'city' to satisfy the ORDER BY directly)

CREATE INDEX idx_city ON students(city);

EXPLAIN SELECT * FROM students ORDER BY city;
-- filesort is now avoided — the index itself is already in sorted order
```

---

## 5. A worked "before and after" optimization example

```sql
-- BEFORE — no relevant index
EXPLAIN SELECT name, marks FROM students WHERE department_id = 1 ORDER BY marks DESC;
-- type: ALL, key: NULL, Extra: Using where; Using filesort
```
```sql
CREATE INDEX idx_dept_marks ON students(department_id, marks);
```
```sql
-- AFTER — composite index covers both the filter AND the sort
EXPLAIN SELECT name, marks FROM students WHERE department_id = 1 ORDER BY marks DESC;
-- type: ref, key: idx_dept_marks, Extra: (filesort gone — the index's stored order already satisfies ORDER BY)
```
- This is a genuinely realistic "diagnose and fix" interview exercise — connecting File 17's leftmost-prefix composite index directly to a measurable EXPLAIN improvement.

---

## 6. EXPLAIN ANALYZE — real execution, not just estimates

```sql
EXPLAIN ANALYZE
SELECT s.name, c.course_name
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c ON e.course_id = c.course_id
WHERE s.department_id = 1;
```
**Output is a text-based tree rather than a table, e.g.:**
```
-> Nested loop inner join  (cost=2.1 rows=4) (actual time=0.05..0.09 rows=4 loops=1)
    -> Nested loop inner join  (cost=1.4 rows=4) (actual time=0.03..0.05 rows=4 loops=1)
        -> Filter: (s.department_id = 1)  (cost=0.85 rows=4) (actual time=0.02..0.03 rows=4 loops=1)
            -> Table scan on s  (cost=0.85 rows=6) (actual time=0.01..0.02 rows=6 loops=1)
        -> Index lookup on e using student_id (cost=0.14 rows=1) (actual time=0.005..0.006 rows=1 loops=4)
    -> Single-row index lookup on c using PRIMARY (cost=0.18 rows=1) (actual time=0.004..0.004 rows=1 loops=4)
```
- The key difference from plain `EXPLAIN`: every line shows both `cost=` (the optimizer's estimate) **and** `actual time=...rows=...` (what genuinely happened when the query ran) — letting you spot exactly where an estimate and reality diverge.
- Shows **actual** row counts and **actual** timing per step, not just the optimizer's estimate — more trustworthy when estimates and reality diverge (e.g., due to stale statistics, File 18).

---

## 7. Interview questions
- What's the single most important column in EXPLAIN output to check first? *(`type` — reveals the access method; `ALL` is the biggest red flag.)*
- What does `key = NULL` mean, and what should you investigate? *(No index was used — check whether an appropriate index exists, or whether the query prevents index usage, e.g. via a function wrapping the column.)*
- What does `Using filesort` in Extra indicate, and how might you fix it? *(A sort couldn't be satisfied by index order — often fixable by adding/adjusting a composite index that matches the ORDER BY.)*
- What's the difference between EXPLAIN and EXPLAIN ANALYZE? *(EXPLAIN shows the planned/estimated strategy without running the query; EXPLAIN ANALYZE actually executes it and reports real numbers.)*

---

## 🧠 Quick Revision
- `EXPLAIN` shows the planned strategy; `EXPLAIN ANALYZE` actually runs the query and reports real numbers.
- **`type`** is the most important column — worst to best: `ALL` → `index` → `range` → `ref` → `eq_ref` → `const`.
- **`key = NULL`** means no index was used — investigate.
- **`Extra`**: `Using index` = great (covering index); `Using temporary`/`Using filesort`/`Using join buffer` = investigate, usually fixable with a better index.
- A composite index can eliminate `Using filesort` when it already stores data in the order the query needs — ties directly back to File 17.

---
## 📎 Sources
- MySQL 8.0 Reference Manual — EXPLAIN Output Format — https://dev.mysql.com/doc/refman/8.0/en/explain-output.html
- GeeksforGeeks — EXPLAIN in MySQL — https://www.geeksforgeeks.org/explain-in-mysql/

---

## 📝 Interview Q&A — Answered

**Q: What's the single most important column in EXPLAIN output to check first?**
A: `type` — it reveals the access method MySQL chose; `ALL` (a full table scan) is the biggest red flag to look for.

**Q: What does `key = NULL` mean, and what should you investigate?**
A: No index was used for this query — check whether an appropriate index exists, or whether something in the query (like a function wrapping the column) is preventing index usage.

**Q: What does `Using filesort` in Extra indicate, and how might you fix it?**
A: MySQL couldn't satisfy the sort using index order and had to sort the results separately. Often fixable by adding or adjusting a composite index whose stored order already matches the ORDER BY.

**Q: What's the difference between EXPLAIN and EXPLAIN ANALYZE?**
A: `EXPLAIN` shows the planned/estimated execution strategy without actually running the query. `EXPLAIN ANALYZE` actually executes it and reports real row counts and timing, which is more trustworthy when estimates and reality diverge.
