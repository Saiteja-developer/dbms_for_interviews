# 01 — SQL Basics

> DB used: `college_db`, starting with two tables (`departments`, `students`) that we grow as constraints are introduced.
> Datatypes used below are explained fully in `00_Datatypes.md` — here we just use them.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## Syntax notation used throughout

`[ ]` = optional. Example:
```sql
CREATE TABLE table_name (
    column_name datatype [constraint]
);
```
`[constraint]` can be skipped. Same notation MySQL's own docs use.

---

## 1. Setting up: two tables, no constraints yet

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

At this point MySQL has no idea `students.department_id` relates to `departments.department_id` — that's just a naming convention we chose. Nothing stops duplicate `student_id`s or a `department_id` that doesn't exist anywhere. We'll fix both with constraints below — this mirrors how real schemas get built: rough draft first, rules added as requirements surface.

```sql
INSERT INTO departments VALUES (1, 'CSE'), (2, 'ECE');
INSERT INTO students VALUES
  (1, 'Aditi', 17, 1, 91.50, 'Hyderabad'),
  (2, 'Rahul', 16, 2, 78.20, 'Chennai'),
  (3, 'Veeraj', 18, 1, 88.00, 'Hyderabad');
```

---

## 2. SQL Categories

| Category | Purpose | Commands |
|----------|---------|----------|
| DDL | Structure | CREATE, ALTER, DROP, TRUNCATE, RENAME |
| DML | Data | INSERT, UPDATE, DELETE |
| DQL | Reading data | SELECT |
| DCL | Permissions | GRANT, REVOKE |
| TCL | Transaction control | COMMIT, ROLLBACK, SAVEPOINT |

Interview framing: DDL auto-commits in MySQL (can't be rolled back); DML is rollback-able on InnoDB; SELECT is sometimes lumped into DML by textbooks but is its own category (DQL) by the standard classification.

---

## 3. DDL — growing the schema with constraints

### 3.1 Full CREATE TABLE syntax

```sql
CREATE TABLE table_name (
    column_name datatype [NOT NULL] [DEFAULT value] [UNIQUE] [PRIMARY KEY] [AUTO_INCREMENT],
    ...
    [PRIMARY KEY (column_name)],
    [FOREIGN KEY (column_name) REFERENCES other_table(other_column)]
);
```

### 3.2 PRIMARY KEY

```sql
ALTER TABLE departments ADD PRIMARY KEY (department_id);
ALTER TABLE students ADD PRIMARY KEY (student_id);
```
Enforces uniqueness + `NOT NULL` on that column, and only one PRIMARY KEY per table (though it can span multiple columns — a **composite key**, e.g. `PRIMARY KEY (student_id, course_id)` in a join table).

### 3.3 AUTO_INCREMENT

```sql
ALTER TABLE students MODIFY student_id INT AUTO_INCREMENT;
ALTER TABLE departments MODIFY department_id INT AUTO_INCREMENT;
```
`MODIFY` changes an existing column's definition in place. AUTO_INCREMENT only makes sense on a key column (usually the PK) — MySQL auto-fills the next integer whenever you omit that column in an INSERT.

**Gotcha:** deleted values are **not** reused — if you delete row `id=5` and insert a new row, it does not become `id=5` again; the counter keeps moving forward. This is a common interview trick question ("will AUTO_INCREMENT reuse a deleted ID?" — no, by default).

### 3.4 NOT NULL

```sql
ALTER TABLE students MODIFY name VARCHAR(50) NOT NULL;
```
Forces every row to have a value. Only stops *future* bad inserts — existing NULLs must be cleaned up first, or the ALTER itself will fail.

### 3.5 UNIQUE

```sql
ALTER TABLE departments ADD CONSTRAINT unique_dept_name UNIQUE (department_name);
```
Like PRIMARY KEY but: multiple UNIQUE columns allowed per table, and NULL is allowed (in fact, multiple NULLs are allowed, since NULL ≠ NULL).

### 3.6 FOREIGN KEY

```sql
ALTER TABLE students
  ADD CONSTRAINT fk_student_dept
  FOREIGN KEY (department_id) REFERENCES departments(department_id);
```
Now `department_id` in `students` must already exist in `departments`, or the insert/update is rejected. This is **referential integrity**.

**Optional cascade behavior** (define at creation or via ALTER):
```sql
ALTER TABLE students
  ADD CONSTRAINT fk_student_dept
  FOREIGN KEY (department_id) REFERENCES departments(department_id)
  ON DELETE CASCADE          -- deleting a department deletes its students too
  ON UPDATE CASCADE;         -- updating a department_id updates it in students too
```
Other options: `ON DELETE SET NULL` (orphaned students get `department_id = NULL` instead of being deleted), `ON DELETE RESTRICT` (default-like behavior — blocks the delete, which is what we saw with no cascade defined).

### 3.7 Schema written fresh, with everything applied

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

### 3.8 Other DDL

```sql
ALTER TABLE students ADD scholarship BOOLEAN DEFAULT FALSE;
ALTER TABLE students DROP COLUMN scholarship;
ALTER TABLE students CHANGE city hometown VARCHAR(80);  -- rename + retype in one step (MySQL-specific)
CREATE INDEX idx_students_dept ON students(department_id);
TRUNCATE TABLE students;      -- wipes rows, keeps structure, resets AUTO_INCREMENT
DROP TABLE students;          -- removes table + data entirely
RENAME TABLE students TO learners;
```

**Gotcha:** `TRUNCATE`/`DROP` on `departments` fails while `students` still references it via FK (unless cascade is set) — the parent can't be removed while children depend on it.

### 3.9 Interview questions
- PRIMARY KEY vs UNIQUE — differences?
- Does AUTO_INCREMENT reuse deleted IDs?
- What do `ON DELETE CASCADE` / `SET NULL` / `RESTRICT` each do?
- Why does DDL auto-commit in MySQL?

---

## 4. DML

```sql
INSERT INTO table_name (col1, col2, ...) VALUES (v1, v2, ...);
INSERT INTO table_name (col1, col2) VALUES (v1,v2), (v3,v4);
INSERT INTO table_name (col1, col2) SELECT colA, colB FROM other_table WHERE condition;

UPDATE table_name SET col1 = v1 [, col2 = v2] [WHERE condition];

DELETE FROM table_name [WHERE condition];
```

**Examples:**
```sql
INSERT INTO departments (department_name) VALUES ('Mechanical');

INSERT INTO students (name, age, department_id, marks, city)
VALUES ('Sneha', 17, 1, 95.75, 'Mumbai');

UPDATE students SET marks = marks + 5 WHERE department_id = 1;

DELETE FROM students WHERE marks IS NULL;
```

**Gotchas:**
- No `WHERE` = every row affected. Always dry-run as a `SELECT` with the same condition first.
- `DELETE` on a parent row (`departments`) with dependent rows (`students`) fails without `ON DELETE CASCADE`/`SET NULL`.
- `INSERT ... SELECT` is still classified as DML — the write target decides the category, not the read source.

**Interview questions:**
- What happens deleting a parent row with FK-linked children and no cascade rule?
- Is DML auto-committed by default in MySQL? (Yes — `autocommit=1` is MySQL's default session setting, unless wrapped in `START TRANSACTION`.)

---

## 5. DQL — SELECT

```sql
SELECT [DISTINCT] column1, column2, ...
FROM table_name
[WHERE condition]
[GROUP BY column]
[HAVING condition]
[ORDER BY column [ASC|DESC]]
[LIMIT count [OFFSET skip]];
```

**Logical execution order** (not the order you type it):
```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```
This is why a `SELECT`-defined alias works in `ORDER BY` but not in `WHERE` (WHERE runs before SELECT logically).

```sql
SELECT name, marks, marks * 0.01 AS marks_fraction FROM students;
```

---

## 6. WHERE

```sql
SELECT columns FROM table_name WHERE condition;
```

```sql
SELECT * FROM students WHERE department_id = 1 AND marks > 85;
SELECT * FROM students WHERE city = 'Delhi' OR city = 'Mumbai';
SELECT * FROM students WHERE marks IS NULL;
SELECT name FROM students WHERE marks > (SELECT AVG(marks) FROM students);
```

**Gotchas:**
- `= NULL` never matches — use `IS NULL` / `IS NOT NULL`.
- No aggregates allowed in WHERE (`HAVING` handles that, post-GROUP BY).
- `AND` binds tighter than `OR` — use parentheses when mixing them.

---

## 7. DISTINCT

```sql
SELECT DISTINCT column1, column2 FROM table_name;
```
Applies to the whole selected row combination, not per-column independently. `COUNT(DISTINCT col)` ignores NULL; plain `SELECT DISTINCT col` shows NULL once, as its own value.

```sql
SELECT DISTINCT city FROM students;
SELECT COUNT(DISTINCT city) AS unique_cities FROM students;
```

---

## 8. ORDER BY

```sql
SELECT columns FROM table_name ORDER BY column1 [ASC|DESC], column2 [ASC|DESC];
```
NULL sorts as the smallest value — appears first in `ASC`, last in `DESC`.

```sql
SELECT name, department_id, marks FROM students
ORDER BY department_id ASC, marks DESC;
```

---

## 9. LIMIT

```sql
SELECT columns FROM table_name [ORDER BY column] LIMIT count [OFFSET skip];
```

```sql
SELECT name, marks FROM students ORDER BY marks DESC LIMIT 3;
SELECT DISTINCT marks FROM students ORDER BY marks DESC LIMIT 1 OFFSET 1;  -- 2nd highest
```

**Gotcha:** `LIMIT` without `ORDER BY` gives no guarantee about *which* rows you get. Large `OFFSET` values are slow (MySQL still scans and discards skipped rows) — real pagination at scale uses keyset/cursor pagination instead.

---

## 10. Aliases

```sql
SELECT column_name AS alias_name FROM table_name;
SELECT t.column_name FROM table_name AS t;
```
`AS` is optional in MySQL for both, but writing it is clearer. Mandatory for self-joins and for naming a subquery used in `FROM`.

```sql
SELECT name AS student_name, (marks/100)*4 AS gpa_scale FROM students;
SELECT a.name AS student1, b.name AS student2
FROM students a JOIN students b ON a.city = b.city AND a.student_id <> b.student_id;
```

---

## 🧠 Quick Revision

- Schema built up: no constraints → PRIMARY KEY → AUTO_INCREMENT → NOT NULL → UNIQUE → FOREIGN KEY (with optional CASCADE/SET NULL/RESTRICT).
- DDL = structure (auto-commits). DML = data (rollback-able on InnoDB). DQL = SELECT.
- Execution order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.
- `IS NULL` not `= NULL`; `HAVING` not `WHERE` for aggregates; `AND` binds tighter than `OR`.
- AUTO_INCREMENT never reuses deleted IDs.
- Deep `OFFSET` pagination is a real performance concern.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks SQL — https://www.geeksforgeeks.org/sql-tutorial/