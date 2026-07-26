# 14 — Normalization

> One of the most heavily tested DBMS topics — interviewers rarely just ask "define 3NF," they give you a bad table and ask you to fix it. This file works through real before/after examples for exactly that reason.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks Normalization

---

## 1. Why normalization exists

### 1.1 The problem, shown directly
Imagine someone designed the college system as **one big flat table** instead of our normalized `departments`/`students`/`courses`/`enrollments`:

```sql
CREATE TABLE bad_enrollments (
    student_name VARCHAR(50),
    student_city VARCHAR(50),
    department_name VARCHAR(50),
    hod_name VARCHAR(50),
    course_name VARCHAR(50),
    credits INT,
    grade VARCHAR(2)
);
```

| student_name | student_city | department_name | hod_name | course_name | credits | grade |
|---------------|----------------|---------------------|-----------|---------------|---------|-------|
| Aditi | Hyderabad | CSE | Dr. Rao | Data Structures | 4 | A |
| Aditi | Hyderabad | CSE | Dr. Rao | DBMS | 4 | A+ |
| Veeraj | Hyderabad | CSE | Dr. Rao | DBMS | 4 | A |

### 1.2 The three concrete problems this causes
- **Insertion anomaly** — you can't add a new department (e.g., "Civil, Dr. Menon") until at least one student from it enrolls in a course — there's nowhere else to put department info.
- **Update anomaly** — if Dr. Rao is replaced as CSE's HOD, you must update **every single row** that mentions CSE — miss one, and your data is now inconsistent (some rows say Dr. Rao, others say the new HOD).
- **Deletion anomaly** — if Veeraj is the only student left taking DBMS and he's deleted, you **lose all record that the DBMS course even exists** — deleting student data accidentally destroys course data too.

### 1.3 What normalization is
- A step-by-step process of splitting one messy table into multiple well-structured related tables (like our actual `departments`/`students`/`courses`/`enrollments`) — each "normal form" fixes a specific category of anomaly.

---

## 2. Functional Dependency (the concept every normal form is built on)

### 2.1 Definition
- Column B is **functionally dependent** on column A (written `A → B`) if, for every value of A, there's exactly one corresponding value of B.

### 2.2 Examples from our schema
- `student_id → name` — each student_id maps to exactly one name.
- `department_id → department_name, hod_name` — each department_id maps to exactly one department name and one HOD.
- `student_id → department_id` — but **NOT** `department_id → student_id` (one department has many students, so this direction fails — it's not a dependency).

### 2.3 Partial vs Full Functional Dependency (needed for 2NF)
- **Full functional dependency** — B depends on the **entire** composite key, not just part of it.
- **Partial functional dependency** — B depends on only **part** of a composite key.
- Example, using a composite-key version of `enrollments(student_id, course_id, grade, student_name)`:
  - `grade` depends on the full `(student_id, course_id)` pair — a full dependency (the grade is specific to *that* student in *that* course).
  - `student_name` depends only on `student_id` (part of the key) — a **partial** dependency, and exactly the kind of thing 2NF eliminates.

### 2.4 Transitive Dependency (needed for 3NF)
- A **transitive dependency** exists when `A → B` and `B → C`, so indirectly `A → C`, but C doesn't depend on A *directly*.
- Example: `student_id → department_id → hod_name`. Here, `hod_name` depends on `student_id` only *transitively*, through `department_id` — not directly. This is exactly what 3NF eliminates.

---

## 3. First Normal Form (1NF)

### 3.1 Rule
- Every column must hold **atomic (indivisible) single values** — no repeating groups, no comma-separated lists in one cell.

### 3.2 Before (violates 1NF)
| student_id | name | courses_taken |
|------------|------|-----------------|
| 1 | Aditi | Data Structures, DBMS |
| 2 | Rahul | Digital Electronics |

- `courses_taken` holds multiple values crammed into one cell — you can't easily query "which students take DBMS" without parsing text.

### 3.3 After (1NF applied)
| student_id | name | course_name |
|------------|------|---------------|
| 1 | Aditi | Data Structures |
| 1 | Aditi | DBMS |
| 2 | Rahul | Digital Electronics |

- Each row now holds one atomic fact. (In our real schema, this eventually becomes the separate `enrollments` table entirely — 1NF is the first step toward that.)

### 3.4 Interview question
- Why can't a VARCHAR column storing `'Math,Science,English'` be considered 1NF-compliant, even though it's technically one string? *(Because it holds multiple logical values in one cell — 1NF requires atomicity, meaning each value should be independently query-able/indexable, not embedded inside a delimited string.)*

---

## 4. Second Normal Form (2NF)

### 4.1 Rule
- Must already be in 1NF, **and** every non-key column must depend on the **entire** primary key (no partial dependency) — this rule only matters when you have a **composite** primary key.

### 4.2 Before (violates 2NF) — composite key `(student_id, course_id)`
| student_id | course_id | student_name | grade |
|------------|-----------|-----------------|-------|
| 1 | 1 | Aditi | A |
| 1 | 3 | Aditi | A+ |
| 3 | 3 | Veeraj | A |

- `student_name` only depends on `student_id` (part of the key), not the full `(student_id, course_id)` pair — a **partial dependency**, violating 2NF.
- Problem in practice: "Aditi" is repeated for every course she takes — if her name is ever corrected, multiple rows need updating (an update anomaly again).

### 4.3 After (2NF applied) — split into two tables
```sql
-- student_name moved OUT, since it only depends on student_id
students(student_id, name)
enrollments(student_id, course_id, grade)   -- grade depends on the FULL composite key
```
- This is exactly the shape of our real `students` and `enrollments` tables — `name` lives in `students` where it belongs, not repeated in every enrollment row.

### 4.4 Interview question
- 2NF violations are only possible under what condition? *(Only when the primary key is composite — a single-column primary key can't have a "partial" dependency, since there's no smaller part of the key to depend on.)*

---

## 5. Third Normal Form (3NF)

### 5.1 Rule
- Must already be in 2NF, **and** no non-key column can depend on another non-key column (no transitive dependency) — every non-key column must depend **only** on the key, the whole key, and nothing but the key.

### 5.2 Before (violates 3NF)
| student_id | name | department_id | department_name | hod_name |
|------------|------|------------------|---------------------|-----------|
| 1 | Aditi | 1 | CSE | Dr. Rao |
| 3 | Veeraj | 1 | CSE | Dr. Rao |

- `department_name` and `hod_name` depend on `department_id`, **not directly on `student_id`** — a transitive dependency (`student_id → department_id → department_name/hod_name`).
- Problem: CSE's info (`department_name`, `hod_name`) is duplicated across every student in that department — the exact update-anomaly problem from Section 1.

### 5.3 After (3NF applied) — split into two tables
```sql
students(student_id, name, department_id)      -- department_id is a FK now
departments(department_id, department_name, hod_name)
```
- This is exactly our real `students` and `departments` tables. Now `department_name`/`hod_name` are stored **once** per department, not once per student.

### 5.4 Interview question
- What's the practical real-world symptom of a 3NF violation? *(Data duplication that leads to update anomalies — the same fact, like a HOD's name, appearing in many rows and requiring many updates if it changes.)*

---

## 6. Boyce-Codd Normal Form (BCNF) — a stricter version of 3NF

### 6.1 Rule
- For every functional dependency `A → B`, `A` must be a **super key** — a slightly stricter version of 3NF that catches a few edge cases 3NF misses (specifically, when a table has multiple overlapping candidate keys).

### 6.2 Example scenario (illustrative, not in our schema)
- Imagine a table tracking which teacher teaches which course, with the rule "each teacher teaches only one course, but a course can have multiple teachers":

| course_id | teacher_id | teacher_name |
|-----------|------------|-----------------|
| 1 | 101 | Dr. Rao |
| 1 | 102 | Dr. Iyer |
| 3 | 101 | Dr. Rao |

- Here `teacher_id → teacher_name` is a valid dependency, but `teacher_id` alone is **not** a super key of this table (the actual key is `course_id + teacher_id` together) — this violates BCNF even though it might slide past a loose 3NF check.
- Fix: split into `teachers(teacher_id, teacher_name)` and `course_teachers(course_id, teacher_id)`.

### 6.3 3NF vs BCNF — the difference in one line
- **3NF** allows a non-key attribute to depend on a candidate key (even a non-primary one). **BCNF** requires that literally everything determining another column must itself be a super key — stricter, and it removes the small set of anomalies 3NF still allows through.

### 6.4 Interview question
- Give a scenario where a table satisfies 3NF but not BCNF. *(A table with overlapping composite candidate keys, like the teacher/course example above — this is the standard textbook scenario asked about.)*

---

## 7. Quick summary table — all normal forms together

| Normal Form | Fixes | Rule in one line |
|-------------|-------|---------------------|
| 1NF | Repeating groups / non-atomic values | Every column holds a single, atomic value |
| 2NF | Partial dependency | Every non-key column depends on the WHOLE composite key |
| 3NF | Transitive dependency | No non-key column depends on another non-key column |
| BCNF | Remaining anomalies from overlapping keys | Every determinant must be a super key |

---

## 8. Denormalization — when breaking these rules is the right call

### 8.1 Definition
- Deliberately introducing some redundancy (going against normalization) to **improve read performance**, usually in reporting/analytics systems where reads vastly outnumber writes.

### 8.2 Example
- A `department_name` column added directly to `students` (duplicating what's in `departments`) so a dashboard query never needs a JOIN — faster reads, at the cost of needing to keep both copies in sync on updates.

### 8.3 When it's a reasonable tradeoff
- Read-heavy analytics/reporting systems (data warehouses), where join costs on huge tables outweigh the update-consistency risk.
- **Not** a good idea in the main transactional (OLTP) tables of a system like our `college_db`, where data is frequently updated and consistency matters more.

### 8.4 Interview question
- When would you intentionally denormalize a schema, and what's the tradeoff? *(Read-heavy reporting/analytics workloads, trading update complexity/redundancy for faster reads — generally not appropriate for transactional systems with frequent writes.)*

---

## 🧠 Quick Revision

- Normalization fixes **insertion, update, and deletion anomalies** caused by data redundancy.
- **Functional dependency** `A → B` = each A value maps to exactly one B value; **partial** dependency (2NF) and **transitive** dependency (3NF) are the two specific patterns normalization targets.
- **1NF** — atomic values only, no repeating groups.
- **2NF** — 1NF + no partial dependency (only relevant with composite keys).
- **3NF** — 2NF + no transitive dependency (non-key → non-key).
- **BCNF** — every determinant must be a super key; catches overlapping-candidate-key edge cases 3NF misses.
- Our real schema (`departments`/`students`/`courses`/`enrollments`) is already a working example of applying 2NF and 3NF correctly.
- **Denormalization** is a deliberate, situational tradeoff for read performance — not a mistake, when used appropriately in reporting/analytics contexts.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks — Normal Forms in DBMS — https://www.geeksforgeeks.org/normal-forms-in-dbms/

---

## 📝 Interview Q&A — Answered

**Q: Why can't a VARCHAR column storing `'Math,Science,English'` be considered 1NF-compliant?**
A: Because it holds multiple logical values in one cell. 1NF requires atomicity — each value should be independently query-able/indexable, not embedded inside a delimited string.

**Q: 2NF violations are only possible under what condition?**
A: Only when the primary key is composite — a single-column primary key can't have a "partial" dependency, since there's no smaller part of the key to depend on.

**Q: What's the practical real-world symptom of a 3NF violation?**
A: Data duplication leading to update anomalies — the same fact (like a department's HOD name) appearing in many rows and requiring many updates if it ever changes.

**Q: Give a scenario where a table satisfies 3NF but not BCNF.**
A: A table with overlapping composite candidate keys — e.g. a teacher/course table where `teacher_id → teacher_name` holds, but `teacher_id` alone isn't a super key of that table (the real key is `course_id + teacher_id` together).

**Q: When would you intentionally denormalize a schema, and what's the tradeoff?**
A: Read-heavy reporting/analytics workloads, trading update complexity/redundancy for faster reads — generally not appropriate for transactional tables with frequent writes, where consistency matters more.
