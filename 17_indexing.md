# 17 — Indexing & B+ Trees

> DB used: `college_db`. Indexing is one of the most practically important DBMS topics — it's also where theory (B+ Trees) meets real performance impact.
> Sources: MySQL 8.0 Reference Manual — InnoDB Indexes, GeeksforGeeks

---

## 1. Why indexes exist

### 1.1 The problem
```sql
SELECT * FROM students WHERE email = 'kiran@gmail.com';
```
- Without an index, MySQL must check **every single row** in the table to find matches — a **full table scan**. On a table with a few rows, this is instant; on a table with 10 million rows, it's painfully slow.

### 1.2 The fix
```sql
CREATE INDEX idx_students_email ON students(email);
```
- An index is a **separate, sorted data structure** that lets MySQL jump almost directly to matching rows, instead of scanning everything — similar to a book's index letting you jump to a page instead of reading cover to cover.

### 1.3 The tradeoff
- Indexes speed up **reads** (SELECT/WHERE/JOIN/ORDER BY), but slow down **writes** (INSERT/UPDATE/DELETE) slightly, since the index itself must also be updated on every write, and they use extra disk space. This tradeoff is a very common interview framing.

---

## 2. Creating and managing indexes — 8 examples

### 2.1 Syntax
```sql
CREATE INDEX index_name ON table_name (column_name);
CREATE UNIQUE INDEX index_name ON table_name (column_name);
CREATE INDEX index_name ON table_name (col1, col2, ...);   -- composite index
DROP INDEX index_name ON table_name;
SHOW INDEX FROM table_name;
```

### 2.2 Examples
```sql
-- 1. Basic single-column index
CREATE INDEX idx_students_dept ON students(department_id);

-- 2. Unique index (functionally similar to a UNIQUE constraint)
CREATE UNIQUE INDEX idx_students_email ON students(email);

-- 3. Composite (multi-column) index
CREATE INDEX idx_dept_marks ON students(department_id, marks);

-- 4. Index on a foreign key column (good practice — FK columns are joined on constantly)
CREATE INDEX idx_enrollments_student ON enrollments(student_id);
CREATE INDEX idx_enrollments_course ON enrollments(course_id);

-- 5. Index used automatically by a WHERE clause
SELECT * FROM students WHERE department_id = 1;   -- uses idx_students_dept if it exists

-- 6. Viewing all indexes on a table
SHOW INDEX FROM students;

-- 7. Dropping an index no longer needed
DROP INDEX idx_students_email ON students;

-- 8. PRIMARY KEY and UNIQUE constraints automatically create indexes too — no separate CREATE INDEX needed
-- (student_id PRIMARY KEY already has an implicit index)
```

### 2.3 Points to remember
- `PRIMARY KEY` and `UNIQUE` constraints automatically create an index behind the scenes — you don't need to `CREATE INDEX` separately for those columns.
- Indexing every column "just in case" is a real anti-pattern — it slows down every write and wastes space for indexes that may never get used.

---

## 3. Clustered vs Non-Clustered Index

### 3.1 Clustered Index
- The table's **actual data rows are physically stored in the order of** this index — there's only **one** clustered index per table, since data can only be physically sorted one way.
- In **InnoDB, the PRIMARY KEY is always the clustered index** — this is why choosing a good primary key (File 12) genuinely affects performance, not just uniqueness.
- If a table has no explicit PRIMARY KEY, InnoDB picks the first UNIQUE NOT NULL column, or — if none exists — generates a hidden internal row ID to cluster on.

### 3.2 Non-Clustered (Secondary) Index
- A **separate structure** from the actual data — it stores the indexed column's value plus a pointer back to the actual row.
- In InnoDB specifically, that "pointer" is actually the **primary key value** — meaning every secondary index lookup does a small extra step (a lookup into the clustered index using the found PK) to get the rest of the row's columns. This is worth knowing as a genuine "deeper understanding" interview point.
- A table can have **many** non-clustered/secondary indexes.

### 3.3 Example
```sql
-- student_id is the clustered index (data physically ordered by it)
-- email has a secondary (non-clustered) index — looking up by email involves:
--   1. Find the row in the email index → get its student_id
--   2. Use that student_id to find the actual row in the clustered index
SELECT * FROM students WHERE email = 'kiran@gmail.com';
```

### 3.4 Interview questions
- Why can a table have only one clustered index but many non-clustered indexes? *(Data can only be physically sorted one way at a time; non-clustered indexes are separate structures pointing back to the data, so there's no such limit.)*
- In InnoDB, what does a secondary index actually store as its "pointer" to the row? *(The primary key value, not a raw physical disk address — this is InnoDB-specific behavior.)*

---

## 4. B-Tree vs B+ Tree

### 4.1 Why a tree structure at all
- Indexes are implemented as **balanced tree structures** so that lookups, inserts, and range scans all stay fast (logarithmic time) even as the table grows to millions of rows.

### 4.2 B-Tree — data can live in any node
```
                [ 50 ]
               /       \
         [ 20, 35 ]   [ 70, 90 ]
```
- Every node (including internal ones) can hold actual data/values, not just navigation keys.

### 4.3 B+ Tree — data lives ONLY in leaf nodes (what MySQL/InnoDB actually uses)
```
                    [ 50 ]                 ← internal nodes: keys only, for navigation
                   /       \
             [ 20 ]        [ 70 ]
            /      \       /      \
      [leaf: 10,20] [leaf:35,50] [leaf:60,70] [leaf:90,99]   ← leaf nodes: ALL actual data, linked together
             └──────────┴─────────────┴────────────┘
                    (leaf nodes linked in a chain)
```

### 4.4 Why B+ Tree specifically, for databases
| Feature | Benefit |
|---------|---------|
| All data lives only in leaf nodes | Internal nodes stay small (keys only) → more keys fit per disk page → shorter tree → fewer disk reads per lookup |
| Leaf nodes are linked together (like a linked list) | **Range queries** (`BETWEEN`, `ORDER BY`, `>`) are fast — once you find the start, just walk the linked leaves, no need to re-traverse the tree |
| Consistent depth for every lookup | Predictable, uniform performance — no lookup is ever "lucky" or "unlucky" |

- **This is the single most common "why B+ Tree not B-Tree" interview answer:** B+ Trees are optimized for **range scans** (extremely common in SQL — `ORDER BY`, `BETWEEN`, `>`, `<`) because leaf nodes are linked, letting a range query avoid re-traversing the tree for every subsequent value.

### 4.5 Interview questions
- What's the structural difference between a B-Tree and a B+ Tree? *(B-Tree stores data in any node; B+ Tree stores data only in leaf nodes, with internal nodes used purely for navigation.)*
- Why is a B+ Tree better suited for database indexes than a plain B-Tree? *(Linked leaf nodes make range queries fast; smaller internal nodes mean shorter trees and fewer disk reads.)*
- Why does tree height matter for index performance? *(Each level of the tree is (at least) one disk read — a shorter/wider tree means fewer disk I/O operations per lookup, which is the actual bottleneck, not CPU computation.)*

---

## 5. Composite Indexes and the Leftmost Prefix Rule

### 5.1 The rule
- A composite index on `(col1, col2, col3)` can be used for queries filtering on:
  - `col1` alone ✅
  - `col1 AND col2` ✅
  - `col1 AND col2 AND col3` ✅
  - `col2` alone ❌ (skips the leftmost column — index can't be used for this)
  - `col3` alone ❌
  - `col2 AND col3` (without col1) ❌

### 5.2 Example
```sql
CREATE INDEX idx_dept_marks_city ON students(department_id, marks, city);

-- Uses the index (starts from the leftmost column)
SELECT * FROM students WHERE department_id = 1;
SELECT * FROM students WHERE department_id = 1 AND marks > 80;
SELECT * FROM students WHERE department_id = 1 AND marks > 80 AND city = 'Hyderabad';

-- Does NOT use this index efficiently (skips department_id)
SELECT * FROM students WHERE marks > 80;
SELECT * FROM students WHERE city = 'Hyderabad';
```

### 5.3 Interview question
- If you have a composite index on `(a, b, c)`, will a query filtering only on `b` use it? *(No — the leftmost prefix rule means the index is only usable when the leftmost column(s) are included in the filter.)*

---

## 6. Covering Index

### 6.1 Definition
- An index that contains **every column** a query needs — so MySQL can answer the query using **only the index**, without ever touching the actual table data (no extra clustered-index lookup step, per Section 3.3).

### 6.2 Example
```sql
CREATE INDEX idx_covering ON students(department_id, marks, name);

-- This query is FULLY answered by the index above — 'Using index' will show in EXPLAIN (File 23)
SELECT name, marks FROM students WHERE department_id = 1;
```
- Because `department_id`, `marks`, and `name` are all present in the index itself, MySQL never needs to jump to the actual row data — noticeably faster on large tables.

### 6.3 Interview question
- What makes an index a "covering index" for a particular query? *(Every column the query needs — both in SELECT and WHERE — exists within the index itself, avoiding a lookup into the actual table data.)*

---

## 7. When NOT to index

- **Low-cardinality columns** (few distinct values, e.g. a `gender` column with only 'M'/'F') — the index provides little benefit, since it can't narrow results down much; MySQL might even ignore it and do a full scan anyway.
- **Small tables** — a full scan on a few hundred rows is already fast; an index adds overhead without meaningful benefit.
- **Columns rarely used in WHERE/JOIN/ORDER BY** — an unused index is pure overhead (slower writes, wasted space) with no upside.
- **Tables with heavy write traffic and light read traffic** — every index adds write overhead; too many indexes can meaningfully slow down INSERT/UPDATE-heavy tables.

---

## 🧠 Quick Revision

- Indexes trade **write speed and storage** for **read speed** — not free, don't over-apply.
- **Clustered index** — actual data physically ordered by it; InnoDB always uses the PRIMARY KEY; only one per table.
- **Non-clustered (secondary) index** — separate structure; in InnoDB, points back via the primary key value; many allowed per table.
- **B+ Tree** (not plain B-Tree) is what MySQL/InnoDB uses — data only in linked leaf nodes, making range queries fast and keeping the tree short.
- **Leftmost prefix rule** — a composite index `(a,b,c)` only helps queries filtering from `a` onward, not skipping to `b`/`c` alone.
- **Covering index** — contains every column a query needs, avoiding the extra clustered-index lookup entirely.
- Don't index low-cardinality columns, tiny tables, or rarely-filtered columns.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — InnoDB Indexes — https://dev.mysql.com/doc/refman/8.0/en/mysql-indexes.html
- GeeksforGeeks — Indexing in DBMS / B+ Trees — https://www.geeksforgeeks.org/indexing-in-databases-set-1/

---

## 📝 Interview Q&A — Answered

**Q: Why can a table have only one clustered index but many non-clustered indexes?**
A: Data can only be physically sorted one way at a time (that's the clustered index). Non-clustered indexes are separate structures pointing back to the data, so there's no such limit on how many can exist.

**Q: In InnoDB, what does a secondary index actually store as its "pointer" to the row?**
A: The primary key value — not a raw physical disk address. Looking a row up via a secondary index means an extra step: use the found PK value to look the full row up in the clustered index.

**Q: What's the structural difference between a B-Tree and a B+ Tree?**
A: A B-Tree can store actual data in any node, including internal ones. A B+ Tree stores data only in leaf nodes, with internal nodes used purely for navigation, and leaf nodes linked together.

**Q: Why is a B+ Tree better suited for database indexes than a plain B-Tree?**
A: Linked leaf nodes make range queries (BETWEEN, ORDER BY, >) fast, since you can just walk the linked leaves instead of re-traversing the tree. Smaller internal nodes (keys only) also mean a shorter, wider tree and fewer disk reads per lookup.

**Q: Why does tree height matter for index performance?**
A: Each level of the tree typically costs at least one disk read — a shorter/wider tree means fewer disk I/O operations per lookup, which is the actual bottleneck, not CPU computation.

**Q: If you have a composite index on `(a, b, c)`, will a query filtering only on `b` use it?**
A: No — the leftmost prefix rule means the index is only usable when the leftmost column(s), starting from `a`, are included in the filter.

**Q: What makes an index a "covering index" for a particular query?**
A: Every column the query needs — both in SELECT and WHERE — exists within the index itself, so MySQL never has to look up the actual row data.
