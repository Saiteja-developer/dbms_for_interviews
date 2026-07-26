# 20 — MVCC (Multi-Version Concurrency Control)

> This is the actual mechanism behind File 16's Repeatable Read isolation level — "how" InnoDB achieves it.
> Sources: MySQL 8.0 Reference Manual — InnoDB Multi-Versioning, GeeksforGeeks

---

## 1. The problem MVCC solves

- Without MVCC, achieving isolation would require heavy locking — readers would block writers, and writers would block readers, badly hurting concurrency.
- **MVCC's core idea:** instead of locking, keep **multiple versions** of a row, so readers can see a consistent "snapshot" of data as of a point in time, **without blocking writers**, and writers don't need to block readers either.

---

## 2. How InnoDB implements it

### 2.1 Hidden columns InnoDB adds to every row
- `DB_TRX_ID` — the transaction ID that last modified this row version.
- `DB_ROLL_PTR` — a pointer into the **undo log** (File 22), pointing to the previous version of this row.
- Together, these let InnoDB reconstruct what a row looked like at any earlier point, by walking backward through undo log entries.

### 2.2 The Read View (snapshot)
- When a transaction starts (under Repeatable Read), it takes a **Read View** — a snapshot of which transactions were already committed at that moment.
- For the rest of that transaction's life, it only ever sees row versions consistent with that snapshot — even if other transactions commit changes afterward, this transaction's view doesn't change.

### 2.3 Walkthrough example
```sql
-- Transaction A starts, takes its Read View
START TRANSACTION;
SELECT marks FROM students WHERE student_id = 1;   -- sees 91.50 (current committed value)

-- Meanwhile, Transaction B commits a change
-- (in another session)
UPDATE students SET marks = 95 WHERE student_id = 1;
COMMIT;

-- Back in Transaction A, still using its ORIGINAL Read View:
SELECT marks FROM students WHERE student_id = 1;   -- STILL sees 91.50 — same as before!
COMMIT;
-- Only AFTER A commits and starts a NEW transaction would it see 95.
```
- This is exactly what makes **Repeatable Read** repeatable — Transaction A gets the same answer both times, because MVCC serves it the older row version via the undo log, instead of the newer committed one.

---

## 3. MVCC and reads — "consistent nonlocking reads"

- A plain `SELECT` (no `FOR UPDATE`/`FOR SHARE`) under InnoDB **never blocks**, and is **never blocked by** other transactions' writes — it just reads the appropriate historical version via MVCC.
- This is why InnoDB handles concurrent read-heavy + write-heavy workloads far better than a purely lock-based approach would.

---

## 4. MVCC vs Locking — when each applies
| | MVCC (plain reads) | Locking (writes, or explicit FOR UPDATE/FOR SHARE) |
|---|------------------------|----------------------------------------------------|
| Blocks other transactions? | No | Yes |
| Used for | Ordinary `SELECT` | `UPDATE`, `DELETE`, `SELECT ... FOR UPDATE` |
| Guarantees | Consistent snapshot view | Prevents concurrent modification |

- MVCC handles the "many readers" side; locking still handles the "writers colliding with writers" side (File 16).

---

## 5. Interview questions
- What two hidden columns does InnoDB use to implement MVCC? *(DB_TRX_ID and DB_ROLL_PTR.)*
- Does a plain SELECT statement ever get blocked by a concurrent UPDATE in InnoDB? *(No — MVCC serves it a consistent snapshot instead of blocking.)*
- How does MVCC specifically enable MySQL's default Repeatable Read isolation level? *(Each transaction keeps using the Read View/snapshot taken at its start, so repeated reads within it see the same data regardless of other transactions committing in between.)*
- What happens to old row versions once no transaction needs them anymore? *(InnoDB's purge process cleans up old undo log entries no longer needed by any active Read View — worth mentioning as a completeness point.)*

---

## 🧠 Quick Revision
- **MVCC** — keeps multiple row versions so readers get a consistent snapshot without blocking writers, and vice versa.
- Implemented via hidden `DB_TRX_ID` + `DB_ROLL_PTR` columns, referencing the **undo log**.
- A transaction's **Read View**, taken at start, determines which row versions it sees for its whole duration (under Repeatable Read).
- Plain `SELECT` = MVCC (non-blocking); writes/`FOR UPDATE` = actual locking (File 16).

---
## 📎 Sources
- MySQL 8.0 Reference Manual — InnoDB Multi-Versioning — https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html
- GeeksforGeeks — MVCC in DBMS — https://www.geeksforgeeks.org/multiversion-concurrency-control-mvcc-in-sql-server/

---

## 📝 Interview Q&A — Answered

**Q: What two hidden columns does InnoDB use to implement MVCC?**
A: `DB_TRX_ID` (the transaction that last modified this row version) and `DB_ROLL_PTR` (a pointer into the undo log for the previous version).

**Q: Does a plain SELECT statement ever get blocked by a concurrent UPDATE in InnoDB?**
A: No — MVCC serves it a consistent snapshot (its Read View) instead of blocking; ordinary reads never wait on writers.

**Q: How does MVCC specifically enable MySQL's default Repeatable Read isolation level?**
A: Each transaction keeps using the Read View/snapshot taken at its start, so repeated reads within it see the same data throughout, regardless of what other transactions commit in the meantime.

**Q: What happens to old row versions once no transaction needs them anymore?**
A: InnoDB's purge process cleans up old undo log entries that are no longer needed by any active Read View.
