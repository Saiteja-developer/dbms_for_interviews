# 16 — Concurrency Control

> DB used: `college_db`. This is the largest theory file — concurrency issues are asked about constantly, usually via "what could go wrong if two people do X at the same time?" scenario questions.
> Sources: MySQL 8.0 Reference Manual — InnoDB Locking and Transaction Model, GeeksforGeeks

---

## 1. Why concurrency control is needed

- Multiple users/transactions run **at the same time** against the same database (e.g., two teachers updating grades simultaneously).
- Without control, this causes specific, well-known problems — each with a name, because each is asked about individually in interviews.

---

## 2. The four concurrency problems

### 2.1 Dirty Read
- Transaction A reads a value that Transaction B has changed but **not yet committed**. If B then rolls back, A acted on data that never really existed.
```sql
-- Transaction B
START TRANSACTION;
UPDATE students SET marks = 95 WHERE student_id = 1;
-- not committed yet...

-- Transaction A (if isolation allows it)
SELECT marks FROM students WHERE student_id = 1;  -- reads 95 — a DIRTY READ
-- Transaction B now rolls back — the 95 A just read never actually existed
ROLLBACK;
```

### 2.2 Lost Update
- Two transactions read the same value, both update it based on what they read, and one update **overwrites** the other, silently losing a change.
```sql
-- Both start by reading marks = 90
-- Transaction A: marks = 90 + 5 = 95, writes 95
-- Transaction B: marks = 90 + 3 = 93, writes 93 (overwriting A's 95)
-- Final result: 93 — Transaction A's +5 is completely lost
```

### 2.3 Non-Repeatable Read
- Transaction A reads a row twice, and gets **different values** each time, because Transaction B committed a change to that row in between A's two reads.
```sql
-- Transaction A
START TRANSACTION;
SELECT marks FROM students WHERE student_id = 1;   -- reads 91.50
-- (Transaction B commits an UPDATE to 95 here, in between)
SELECT marks FROM students WHERE student_id = 1;   -- reads 95 — different result, same transaction!
COMMIT;
```

### 2.4 Phantom Read
- Transaction A runs the same **range query** twice, and the **number of rows** differs, because Transaction B inserted/deleted a row matching that range in between.
```sql
-- Transaction A
START TRANSACTION;
SELECT COUNT(*) FROM students WHERE department_id = 1;   -- returns 3
-- (Transaction B commits an INSERT of a new dept-1 student here)
SELECT COUNT(*) FROM students WHERE department_id = 1;   -- returns 4 — a "phantom" row appeared
COMMIT;
```

### 2.5 Non-Repeatable Read vs Phantom Read — the distinction
- Non-repeatable read = an **existing row's value** changed between reads.
- Phantom read = the **set of rows matching a condition** changed between reads (new rows appeared/disappeared).

---

## 3. Locking

### 3.1 Shared Lock (S) and Exclusive Lock (X)
| | Shared Lock (S) | Exclusive Lock (X) |
|---|---------------------|------------------------|
| Purpose | Reading | Writing |
| Can coexist with other S locks on the same row? | Yes | No |
| Can coexist with an X lock? | No | No |
| Acquired by | `SELECT ... LOCK IN SHARE MODE` / `SELECT ... FOR SHARE` | `UPDATE`, `DELETE`, `SELECT ... FOR UPDATE` |

### 3.2 Lock compatibility matrix
| | S requested | X requested |
|---|---------------|----------------|
| S held | ✅ Allowed | ❌ Blocked |
| X held | ❌ Blocked | ❌ Blocked |

### 3.3 Example — explicit locking in MySQL
```sql
-- Session A: lock a row for update, preventing others from modifying it until this transaction ends
START TRANSACTION;
SELECT * FROM students WHERE student_id = 1 FOR UPDATE;
-- Session B trying to UPDATE or SELECT ... FOR UPDATE the same row now BLOCKS until Session A commits/rolls back
```

### 3.4 Row-level vs Table-level locking
- **InnoDB** locks at the **row level** by default — only the specific rows touched are locked, letting other transactions freely work on other rows in the same table.
- **MyISAM** locks at the **table level** — an entire table is locked for any write, blocking all other writes to it, even to unrelated rows. This is one of the biggest practical reasons InnoDB is preferred for concurrent workloads.

---

## 4. Two-Phase Locking (2PL)

### 4.1 Definition
- A protocol ensuring transaction isolation by splitting a transaction into two distinct phases:
  - **Growing phase** — the transaction can **acquire** locks, but cannot release any.
  - **Shrinking phase** — the transaction can **release** locks, but cannot acquire any new ones.
- Once a transaction releases even one lock, it has entered the shrinking phase and cannot go back to acquiring.

### 4.2 Why it matters
- 2PL guarantees **serializability** — the concurrent execution behaves as if transactions ran one after another in some order, not interleaved chaotically.

### 4.3 Strict 2PL (what MySQL/InnoDB actually uses)
- A variant where **all** locks are held until the transaction fully commits or rolls back (no early releases at all) — this is what InnoDB does in practice, and it additionally prevents cascading rollbacks (one transaction's abort forcing others to abort too).

### 4.4 Interview question
- What are the two phases of 2PL, and what's allowed in each? *(Growing = acquire only; Shrinking = release only.)*

---

## 5. Isolation Levels

### 5.1 The four standard levels, and what each prevents
| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|--------------------|:------------:|:----------------------:|:---------------:|
| Read Uncommitted | ❌ Possible | ❌ Possible | ❌ Possible |
| Read Committed | ✅ Prevented | ❌ Possible | ❌ Possible |
| Repeatable Read *(MySQL default)* | ✅ Prevented | ✅ Prevented | ✅ Mostly prevented* |
| Serializable | ✅ Prevented | ✅ Prevented | ✅ Prevented |

*InnoDB's Repeatable Read prevents most phantom reads too, via a mechanism called **next-key locking** — stricter than the SQL standard technically requires at this level, a genuinely good "deeper knowledge" interview point.

### 5.2 Syntax
```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

SELECT @@transaction_isolation;   -- check the current session's level
```

### 5.3 Examples of each level's behavior
```sql
-- 1. Read Uncommitted — sees another transaction's uncommitted changes (dirty read possible)
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
START TRANSACTION;
SELECT marks FROM students WHERE student_id = 1;
COMMIT;

-- 2. Read Committed — only ever sees committed data, but the SAME transaction can see different
-- committed values across two reads if another transaction commits in between
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- 3. Repeatable Read (MySQL's default) — the transaction's view of already-read rows stays consistent
-- for its entire duration, via MVCC (File 20 covers the mechanism in depth)
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- 4. Serializable — strictest; effectively adds locking to plain SELECTs too, forcing full isolation
-- at the cost of the most blocking/lowest concurrency
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

### 5.4 The tradeoff
- Stricter isolation (toward Serializable) = **fewer anomalies, more blocking, lower concurrency/throughput**.
- Looser isolation (toward Read Uncommitted) = **more anomalies possible, less blocking, higher concurrency/throughput**.
- This tradeoff — correctness vs performance — is the single most important thing to understand about isolation levels for an interview.

### 5.5 Interview questions
- What is MySQL/InnoDB's default isolation level? *(Repeatable Read — notably different from many other RDBMSs, which default to Read Committed.)*
- Why would you ever choose a looser isolation level despite the risk of anomalies? *(Higher concurrency/throughput for workloads where the specific anomaly risk is acceptable or handled another way.)*
- How does InnoDB's Repeatable Read mostly avoid phantom reads despite the SQL standard not strictly requiring it at that level? *(Next-key locking — a combination of row locks and gap locks.)*

---

## 6. Deadlocks

### 6.1 Definition
- Two (or more) transactions are each waiting for a lock the other one holds — neither can proceed, and neither will ever release its lock, since it's waiting on the other.

### 6.2 Example — the classic circular-wait scenario
```sql
-- Transaction A
START TRANSACTION;
UPDATE students SET marks = marks + 1 WHERE student_id = 1;   -- locks row 1
-- ... then tries:
UPDATE students SET marks = marks + 1 WHERE student_id = 3;   -- wants to lock row 3

-- Transaction B (running concurrently)
START TRANSACTION;
UPDATE students SET marks = marks + 1 WHERE student_id = 3;   -- locks row 3
-- ... then tries:
UPDATE students SET marks = marks + 1 WHERE student_id = 1;   -- wants to lock row 1 — DEADLOCK
```
- A holds row 1, wants row 3. B holds row 3, wants row 1. Neither can ever get what they want.

### 6.3 How MySQL handles it
- InnoDB **automatically detects** deadlocks (using a wait-for graph internally) and picks one transaction as the "victim" — it's automatically **rolled back** with an error (`ERROR 1213: Deadlock found when trying to get lock`), letting the other transaction proceed.
- The victim is typically the transaction that has done the **least work** (cheapest to roll back).

### 6.4 Deadlock prevention (application-level best practices)
- **Always acquire locks/access rows in the same, consistent order** across all transactions — e.g., always update the lower `student_id` before the higher one. This alone eliminates the circular-wait pattern.
- Keep transactions **short** — the longer a transaction holds locks, the more likely it collides with another.
- Use appropriate indexes — poor indexing causes InnoDB to lock more rows than necessary (scanning extra rows to find matches), increasing collision chances.
- Retry logic in the application — since deadlocks are somewhat expected under high concurrency, catch the deadlock error and simply retry the transaction.

### 6.5 Interview questions
- What is a deadlock, and how does InnoDB resolve one automatically? *(Detects via a wait-for graph, rolls back the "cheapest" transaction as the victim.)*
- Name a concrete application-level technique to prevent deadlocks. *(Consistent lock ordering across transactions.)*
- Is a deadlock the same as a transaction just running slowly? *(No — a deadlock is a permanent circular wait that will never resolve on its own; a slow transaction will eventually finish.)*

---

## 🧠 Quick Revision

- **Dirty read** — reads uncommitted data. **Lost update** — one transaction's write silently overwritten. **Non-repeatable read** — same row, different value on re-read. **Phantom read** — same query, different row count on re-run.
- **Shared (S) lock** for reading, **Exclusive (X) lock** for writing; S+S compatible, anything with X is not.
- **InnoDB = row-level locking**; **MyISAM = table-level locking** — a major reason InnoDB suits concurrent workloads better.
- **2PL** — Growing phase (acquire only) → Shrinking phase (release only); InnoDB uses **Strict 2PL** (all locks held until commit/rollback).
- **Isolation levels**, loosest to strictest: Read Uncommitted → Read Committed → **Repeatable Read (MySQL default)** → Serializable. Stricter = fewer anomalies, less concurrency.
- **Deadlock** — circular lock wait; InnoDB auto-detects and rolls back the cheapest transaction; prevent via consistent lock ordering and short transactions.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — InnoDB Locking and Transaction Model — https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-transaction-model.html
- GeeksforGeeks — Concurrency Control in DBMS — https://www.geeksforgeeks.org/concurrency-control-in-dbms/

---

## 📝 Interview Q&A — Answered

**Q: What are the two phases of 2PL, and what's allowed in each?**
A: Growing phase — locks can only be acquired, not released. Shrinking phase — locks can only be released, not acquired.

**Q: What is MySQL/InnoDB's default isolation level?**
A: Repeatable Read — notably stricter than many other RDBMSs, which default to Read Committed.

**Q: Why would you ever choose a looser isolation level despite the risk of anomalies?**
A: Higher concurrency/throughput for workloads where the specific anomaly risk is acceptable or already handled another way in the application.

**Q: How does InnoDB's Repeatable Read mostly avoid phantom reads despite the SQL standard not strictly requiring it at that level?**
A: Next-key locking — a combination of row locks and gap locks that prevents new rows from being inserted into a range another transaction has already read.

**Q: What is a deadlock, and how does InnoDB resolve one automatically?**
A: A circular wait where two transactions each hold a lock the other needs. InnoDB detects it via a wait-for graph and automatically rolls back the transaction that's done the least work (cheapest to undo) as the "victim."

**Q: Name a concrete application-level technique to prevent deadlocks.**
A: Always acquire locks / access rows in the same consistent order across all transactions — this alone eliminates the circular-wait pattern.

**Q: Is a deadlock the same as a transaction just running slowly?**
A: No — a deadlock is a permanent circular wait that will never resolve on its own without intervention; a slow transaction will eventually finish naturally.

**Q: InnoDB vs MyISAM locking granularity?**
A: InnoDB locks at the row level, letting other transactions freely work on unrelated rows. MyISAM locks at the table level, blocking all other writes to the entire table.
