# 15 — Transactions & ACID

> DB used: `college_db`. This file explains ACID conceptually with concrete scenarios — the SQL syntax (`START TRANSACTION`/`COMMIT`/`ROLLBACK`/`SAVEPOINT`) was already covered practically in File 10, Section 6.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks Transactions & ACID

---

## 1. What is a transaction?

### 1.1 Definition
- A **transaction** is a sequence of one or more SQL operations treated as a single logical unit of work — either **all** of it succeeds, or **none** of it does.

### 1.2 Classic example — money transfer (the textbook illustration)
- Transferring marks-adjustment "credit" between two students (or, more classically, money between two bank accounts) requires **two** updates:
```sql
START TRANSACTION;
UPDATE students SET marks = marks - 5 WHERE student_id = 1;  -- deduct from Aditi
UPDATE students SET marks = marks + 5 WHERE student_id = 3;  -- add to Veeraj
COMMIT;
```
- If the second `UPDATE` failed (say, a crash between the two statements) and there was no transaction wrapping both, Aditi would lose 5 marks that Veeraj never received — data corruption. The transaction guarantees **both happen, or neither does.**

### 1.3 Transaction States
```
ACTIVE → PARTIALLY COMMITTED → COMMITTED
   │                               
   └──────→ FAILED → ABORTED (rolled back)
```
- **Active** — the transaction is executing its statements.
- **Partially Committed** — the last statement has executed, but changes aren't yet permanently saved.
- **Committed** — changes are permanently saved (via `COMMIT`).
- **Failed** — something went wrong (error, constraint violation, crash).
- **Aborted** — the transaction was rolled back (via `ROLLBACK`), database returned to its pre-transaction state.

---

## 2. ACID — the four guarantees

## A — Atomicity

### 2.1 Definition
- "All or nothing" — every operation in the transaction either **all** complete successfully, or **all** are undone. There's no partial/half-done state left behind.

### 2.2 Example
```sql
START TRANSACTION;
UPDATE students SET marks = marks - 5 WHERE student_id = 1;
UPDATE students SET marks = marks + 5 WHERE student_id = 99;  -- student_id 99 doesn't exist / FK fails
ROLLBACK;   -- Aditi's marks deduction is undone too, even though her statement succeeded individually
```
- If the second statement fails, Atomicity guarantees the first statement's effects don't stick around either — MySQL/InnoDB rolls back the entire transaction.

### 2.3 How MySQL implements it
- Via the **undo log** — before making a change, InnoDB records how to reverse it. If a `ROLLBACK` happens (or a crash occurs mid-transaction), the undo log is used to unwind changes back to the starting state. (Covered in depth in the MySQL Internals track, File 22.)

---

## B — Consistency

### 2.4 Definition
- A transaction must take the database from one **valid** state to another valid state — never leaving it violating any defined rule (constraints, triggers, cascades).

### 2.5 Example
```sql
START TRANSACTION;
INSERT INTO students (name, age, department_id, marks, city)
VALUES ('Test', 17, 99, 70.00, 'Pune');   -- department_id 99 doesn't exist
COMMIT;
```
- This transaction **cannot commit successfully** — the `FOREIGN KEY` constraint (File 12) blocks it, because allowing it would leave the database in an inconsistent state (a student pointing to a nonexistent department). MySQL enforces Consistency by refusing to let constraint-violating changes through.

### 2.6 Points to remember
- Consistency is enforced through the **rules you defined** — PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, CHECK constraints, triggers. The database doesn't know what "valid" means on its own; it only knows the constraints you gave it.

---

## C — Isolation

### 2.7 Definition
- Concurrent transactions (multiple things happening "at the same time") should not interfere with each other — each transaction should behave as if it were running **alone**, even when others are running simultaneously.

### 2.8 Example scenario — two transactions running at once
```sql
-- Transaction A (Teacher 1, updating Aditi's marks)
START TRANSACTION;
UPDATE students SET marks = 95 WHERE student_id = 1;
-- not yet committed...

-- Transaction B (Teacher 2, reading Aditi's marks at the same moment)
SELECT marks FROM students WHERE student_id = 1;
-- Should Teacher 2 see 91.50 (old) or 95 (new, uncommitted)? This is exactly what Isolation Levels control.
```
- Without proper isolation, Transaction B might see Transaction A's **uncommitted** change (a "dirty read") — if Transaction A then rolls back, Teacher 2 acted on data that never actually existed.

### 2.9 Isolation is a spectrum, not a single behavior
- MySQL/InnoDB offers 4 isolation levels (Read Uncommitted, Read Committed, Repeatable Read, Serializable) that trade off strictness against performance — covered in full depth in File 16 (Concurrency Control), since this is a large enough topic to deserve its own file.

---

## D — Durability

### 2.10 Definition
- Once a transaction is **committed**, its changes are permanent — they survive even a power failure or crash immediately afterward.

### 2.11 Example
```sql
START TRANSACTION;
UPDATE students SET marks = 95 WHERE student_id = 1;
COMMIT;
-- Even if the server crashes 1 millisecond after this COMMIT returns "success,"
-- Aditi's marks = 95 WILL be there when the server comes back up.
```

### 2.12 How MySQL implements it
- Via the **redo log** — committed changes are written to a durable log on disk *before* the commit is acknowledged as successful, so even if the in-memory data (buffer pool) hasn't been flushed to the actual data files yet, the redo log can replay the change on restart. (Covered in depth in File 22.)

---

## 3. ACID summary table

| Property | Guarantees | What breaks without it | MySQL mechanism |
|----------|--------------|---------------------------|---------------------|
| **A**tomicity | All-or-nothing execution | Partial updates (e.g., money deducted but never credited) | Undo log |
| **C**onsistency | Only valid states are ever committed | Orphaned/invalid data (e.g., FK violations) | Constraints, triggers |
| **I**solation | Concurrent transactions don't interfere | Dirty reads, lost updates, phantom reads | Locking, isolation levels (MVCC) |
| **D**urability | Committed data survives crashes | Data loss after a crash, right after a successful commit | Redo log |

---

## 4. ACID and storage engines — a genuinely important gotcha

### 4.1 Not every MySQL storage engine supports ACID
- **InnoDB** (MySQL's default since 5.5) — fully supports ACID, transactions, foreign keys, row-level locking.
- **MyISAM** (older, legacy engine) — does **not** support transactions at all. `COMMIT`/`ROLLBACK` are effectively no-ops on MyISAM tables — every statement is immediately, individually "final."

### 4.2 Interview question
- If you run `START TRANSACTION`, some DML, then `ROLLBACK` on a MyISAM table, what happens? *(Nothing rolls back — MyISAM doesn't support transactions, so the changes are already permanent regardless of the ROLLBACK call. This is a classic gotcha question testing whether you know ACID is an engine-level guarantee, not a MySQL-wide one.)*

---

## 5. Interview questions (consolidated)

- Explain ACID with a real-world (non-banking) example. *(The marks-transfer example above works well.)*
- Which ACID property is responsible for preventing a transaction from seeing another transaction's uncommitted changes? *(Isolation.)*
- Which ACID property relies on the undo log, and which relies on the redo log? *(Atomicity → undo log; Durability → redo log.)*
- Does MyISAM support ACID transactions? *(No — only InnoDB does, among MySQL's common engines.)*
- If a transaction violates a FOREIGN KEY constraint mid-way, which ACID property is being enforced by blocking it? *(Consistency.)*

---

## 🧠 Quick Revision

- **Transaction** = one or more operations treated as a single all-or-nothing unit.
- **Atomicity** — all or nothing; backed by the undo log.
- **Consistency** — only valid (constraint-respecting) states are ever committed.
- **Isolation** — concurrent transactions don't see each other's uncommitted work; degree is tunable via isolation levels (File 16).
- **Durability** — committed data survives a crash; backed by the redo log.
- **ACID is an engine-level guarantee** — InnoDB supports it fully; MyISAM does not support transactions at all.
- Transaction states: Active → Partially Committed → Committed, or Active → Failed → Aborted.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — InnoDB and ACID — https://dev.mysql.com/doc/refman/8.0/en/mysql-acid.html
- GeeksforGeeks — ACID Properties in DBMS — https://www.geeksforgeeks.org/acid-properties-in-dbms/

---

## 📝 Interview Q&A — Answered

**Q: Explain ACID with a real-world example.**
A: Atomicity — a marks transfer between two students either both updates happen or neither does. Consistency — a FOREIGN KEY blocks a transaction that would leave a student pointing to a nonexistent department. Isolation — one teacher's uncommitted grade update shouldn't be visible to another teacher reading at the same time. Durability — once a grade update commits, it survives even a crash immediately afterward.

**Q: Which ACID property is responsible for preventing a transaction from seeing another transaction's uncommitted changes?**
A: Isolation.

**Q: Which ACID property relies on the undo log, and which relies on the redo log?**
A: Atomicity relies on the undo log (to roll back); Durability relies on the redo log (to replay committed-but-unflushed changes after a crash).

**Q: Does MyISAM support ACID transactions?**
A: No — only InnoDB does among MySQL's common engines. `COMMIT`/`ROLLBACK` are effectively no-ops on MyISAM tables.

**Q: If a transaction violates a FOREIGN KEY constraint mid-way, which ACID property is being enforced by blocking it?**
A: Consistency.

**Q: If you run `START TRANSACTION`, some DML, then `ROLLBACK` on a MyISAM table, what happens?**
A: Nothing rolls back — MyISAM doesn't support transactions, so the changes are already permanent regardless of the ROLLBACK call. This tests whether you know ACID is an engine-level guarantee, not a MySQL-wide one.
