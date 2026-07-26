# 01 — SQL Basics

> DB used: `college_db`, starting with two tables (`departments`, `students`) that we grow as constraints are introduced.
> Datatypes used below are explained fully in `00_Datatypes.md`.
> **Note:** DCL (GRANT/REVOKE) and TCL (COMMIT/ROLLBACK/SAVEPOINT) are covered later in `10_Advanced_SQL.md`, once transactions make more sense.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## Syntax notation used

- `[ ]` = optional part, can be skipped
- `UPPERCASE` = SQL keyword
- `lowercase` = placeholder you replace with your own name/value

---

## 1. Setup — two tables, no constraints yet

```sql
CREATE DATABASE college_db;
USE college_db;

CREATE TABLE departments (
    department_id   INT,
    department_name VARCHAR(50)
);

CREATE TABLE students (
    student_id      INT,
    name            VARCHAR(50),
    age             INT,
    department_id   INT,
    marks           DECIMAL(5,2),
    city            VARCHAR(50)
);
```

- No rules connect the two tables yet — `students.department_id` is just a column name, MySQL doesn't enforce any link.
- Nothing stops duplicate `student_id`s or a `department_id` that doesn't exist.
- This is intentional — we fix each gap with a constraint below.

```sql
INSERT INTO departments VALUES (1, 'CSE'), (2, 'ECE');
INSERT INTO students VALUES
  (1, 'Aditi', 17, 1, 91.50, 'Hyderabad'),
  (2, 'Rahul', 16, 2, 78.20, 'Chennai'),
  (3, 'Veeraj', 18, 1, 88.00, 'Hyderabad');
```

---

## 2. SQL Categories

| Category | Purpose | Commands | Covered in |
|----------|---------|----------|------------|
| DDL | Structure | CREATE, ALTER, DROP, TRUNCATE, RENAME | This file |
| DML | Data | INSERT, UPDATE, DELETE | This file |
| DQL | Reading data | SELECT | This file |
| DCL | Permissions | GRANT, REVOKE | File 10 |
| TCL | Transaction control | COMMIT, ROLLBACK, SAVEPOINT | File 10 |

- DDL auto-commits in MySQL — cannot be rolled back.
- DML is rollback-able on the InnoDB engine.
- SELECT is its own category (DQL) by standard classification, even though some textbooks lump it under DML.

---

## 3. DDL — Data Definition Language

### 3.1 CREATE — full syntax

```sql
CREATE DATABASE database_name;

CREATE TABLE table_name (
    column_name datatype [NOT NULL] [DEFAULT value] [UNIQUE] [PRIMARY KEY] [AUTO_INCREMENT],
    ...
    [PRIMARY KEY (column_name)],
    [FOREIGN KEY (column_name) REFERENCES other_table(other_column)]
);

CREATE INDEX index_name ON table_name (column_name);
```

- `CREATE DATABASE` — makes a new empty database (a container for tables).
- `CREATE TABLE` — makes a new empty table with the given columns.
- `CREATE INDEX` — adds an index to speed up lookups on a column (covered in depth in the Indexing/DBMS file).

### 3.2 ALTER — full syntax

```sql
-- Add a new column
ALTER TABLE table_name ADD column_name datatype [constraint];

-- Add a constraint to an existing column
ALTER TABLE table_name ADD PRIMARY KEY (column_name);
ALTER TABLE table_name ADD CONSTRAINT constraint_name UNIQUE (column_name);
ALTER TABLE table_name ADD CONSTRAINT constraint_name FOREIGN KEY (column_name) REFERENCES other_table(other_column) [ON DELETE action] [ON UPDATE action];

-- Change an existing column's datatype/rules (name stays the same)
ALTER TABLE table_name MODIFY column_name new_datatype [constraint];

-- Rename AND retype a column in one step (MySQL-specific)
ALTER TABLE table_name CHANGE old_column_name new_column_name datatype [constraint];

-- Rename a column only (keeps datatype)
ALTER TABLE table_name RENAME COLUMN old_name TO new_name;

-- Remove a column
ALTER TABLE table_name DROP COLUMN column_name;

-- Remove a constraint
ALTER TABLE table_name DROP PRIMARY KEY;
ALTER TABLE table_name DROP FOREIGN KEY constraint_name;
ALTER TABLE table_name DROP INDEX constraint_name;   -- used to drop a UNIQUE constraint too

-- Rename the whole table
ALTER TABLE table_name RENAME TO new_table_name;
```

- `ADD` → introduces something new (column or constraint) that wasn't there before.
- `MODIFY` → changes an existing column's datatype/rules, keeps the same name.
- `CHANGE` → MySQL-only, lets you rename **and** retype in the same statement (`MODIFY` alone cannot rename).
- `DROP COLUMN` / `DROP PRIMARY KEY` / `DROP FOREIGN KEY` → removes structure, not data (the surrounding table stays).

### 3.3 DROP — full syntax

```sql
DROP TABLE table_name;
DROP TABLE IF EXISTS table_name;      -- won't error if the table doesn't exist
DROP DATABASE database_name;
DROP INDEX index_name ON table_name;
```

- Removes the object **and all its data**, permanently. No undo (outside of a backup).
- `IF EXISTS` is a safety option — prevents an error if you're not sure the object exists (useful in scripts).
- Fails on a parent table (e.g. `departments`) while a child table (`students`) still holds a `FOREIGN KEY` pointing to it — unless the FK is removed first, or cascade is set up.

### 3.4 TRUNCATE — full syntax

```sql
TRUNCATE TABLE table_name;
```

- Deletes **all rows**, keeps the table structure intact.
- Resets `AUTO_INCREMENT` back to its starting value.
- Cannot use `WHERE` — it's all-or-nothing.
- Classified as DDL, not DML — auto-commits, generally cannot be rolled back.
- Blocked if another table has a `FOREIGN KEY` referencing this table's rows.

### 3.5 RENAME — full syntax

```sql
RENAME TABLE old_table_name TO new_table_name;
RENAME TABLE old_name1 TO new_name1, old_name2 TO new_name2;   -- rename multiple in one statement
```

- Renames one or more tables at once.
- Equivalent to `ALTER TABLE old_name RENAME TO new_name` for a single table — `RENAME TABLE` is the dedicated command and supports multi-table renames.

### 3.6 Growing our schema — applying constraints step by step

**Step 1 — PRIMARY KEY:**
```sql
ALTER TABLE departments ADD PRIMARY KEY (department_id);
ALTER TABLE students ADD PRIMARY KEY (student_id);
```
- Forces uniqueness + `NOT NULL` on that column.
- Only one PRIMARY KEY per table (can span multiple columns as a **composite key**).

**Step 2 — AUTO_INCREMENT:**
```sql
ALTER TABLE departments MODIFY department_id INT AUTO_INCREMENT;
ALTER TABLE students MODIFY student_id INT AUTO_INCREMENT;
```
- MySQL fills the next integer automatically when the column is omitted from an INSERT.
- Deleted IDs are **not reused** — the counter always moves forward.

**Step 3 — NOT NULL:**
```sql
ALTER TABLE students MODIFY name VARCHAR(50) NOT NULL;
```
- Rejects any row that leaves this column blank going forward.
- Existing NULL values must be cleaned up first, or this ALTER fails.

**Step 4 — UNIQUE:**
```sql
ALTER TABLE departments ADD CONSTRAINT unique_dept_name UNIQUE (department_name);
```
- Stops duplicate values.
- Unlike PRIMARY KEY: multiple UNIQUE columns allowed per table, and NULL is allowed (even more than once, since `NULL ≠ NULL`).

**Step 5 — FOREIGN KEY:**
```sql
ALTER TABLE students
  ADD CONSTRAINT fk_student_dept
  FOREIGN KEY (department_id) REFERENCES departments(department_id)
  ON DELETE CASCADE
  ON UPDATE CASCADE;
```
- `department_id` in `students` must now already exist in `departments`.
- `ON DELETE CASCADE` → deleting a department deletes its students too.
- `ON DELETE SET NULL` → orphaned students get `department_id = NULL` instead.
- `ON DELETE RESTRICT` (default-like behavior) → blocks the delete entirely.

### 3.7 Final schema, written fresh

```sql
CREATE TABLE departments (
    department_id   INT PRIMARY KEY AUTO_INCREMENT,
    department_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE students (
    student_id      INT PRIMARY KEY AUTO_INCREMENT,
    name            VARCHAR(50) NOT NULL,
    age             INT,
    department_id   INT,
    marks           DECIMAL(5,2),
    city            VARCHAR(50),
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);
```

### 3.8 DDL gotchas
- `TRUNCATE`/`DROP` on `departments` fails while `students` still references it, unless cascade is defined.
- Shrinking a datatype with `MODIFY` (e.g. `VARCHAR(50)` → `VARCHAR(10)`) can silently truncate or error on existing data.
- DDL auto-commits — running it mid-transaction commits everything before it, breaking any later `ROLLBACK`.

### 3.9 DDL interview questions
- PRIMARY KEY vs UNIQUE — what's different?
- Does AUTO_INCREMENT reuse a deleted ID?
- What's the difference between `MODIFY` and `CHANGE`?
- What do `ON DELETE CASCADE` / `SET NULL` / `RESTRICT` each do?
- Why does DDL auto-commit in MySQL?
- Difference between `TRUNCATE`, `DELETE`, and `DROP`?

---

## 4. DML — Data Manipulation Language

### 4.1 Full syntax

```sql
INSERT INTO table_name (col1, col2, ...) VALUES (v1, v2, ...);
INSERT INTO table_name (col1, col2) VALUES (v1,v2), (v3,v4);
INSERT INTO table_name (col1, col2) SELECT colA, colB FROM other_table [WHERE condition];

UPDATE table_name SET col1 = v1 [, col2 = v2, ...] [WHERE condition];

DELETE FROM table_name [WHERE condition];
```

### 4.2 Examples
```sql
INSERT INTO departments (department_name) VALUES ('Mechanical');

INSERT INTO students (name, age, department_id, marks, city)
VALUES ('Sneha', 17, 1, 95.75, 'Mumbai');

UPDATE students SET marks = marks + 5 WHERE department_id = 1;

DELETE FROM students WHERE marks IS NULL;
```

### 4.3 Gotchas
- No `WHERE` in UPDATE/DELETE = every row affected. Always dry-run as a `SELECT` with the same condition first.
- Deleting a parent row (`departments`) with dependent rows (`students`) fails unless `ON DELETE CASCADE`/`SET NULL` is set.
- `INSERT ... SELECT` is still DML — the write target decides the category, not the read source.

### 4.4 Interview questions
- What happens deleting a parent row with FK-linked children and no cascade rule?
- Is DML auto-committed by default in MySQL? *(Yes — `autocommit=1` is MySQL's default, unless wrapped in `START TRANSACTION`.)*

---

## 5. DQL — SELECT

### 5.1 Full syntax

```sql
SELECT [DISTINCT] column1, column2, ...
FROM table_name
[WHERE condition]
[GROUP BY column]
[HAVING condition]
[ORDER BY column [ASC|DESC]]
[LIMIT count [OFFSET skip]];
```

### 5.2 What SELECT actually does
- `SELECT` is how you **read/retrieve** data — it doesn't change anything in the table, it just returns rows matching what you asked for.
- Everything in `[ ]` (WHERE, GROUP BY, HAVING, ORDER BY, LIMIT) is optional filtering/shaping applied on top of the base `SELECT ... FROM ...` — you add each clause only when you need that specific behavior.

### 5.3 Logical execution order (not the order you type it)
```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```
- This is why a `SELECT`-defined alias works in `ORDER BY` but not `WHERE` — WHERE runs before SELECT logically.

### 5.4 Examples
```sql
SELECT * FROM students;
SELECT name, marks FROM students;
SELECT name, marks, marks * 0.01 AS marks_fraction FROM students;
```

---

## 6. WHERE

### 6.1 Syntax
```sql
SELECT columns FROM table_name WHERE condition;
```

### 6.2 What WHERE actually does
- `WHERE` is a **filter on rows** — MySQL checks the condition against every row in the table, and only keeps the rows where it evaluates to `TRUE`. Rows that don't match are simply left out of the result — nothing happens to them in the actual table.
- It runs **before** grouping/aggregation (recap Section 5's execution order) — so it can't use aggregate functions like `COUNT()`/`SUM()`.

### 6.3 Examples
```sql
SELECT * FROM students WHERE department_id = 1 AND marks > 85;
SELECT * FROM students WHERE city = 'Delhi' OR city = 'Mumbai';
SELECT * FROM students WHERE marks IS NULL;
SELECT name FROM students WHERE marks > (SELECT AVG(marks) FROM students);
```

### 6.4 Gotchas
- `= NULL` never matches — use `IS NULL` / `IS NOT NULL`.
- No aggregate functions allowed in WHERE — that's what `HAVING` is for, evaluated after `GROUP BY`.
- `AND` binds tighter than `OR` — use parentheses when mixing them.

---

## 7. DISTINCT

### 7.1 Syntax
```sql
SELECT DISTINCT column1 [, column2, ...] FROM table_name;
```

### 7.2 What DISTINCT actually does
- Normally, `SELECT` returns one output row for every matching table row, even if the values repeat (e.g. the same city showing up 3 times because 3 students live there).
- `DISTINCT` collapses those repeated values in the **output** down to a single appearance each — it doesn't touch or change the actual table, only what gets displayed for that one query.

### 7.3 Examples
```sql
SELECT DISTINCT city FROM students;
SELECT COUNT(DISTINCT city) AS unique_cities FROM students;
```

### 7.4 Points to remember
- Applies to the whole selected row combination, not per-column independently.
- `COUNT(DISTINCT col)` ignores NULL.
- Plain `SELECT DISTINCT col` shows NULL once, as its own value.

---

## 8. ORDER BY

### 8.1 Syntax
```sql
SELECT columns FROM table_name ORDER BY column1 [ASC|DESC] [, column2 [ASC|DESC], ...];
```

### 8.2 What ORDER BY actually does
- Without it, MySQL does **not** guarantee any particular order for the rows it returns — the order can look consistent by accident, but it isn't promised.
- `ORDER BY` explicitly sorts the final result set by the column(s) you specify — `ASC` (default) sorts smallest/earliest first, `DESC` sorts largest/latest first. Listing multiple columns sorts by the first, then breaks ties using the next.

### 8.3 Examples
```sql
SELECT name, department_id, marks FROM students
ORDER BY department_id ASC, marks DESC;
```

### 8.4 Points to remember
- Default sort direction is `ASC`.
- NULL sorts as the smallest value — appears first in `ASC`, last in `DESC`.

---

## 9. LIMIT

### 9.1 Syntax
```sql
SELECT columns FROM table_name [ORDER BY column] LIMIT count [OFFSET skip];
```

### 9.2 What LIMIT actually does
- `LIMIT count` cuts the result set down to at most `count` rows — MySQL still finds all matching rows internally, but only returns the first `count` of them to you.
- `OFFSET skip` additionally skips the first `skip` rows before starting to count — this is what makes pagination ("page 2, page 3...") possible.

### 9.3 Examples
```sql
SELECT name, marks FROM students ORDER BY marks DESC LIMIT 3;
SELECT DISTINCT marks FROM students ORDER BY marks DESC LIMIT 1 OFFSET 1;  -- 2nd highest
```

### 9.4 Points to remember
- `LIMIT` without `ORDER BY` gives no guarantee about which rows come back.
- Large `OFFSET` values are slow (MySQL still scans and discards skipped rows) — real pagination at scale uses keyset/cursor pagination instead.

---

## 10. Aliases

### 10.1 Syntax
```sql
SELECT column_name AS alias_name FROM table_name;
SELECT t.column_name FROM table_name AS t;
```

### 10.2 What an alias actually does
- An alias gives a column or table a **temporary nickname**, valid only for the duration of that one query — it does not rename anything in the real table/schema.
- Useful for making output more readable (`marks AS score`), naming a calculated column, or shortening long table names when writing JOINs.

### 10.3 Examples
```sql
SELECT name AS student_name, (marks/100)*4 AS gpa_scale FROM students;

SELECT a.name AS student1, b.name AS student2
FROM students a JOIN students b ON a.city = b.city AND a.student_id <> b.student_id;
```

### 10.4 Points to remember
- `AS` is optional in MySQL for both column and table aliases, but writing it is clearer.
- Mandatory for self-joins and for naming a subquery used in `FROM`.

---

## 🧠 Quick Revision

- Schema built up: no constraints → PRIMARY KEY → AUTO_INCREMENT → NOT NULL → UNIQUE → FOREIGN KEY (+ optional CASCADE/SET NULL/RESTRICT).
- DDL = structure (auto-commits): CREATE, ALTER (ADD/MODIFY/CHANGE/DROP), DROP, TRUNCATE, RENAME.
- DML = data (rollback-able on InnoDB): INSERT, UPDATE, DELETE.
- DQL = SELECT; execution order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.
- `IS NULL` not `= NULL`; `HAVING` not `WHERE` for aggregates; `AND` binds tighter than `OR`.
- AUTO_INCREMENT never reuses deleted IDs.
- Deep `OFFSET` pagination is a real performance concern.
- DCL and TCL are covered in File 10, once transactions are introduced.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks SQL — https://www.geeksforgeeks.org/sql-tutorial/

---

## 📝 Interview Q&A — Answered

### DDL

**Q: PRIMARY KEY vs UNIQUE — what's different?**
A: PRIMARY KEY uniquely identifies each row, never allows NULL, and only one is allowed per table. UNIQUE also enforces uniqueness, but allows NULL (even multiple NULLs, since `NULL ≠ NULL`), and a table can have several UNIQUE constraints.

**Q: Does AUTO_INCREMENT reuse a deleted ID?**
A: No. Deleting a row does not reset or reuse its AUTO_INCREMENT value — the counter always moves forward, even across deletes.

**Q: What's the difference between MODIFY and CHANGE?**
A: `MODIFY` changes a column's datatype/constraints but keeps its existing name. `CHANGE` can rename the column **and** change its datatype/constraints in the same statement — `MODIFY` alone cannot rename.

**Q: What do ON DELETE CASCADE / SET NULL / RESTRICT each do?**
A: `CASCADE` automatically deletes matching child rows when the parent row is deleted. `SET NULL` sets the child's foreign key column to NULL instead (the column must allow NULL). `RESTRICT` (the default-like behavior) blocks the parent delete entirely while matching child rows still exist.

**Q: Why does DDL auto-commit in MySQL?**
A: MySQL implicitly commits any currently open transaction before and after running a DDL statement, since DDL changes the database's structure. This is also why DDL can't be undone with `ROLLBACK`.

**Q: Difference between TRUNCATE, DELETE, and DROP?**
A: `DELETE` (DML) removes rows matching an optional `WHERE`, is rollback-able (on InnoDB), and fires triggers. `TRUNCATE` (DDL) removes **all** rows at once, doesn't support `WHERE`, resets `AUTO_INCREMENT`, and generally can't be rolled back. `DROP` removes the entire table — both structure and data — permanently.

### DML

**Q: What happens deleting a parent row with FK-linked children and no cascade rule?**
A: The `DELETE` fails with a foreign key constraint error — MySQL blocks it to prevent orphaned child rows, unless `ON DELETE CASCADE` or `ON DELETE SET NULL` was defined on that foreign key.

**Q: Is DML auto-committed by default in MySQL?**
A: Yes — `autocommit = 1` is MySQL's default session setting, so each DML statement commits immediately on its own, unless it's explicitly wrapped in `START TRANSACTION ... COMMIT`.
