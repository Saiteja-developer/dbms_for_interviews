# 10 — Advanced SQL (UNION, Views, Procedures, Triggers, DCL, TCL)

> **Database:** `college_db`. All examples run in **MySQL 8.0**.
> **Format:** every example = **Question → Query → Output → Why**.
> 🎯 = asked a lot in interviews. 💼 = habit for real jobs.
> ⚠️ Try the destructive examples (DROP, REVOKE, ROLLBACK) on a **practice copy**, not real data.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Data used

`students` (7 rows, ids 1–7, after File 07 added Arjun), `departments` (1 CSE, 2 ECE), `courses`, `enrollments` (5 rows).

---

## 1. 🎯 UNION and UNION ALL — stack results on top of each other

```sql
SELECT ...  UNION       SELECT ...   -- stacks and REMOVES duplicates
SELECT ...  UNION ALL   SELECT ...   -- stacks and KEEPS duplicates (faster)
```
**Rules:** same number of columns, compatible types, column names come from the **first** query.

### Example 1 — the duplicate difference
**Question:** Combine the department ids from `students` and `courses`. See how the two forms differ.
```sql
SELECT department_id FROM students
UNION
SELECT department_id FROM courses;                 -- distinct only
```
**Output:** 2 rows (1 and 2)

```sql
SELECT department_id FROM students
UNION ALL
SELECT department_id FROM courses;                 -- everything
```
**Output:** 12 rows (7 from students + 5 from courses)

**Why:** `UNION` has to sort/compare to remove duplicates, which is extra work. Use `UNION ALL` when you know there are no duplicates or you want them.

### Example 2 — 💼 one combined activity list
**Question:** Make a single log of "student admitted" and "student enrolled" events.
```sql
SELECT name AS who, admission_date AS event_date, 'Admission' AS event
FROM students
UNION ALL
SELECT s.name, e.enrollment_date, 'Enrollment'
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
ORDER BY event_date, who;
```
**Output:** 12 rows: 7 admissions + 5 enrollments, oldest first.

**Why:** an `ORDER BY` after a `UNION` applies to the **whole** result, so write it once at the very end.

> **UNION vs JOIN:** `UNION` adds **rows** (stacks tables vertically). `JOIN` adds **columns** (places tables side by side).

---

## 2. 🎯 Views — a saved query that acts like a table

```sql
CREATE VIEW view_name AS SELECT ...;
```
A view stores **the query**, not the data. Each time you read it, MySQL runs the query on the live tables.

**Question:** Give the front desk an easy list of student names with department names, without exposing marks.
```sql
CREATE VIEW student_dept AS
SELECT s.student_id, s.name, s.city, d.department_name
FROM students s
JOIN departments d ON s.department_id = d.department_id;

SELECT * FROM student_dept WHERE city = 'Hyderabad';
```
**Output:** Aditi (CSE), Meera (CSE), Veeraj (CSE)

**Why:** the join is written once, and anyone can use `SELECT * FROM student_dept`. If the data in `students` changes, the view shows the new data.

| Use | Why a view helps |
|---|---|
| **Simplify** | Hide a long join behind one name. |
| **Security** | Show some columns only (no marks, no emails). |
| **Consistency** | Everyone uses the same business definition. |

Change or remove: `CREATE OR REPLACE VIEW ...` and `DROP VIEW student_dept;`
> A simple view (one table, no `GROUP BY`/`DISTINCT`) can often be updated through. Complex views are read-only. A view does **not** make a slow query faster (it is not stored result data).

---

## 3. Stored procedures — saved code you call by name

```sql
DELIMITER //
CREATE PROCEDURE name (IN param type, OUT result type)
BEGIN
    ... statements ...
END //
DELIMITER ;

CALL name(args);
```
`DELIMITER //` is needed in the MySQL client so the `;` inside the body does not end the whole command early.

### Example 1 — IN parameter
**Question:** Get every student of a given department with one call.
```sql
DELIMITER //
CREATE PROCEDURE get_students_by_dept (IN dept INT)
BEGIN
    SELECT name, marks FROM students WHERE department_id = dept ORDER BY name;
END //
DELIMITER ;

CALL get_students_by_dept(2);
```
**Output:** Arjun 88.00, Kiran 60.00, Rahul 78.20

### Example 2 — 🎯 OUT parameter
**Question:** Get the number of students in a department back in a variable.
```sql
DELIMITER //
CREATE PROCEDURE count_students (IN dept INT, OUT total INT)
BEGIN
    SELECT COUNT(*) INTO total FROM students WHERE department_id = dept;
END //
DELIMITER ;

CALL count_students(1, @n);
SELECT @n AS students_in_dept1;
```
**Output:** 4

**Why:** `IN` sends a value in, `OUT` sends a value back. `@n` is a session variable that holds the answer.

> 💼 **At work:** procedures keep business logic on the database side and cut network round-trips. Many teams prefer logic in application code, so know the trade-off: **fast and secure** versus **harder to version, test and debug**.

---

## 4. 🎯 Triggers — code that runs by itself on INSERT / UPDATE / DELETE

```sql
CREATE TRIGGER name
{BEFORE | AFTER} {INSERT | UPDATE | DELETE} ON table
FOR EACH ROW
BEGIN ... END;
```
Inside the body: `NEW.col` = the new value, `OLD.col` = the old value (`OLD` for UPDATE/DELETE, `NEW` for INSERT/UPDATE).

### Example 1 — keep a copy of deleted students
**Question:** Whenever a student is deleted, save their details in an archive table.
```sql
CREATE TABLE students_archive (
    student_id INT, name VARCHAR(50), department_id INT, marks DECIMAL(5,2),
    deleted_at DATETIME
);

DELIMITER //
CREATE TRIGGER before_student_delete
BEFORE DELETE ON students
FOR EACH ROW
BEGIN
    INSERT INTO students_archive (student_id, name, department_id, marks, deleted_at)
    VALUES (OLD.student_id, OLD.name, OLD.department_id, OLD.marks, NOW());
END //
DELIMITER ;
```
**Why:** list the columns explicitly. `SELECT OLD.*` is **not** valid in MySQL. Now every `DELETE FROM students ...` also leaves a row in `students_archive`.

### Example 2 — 🎯 audit a change
**Question:** Log every change to a student's marks (old and new value).
```sql
CREATE TABLE marks_audit (student_id INT, old_marks DECIMAL(5,2), new_marks DECIMAL(5,2), changed_at DATETIME);

DELIMITER //
CREATE TRIGGER after_marks_update
AFTER UPDATE ON students
FOR EACH ROW
BEGIN
    IF NOT (OLD.marks <=> NEW.marks) THEN
        INSERT INTO marks_audit VALUES (OLD.student_id, OLD.marks, NEW.marks, NOW());
    END IF;
END //
DELIMITER ;
```
**Why:** `<=>` is the NULL-safe "equal" (File 02). A plain `OLD.marks <> NEW.marks` is NULL when either side is NULL, so changes from or to NULL would be missed.

**BEFORE vs AFTER:** `BEFORE` can fix or validate the new values (`SET NEW.marks = ...`). `AFTER` is used for logging and side effects once the row is saved.

> ⚠️ A trigger fires **once per row**, so an `UPDATE` touching 1000 rows runs it 1000 times. It runs silently, which makes it hard to debug. Use triggers sparingly.

---

## 5. DCL — who is allowed to do what

| Command | What it does |
|---|---|
| `CREATE USER` | Makes a database login. |
| `GRANT` | Gives permissions. |
| `REVOKE` | Takes permissions back. |

```sql
CREATE USER 'report_user'@'localhost' IDENTIFIED BY 'StrongPass#123';  -- 1. create the user first (MySQL 8)
GRANT SELECT ON college_db.* TO 'report_user'@'localhost';              -- 2. read-only on every table of college_db
SHOW GRANTS FOR 'report_user'@'localhost';                              -- check
REVOKE SELECT ON college_db.* FROM 'report_user'@'localhost';           -- take it back
```
**Why:** in MySQL 8 you must run `CREATE USER` first. `GRANT ... IDENTIFIED BY` no longer creates users.
> 💼 **Least privilege:** give each user only what they need. Reports get `SELECT` only. Apps get `SELECT, INSERT, UPDATE, DELETE`, never `DROP` or `ALL PRIVILEGES`.

---

## 6. 🎯 TCL — transactions (all-or-nothing)

| Command | What it does |
|---|---|
| `START TRANSACTION` | Begins a group of statements. |
| `COMMIT` | Saves them permanently. |
| `ROLLBACK` | Undoes everything since the start. |
| `SAVEPOINT name` | Marks a point you can return to. |
| `ROLLBACK TO name` | Undoes back to that point only. |

### Example 1 — undo a mistake
**Question:** Give CSE students +5 marks, check, then change your mind.
```sql
START TRANSACTION;
UPDATE students SET marks = marks + 5 WHERE department_id = 1;
SELECT name, marks FROM students WHERE department_id = 1;   -- check the result
ROLLBACK;                                                   -- changed my mind: nothing is saved
```
**Output of the UPDATE:** `Rows matched: 4  Changed: 3`

**Why:** 4 rows matched, but only 3 changed. Meera's marks are NULL, and `NULL + 5` is still NULL. After `ROLLBACK`, every value is back to what it was. Use `COMMIT` instead to keep the change.

### Example 2 — SAVEPOINT
**Question:** Make two changes, but undo only the second one.
```sql
START TRANSACTION;
UPDATE students SET marks = marks + 1 WHERE student_id = 1;   -- step 1
SAVEPOINT after_step1;
UPDATE students SET marks = marks + 1 WHERE student_id = 2;   -- step 2
ROLLBACK TO after_step1;                                      -- undo step 2 only
COMMIT;                                                       -- saves step 1
```
**Result:** Aditi's marks are +1, Rahul's are unchanged.

### 🎯 ACID, in one line each
| Letter | Meaning |
|---|---|
| **A**tomicity | All statements succeed or none do. |
| **C**onsistency | The database moves from one valid state to another. |
| **I**solation | Transactions running together do not see each other's half-done work. |
| **D**urability | A committed change survives a crash. |

> MySQL's default engine **InnoDB** supports transactions. The old MyISAM engine does not.
> **Autocommit:** by default each single statement commits by itself. `START TRANSACTION` pauses that until `COMMIT` / `ROLLBACK`.
> DDL such as `CREATE`, `DROP`, `ALTER` **commits automatically** and cannot be rolled back.

---

## 7. Practice

**Q1.** List every city that appears in `students`, with each city once, followed by the string `'Campus'` as a final row. (Use UNION.)
**Q2.** Create a view of students with marks above 85 (name, marks only).
**Q3.** In a transaction, delete the student with id 7, check, and undo it.

<details>
<summary>Answers</summary>

```sql
-- Q1
SELECT city FROM students
UNION
SELECT 'Campus';

-- Q2 → Aditi, Veeraj, Sneha, Arjun
CREATE VIEW top_students AS
SELECT name, marks FROM students WHERE marks > 85;

-- Q3
START TRANSACTION;
DELETE FROM students WHERE student_id = 7;
SELECT COUNT(*) FROM students;     -- one fewer
ROLLBACK;                          -- Arjun is back
```
</details>

---

## 🧠 Quick Revision

- **UNION** removes duplicates. **UNION ALL** keeps them and is faster. Same column count, one `ORDER BY` at the end.
- **View** = saved `SELECT`. Simplifies queries and limits what users see. It does not store data or speed things up.
- **Procedure** = saved code with `IN`/`OUT` parameters, run with `CALL`.
- **Trigger** = code that runs automatically per row on INSERT/UPDATE/DELETE. `NEW` and `OLD` hold the values. Use `<=>` for NULL-safe checks.
- **DCL:** `CREATE USER` → `GRANT` → `REVOKE`. Give the least privilege needed.
- **TCL:** `START TRANSACTION` → `COMMIT` or `ROLLBACK`. `SAVEPOINT` for partial undo. DDL auto-commits.
- **ACID** = Atomicity, Consistency, Isolation, Durability.

---

## 📝 Interview Q&A

**Q: UNION vs UNION ALL?**
`UNION` removes duplicate rows and does extra work to do it. `UNION ALL` keeps every row and is faster.

**Q: What is a view, and does it store data?**
A saved query. It stores no data, and each read runs the query on the live tables.

**Q: Why use a view?**
To simplify a complex query, to hide sensitive columns, and to give everyone one shared definition.

**Q: Procedure vs function?**
A procedure is called with `CALL` and can send values back through `OUT` parameters and can also return result sets. A function is used inside a query and returns one value.

**Q: What is a trigger and what are `OLD` and `NEW`?**
Code that fires automatically on a table change. `OLD` is the row before the change and `NEW` is the row after it.

**Q: What is a transaction, and what are ACID properties?**
A group of statements that succeed or fail as one unit. ACID stands for Atomicity, Consistency, Isolation and Durability.

**Q: What is the difference between COMMIT and ROLLBACK?**
`COMMIT` saves all changes made in the transaction permanently. `ROLLBACK` undoes them.

**Q: Can you roll back a `DROP TABLE`?**
No. DDL statements commit implicitly in MySQL.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — UNION, CREATE VIEW, CREATE PROCEDURE, CREATE TRIGGER, GRANT, START TRANSACTION — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks SQL Tutorial — https://www.geeksforgeeks.org/sql-tutorial/
