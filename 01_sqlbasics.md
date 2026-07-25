# 01 — SQL Basics

> Reference DB used throughout this file: `college_db`
> Sources: MySQL 8.0 Official Reference Manual, GeeksforGeeks SQL section

---

## 📌 Reference Schema — `college_db` Database

A small college system with 4 related tables. We'll reuse this everywhere, including in later files (JOINs, subqueries, etc.), so get comfortable with it now.

```sql
CREATE DATABASE college_db;
USE college_db;

CREATE TABLE departments (
    department_id   INT PRIMARY KEY AUTO_INCREMENT,
    department_name VARCHAR(50)  NOT NULL UNIQUE,
    hod_name        VARCHAR(50),
    building        VARCHAR(30)
);

CREATE TABLE students (
    student_id      INT PRIMARY KEY AUTO_INCREMENT,
    name            VARCHAR(50)  NOT NULL,
    age             INT,
    gender          VARCHAR(10),
    department_id   INT,
    marks           DECIMAL(5,2),
    city            VARCHAR(50),
    admission_date  DATE,
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);

CREATE TABLE courses (
    course_id       INT PRIMARY KEY AUTO_INCREMENT,
    course_name     VARCHAR(50) NOT NULL,
    department_id   INT,
    credits         INT,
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

**Sample data — `departments`**

| department_id | department_name | hod_name       | building |
|---------------|------------------|-----------------|----------|
| 1             | CSE              | Dr. Rao         | Block A  |
| 2             | ECE              | Dr. Kavitha     | Block B  |
| 3             | Mechanical       | Dr. Prasad      | Block C  |

**Sample data — `students`**

| student_id | name    | age | gender | department_id | marks | city      | admission_date |
|-----------:|---------|-----|--------|---------------|-------|-----------|-----------------|
| 1          | Aditi   | 17  | F      | 1             | 91.50 | Hyderabad | 2023-06-01      |
| 2          | Rahul   | 16  | M      | 2             | 78.20 | Chennai   | 2023-06-03      |
| 3          | Veeraj  | 18  | M      | 1             | 88.00 | Hyderabad | 2022-06-05      |
| 4          | Sneha   | 17  | F      | 3             | 95.75 | Mumbai    | 2023-06-01      |
| 5          | Kiran   | 16  | M      | 2             | 60.00 | Delhi     | 2023-07-10      |
| 6          | Meera   | NULL| F      | 1             | NULL  | Hyderabad | 2023-06-01      |

**Sample data — `courses`**

| course_id | course_name         | department_id | credits |
|-----------|---------------------|---------------|---------|
| 1         | Data Structures     | 1             | 4       |
| 2         | Digital Electronics | 2             | 3       |
| 3         | Thermodynamics      | 3             | 4       |
| 4         | DBMS                | 1             | 4       |

**Sample data — `enrollments`**

| enroll_id | student_id | course_id | enrollment_date | grade |
|-----------|------------|-----------|-------------------|-------|
| 1         | 1          | 1         | 2023-08-01        | A     |
| 2         | 1          | 4         | 2023-08-01        | A+    |
| 3         | 2          | 2         | 2023-08-02        | B     |
| 4          | 3         | 4         | 2022-08-05        | A     |

*(Note: `department_id`, `student_id`, `course_id` are the foreign keys that connect these 4 tables — this is exactly the kind of schema you'll see in real interview SQL rounds.)*

---

## 1. Introduction to SQL

**Definition:**
SQL (Structured Query Language) is the standard language used to create, manage, query, and manipulate data stored in a Relational Database Management System (RDBMS) like MySQL, PostgreSQL, Oracle, SQL Server.

**Key characteristics:**
- Declarative — you specify *what* result you want; the query optimizer decides *how* to fetch it.
- Operates on relations (tables) made of rows (records/tuples) and columns (fields/attributes).
- Standardized by ANSI/ISO, with vendor-specific dialect differences (MySQL vs PostgreSQL vs SQL Server all diverge in small ways — e.g., `LIMIT` vs `TOP` vs `FETCH FIRST`).
- Case-insensitive keywords by convention SQL keywords are written in UPPERCASE (`SELECT`, `WHERE`) purely as a style convention — MySQL doesn't require it.

**Why a relational, multi-table schema like `college_db` matters:** Real systems are never one flat table. A `students` table connects to `departments` (many students → one department) and, through `enrollments`, to `courses` (many-to-many: a student takes many courses, a course has many students). Understanding these relationships early makes JOINs (Phase 4) click much faster later.

**Why it matters for interviews:** Nearly every backend/data/analyst interview includes a SQL round testing both syntax fluency and *why*-level understanding (e.g., "why would this query be slow on a million-row table?").

---

## 2. SQL Categories (Sub-languages)

A classic opening interview question: *"What are the categories of SQL commands?"*

| Category | Full Form | Purpose | Commands |
|----------|-----------|---------|----------|
| DDL | Data Definition Language | Defines/modifies structure | CREATE, ALTER, DROP, TRUNCATE, RENAME |
| DML | Data Manipulation Language | Modifies data | INSERT, UPDATE, DELETE |
| DQL | Data Query Language | Retrieves data | SELECT |
| DCL | Data Control Language | Controls access/permissions | GRANT, REVOKE |
| TCL | Transaction Control Language | Manages transactions | COMMIT, ROLLBACK, SAVEPOINT |

---

### 2.1 DDL — Data Definition Language

**Definition:** Commands that define or change the **structure** of database objects (databases, tables, indexes, views, constraints) — not the data inside them. In MySQL, DDL statements are **auto-committed**: you cannot roll them back with `ROLLBACK`, and running one mid-transaction silently commits everything before it.

#### Full syntax structures

```sql
-- Database level
CREATE DATABASE db_name;
DROP DATABASE db_name;

-- Table level
CREATE TABLE table_name (
    column1 datatype constraints,
    column2 datatype constraints,
    ...
    [table_constraints]
);

ALTER TABLE table_name ADD column_name datatype [constraints];
ALTER TABLE table_name ADD CONSTRAINT constraint_name FOREIGN KEY (col) REFERENCES other_table(col);
ALTER TABLE table_name MODIFY column_name new_datatype;
ALTER TABLE table_name CHANGE old_col_name new_col_name datatype;   -- MySQL-specific: rename + retype together
ALTER TABLE table_name DROP COLUMN column_name;
ALTER TABLE table_name DROP FOREIGN KEY constraint_name;
ALTER TABLE table_name RENAME COLUMN old_name TO new_name;
ALTER TABLE table_name RENAME TO new_table_name;

DROP TABLE table_name;
TRUNCATE TABLE table_name;
RENAME TABLE old_name TO new_name;

-- Index level (also DDL)
CREATE INDEX idx_name ON table_name(column_name);
DROP INDEX idx_name ON table_name;
```

#### Examples (using `college_db`)

1. **Create the whole schema** (already shown above) — note how `students`, `courses`, and `enrollments` all use `FOREIGN KEY` to enforce that a `department_id` or `student_id` must actually exist in the parent table. This is **referential integrity**, defined entirely through DDL.

2. **Add a new column** to track scholarship status:
```sql
ALTER TABLE students ADD scholarship BOOLEAN DEFAULT FALSE;
```

3. **Widen a column** because department names are getting longer:
```sql
ALTER TABLE departments MODIFY department_name VARCHAR(100);
```

4. **Rename AND retype in one step** using MySQL's `CHANGE` (standard `ALTER...MODIFY` can only retype, not rename):
```sql
ALTER TABLE students CHANGE city hometown VARCHAR(80);
```

5. **Add a foreign key to an existing table** (common when a schema evolves):
```sql
ALTER TABLE courses
  ADD CONSTRAINT fk_course_dept
  FOREIGN KEY (department_id) REFERENCES departments(department_id);
```

6. **Drop a column no longer needed:**
```sql
ALTER TABLE students DROP COLUMN scholarship;
```

7. **Create an index to speed up lookups** by department (very common in real schemas, and a DDL topic that bridges into indexing later):
```sql
CREATE INDEX idx_students_dept ON students(department_id);
```

8. **Truncate vs Drop, applied to the child table `enrollments`:**
```sql
TRUNCATE TABLE enrollments;   -- wipes all rows, keeps structure, resets AUTO_INCREMENT
DROP TABLE enrollments;       -- removes rows AND the table itself entirely
```

9. **Rename a table:**
```sql
RENAME TABLE students TO learners;
```

#### Special cases / gotchas
- Because `students`, `courses`, and `enrollments` are linked by foreign keys, `DROP TABLE departments` will **fail** while `students`/`courses` still reference it — you must drop child tables first, remove the FK constraint, or use `SET FOREIGN_KEY_CHECKS = 0;` temporarily (risky — only for controlled scripts/migrations).
- `TRUNCATE TABLE enrollments` works fine on its own (it's the "grandchild" table here with nothing depending on it), but `TRUNCATE TABLE students` will fail if `enrollments` rows still reference existing `student_id`s, because TRUNCATE can't cascade through FKs.
- `ALTER TABLE ... MODIFY` shrinking a datatype (e.g., `VARCHAR(50)` → `VARCHAR(10)`) can silently truncate existing data or throw an error depending on `sql_mode` strictness.
- DDL auto-commits — so if you're inside `START TRANSACTION` and run an `ALTER TABLE`, everything before it is now permanently committed, even if you later call `ROLLBACK`.

#### Common mistakes
- Confusing `DELETE` (DML, rollback-able, respects FK constraints row by row, fires triggers) with `TRUNCATE` (DDL, whole-table, blocked entirely by FK references, no triggers).
- Forgetting to add `FOREIGN KEY` constraints when creating child tables like `enrollments`, which lets "orphan" rows sneak in (e.g., an enrollment pointing to a `student_id` that doesn't exist).
- Trying to `TRUNCATE` a parent table (`departments`) while child tables (`students`) still hold references to it.

#### Interview questions
- Difference between DELETE, TRUNCATE, and DROP?
- Why does TRUNCATE fail on a table that other tables have foreign keys pointing into?
- What's the difference between `ALTER ... MODIFY` and `ALTER ... CHANGE` in MySQL?
- Why do DDL statements auto-commit?

#### Revision points
- DDL = structure & constraints, not data.
- Auto-commits in MySQL — breaks transactions if run mid-transaction.
- FK constraints (defined via DDL) are why TRUNCATE/DROP order matters across related tables.

---

### 2.2 DML — Data Manipulation Language

**Definition:** Commands that manipulate the **data** inside tables without altering their structure. DML changes **can** be rolled back inside a transaction, provided the storage engine is InnoDB (MySQL's default and the only common engine with real transaction support).

#### Full syntax structures

```sql
INSERT INTO table_name (col1, col2, ...) VALUES (val1, val2, ...);
INSERT INTO table_name VALUES (val1, val2, ...);                  -- all columns, positional
INSERT INTO table_name (col1, col2) VALUES (v1,v2), (v3,v4);      -- multi-row insert
INSERT INTO table_name (col1, col2) SELECT colA, colB FROM other_table WHERE condition;  -- insert from query

UPDATE table_name SET col1 = val1, col2 = val2 WHERE condition;

DELETE FROM table_name WHERE condition;
```

#### Examples (using `college_db`)

1. **Insert a new department:**
```sql
INSERT INTO departments (department_name, hod_name, building)
VALUES ('Civil', 'Dr. Menon', 'Block D');
```

2. **Insert a new student, referencing an existing department by its known ID:**
```sql
INSERT INTO students (name, age, gender, department_id, marks, city, admission_date)
VALUES ('Arjun', 17, 'M', 1, 82.40, 'Bangalore', '2023-06-02');
```

3. **Insert multiple rows in one statement** (new enrollments):
```sql
INSERT INTO enrollments (student_id, course_id, enrollment_date, grade)
VALUES
  (2, 4, '2023-08-03', 'B+'),
  (4, 3, '2023-08-04', 'A');
```

4. **Insert derived from another query** — enroll every CSE student into the DBMS course (course_id 4):
```sql
INSERT INTO enrollments (student_id, course_id, enrollment_date)
SELECT student_id, 4, '2023-09-01'
FROM students
WHERE department_id = 1;
```

5. **Update a single student's marks:**
```sql
UPDATE students SET marks = 93.00 WHERE student_id = 2;
```

6. **Update multiple columns at once, moving a student to a different department:**
```sql
UPDATE students SET department_id = 3, city = 'Mumbai' WHERE name = 'Kiran';
```

7. **Conditional bulk update** — give every ECE student (department_id = 2) 5 bonus marks:
```sql
UPDATE students SET marks = marks + 5 WHERE department_id = 2;
```

8. **Update using a join-like subquery** — bump marks for all students enrolled in DBMS:
```sql
UPDATE students
SET marks = marks + 3
WHERE student_id IN (SELECT student_id FROM enrollments WHERE course_id = 4);
```

9. **Delete a specific enrollment record:**
```sql
DELETE FROM enrollments WHERE enroll_id = 3;
```

10. **Delete with a subquery condition** — remove all enrollments for students with marks below 60 (cleanup scenario):
```sql
DELETE FROM enrollments
WHERE student_id IN (SELECT student_id FROM students WHERE marks < 60);
```

#### Special cases / gotchas
- Running `UPDATE`/`DELETE` **without WHERE** touches every row in the table — one of the most common real-world SQL disasters. Always write the equivalent `SELECT ... WHERE ...` first, check the rows returned, *then* convert to UPDATE/DELETE.
- Deleting a `students` row that still has matching rows in `enrollments` will **fail** by default (FK constraint violation), unless the FK was defined with `ON DELETE CASCADE` — a very common interview follow-up: *"What happens if you try to delete a parent row with dependent child rows?"*
- `INSERT INTO ... SELECT` (example 4 above) is a DML statement even though it *reads* via a SELECT — the write target (`enrollments`) is what classifies it as DML.
- MySQL's `sql_safe_updates` mode blocks UPDATE/DELETE that don't use a key column in WHERE — worth enabling while practicing.

#### Common mistakes
- Forgetting WHERE in UPDATE/DELETE.
- Trying to delete a department row from `departments` while `students`/`courses` still reference it, and not understanding *why* it's blocked (FK constraint, not a bug).
- Mismatched column/value counts, or omitting the column list in INSERT and getting values in the wrong columns after a schema change.

#### Interview questions
- What happens if you DELETE a parent row that has child rows referencing it via FK? What are `ON DELETE CASCADE` / `ON DELETE SET NULL` / `ON DELETE RESTRICT`?
- Is DML auto-committed in MySQL? (Depends on the `autocommit` session variable — ON by default, but can be wrapped in an explicit transaction.)
- Difference between `INSERT INTO ... VALUES` and `INSERT INTO ... SELECT`?

#### Revision points
- DML = data, not structure; rollback-able in InnoDB.
- FK constraints affect DELETE behavior on parent tables — know `CASCADE` / `SET NULL` / `RESTRICT`.
- Always dry-run destructive UPDATE/DELETE as a SELECT first.

---

### 2.3 DQL — Data Query Language

**Definition:** The command used purely to **retrieve** data — `SELECT`. Technically the only member of this category, and it gets a full deep-dive in Section 3 below since it's the command you'll write the most.

```sql
SELECT column1, column2 FROM table_name WHERE condition;
```

**Note:** Some textbooks fold DQL into DML since SELECT doesn't "manipulate" stored data — but in interviews, treating SELECT as its own category (DQL) is the expected, standard answer, and it's worth stating explicitly if asked "what category is SELECT?"

---

### 2.4 DCL — Data Control Language

**Definition:** Commands that control **access and permissions** on database objects — who is allowed to do what, at what scope (whole server, a database, a table, even specific columns).

#### Full syntax structures
```sql
GRANT privilege_type [, privilege_type ...] ON object TO 'user'@'host';
REVOKE privilege_type [, privilege_type ...] ON object FROM 'user'@'host';
SHOW GRANTS FOR 'user'@'host';
```

#### Examples

1. Give a reporting user **read-only** access to the whole `college_db`:
```sql
GRANT SELECT ON college_db.* TO 'reporting_user'@'localhost';
```

2. Give a registrar-role user rights to manage enrollments specifically:
```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON college_db.enrollments TO 'registrar'@'localhost';
```

3. Give full privileges on the whole database to an admin:
```sql
GRANT ALL PRIVILEGES ON college_db.* TO 'admin_user'@'localhost';
```

4. Restrict a teaching-staff user to INSERT/UPDATE only on `students`, no DELETE (principle of least privilege):
```sql
GRANT INSERT, UPDATE ON college_db.students TO 'teacher'@'localhost';
```

5. Revoke a previously granted privilege after a role changes:
```sql
REVOKE DELETE ON college_db.enrollments FROM 'registrar'@'localhost';
```

6. Check what a user currently has:
```sql
SHOW GRANTS FOR 'teacher'@'localhost';
```

7. Apply changes immediately after manually editing grant tables:
```sql
FLUSH PRIVILEGES;
```

#### Special cases
- DCL is rarely tested as *write-a-query*, but shows up often as **theory**: "What are DCL commands, and why does least-privilege access matter?"
- Column-level GRANTs are possible too (`GRANT SELECT (name, marks) ON students TO ...`) — worth mentioning as a deeper-knowledge point in interviews.
- `FLUSH PRIVILEGES` is only needed after directly editing MySQL's internal grant tables — not usually required after normal `GRANT`/`REVOKE` statements.

#### Interview questions
- Difference between GRANT and REVOKE?
- What is the principle of least privilege, and how does DCL enforce it?
- Can you grant access to specific columns only?

#### Revision points
- DCL = permissions, not data or structure.
- GRANT gives access, REVOKE removes it; `SHOW GRANTS` audits it.

---

### 2.5 TCL — Transaction Control Language

**Definition:** Commands that manage **transactions** — groups of DML statements that must succeed or fail together, forming the basis of the ACID properties (covered in depth in the DBMS notes file).

#### Full syntax structures
```sql
START TRANSACTION;    -- or: BEGIN;
    -- DML statements here
SAVEPOINT savepoint_name;
COMMIT;                -- makes all changes since START TRANSACTION permanent
ROLLBACK;              -- undoes all changes since START TRANSACTION
ROLLBACK TO savepoint_name;   -- undoes only changes made after that savepoint
RELEASE SAVEPOINT savepoint_name;  -- discards a savepoint without rolling back
```

#### Examples (using `college_db`)

1. **Basic transaction — bulk grade update, committed:**
```sql
START TRANSACTION;
UPDATE enrollments SET grade = 'A' WHERE course_id = 4 AND grade = 'A+';
COMMIT;
```

2. **Rollback on a mistake:**
```sql
START TRANSACTION;
DELETE FROM enrollments WHERE course_id = 1;  -- wrong course_id, meant to target a test row
ROLLBACK;   -- undoes the delete completely
```

3. **SAVEPOINT for partial rollback across multiple related updates:**
```sql
START TRANSACTION;
UPDATE students SET marks = 100 WHERE student_id = 1;
SAVEPOINT after_student1;
UPDATE students SET marks = 0 WHERE student_id = 2;   -- this one's a mistake
ROLLBACK TO after_student1;    -- undoes only student 2's update
COMMIT;                         -- student 1's update is kept
```

4. **Multi-table atomic operation** — admit a new student AND enroll them in a course as one unit; either both happen or neither does:
```sql
START TRANSACTION;

INSERT INTO students (name, age, gender, department_id, marks, city, admission_date)
VALUES ('Isha', 17, 'F', 2, 74.5, 'Chennai', '2023-08-01');

INSERT INTO enrollments (student_id, course_id, enrollment_date)
VALUES (LAST_INSERT_ID(), 2, '2023-08-01');

COMMIT;
```
If the second INSERT fails (say, an invalid `course_id`), you can `ROLLBACK` and the student insert is undone too — no "half-admitted" student left behind.

5. **Checking and toggling autocommit:**
```sql
SELECT @@autocommit;
SET autocommit = 0;   -- now every statement stays open until explicit COMMIT
-- ... run several DML statements ...
COMMIT;
SET autocommit = 1;   -- back to default MySQL behavior
```

#### Special cases / gotchas
- TCL only has real effect on **transactional storage engines** (InnoDB). MySQL's older `MyISAM` engine ignores COMMIT/ROLLBACK semantics — this is a classic interview trap question.
- MySQL's default is `autocommit = 1`: every standalone statement is implicitly its own transaction unless you explicitly `START TRANSACTION`.
- Running a DDL statement (like `ALTER TABLE`) *inside* a transaction triggers an implicit commit — everything before it becomes permanent immediately, and `ROLLBACK` afterward won't undo it.
- Foreign key checks are enforced *within* a transaction too — example 4 above will actually fail and roll back cleanly if `course_id` doesn't exist in `courses`.

#### Common mistakes
- Assuming ROLLBACK works after DDL ran in between (it won't reach past the implicit commit point).
- Forgetting `autocommit` is ON by default, so a single UPDATE outside a transaction block is already permanent.
- Using TRUNCATE inside a transaction expecting it to be rollback-able like DELETE — it isn't, reliably, since it's DDL.

#### Interview questions
- What is a transaction, and what does ACID stand for? *(full detail in the DBMS file)*
- Difference between COMMIT and SAVEPOINT?
- Does TRUNCATE respect ROLLBACK? Why not?
- Which MySQL storage engine is required for real transaction support?

#### Revision points
- TCL = transaction boundaries; only InnoDB honors them properly.
- DDL inside a transaction = implicit commit = broken rollback chain.
- SAVEPOINT enables partial rollback without discarding the whole transaction.

---

## 3. SELECT — The Core of DQL

**Definition:** `SELECT` retrieves rows from one or more tables based on specified columns and conditions. It's the single most-used SQL statement, and the one interviewers spend the most time probing.

### Full syntax structure (with logical clause order)

```sql
SELECT [DISTINCT] column1, column2, ...
FROM table_name
[WHERE condition]
[GROUP BY column]
[HAVING condition]
[ORDER BY column [ASC|DESC]]
[LIMIT count [OFFSET skip]];
```

**Critical interview point — Logical execution order** (different from written/typed order):
```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```
This single fact explains why a SELECT-defined alias can't be used in WHERE (WHERE runs before SELECT logically) but can be used in ORDER BY (which runs after).

### Examples (using `college_db`)

1. **Select all columns and rows:**
```sql
SELECT * FROM students;
```

2. **Select specific columns only:**
```sql
SELECT name, marks, department_id FROM students;
```

3. **Select with a computed/expression column:**
```sql
SELECT name, marks, marks * 0.01 AS marks_fraction FROM students;
```

4. **Select with WHERE + ORDER BY + LIMIT combined** — top 2 CSE students by marks:
```sql
SELECT name, marks
FROM students
WHERE department_id = 1
ORDER BY marks DESC
LIMIT 2;
```

5. **Select from a different table entirely** — list all courses with their credit load:
```sql
SELECT course_name, credits FROM courses;
```

6. **Select a constant/expression without touching any table** (useful for quick checks):
```sql
SELECT 1 + 1 AS result;
SELECT NOW() AS current_time;
```

7. **Select with a subquery inside the column list** — show each student alongside the department's HOD name:
```sql
SELECT name,
       (SELECT hod_name FROM departments d WHERE d.department_id = s.department_id) AS hod
FROM students s;
```
*(This is a preview of correlated subqueries — covered fully in Phase 5, but useful to see early.)*

### Special cases
- `SELECT *` is convenient but discouraged in production — pulls unneeded columns, breaks silently if the schema changes, and can prevent index-only ("covering index") optimizations.
- Column order in the SELECT list controls output order — it's independent of the table's physical column order.
- A SELECT with no FROM clause is valid in MySQL (example 6) — useful for testing expressions or functions.

### Common mistakes
- Referencing a SELECT-defined alias inside the *same query's* WHERE clause — fails due to logical execution order.
- Assuming row order is guaranteed without `ORDER BY` — it isn't, ever, even if it "looks" consistent in testing.

### Interview questions
- What is the logical order of execution of a SQL query?
- Why is `SELECT *` discouraged in production code?
- Can WHERE use a column alias defined in SELECT? Why or why not?

### Revision points
- Logical order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.
- Written order ≠ execution order.

---

## 4. WHERE — Filtering Rows

**Definition:** Filters rows **before** grouping/aggregation, keeping only rows where the condition evaluates to `TRUE`.

### Syntax
```sql
SELECT columns FROM table_name WHERE condition;
```

### Examples

1. **Simple equality filter** — students in Hyderabad:
```sql
SELECT * FROM students WHERE city = 'Hyderabad';
```

2. **Numeric comparison** — high scorers:
```sql
SELECT name, marks FROM students WHERE marks > 80;
```

3. **AND across columns** — CSE students scoring above 85:
```sql
SELECT * FROM students WHERE department_id = 1 AND marks > 85;
```

4. **OR across values** — students from Delhi or Mumbai:
```sql
SELECT * FROM students WHERE city = 'Delhi' OR city = 'Mumbai';
```

5. **NULL check** — students with no recorded marks yet:
```sql
SELECT * FROM students WHERE marks IS NULL;
SELECT * FROM students WHERE marks IS NOT NULL;
```

6. **Filtering with a subquery** — students scoring above the college average:
```sql
SELECT name FROM students
WHERE marks > (SELECT AVG(marks) FROM students);
```

7. **Filtering using another table via subquery** — students enrolled in the DBMS course:
```sql
SELECT name FROM students
WHERE student_id IN (SELECT student_id FROM enrollments WHERE course_id = 4);
```

8. **Filtering on a date range** — students admitted in June 2023:
```sql
SELECT name, admission_date FROM students
WHERE admission_date BETWEEN '2023-06-01' AND '2023-06-30';
```

### Special cases / gotchas
- `WHERE column = NULL` always returns **zero rows** — NULL means "unknown," and unknown can't be tested with `=`. Must use `IS NULL` / `IS NOT NULL`.
- `WHERE` cannot filter on aggregates (`WHERE COUNT(*) > 5` is invalid syntax) — that's `HAVING`'s job, evaluated after `GROUP BY`.
- String comparisons are typically **case-insensitive** under MySQL's default collation (e.g. `utf8mb4_general_ci`), so `WHERE city = 'hyderabad'` still matches `'Hyderabad'`.
- Filtering across tables in WHERE (examples 6–7) works via subqueries even before you've learned JOIN syntax — good to know both approaches exist.

### Common mistakes
- Using `=` instead of `IS NULL`.
- Operator precedence surprises: `WHERE department_id = 1 OR department_id = 2 AND marks > 90` doesn't mean what most people expect, since `AND` binds tighter than `OR` — use parentheses: `WHERE department_id = 1 OR (department_id = 2 AND marks > 90)`.

### Interview questions
- Why does `WHERE x = NULL` return no rows?
- Difference between WHERE and HAVING?
- How would you filter students based on a condition in a *related* table without using JOIN?

### Revision points
- WHERE filters rows before grouping; no aggregates allowed.
- NULL needs `IS NULL` / `IS NOT NULL`.
- Cross-table filtering is possible via subqueries in WHERE.

---

## 5. DISTINCT — Removing Duplicates

**Definition:** Returns only unique combinations of the selected column(s) from the result set — it does not modify the underlying table.

### Syntax
```sql
SELECT DISTINCT column1, column2 FROM table_name;
```

### Examples

1. **Unique cities students come from:**
```sql
SELECT DISTINCT city FROM students;
```

2. **Unique department IDs actually in use among students** (useful sanity check vs. all departments):
```sql
SELECT DISTINCT department_id FROM students;
```

3. **DISTINCT across multiple columns** — unique (department, city) combinations:
```sql
SELECT DISTINCT department_id, city FROM students;
```
This gives unique *pairs*, not independent unique department_ids and unique cities.

4. **Counting unique values:**
```sql
SELECT COUNT(DISTINCT city) AS unique_cities FROM students;
```

5. **DISTINCT combined with a related table** — which courses actually have at least one enrollment:
```sql
SELECT DISTINCT course_id FROM enrollments;
```

6. **DISTINCT with NULL** — NULL is treated as a single distinct value:
```sql
SELECT DISTINCT marks FROM students;
```

7. **Using DISTINCT to find how many different grades have been awarded:**
```sql
SELECT COUNT(DISTINCT grade) FROM enrollments;
```

### Special cases / gotchas
- `DISTINCT` applies to the **whole selected row** when multiple columns are involved — not per-column independently.
- `SELECT DISTINCT` can be costly on large tables since MySQL often needs an internal sort or hash pass to detect duplicates.
- `COUNT(DISTINCT col)` **ignores NULLs** — different from a plain `SELECT DISTINCT col`, where NULL shows up once as its own row.

### Common mistakes
- Assuming `SELECT DISTINCT department_id, city` gives unique department_ids and unique cities separately.
- Reaching for DISTINCT to "fix" duplicate rows that are actually caused by an incorrect JOIN — treats the symptom, not the cause.

### Interview questions
- Does DISTINCT treat NULL as a duplicate value?
- How is `SELECT DISTINCT col1, col2` different from deduplicating each column independently?
- Why might `SELECT DISTINCT` on a joined query be a "smell" rather than a real fix?

### Revision points
- DISTINCT = unique rows/combinations, not unique per column.
- NULL collapses to one value under DISTINCT; `COUNT(DISTINCT ...)` excludes NULL entirely.

---

## 6. ORDER BY — Sorting Results

**Definition:** Sorts the final result set by one or more columns, ascending (`ASC`, default) or descending (`DESC`).

### Syntax
```sql
SELECT columns FROM table_name
ORDER BY column1 [ASC|DESC], column2 [ASC|DESC];
```

### Examples

1. **Sort ascending (default) by marks:**
```sql
SELECT name, marks FROM students ORDER BY marks;
```

2. **Sort descending:**
```sql
SELECT name, marks FROM students ORDER BY marks DESC;
```

3. **Sort by multiple columns** — department ascending, then marks descending within each department:
```sql
SELECT name, department_id, marks FROM students
ORDER BY department_id ASC, marks DESC;
```

4. **Sort by column position** (works, but avoid in production — breaks if SELECT list changes):
```sql
SELECT name, marks FROM students ORDER BY 2 DESC;
```

5. **Sort by an expression:**
```sql
SELECT name, marks FROM students ORDER BY marks * -1;
```

6. **NULLs in ORDER BY** — MySQL treats NULL as the smallest value:
```sql
SELECT name, marks FROM students ORDER BY marks ASC;   -- NULL marks appear FIRST
SELECT name, marks FROM students ORDER BY marks DESC;  -- NULL marks appear LAST
```

7. **Sort using a related table's data via subquery** — students ordered by their department's name alphabetically:
```sql
SELECT s.name,
       (SELECT department_name FROM departments d WHERE d.department_id = s.department_id) AS dept
FROM students s
ORDER BY dept;
```

### Special cases / gotchas
- `ORDER BY` runs **after** `SELECT` logically, so it *can* reference a SELECT alias — unlike WHERE.
- Sorting on a non-indexed column on a large table can trigger a `filesort` (visible in `EXPLAIN`), which is a common performance-tuning discussion point.
- `ORDER BY` + `LIMIT` is the standard "top N" pattern — but LIMIT alone (no ORDER BY) gives no row-order guarantee.

### Common mistakes
- Assuming default row order reflects insertion order — MySQL gives no such guarantee without explicit ORDER BY.
- Forgetting NULLs sort first in ASC, which can unexpectedly put incomplete records at the top of a report.

### Interview questions
- Where do NULLs land in ascending vs. descending order?
- Why can ORDER BY use a SELECT alias but WHERE cannot?
- What is a filesort, and when does MySQL need one?

### Revision points
- Default is ASC; NULL = smallest.
- Pair with LIMIT for reliable "top N" results.

---

## 7. LIMIT — Restricting Row Count

**Definition:** Restricts the number of rows returned. MySQL-specific syntax (other RDBMS use `TOP` or `FETCH FIRST`).

### Syntax
```sql
SELECT columns FROM table_name LIMIT count;
SELECT columns FROM table_name LIMIT offset, count;    -- MySQL shorthand
SELECT columns FROM table_name LIMIT count OFFSET offset;  -- standard form
```

### Examples

1. **First 3 rows (unordered — not reliable without ORDER BY):**
```sql
SELECT * FROM students LIMIT 3;
```

2. **Top 3 highest scorers (reliable, paired with ORDER BY):**
```sql
SELECT name, marks FROM students ORDER BY marks DESC LIMIT 3;
```

3. **Pagination — page 2 of enrollments, 2 rows per page:**
```sql
SELECT * FROM enrollments ORDER BY enroll_id LIMIT 2 OFFSET 2;
-- equivalent shorthand:
SELECT * FROM enrollments ORDER BY enroll_id LIMIT 2, 2;
```

4. **Single highest scorer overall:**
```sql
SELECT name, marks FROM students ORDER BY marks DESC LIMIT 1;
```

5. **Classic "Nth highest" interview pattern** — 2nd highest marks:
```sql
SELECT DISTINCT marks FROM students
ORDER BY marks DESC
LIMIT 1 OFFSET 1;
```

6. **Latest enrollment per the whole college** (most recent enrollment_date):
```sql
SELECT * FROM enrollments ORDER BY enrollment_date DESC LIMIT 1;
```

### Special cases / gotchas
- **LIMIT without ORDER BY is non-deterministic** — MySQL may return different rows across runs as the table changes internally. Always pair LIMIT with ORDER BY when the specific rows matter.
- MySQL's shorthand `LIMIT offset, count` reverses the argument order compared to standard `LIMIT count OFFSET offset` — a classic source of confusion switching between MySQL and other databases.
- Large `OFFSET` values (e.g. `OFFSET 100000`) are slow because MySQL still scans and discards all skipped rows internally — a known real-world pagination performance problem, usually solved with keyset/cursor-based pagination.

### Common mistakes
- Using LIMIT for "top N" without ORDER BY.
- Transposing the numbers when switching between `LIMIT x, y` and `LIMIT y OFFSET x`.

### Interview questions
- Why should LIMIT almost always be paired with ORDER BY?
- How do you get the Nth highest value using LIMIT/OFFSET?
- Why is deep OFFSET pagination inefficient, and what's a better alternative?

### Revision points
- LIMIT restricts count; OFFSET skips rows; never trust it without ORDER BY.
- Deep OFFSET pagination = real performance concern, worth mentioning as an optimization point.

---

## 8. Aliases — Renaming Columns and Tables

**Definition:** Temporary alternate names for columns or tables, used for readability or to shorten references in complex/multi-table queries.

### Syntax
```sql
-- Column alias
SELECT column_name AS alias_name FROM table_name;
SELECT column_name alias_name FROM table_name;   -- AS is optional in MySQL

-- Table alias
SELECT t.column_name FROM table_name AS t;
SELECT t.column_name FROM table_name t;          -- AS optional here too
```

### Examples

1. **Basic column alias:**
```sql
SELECT name AS student_name, marks AS score FROM students;
```

2. **Alias with a space (needs backticks):**
```sql
SELECT name AS `Student Name`, marks AS `Final Score` FROM students;
```

3. **Alias on a computed expression:**
```sql
SELECT name, marks, (marks / 100) * 4 AS gpa_scale FROM students;
```

4. **Table aliases across multiple related tables** — shortens references once JOINs come in:
```sql
SELECT s.name, c.course_name
FROM students AS s
JOIN enrollments AS e ON s.student_id = e.student_id
JOIN courses AS c ON e.course_id = c.course_id;
```

5. **Table alias required for a self-join** — pair up students from the same city:
```sql
SELECT a.name AS student1, b.name AS student2, a.city
FROM students a
JOIN students b ON a.city = b.city AND a.student_id <> b.student_id;
```

6. **Alias reused in ORDER BY (allowed) but NOT in WHERE (not allowed):**
```sql
SELECT name, marks * 0.01 AS scaled
FROM students
ORDER BY scaled DESC;   -- ✅ works, ORDER BY runs after SELECT

-- ❌ fails:
-- SELECT name, marks * 0.01 AS scaled FROM students WHERE scaled > 0.8;
```

7. **Aliasing a subquery result itself** (subqueries in FROM *must* be aliased in MySQL):
```sql
SELECT dept_avg.department_id, dept_avg.avg_marks
FROM (
    SELECT department_id, AVG(marks) AS avg_marks
    FROM students
    GROUP BY department_id
) AS dept_avg
WHERE dept_avg.avg_marks > 80;
```

### Special cases / gotchas
- `AS` is optional in MySQL for both column and table aliases, but writing it explicitly is generally recommended for readability, especially in interview answers.
- Aliases with spaces or reserved words must be wrapped in backticks (`` ` ``).
- Table aliases are **mandatory** in self-joins (example 5) since the same table name can't be referenced twice unambiguously otherwise.
- A derived table (subquery in FROM) **must** have an alias in MySQL — leaving it out is a syntax error.

### Common mistakes
- Using a SELECT alias inside WHERE (fails — WHERE runs before SELECT in logical order).
- Forgetting backticks around multi-word aliases.
- Forgetting to alias a FROM-subquery and hitting a syntax error.

### Interview questions
- Is `AS` mandatory for aliases in MySQL?
- Why are table aliases required in self-joins?
- Why must a derived table (subquery in FROM) always have an alias?

### Revision points
- Aliases are cosmetic/scoping tools — they don't change the underlying data.
- Mandatory in self-joins and for FROM-subqueries.
- Usable in ORDER BY/GROUP BY/HAVING, not WHERE (execution order).

---

## 🧠 Quick Revision Summary (Phase 1)

- **DDL** (structure): CREATE, ALTER, DROP, TRUNCATE, RENAME — auto-commits; FK order matters across `departments → students/courses → enrollments`.
- **DML** (data): INSERT, UPDATE, DELETE — rollback-able in InnoDB; FK constraints affect DELETE on parent rows.
- **DQL**: SELECT — the query command, its own category despite only reading data.
- **DCL** (permissions): GRANT, REVOKE — enforce least privilege.
- **TCL** (transactions): COMMIT, ROLLBACK, SAVEPOINT — only meaningful in InnoDB; DDL mid-transaction breaks the chain.
- **Logical execution order:** FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.
- **WHERE**: filters rows, no aggregates, `IS NULL` not `= NULL`, can filter using subqueries against related tables.
- **DISTINCT**: unique row combinations; NULL counts as one distinct value; `COUNT(DISTINCT)` excludes NULL.
- **ORDER BY**: NULL sorts first in ASC; pair with LIMIT for reliable "top N."
- **LIMIT**: always pair with ORDER BY; deep OFFSET pagination is a real perf issue.
- **Aliases**: optional `AS`; mandatory in self-joins and FROM-subqueries; usable everywhere except WHERE.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks SQL — https://www.geeksforgeeks.org/sql-tutorial/
