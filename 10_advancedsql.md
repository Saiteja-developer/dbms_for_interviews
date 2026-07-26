# 10 — Advanced SQL

> DB used: `college_db` (`departments`, `students`, `courses`, `enrollments`).
> This file closes out the SQL track: UNION, Views, Stored Procedures, Triggers — plus DCL and TCL, deferred here from File 01 as planned.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 1. UNION and UNION ALL — combining result sets

### 1.1 Syntax
```sql
SELECT columns FROM table1
UNION [ALL]
SELECT columns FROM table2;
```
- Both `SELECT`s must return the **same number of columns**, in compatible datatypes — column names in the output come from the first `SELECT`.

### 1.2 Examples

> Working data for this section: students Aditi(dept1,91.50,Hyderabad), Rahul(dept2,78.20,Chennai), Veeraj(dept1,88.00,Hyderabad), Sneha(dept1,95.75,Mumbai), Kiran(dept2,60.00,Delhi), Meera(dept1,NULL,Hyderabad); departments 1=CSE, 2=ECE.

**1. Basic UNION — combine two lists, duplicates removed:**
```sql
SELECT city FROM students
UNION
SELECT department_name FROM departments;
```
**Output:** Hyderabad, Chennai, Mumbai, Delhi, CSE, ECE *(6 rows — every value here happens to be unique already, so UNION's de-duplication has nothing to actually remove in this particular case; it would matter if a city name and a department name ever collided.)*

**2. UNION ALL — same combine, but keeps duplicates:**
```sql
SELECT department_id FROM students
UNION ALL
SELECT department_id FROM courses;
```
**Output:** 10 rows total — the 6 students' department_ids (1,2,1,1,2,1) followed by the 4 courses' department_ids (1,2,1,2), with every duplicate value kept since this is `UNION ALL`.

**3. UNION to merge two filtered subsets into one report:**
```sql
SELECT name, 'High Scorer' AS category FROM students WHERE marks > 90
UNION
SELECT name, 'Needs Support' AS category FROM students WHERE marks < 65;
```
**Output:**
| name | category |
|------|-------------|
| Aditi | High Scorer |
| Sneha | High Scorer |
| Kiran | Needs Support |
*(Meera is excluded from both halves — her NULL marks never satisfies `> 90` or `< 65`.)*

**4. UNION with ORDER BY at the very end:**
```sql
SELECT name, marks FROM students WHERE department_id = 1
UNION
SELECT name, marks FROM students WHERE department_id = 2
ORDER BY marks DESC;
```
**Output:** Sneha (95.75), Aditi (91.50), Veeraj (88.00), Rahul (78.20), Kiran (60.00), Meera (NULL, sorts last in DESC) — all 6 students, sorted once as a single combined result.

**5. UNION of three SELECTs together:**
```sql
SELECT name FROM students WHERE city = 'Hyderabad'
UNION
SELECT name FROM students WHERE city = 'Chennai'
UNION
SELECT name FROM students WHERE city = 'Mumbai';
```
**Output:** Aditi, Veeraj, Meera, Rahul, Sneha *(5 rows — everyone except Kiran, who's in Delhi, not covered by any of the three branches)*

**6. Simulating FULL OUTER JOIN — the classic real use of UNION:**
```sql
SELECT s.name, e.grade FROM students s LEFT JOIN enrollments e ON s.student_id = e.student_id
UNION
SELECT s.name, e.grade FROM students s RIGHT JOIN enrollments e ON s.student_id = e.student_id;
```
**Output:** identical to File 04 Section 11's result — Aditi/A, Aditi/A+, Rahul/B, Veeraj/A, Sneha/B+, Kiran/NULL, Meera/NULL (7 rows).

**7. UNION ALL for a combined activity log:**
```sql
SELECT student_id, admission_date AS event_date, 'Admission' AS event_type FROM students
UNION ALL
SELECT student_id, enrollment_date, 'Enrollment' FROM enrollments;
```
**Output:** 11 rows total — 6 "Admission" events (one per student) plus 5 "Enrollment" events, all stacked together in one combined timeline.

**8. Column aliases come from the FIRST SELECT only:**
```sql
SELECT name AS person_name FROM students
UNION
SELECT department_name FROM departments;
```
**Output:** 8 rows — Aditi, Rahul, Veeraj, Sneha, Kiran, Meera, CSE, ECE — all returned under a single output column literally labeled `person_name`, even for the department-name rows contributed by the second half.

### 1.3 UNION vs UNION ALL vs JOIN
| | UNION | UNION ALL | JOIN |
|---|-------|-----------|------|
| Combines rows... | Vertically (stacks results) | Vertically, keeps duplicates | Horizontally (side by side) |
| Removes duplicates | Yes | No | N/A |
| Performance | Slower (dedup pass) | Faster | Depends on indexes |
| Column requirement | Same count/compatible types | Same count/compatible types | No such requirement |

### 1.4 Interview questions
- What's the performance difference between UNION and UNION ALL, and why?
- Can two SELECTs with a different number of columns be UNIONed? *(No — MySQL throws an error.)*
- Where must ORDER BY go in a query using UNION?

---

## 2. Views — saved, reusable virtual tables

### 2.1 Syntax
```sql
CREATE [OR REPLACE] VIEW view_name AS
SELECT ...;

DROP VIEW view_name;
ALTER VIEW view_name AS SELECT ...;   -- redefine an existing view
```

### 2.2 Examples
```sql
-- 1. Basic view — hides a JOIN behind a simple name
CREATE VIEW student_courses AS
SELECT s.name, c.course_name, e.grade
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c ON e.course_id = c.course_id;

SELECT * FROM student_courses WHERE grade = 'A';
-- Output: Aditi/Data Structures/A, Veeraj/DBMS/A (2 rows — Aditi's A+ and Rahul's/Sneha's B/B+ don't match grade = 'A' exactly)

-- 2. View that pre-aggregates data
CREATE VIEW department_summary AS
SELECT department_id, COUNT(*) AS student_count, AVG(marks) AS avg_marks
FROM students GROUP BY department_id;

SELECT * FROM department_summary WHERE avg_marks > 80;
-- Output: department_id=1, student_count=4, avg_marks=91.75 (dept 2's 69.10 doesn't clear 80)

-- 3. View that restricts columns — useful for DCL-style access control (recap File 01/DCL below)
CREATE VIEW public_student_directory AS
SELECT name, city, department_id FROM students;   -- marks/email hidden from whoever queries this view

-- 4. Updating a view's definition
CREATE OR REPLACE VIEW student_courses AS
SELECT s.name, c.course_name, e.grade, e.enrollment_date
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c ON e.course_id = c.course_id;

-- 5. A view built on top of another view
CREATE VIEW top_grade_courses AS
SELECT * FROM student_courses WHERE grade IN ('A', 'A+');

-- 6. Dropping a view (structure only — the underlying tables/data are untouched)
DROP VIEW public_student_directory;

-- 7. Updatable view — simple views (single table, no aggregation) can be used with INSERT/UPDATE
CREATE VIEW cse_students AS SELECT * FROM students WHERE department_id = 1;
UPDATE cse_students SET marks = marks + 1 WHERE name = 'Aditi';   -- actually updates the underlying `students` table

-- 8. Checking what a view actually contains
SHOW CREATE VIEW student_courses;
```

### 2.3 Points to remember
- A view stores a **query**, not data — every time you `SELECT` from it, MySQL re-runs the underlying query.
- Views are **not always updatable** — a view with `JOIN`, `GROUP BY`, `DISTINCT`, or aggregate functions generally cannot be used with `INSERT`/`UPDATE`/`DELETE`. A simple single-table view (example 7) usually can be.
- Common real uses: hiding query complexity from other developers, restricting which columns/rows a user can see (works together with DCL's `GRANT` on the view instead of the base table), and providing a stable interface even if the underlying table structure changes.

### 2.4 Interview questions
- Does a view store data, or does it store a query?
- Why can't a view with GROUP BY be updated directly?
- Give a real use case for views. *(Access control combined with GRANT, simplifying repeated complex joins, providing a stable API over changing tables.)*

---

## 3. Stored Procedures — reusable, saved blocks of SQL logic

### 3.1 Syntax
```sql
DELIMITER $$

CREATE PROCEDURE procedure_name ([IN|OUT|INOUT] param_name param_type, ...)
BEGIN
    -- SQL statements here
END $$

DELIMITER ;

CALL procedure_name(arguments);
```
- `DELIMITER $$` is needed because a procedure body itself contains semicolons — without changing the delimiter, MySQL would think the procedure ends at the first internal semicolon.

### 3.2 Examples
```sql
-- 1. Simple procedure, no parameters — get all high scorers
DELIMITER $$
CREATE PROCEDURE get_high_scorers()
BEGIN
    SELECT name, marks FROM students WHERE marks > 90;
END $$
DELIMITER ;

CALL get_high_scorers();

-- 2. Procedure with an IN parameter
DELIMITER $$
CREATE PROCEDURE get_students_by_department(IN dept_id INT)
BEGIN
    SELECT name, marks FROM students WHERE department_id = dept_id;
END $$
DELIMITER ;

CALL get_students_by_department(1);

-- 3. Procedure with an OUT parameter — returns a computed value back to the caller
DELIMITER $$
CREATE PROCEDURE get_department_average(IN dept_id INT, OUT avg_marks DECIMAL(5,2))
BEGIN
    SELECT AVG(marks) INTO avg_marks FROM students WHERE department_id = dept_id;
END $$
DELIMITER ;

CALL get_department_average(1, @result);
SELECT @result;

-- 4. Procedure that performs a DML action, not just a SELECT
DELIMITER $$
CREATE PROCEDURE add_bonus_marks(IN dept_id INT, IN bonus DECIMAL(5,2))
BEGIN
    UPDATE students SET marks = marks + bonus WHERE department_id = dept_id;
END $$
DELIMITER ;

CALL add_bonus_marks(2, 5.00);

-- 5. Procedure with conditional logic (IF/ELSE)
DELIMITER $$
CREATE PROCEDURE classify_student(IN student_marks DECIMAL(5,2), OUT category VARCHAR(20))
BEGIN
    IF student_marks >= 90 THEN
        SET category = 'Excellent';
    ELSEIF student_marks >= 75 THEN
        SET category = 'Good';
    ELSE
        SET category = 'Needs Improvement';
    END IF;
END $$
DELIMITER ;

CALL classify_student(88, @cat);
SELECT @cat;

-- 6. Procedure using a loop-like construct (WHILE) — rarely needed for basic interview prep, good to recognize
DELIMITER $$
CREATE PROCEDURE count_down(IN start_num INT)
BEGIN
    DECLARE i INT DEFAULT start_num;
    WHILE i > 0 DO
        SELECT i;
        SET i = i - 1;
    END WHILE;
END $$
DELIMITER ;

-- 7. Procedure combining multiple statements — enroll a student and log it as one operation
DELIMITER $$
CREATE PROCEDURE enroll_student(IN sid INT, IN cid INT)
BEGIN
    INSERT INTO enrollments (student_id, course_id, enrollment_date) VALUES (sid, cid, CURDATE());
    SELECT 'Enrollment successful' AS status;
END $$
DELIMITER ;

CALL enroll_student(2, 4);

-- 8. Viewing and removing procedures
SHOW PROCEDURE STATUS WHERE Db = 'college_db';
DROP PROCEDURE IF EXISTS get_high_scorers;
```

### 3.3 Points to remember
- `IN` — passes a value into the procedure (default, most common).
- `OUT` — the procedure sets this value, and the caller reads it afterward via `SELECT @variable`.
- `INOUT` — combines both — the caller passes a value in, the procedure can change it, caller reads the new value.
- Stored procedures execute **on the database server itself**, which reduces back-and-forth network calls compared to running several separate queries from application code.

### 3.4 Interview questions
- What's the difference between IN, OUT, and INOUT parameters?
- Why is `DELIMITER $$` necessary when writing a procedure?
- What's one real advantage of a stored procedure over running the same logic from application code?

---

## 4. Triggers — code that runs automatically on a table event

### 4.1 Syntax
```sql
DELIMITER $$

CREATE TRIGGER trigger_name
{BEFORE | AFTER} {INSERT | UPDATE | DELETE} ON table_name
FOR EACH ROW
BEGIN
    -- statements; use NEW.column / OLD.column
END $$

DELIMITER ;
```
- `NEW.column` — the incoming/new value (available for INSERT and UPDATE triggers).
- `OLD.column` — the previous/existing value (available for UPDATE and DELETE triggers).

### 4.2 Examples
```sql
-- 1. BEFORE INSERT — validate/clean data before it's saved
DELIMITER $$
CREATE TRIGGER trim_name_before_insert
BEFORE INSERT ON students
FOR EACH ROW
BEGIN
    SET NEW.name = TRIM(NEW.name);
END $$
DELIMITER ;

-- 2. AFTER INSERT — log every new student into an audit table
CREATE TABLE student_audit (
    audit_id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT,
    action VARCHAR(20),
    action_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

DELIMITER $$
CREATE TRIGGER log_new_student
AFTER INSERT ON students
FOR EACH ROW
BEGIN
    INSERT INTO student_audit (student_id, action) VALUES (NEW.student_id, 'INSERTED');
END $$
DELIMITER ;

-- 3. BEFORE UPDATE — prevent marks from ever being set negative
DELIMITER $$
CREATE TRIGGER prevent_negative_marks
BEFORE UPDATE ON students
FOR EACH ROW
BEGIN
    IF NEW.marks < 0 THEN
        SET NEW.marks = 0;
    END IF;
END $$
DELIMITER ;

-- 4. AFTER UPDATE — log a change, comparing OLD and NEW
DELIMITER $$
CREATE TRIGGER log_marks_change
AFTER UPDATE ON students
FOR EACH ROW
BEGIN
    IF OLD.marks <> NEW.marks THEN
        INSERT INTO student_audit (student_id, action) VALUES (NEW.student_id, CONCAT('Marks changed from ', OLD.marks, ' to ', NEW.marks));
    END IF;
END $$
DELIMITER ;

-- 5. BEFORE DELETE — archive a row before it's removed
CREATE TABLE students_archive LIKE students;

DELIMITER $$
CREATE TRIGGER archive_before_delete
BEFORE DELETE ON students
FOR EACH ROW
BEGIN
    INSERT INTO students_archive SELECT OLD.*;
END $$
DELIMITER ;

-- 6. AFTER DELETE — log the deletion
DELIMITER $$
CREATE TRIGGER log_student_delete
AFTER DELETE ON students
FOR EACH ROW
BEGIN
    INSERT INTO student_audit (student_id, action) VALUES (OLD.student_id, 'DELETED');
END $$
DELIMITER ;

-- 7. Trigger that enforces a business rule across tables (blocking, via a deliberate error)
DELIMITER $$
CREATE TRIGGER prevent_overload
BEFORE INSERT ON enrollments
FOR EACH ROW
BEGIN
    IF (SELECT COUNT(*) FROM enrollments WHERE student_id = NEW.student_id) >= 6 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Cannot enroll in more than 6 courses';
    END IF;
END $$
DELIMITER ;

-- 8. Viewing and removing triggers
SHOW TRIGGERS FROM college_db;
DROP TRIGGER IF EXISTS log_new_student;
```

### 4.3 Points to remember
- `BEFORE` triggers can **modify** the incoming row (via `SET NEW.column = ...`) before it's actually written — useful for validation/cleaning.
- `AFTER` triggers run once the change has already happened — useful for logging/auditing, since you're reacting to a committed change within the same transaction, not preventing it.
- A trigger fires **once per row** affected by the statement, not once per statement — a single `UPDATE` touching 100 rows fires an `AFTER UPDATE` trigger 100 times.
- Overusing triggers can make a system's behavior hard to trace ("hidden" logic that isn't visible in the application code) — a common architecture-discussion point in interviews.

### 4.4 Interview questions
- Difference between BEFORE and AFTER triggers — when would you use each?
- Does a trigger fire once per statement or once per row?
- What are `NEW` and `OLD`, and which trigger types can access each?
- What's a downside of relying heavily on triggers in a real system?

---

## 5. DCL — Data Control Language *(deferred from File 01)*

### 5.1 Syntax
```sql
GRANT privilege_type [, privilege_type ...] ON object TO 'user'@'host';
REVOKE privilege_type [, privilege_type ...] ON object FROM 'user'@'host';
SHOW GRANTS FOR 'user'@'host';
FLUSH PRIVILEGES;
```

### 5.2 Examples
```sql
-- 1. Read-only access to the whole database
GRANT SELECT ON college_db.* TO 'reporting_user'@'localhost';

-- 2. Access restricted to a view, not the base table (ties directly to Section 2 above)
GRANT SELECT ON college_db.public_student_directory TO 'guest_user'@'localhost';

-- 3. Insert/update rights on one table only, no delete (least privilege)
GRANT INSERT, UPDATE ON college_db.students TO 'teacher'@'localhost';

-- 4. Full privileges for an admin account
GRANT ALL PRIVILEGES ON college_db.* TO 'admin_user'@'localhost';

-- 5. Grant EXECUTE rights so a user can call a stored procedure without table access
GRANT EXECUTE ON PROCEDURE college_db.get_high_scorers TO 'app_user'@'localhost';

-- 6. Revoke a specific privilege after a role changes
REVOKE DELETE ON college_db.enrollments FROM 'registrar'@'localhost';

-- 7. Audit what a user currently has access to
SHOW GRANTS FOR 'teacher'@'localhost';

-- 8. Apply changes after directly editing grant tables (rarely needed after plain GRANT/REVOKE)
FLUSH PRIVILEGES;
```

### 5.3 Interview questions
- What is the principle of least privilege, and how does DCL enforce it?
- Why might you GRANT access to a view instead of the underlying table? *(Restricts visible columns/rows — see Section 2.)*

---

## 6. TCL — Transaction Control Language *(deferred from File 01)*

### 6.1 Syntax
```sql
START TRANSACTION;   -- or BEGIN;
SAVEPOINT savepoint_name;
COMMIT;
ROLLBACK;
ROLLBACK TO savepoint_name;
RELEASE SAVEPOINT savepoint_name;
```

### 6.2 Examples
```sql
-- 1. Basic transaction, committed
START TRANSACTION;
UPDATE students SET marks = marks + 5 WHERE department_id = 1;
COMMIT;
-- Result: 4 rows affected (Aditi, Veeraj, Sneha, Meera — all dept 1); permanent once COMMIT runs

-- 2. Rollback on a mistake
START TRANSACTION;
DELETE FROM enrollments WHERE course_id = 1;
ROLLBACK;   -- undoes the delete completely
-- Result: the 2 deleted enrollment rows (Aditi's and Sneha's Data Structures entries) are restored — as if the DELETE never happened

-- 3. SAVEPOINT for partial rollback
START TRANSACTION;
UPDATE students SET marks = 100 WHERE student_id = 1;
SAVEPOINT after_first;
UPDATE students SET marks = 0 WHERE student_id = 2;
ROLLBACK TO after_first;   -- undoes only the second update
COMMIT;
-- Result: Aditi's marks = 100 (kept); Rahul's marks = 78.20, unchanged (the marks=0 update was rolled back to the savepoint)

-- 4. Multi-step atomic operation, tied to a stored procedure (Section 3) for real reuse
DELIMITER $$
CREATE PROCEDURE safe_enroll(IN sid INT, IN cid INT)
BEGIN
    START TRANSACTION;
    INSERT INTO enrollments (student_id, course_id, enrollment_date) VALUES (sid, cid, CURDATE());
    -- if any later step failed here, ROLLBACK would undo the insert too
    COMMIT;
END $$
DELIMITER ;

-- 5. Checking/toggling autocommit
SELECT @@autocommit;
SET autocommit = 0;
UPDATE students SET marks = marks + 1 WHERE student_id = 3;
COMMIT;
SET autocommit = 1;

-- 6. RELEASE SAVEPOINT — discard a savepoint without rolling back to it
START TRANSACTION;
UPDATE students SET marks = marks + 1 WHERE student_id = 1;
SAVEPOINT sp1;
UPDATE students SET marks = marks + 1 WHERE student_id = 2;
RELEASE SAVEPOINT sp1;   -- sp1 is discarded, but the update itself is kept
COMMIT;

-- 7. DDL breaking a transaction mid-way (recap gotcha from File 01)
START TRANSACTION;
UPDATE students SET marks = marks + 1 WHERE student_id = 1;
-- ALTER TABLE students ADD test_col INT;  -- would auto-commit everything above, breaking later ROLLBACK
COMMIT;

-- 8. A trigger firing inside a transaction — if the outer transaction rolls back, the trigger's effects roll back too
START TRANSACTION;
DELETE FROM students WHERE student_id = 6;   -- fires the archive/log triggers from Section 4
ROLLBACK;   -- the delete AND everything the triggers did are both undone
```

### 6.3 Interview questions
- What's the difference between COMMIT and SAVEPOINT?
- Does TRUNCATE respect ROLLBACK? *(No — it's DDL, auto-commits.)*
- If a trigger's actions happen inside a transaction that later rolls back, are the trigger's changes undone too? *(Yes.)*

---

## 🧠 Quick Revision

- **UNION** removes duplicates (slower); **UNION ALL** keeps them (faster) — both need matching column counts/types; `ORDER BY` goes once, at the end.
- **Views** store a query, not data; simple single-table views are updatable, JOIN/GROUP BY views generally aren't.
- **Stored Procedures** — `IN`/`OUT`/`INOUT` parameters; run server-side; use `DELIMITER $$` while defining.
- **Triggers** — `BEFORE` can modify `NEW.column`; `AFTER` is for logging/auditing; fire once **per row**, not per statement.
- **DCL** — `GRANT`/`REVOKE`; can target a view instead of a base table for finer access control.
- **TCL** — `START TRANSACTION` / `COMMIT` / `ROLLBACK` / `SAVEPOINT`; only meaningful on InnoDB; DDL mid-transaction auto-commits everything before it; a rolled-back transaction undoes trigger side-effects too.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks — Views / Stored Procedures / Triggers — https://www.geeksforgeeks.org/sql-tutorial/

---

## 📝 Interview Q&A — Answered

**Q: What's the performance difference between UNION and UNION ALL, and why?**
A: UNION is slower — it runs an extra pass to remove duplicate rows across the combined results. UNION ALL skips that pass and simply concatenates everything, so it's faster.

**Q: Can two SELECTs with a different number of columns be UNIONed?**
A: No — MySQL throws an error; both SELECTs must return the same number of columns, in compatible types.

**Q: Where must ORDER BY go in a query using UNION?**
A: Only once, at the very end of the entire combined query — it applies to the whole unioned result set, not to either SELECT individually.

**Q: Does a view store data, or does it store a query?**
A: A query — every time you `SELECT` from a view, MySQL re-runs the underlying query against the live base tables.

**Q: Why can't a view with GROUP BY be updated directly?**
A: MySQL can't unambiguously map an aggregated/grouped output row back to a single underlying source row to apply the update to.

**Q: Give a real use case for views.**
A: Restricting which columns/rows a user can see (combined with `GRANT` on the view instead of the base table), simplifying a repeated complex JOIN, or providing a stable interface even if the underlying tables change.

**Q: What's the difference between IN, OUT, and INOUT parameters?**
A: `IN` passes a value into the procedure (the default). `OUT` lets the procedure set a value that the caller reads afterward. `INOUT` does both — the caller passes a value in, the procedure can modify it, and the caller reads the updated value back.

**Q: Why is `DELIMITER $$` necessary when writing a procedure?**
A: A procedure's body contains semicolons internally; without temporarily changing the statement delimiter, MySQL would think the `CREATE PROCEDURE` statement ends at the very first internal semicolon.

**Q: What's one real advantage of a stored procedure over running the same logic from application code?**
A: It executes server-side, cutting down the network round trips needed for multi-step logic compared to issuing several separate queries from the application.

**Q: Difference between BEFORE and AFTER triggers — when would you use each?**
A: BEFORE triggers can modify the incoming row (via `NEW.column`) before it's written — used for validation/cleaning. AFTER triggers run once the change is already applied — used for logging/auditing.

**Q: Does a trigger fire once per statement or once per row?**
A: Once per row affected — a single UPDATE touching 100 rows fires an AFTER UPDATE trigger 100 times.

**Q: What are `NEW` and `OLD`, and which trigger types can access each?**
A: `NEW` is the incoming/new row value, available in INSERT and UPDATE triggers. `OLD` is the previous/existing value, available in UPDATE and DELETE triggers.

**Q: What's a downside of relying heavily on triggers in a real system?**
A: The logic becomes "hidden" — not visible in the application code — making the system's overall behavior harder to trace and debug.

**Q: What is the principle of least privilege, and how does DCL enforce it?**
A: Grant a user only the minimum privileges needed to do their job, nothing more. `GRANT`/`REVOKE` let you tune access precisely — per database, table, or even column/procedure.

**Q: Why might you GRANT access to a view instead of the underlying table?**
A: It restricts which columns/rows are visible — e.g. hiding `marks`/`email` from a directory view while still allowing name/city to be queried.

**Q: What's the difference between COMMIT and SAVEPOINT?**
A: COMMIT permanently ends the transaction, making all its changes final. SAVEPOINT marks an intermediate point within an ongoing transaction that you can roll back to without ending or losing the whole transaction.

**Q: Does TRUNCATE respect ROLLBACK?**
A: No — it's DDL, which auto-commits, so it generally can't be undone with ROLLBACK.

**Q: If a trigger's actions happen inside a transaction that later rolls back, are the trigger's changes undone too?**
A: Yes — the trigger's effects are part of the same transaction, so a ROLLBACK undoes both the original statement and anything the trigger did.
