# 01 — SQL Basics

> **Database:** `college_db`. We start with two tables and add rules (constraints) step by step.
> **Format:** every example = **Question → Query → Output → Why**. Table state is tracked after each change.
> DDL statements (CREATE, ALTER, DROP...) return no rows, so their "output" is what changed.
> 🎯 = asked a lot in interviews. 💼 = habit for real jobs.
> DCL (GRANT/REVOKE) and TCL (COMMIT/ROLLBACK) are in File 10.
> Datatypes are in File 00.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

**Syntax notation:** `[ ]` = optional, `UPPERCASE` = SQL keyword, `lowercase` = your own name or value.

---

## 1. Setup — two tables, no rules yet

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

INSERT INTO departments VALUES (1, 'CSE'), (2, 'ECE');
INSERT INTO students VALUES
  (1, 'Aditi',  17, 1, 91.50, 'Hyderabad'),
  (2, 'Rahul',  16, 2, 78.20, 'Chennai'),
  (3, 'Veeraj', 18, 1, 88.00, 'Hyderabad');
```
**Result:** two tables with data. Right now there are **no rules**: nothing stops two students with the same `student_id`, or a `department_id` that does not exist. We fix each gap with a constraint in Section 4.

| department_id | department_name |
|---:|---|
| 1 | CSE |
| 2 | ECE |

| student_id | name | age | department_id | marks | city |
|---:|---|---:|---:|---:|---|
| 1 | Aditi | 17 | 1 | 91.50 | Hyderabad |
| 2 | Rahul | 16 | 2 | 78.20 | Chennai |
| 3 | Veeraj | 18 | 1 | 88.00 | Hyderabad |

---

## 2. SQL has 5 families of commands

| Family | Purpose | Commands |
|---|---|---|
| **DDL** (Definition) | Builds and changes the **structure**. | CREATE, ALTER, DROP, TRUNCATE, RENAME |
| **DML** (Manipulation) | Changes the **data** inside tables. | INSERT, UPDATE, DELETE |
| **DQL** (Query) | **Reads** data. | SELECT |
| **DCL** (Control) | Gives or removes **permissions**. | GRANT, REVOKE (File 10) |
| **TCL** (Transaction) | Saves or undoes groups of changes. | COMMIT, ROLLBACK, SAVEPOINT (File 10) |

- 🎯 **DDL auto-commits** in MySQL. It cannot be rolled back, and it also commits any open transaction before it.
- DML can be rolled back on InnoDB, MySQL's default engine.
- Some books put `SELECT` under DML. The standard classification gives it its own family, DQL.

---

## 3. DDL — building the structure

### 3.1 CREATE
```sql
CREATE DATABASE database_name;
CREATE TABLE table_name (
    column_name datatype [NOT NULL] [DEFAULT value] [UNIQUE] [PRIMARY KEY] [AUTO_INCREMENT],
    ...
    [FOREIGN KEY (column_name) REFERENCES other_table(other_column)]
);
CREATE INDEX index_name ON table_name (column_name);
```
- `CREATE DATABASE` makes an empty database. `CREATE TABLE` makes an empty table. `CREATE INDEX` adds a lookup helper for faster searches.
- **Result:** no rows. A new empty structure exists.

### 3.2 ALTER — change an existing table

**Question:** The college wants to store each student's email. How do we add the column, change its size, rename it, and remove it?
```sql
ALTER TABLE students ADD email VARCHAR(50);                         -- add a column
ALTER TABLE students MODIFY email VARCHAR(100);                     -- change type or size, same name
ALTER TABLE students RENAME COLUMN email TO email_id;               -- rename only
ALTER TABLE students CHANGE email_id email VARCHAR(100);            -- rename AND retype in one step
ALTER TABLE students DROP COLUMN email;                             -- remove the column (and its data)
```
**Result:** no rows. The column appears, changes, and disappears. Other columns are untouched.

| MODIFY | CHANGE |
|---|---|
| `MODIFY` changes a column's datatype or rules but **keeps the same name**. | `CHANGE` is MySQL-only and can **rename and retype** in the same statement. |

More `ALTER` forms you will meet:
```sql
ALTER TABLE t ADD PRIMARY KEY (col);
ALTER TABLE t ADD CONSTRAINT name UNIQUE (col);
ALTER TABLE t ADD CONSTRAINT name FOREIGN KEY (col) REFERENCES other(col) [ON DELETE action] [ON UPDATE action];
ALTER TABLE t DROP PRIMARY KEY;
ALTER TABLE t DROP FOREIGN KEY name;
ALTER TABLE t DROP INDEX name;          -- also removes a UNIQUE constraint
ALTER TABLE t RENAME TO new_name;
```
> ⚠️ Shrinking a column (e.g. `VARCHAR(50)` → `VARCHAR(10)`) fails or cuts data that no longer fits. Check the data first.

### 3.3 🎯 DROP, TRUNCATE and DELETE — remove things, three different ways

**Question:** What is the difference between removing all students with each command?
```sql
DELETE FROM students;              -- DML: removes rows one by one (WHERE allowed), can be rolled back
TRUNCATE TABLE students;           -- DDL: removes ALL rows at once, no WHERE, resets AUTO_INCREMENT
DROP TABLE students;               -- DDL: removes rows AND the table itself
```
| Command | What it does |
|---|---|
| `DELETE` | `DELETE` removes only the rows you pick with `WHERE` (or all rows if you skip it), it can be rolled back on InnoDB, and the `AUTO_INCREMENT` counter keeps going from where it was. |
| `TRUNCATE` | `TRUNCATE` removes every row at once but keeps the empty table, it accepts no `WHERE`, it auto-commits so it cannot be rolled back, and it resets `AUTO_INCREMENT` to 1. |
| `DROP` | `DROP` removes the whole table with its rows and its structure, and it auto-commits so it cannot be rolled back. |

> ⚠️ **Do not run these three on your real `students` table.** They are shown only to compare what each one does. Try them on a throwaway copy, for example `CREATE TABLE students_copy AS SELECT * FROM students;`.

- `DROP TABLE IF EXISTS table_name;` avoids an error if the table is not there (useful in scripts).
- A parent table (`departments`) cannot be dropped or truncated while a child (`students`) has a foreign key to it.
- **After DROP:** `SELECT * FROM students` gives an error "table doesn't exist".

### 3.4 RENAME TABLE
```sql
RENAME TABLE old_name TO new_name;
RENAME TABLE a TO a_new, b TO b_new;       -- several at once
```
Same data, same structure, new name.

---

## 4. 🎯 Adding rules (constraints), one at a time

We take the rule-free tables from Section 1 and fix each gap.

### Step 1 — PRIMARY KEY
**Question:** How do we stop two students having the same `student_id`?
```sql
ALTER TABLE departments ADD PRIMARY KEY (department_id);
ALTER TABLE students    ADD PRIMARY KEY (student_id);
```
**Result:** no rows. From now on, a second row with `student_id = 1` is rejected.

**Why:** a primary key forces **unique + NOT NULL**. Only one per table, but it can cover several columns (a *composite key*).

### Step 2 — AUTO_INCREMENT
**Question:** How do we make MySQL pick the next id for us?
```sql
ALTER TABLE departments MODIFY department_id INT AUTO_INCREMENT;
ALTER TABLE students    MODIFY student_id    INT AUTO_INCREMENT;
```
**Result:** no rows. `INSERT` without an id now fills the next number.

**Why:** 🎯 deleted ids are **never reused**. The counter only moves forward.

### Step 3 — NOT NULL
**Question:** How do we make sure every student has a name?
```sql
ALTER TABLE students MODIFY name VARCHAR(50) NOT NULL;
```
**Result:** works, because no existing name is NULL. If one were NULL, this would fail until you fix that row.

### Step 4 — UNIQUE
**Question:** How do we stop two departments having the same name?
```sql
ALTER TABLE departments ADD CONSTRAINT unique_dept_name UNIQUE (department_name);
```
**Result:** works (CSE and ECE are different). A second 'CSE' is now rejected.

| PRIMARY KEY | UNIQUE |
|---|---|
| A table can have **only one** primary key, and it never allows NULL. | A table can have **many** unique constraints, and each allows NULL (even several NULLs, since one NULL is never equal to another). |

### Step 5 — FOREIGN KEY
**Question:** How do we stop a student pointing to a department that does not exist?
```sql
ALTER TABLE students
  ADD CONSTRAINT fk_student_dept
  FOREIGN KEY (department_id) REFERENCES departments(department_id)
  ON DELETE CASCADE
  ON UPDATE CASCADE;
```
**Result:** works, because every `students.department_id` (1 or 2) exists in `departments`. A student with `department_id = 9` is now rejected.

| Option | What happens when the parent row is deleted |
|---|---|
| `ON DELETE CASCADE` | The matching child rows are deleted too. Deleting CSE would also delete Aditi and Veeraj. |
| `ON DELETE SET NULL` | The child's foreign key becomes NULL instead (the column must allow NULL). |
| `ON DELETE RESTRICT` | The delete is blocked while child rows exist. This is also what happens when you write no option. |

> 💼 **At work:** `CASCADE` is convenient but dangerous, because one delete can wipe many rows. Many teams prefer `RESTRICT` or `SET NULL`.

### The same schema, written in one go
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
*(In a real project you build it like this from the start. The step-by-step version just shows what each rule adds.)*

---

## 5. DML — changing the data

```sql
INSERT INTO table_name (col1, col2, ...) VALUES (v1, v2, ...);
INSERT INTO table_name (col1, col2) VALUES (v1, v2), (v3, v4);          -- several rows
INSERT INTO table_name (col1, col2) SELECT a, b FROM other [WHERE ...];

UPDATE table_name SET col1 = v1 [, col2 = v2] [WHERE condition];

DELETE FROM table_name [WHERE condition];
```
Each example below builds on the table state left by the one before it.

### Example 1 — insert a student
**Question:** Add Sneha (17, CSE, 95.75, Mumbai). We leave out `student_id`, so MySQL picks it.
```sql
INSERT INTO students (name, age, department_id, marks, city)
VALUES ('Sneha', 17, 1, 95.75, 'Mumbai');
```
**Result:** `1 row inserted`. Sneha gets id **4**.

| student_id | name | age | department_id | marks | city |
|---:|---|---:|---:|---:|---|
| 1 | Aditi | 17 | 1 | 91.50 | Hyderabad |
| 2 | Rahul | 16 | 2 | 78.20 | Chennai |
| 3 | Veeraj | 18 | 1 | 88.00 | Hyderabad |
| 4 | Sneha | 17 | 1 | 95.75 | Mumbai |

### Example 2 — insert a department
**Question:** Add a new department, Mechanical.
```sql
INSERT INTO departments (department_name) VALUES ('Mechanical');
```
**Result:** `1 row inserted`. It gets id **3**, so `departments` now has CSE, ECE, Mechanical.

### Example 3 — 🎯 update many rows safely
**Question:** Give every CSE student 5 bonus marks.

Step 1, **preview first** with a `SELECT` using the same condition:
```sql
SELECT name, marks FROM students WHERE department_id = 1;
```
**Output:** Aditi 91.50, Veeraj 88.00, Sneha 95.75 (so 3 rows will change)

Step 2, run the update:
```sql
UPDATE students SET marks = marks + 5 WHERE department_id = 1;
```
**Result:** `3 rows affected`. Aditi 96.50, Veeraj 93.00, Sneha **100.75**. Rahul (department 2) is untouched.

> 💼 **At work:** with no `WHERE`, `UPDATE` and `DELETE` hit **every** row. Always run the same condition as a `SELECT` first, as above.
> ⚠️ Sneha now has 100.75, which is more than 100. `DECIMAL(5,2)` allows it. A `CHECK (marks <= 100)` rule would have blocked it (File 00).

**Undo the bonus** so the data goes back to normal for the rest of the files:
```sql
UPDATE students SET marks = marks - 5 WHERE department_id = 1;
```
**Result:** `3 rows affected`. Marks are back to 91.50, 88.00 and 95.75.

### Example 4 — delete with a condition
**Question:** Remove the Mechanical department, because no student is in it.
```sql
DELETE FROM departments WHERE department_name = 'Mechanical';
```
**Result:** `1 row affected`. `departments` is back to CSE and ECE. The counter does **not** go back: the next new department gets id **4**, not 3.

### Example 5 — a delete that matches nothing
**Question:** Delete students whose marks are missing.
```sql
DELETE FROM students WHERE marks IS NULL;
```
**Result:** `0 rows affected`.

**Why:** every student has marks right now, so nothing matches. The same query will delete a row in File 02, once Meera (NULL marks) is added. A query's result depends on the data present when it runs.

### Gotchas
- 🎯 Deleting a parent row (`departments`) that still has children (`students`) **fails** with a foreign key error, unless `CASCADE` or `SET NULL` is set.
- `INSERT ... SELECT` is still DML. The table being written to decides the category.
- 🎯 MySQL's default `autocommit = 1` means each DML statement saves itself immediately. To group changes and be able to undo them, use `START TRANSACTION` (File 10).

---

## 6. DQL — reading data with SELECT

> From here on the table state is: students **Aditi 91.50, Rahul 78.20, Veeraj 88.00, Sneha 95.75**, and departments **CSE, ECE**.

```sql
SELECT [DISTINCT] column1, column2, ...
FROM table_name
[WHERE condition]
[GROUP BY column]
[HAVING condition]
[ORDER BY column [ASC|DESC]]
[LIMIT count [OFFSET skip]];
```
`SELECT` only reads. It never changes the table.

### 🎯 The order SQL really runs a query
```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```
This is why an alias made in `SELECT` works in `ORDER BY` but **not** in `WHERE`: `WHERE` runs first.

### 6.1 SELECT — choose columns

**Question:** Show every column for all students.
```sql
SELECT * FROM students;
```
**Output:** all 4 rows and all 6 columns.
> 💼 `SELECT *` is fine for a quick look. In real code, list the columns you need. It is faster and does not break when someone adds a column.

**Question:** Show each student's name, marks, and marks as a fraction of 100.
```sql
SELECT name, marks, marks * 0.01 AS marks_fraction FROM students;
```
| name | marks | marks_fraction |
|---|---:|---:|
| Aditi | 91.50 | 0.9150 |
| Rahul | 78.20 | 0.7820 |
| Veeraj | 88.00 | 0.8800 |
| Sneha | 95.75 | 0.9575 |

**Why:** `AS marks_fraction` names the calculated column.

### 6.2 WHERE — filter rows

**Question:** Which CSE students scored above 85?
```sql
SELECT name, marks FROM students WHERE department_id = 1 AND marks > 85;
```
**Output:** Aditi 91.50, Veeraj 88.00, Sneha 95.75

**Question:** Who lives in Delhi or Mumbai?
```sql
SELECT name, city FROM students WHERE city = 'Delhi' OR city = 'Mumbai';
```
**Output:** Sneha (Mumbai). Nobody lives in Delhi yet.

**Question:** Who scored above the class average?
```sql
SELECT name FROM students WHERE marks > (SELECT AVG(marks) FROM students);
```
**Output:** Aditi, Sneha

**Why:** the average is (91.50 + 78.20 + 88.00 + 95.75) ÷ 4 = 88.36. Aditi and Sneha are above it. Veeraj (88.00) is just below.

**Gotchas:**
- 🎯 `= NULL` never matches. Use `IS NULL` / `IS NOT NULL` (File 02).
- An aggregate such as `COUNT()` cannot go in `WHERE`. Use `HAVING` (File 03).
- `AND` is done before `OR`. Use brackets when you mix them.

### 6.3 DISTINCT — remove repeated values in the output

**Question:** Which cities do our students live in?
```sql
SELECT DISTINCT city FROM students;
```
**Output:** Hyderabad, Chennai, Mumbai

**Why:** Hyderabad appears twice in the table (Aditi, Veeraj) but once here. `DISTINCT` only changes the **output**, not the table.

**Question:** How many different cities?
```sql
SELECT COUNT(DISTINCT city) AS unique_cities FROM students;
```
**Output:** `3`

> `DISTINCT` looks at the **whole combination** of selected columns, not each column on its own. `COUNT(DISTINCT col)` ignores NULL.

### 6.4 ORDER BY — sort the result

**Question:** List students by department, and inside each department by marks, highest first.
```sql
SELECT name, department_id, marks FROM students
ORDER BY department_id ASC, marks DESC;
```
| name | department_id | marks |
|---|---:|---:|
| Sneha | 1 | 95.75 |
| Aditi | 1 | 91.50 |
| Veeraj | 1 | 88.00 |
| Rahul | 2 | 78.20 |

**Why:** it sorts by the first column, then uses the next column to break ties. Default is `ASC`.
> 🎯 Without `ORDER BY`, MySQL promises **no** particular order, even if it looks sorted. NULL counts as the smallest value, so it comes first in `ASC`.

### 6.5 LIMIT — keep only some rows

**Question:** Who are the top 3 scorers?
```sql
SELECT name, marks FROM students ORDER BY marks DESC LIMIT 3;
```
| name | marks |
|---|---:|
| Sneha | 95.75 |
| Aditi | 91.50 |
| Veeraj | 88.00 |

**Question:** 🎯 What is the second-highest mark?
```sql
SELECT DISTINCT marks FROM students ORDER BY marks DESC LIMIT 1 OFFSET 1;
```
**Output:** `91.50`

**Why:** marks sorted high to low are 95.75, **91.50**, 88.00, 78.20. `OFFSET 1` skips the first, and `LIMIT 1` takes the next. `DISTINCT` makes sure a tie for first does not count twice.

**Question:** Show page 2 if each page has 2 students (highest marks first).
```sql
SELECT name, marks FROM students ORDER BY marks DESC LIMIT 2 OFFSET 2;
```
**Output:** Veeraj 88.00, Rahul 78.20

> `LIMIT` without `ORDER BY` gives no guarantee about which rows you get. 💼 A very large `OFFSET` is slow, because MySQL still reads and throws away the skipped rows.

### 6.6 Aliases — temporary nicknames

**Question:** Show each student's marks on a 4-point scale, with a friendly column name.
```sql
SELECT name AS student_name, ROUND(marks / 100 * 4, 2) AS gpa_scale FROM students;
```
| student_name | gpa_scale |
|---|---:|
| Aditi | 3.66 |
| Rahul | 3.13 |
| Veeraj | 3.52 |
| Sneha | 3.83 |

**Why:** `ROUND(..., 2)` keeps 2 decimals. An alias lasts only for that query and does not rename anything in the table.

**Question:** 🎯 Which pairs of students live in the same city? (A table joined to itself needs aliases.)
```sql
SELECT a.name AS student1, b.name AS student2
FROM students a
JOIN students b ON a.city = b.city AND a.student_id < b.student_id;
```
**Output:** Aditi, Veeraj

**Why:** `a` and `b` are two nicknames for the same table. `a.student_id < b.student_id` keeps each pair **once**. With `<>` you would get both (Aditi, Veeraj) and (Veeraj, Aditi). More in File 04.

> `AS` is optional in MySQL, but writing it is clearer. Aliases are required for self-joins and for a subquery used in `FROM`.

---

## 7. 🎯 Interview drill

**D1.** You delete the student with id 4 (Sneha), then insert a new student. What id does the new student get?
**D2.** `TRUNCATE` or `DELETE` — which one can use `WHERE`?
**D3.** A table has a `FOREIGN KEY` to `departments`. You run `DROP TABLE departments;`. What happens?
**D4.** You run `UPDATE students SET marks = 0;` by mistake in autocommit mode. Can you undo it?

<details>
<summary>Answers</summary>

| # | Answer | Why |
|---|---|---|
| D1 | **5** | `AUTO_INCREMENT` never reuses a deleted id. |
| D2 | **DELETE** | `TRUNCATE` is all-or-nothing. |
| D3 | **It fails** | A table that another table points to cannot be dropped. Remove the foreign key first. |
| D4 | **No** (not with a plain `ROLLBACK`) | Autocommit saved the change straight away. Restore from a backup. This is why you wrap risky changes in `START TRANSACTION` (File 10) and preview with `SELECT`. |

</details>

---

## 8. Practice

**Q1.** Add a practice student named Test, age 16, ECE, marks 60, city Delhi (leave out the id), then delete that row again so File 02's data stays clean.
**Q2.** Show the names of students in Hyderabad, sorted A to Z.
**Q3.** Show the two lowest scorers.

<details>
<summary>Answers</summary>

```sql
-- Q1  (gets id 5)
INSERT INTO students (name, age, department_id, marks, city)
VALUES ('Test', 16, 2, 60.00, 'Delhi');
DELETE FROM students WHERE name = 'Test';      -- clean up
ALTER TABLE students AUTO_INCREMENT = 5;       -- put the counter back, so Kiran gets id 5 in File 02 (deleted ids are not reused on their own)

-- Q2  → Aditi, Veeraj
SELECT name FROM students WHERE city = 'Hyderabad' ORDER BY name;

-- Q3  → Rahul 78.20, Veeraj 88.00
SELECT name, marks FROM students ORDER BY marks ASC LIMIT 2;
```
</details>

---

## 🧠 Quick Revision

- **DDL** = structure (auto-commits): CREATE, ALTER, DROP, TRUNCATE, RENAME. **DML** = data: INSERT, UPDATE, DELETE. **DQL** = SELECT.
- **ALTER:** `ADD` new, `MODIFY` retype (same name), `CHANGE` rename + retype, `DROP COLUMN` remove.
- **DELETE** = chosen rows, rollback-able. **TRUNCATE** = all rows, resets the counter. **DROP** = the whole table.
- **Constraints:** PRIMARY KEY (unique, not null, one per table), AUTO_INCREMENT (never reuses ids), NOT NULL, UNIQUE (many allowed, NULL allowed), FOREIGN KEY (`CASCADE` / `SET NULL` / `RESTRICT`).
- **Run order:** `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.
- **Safety habit:** preview an `UPDATE`/`DELETE` as a `SELECT` first. Without `WHERE` it hits every row.
- `IS NULL`, never `= NULL`. `ORDER BY` is needed for a guaranteed order. `LIMIT` needs `ORDER BY` to be meaningful.

---

## 📝 Interview Q&A

**Q: PRIMARY KEY vs UNIQUE?**
A primary key is unique and never NULL, with only one per table. `UNIQUE` also blocks duplicates, but allows NULL, and a table can have several.

**Q: Does AUTO_INCREMENT reuse a deleted id?**
No. The counter only moves forward.

**Q: MODIFY vs CHANGE?**
`MODIFY` changes the type or rules and keeps the name. `CHANGE` can rename and retype in one statement.

**Q: What do `ON DELETE CASCADE`, `SET NULL` and `RESTRICT` do?**
`CASCADE` deletes the matching child rows. `SET NULL` sets the child's foreign key to NULL. `RESTRICT` blocks the delete while children exist.

**Q: Why does DDL auto-commit in MySQL?**
MySQL commits any open transaction before and after a DDL statement, because it changes the database structure. That is why DDL cannot be rolled back.

**Q: TRUNCATE vs DELETE vs DROP?**
`DELETE` (DML) removes chosen rows and can be rolled back. `TRUNCATE` (DDL) removes all rows quickly, has no `WHERE`, and resets `AUTO_INCREMENT`. `DROP` removes the whole table.

**Q: What happens when you delete a parent row that has children and no cascade rule?**
The delete fails with a foreign key error, so no orphaned child rows are created.

**Q: Is DML auto-committed in MySQL?**
Yes, by default (`autocommit = 1`), unless you wrap it in `START TRANSACTION ... COMMIT`.

**Q: In what order does SQL execute a query?**
`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.

**Q: How do you find the second-highest value with LIMIT?**
`SELECT DISTINCT marks FROM students ORDER BY marks DESC LIMIT 1 OFFSET 1;`

**Q: In a self-join, why use `a.id < b.id` instead of `<>`?**
`<>` returns each pair twice, once in each direction. `<` keeps each pair once.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks SQL Tutorial — https://www.geeksforgeeks.org/sql-tutorial/
