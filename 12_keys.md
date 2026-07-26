# 12 — Keys

> DB used for examples: `college_db`.
> Keys are how a relational database uniquely identifies rows and connects tables — this file covers the full theoretical taxonomy, since File 01 only covered PRIMARY KEY/FOREIGN KEY/UNIQUE at the practical syntax level.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks DBMS Keys

---

## 1. The full picture — how key types relate

```
                    Super Key
                        │
              (minimal super keys)
                        │
                  Candidate Key
                   /          \
          Primary Key      Alternate Key
```
- Every **Candidate Key** is a **Super Key**, but not every Super Key is a Candidate Key.
- Out of all Candidate Keys, you pick **one** to be the **Primary Key** — the rest become **Alternate Keys**.
- This relationship diagram is one of the most commonly asked "explain how these connect" interview questions.

---

## 2. Super Key

### 2.1 Definition
- **Any** column (or combination of columns) that can uniquely identify a row — including combinations with extra, unnecessary columns.

### 2.2 Example, using `students(student_id, name, age, department_id, marks, city, email)`
- `{student_id}` → a super key (uniquely identifies a row).
- `{student_id, name}` → also a super key (still uniquely identifies a row, even though `name` adds nothing necessary).
- `{student_id, name, city}` → also a super key, for the same reason.
- `{email}` → a super key too, assuming emails are unique per student.

### 2.3 Points to remember
- A super key can have **extra, redundant columns** — that's what makes it different from a candidate key.
- Every table has at least one super key (in the worst case, "all columns together" is always a super key).

---

## 3. Candidate Key

### 3.1 Definition
- A **minimal** super key — no column can be removed from it without losing uniqueness.

### 3.2 Example
- `{student_id}` → a candidate key (minimal — removing it leaves nothing, and it alone guarantees uniqueness).
- `{email}` → also a candidate key, assuming it's always unique and never NULL.
- `{student_id, name}` → **NOT** a candidate key — it's a super key, but not minimal, since `{student_id}` alone is already enough.

### 3.3 Points to remember
- A table can have **multiple** candidate keys (`student_id` and `email` in our example).
- A candidate key must be unique **and** should not contain NULLs (practically enforced by choosing NOT NULL + UNIQUE together).

---

## 4. Primary Key

### 4.1 Definition
- **One** candidate key, chosen by the database designer, to be the table's official main identifier.

### 4.2 Syntax (recap from File 01)
```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    ...
);
-- or, added after the fact:
ALTER TABLE students ADD PRIMARY KEY (student_id);
```

### 4.3 Points to remember
- Only **one** PRIMARY KEY per table (though it can span multiple columns — see Composite Key below).
- Automatically enforces `UNIQUE` + `NOT NULL`.
- MySQL's InnoDB engine physically **clusters** table data around the primary key (File 17 — Indexing goes deeper on this) — meaning the choice of primary key affects real storage performance, not just uniqueness.

### 4.4 Interview questions
- Can a table have more than one PRIMARY KEY? *(No — only one, though it can be composite.)*
- Why does InnoDB care about your choice of primary key beyond just uniqueness? *(Because data is physically clustered around it — an auto-incrementing integer PK generally performs better for inserts than a random value like a UUID.)*

---

## 5. Alternate Key

### 5.1 Definition
- Any candidate key that was **not** chosen as the primary key.

### 5.2 Example
- If `student_id` is chosen as the PRIMARY KEY, then `email` (also a candidate key) becomes an **alternate key**.

### 5.3 Syntax
```sql
ALTER TABLE students ADD CONSTRAINT unique_email UNIQUE (email);
```
- In practice, alternate keys are implemented in MySQL using the `UNIQUE` constraint, since MySQL doesn't have a separate "ALTERNATE KEY" syntax — `UNIQUE` is how you enforce it.

### 5.4 Interview question
- What SQL constraint is used to implement an alternate key in MySQL? *(`UNIQUE`.)*

---

## 6. Composite Key (Composite Primary Key)

### 6.1 Definition
- A primary key made of **two or more columns together**, where no single one of them is unique on its own, but the combination is.

### 6.2 Example — a natural fit in `enrollments`
```sql
CREATE TABLE enrollments (
    student_id INT,
    course_id  INT,
    enrollment_date DATE,
    grade VARCHAR(2),
    PRIMARY KEY (student_id, course_id),   -- composite key
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id)  REFERENCES courses(course_id)
);
```
- Neither `student_id` alone nor `course_id` alone is unique (a student has many enrollments, a course has many students) — but the **pair** together is (a student can't enroll in the exact same course twice).

### 6.3 Points to remember
- Note our actual working schema uses a separate `enroll_id` (a **surrogate key**, see below) instead — both approaches are valid design choices, and knowing the tradeoff is itself an interview point.

### 6.4 Interview question
- When would you use a composite key instead of a surrogate key for a junction/linking table like `enrollments`? *(Composite: enforces the "no duplicate enrollment" rule directly via the key itself. Surrogate: simpler for other tables to reference with a single foreign key column, and typically better for AUTO_INCREMENT-based clustering performance in InnoDB.)*

---

## 7. Foreign Key

### 7.1 Definition
- A column (or set of columns) in one table that references the **primary key** (or a unique key) of another table — this is what creates the actual relationship between two tables.

### 7.2 Syntax (recap from File 01)
```sql
ALTER TABLE students
  ADD CONSTRAINT fk_student_dept
  FOREIGN KEY (department_id) REFERENCES departments(department_id)
  ON DELETE CASCADE
  ON UPDATE CASCADE;
```

### 7.3 Points to remember
- Enforces **referential integrity** — you can't insert a `department_id` into `students` that doesn't exist in `departments`.
- A foreign key value **can be NULL** (unlike a primary key) — meaning "this row doesn't (yet) relate to anything," e.g. a student not yet assigned to a department.
- A foreign key doesn't have to reference a PRIMARY KEY specifically — it can reference any column with a `UNIQUE` constraint too.

### 7.4 Interview questions
- Can a foreign key column contain NULL values? *(Yes, unlike a primary key.)*
- Does a foreign key have to reference a primary key specifically? *(No — any UNIQUE column works.)*

---

## 8. Surrogate Key vs Natural Key

### 8.1 Definitions
- **Natural Key** — a key made from data that has real-world meaning (e.g., `email`, a national ID number, a course code like `'CS101'`).
- **Surrogate Key** — an artificial key with **no real-world meaning**, created purely to identify rows (e.g., an `AUTO_INCREMENT` integer `student_id`).

### 8.2 Example
- `email` as a primary key → natural key (it means something outside the database).
- `student_id INT AUTO_INCREMENT` → surrogate key (the number itself carries no real-world meaning).

### 8.3 Why surrogate keys are usually preferred in practice
| | Natural Key | Surrogate Key |
|---|---------------|------------------|
| Can change over time | Sometimes (e.g., email changes) | Never (arbitrary, stable) |
| Meaningful outside the DB | Yes | No |
| Typical size/performance | Can be large (e.g., long strings) | Small, fast (usually INT/BIGINT) |
| Risk if the "real" value has a data-entry mistake | Breaks the key | No effect — the surrogate key is untouched |

### 8.4 Interview question
- Why do most real schemas use a surrogate key (like an auto-incrementing ID) instead of a natural key (like email) as the primary key, even when the natural key IS unique? *(Stability — natural values can change or contain errors; changing a primary key value cascades painfully through every foreign key referencing it, while a surrogate key never needs to change.)*

---

## 9. A few more key-adjacent terms

- **Unique Key** — MySQL's actual constraint name for enforcing uniqueness on a non-primary column (implements Alternate Keys in practice — see Section 5).
- **Compound Key** — sometimes used interchangeably with Composite Key; technically a compound key is a composite key where each part is *also* a foreign key to another table (our `enrollments(student_id, course_id)` composite example is also a compound key, since both parts are FKs).

---

## 10. Applying all of it — `college_db` key summary

| Table | Primary Key | Foreign Key(s) | Candidate/Alternate Key |
|-------|---------------|--------------------|----------------------------|
| `departments` | `department_id` (surrogate) | — | `department_name` (UNIQUE → alternate key) |
| `students` | `student_id` (surrogate) | `department_id` → `departments` | `email` (UNIQUE → alternate key) |
| `courses` | `course_id` (surrogate) | `department_id` → `departments`, `prerequisite_id` → `courses` (self-referencing FK) | — |
| `enrollments` | `enroll_id` (surrogate) | `student_id` → `students`, `course_id` → `courses` | `{student_id, course_id}` could be an alternate composite candidate key if made UNIQUE |

- Note `courses.prerequisite_id → courses.course_id` — a **self-referencing foreign key**, exactly the structure the recursive CTE in File 06 traversed.

---

## 🧠 Quick Revision

- **Super Key** — any column combo that uniquely identifies a row (can have redundant columns).
- **Candidate Key** — a *minimal* super key (no redundant columns).
- **Primary Key** — the one candidate key chosen as the table's main identifier; only one per table; auto-enforces UNIQUE + NOT NULL.
- **Alternate Key** — any candidate key not chosen as primary; implemented via `UNIQUE` in MySQL.
- **Composite Key** — a primary/candidate key spanning multiple columns together.
- **Foreign Key** — references another table's PK/unique column; enforces referential integrity; CAN be NULL.
- **Surrogate Key** (artificial, e.g. AUTO_INCREMENT ID) vs **Natural Key** (real-world meaning, e.g. email) — surrogate keys are usually preferred for stability.
- Relationship chain: **Super Key → Candidate Key → (Primary Key + Alternate Keys)**.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks — Keys in DBMS — https://www.geeksforgeeks.org/types-of-keys-in-relational-model-candidate-super-primary-alternate-and-foreign/

---

## 📝 Interview Q&A — Answered

**Q: Can a table have more than one PRIMARY KEY?**
A: No — only one, though it can be composite (span multiple columns together).

**Q: Why does InnoDB care about your choice of primary key beyond just uniqueness?**
A: Because InnoDB physically clusters table data around the primary key — an auto-incrementing integer PK generally performs better for inserts than a large/random value like a UUID.

**Q: What SQL constraint is used to implement an alternate key in MySQL?**
A: `UNIQUE` — MySQL has no separate "ALTERNATE KEY" syntax.

**Q: When would you use a composite key instead of a surrogate key for a junction table like `enrollments`?**
A: A composite key enforces a rule like "no duplicate enrollment" directly through the key itself. A surrogate key is simpler for other tables to reference with one FK column, and typically clusters/performs better with AUTO_INCREMENT in InnoDB.

**Q: Can a foreign key column contain NULL values?**
A: Yes — unlike a primary key, which cannot.

**Q: Does a foreign key have to reference a primary key specifically?**
A: No — it can reference any column that has a UNIQUE constraint.

**Q: Why do most real schemas use a surrogate key instead of a natural key, even when the natural key is unique?**
A: Stability — natural values (like email) can change or contain data-entry errors; changing a primary key's value cascades painfully through every foreign key referencing it, while a surrogate key never needs to change.
