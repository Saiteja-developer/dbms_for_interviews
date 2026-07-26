# 22 — Redo Log, Undo Log, and Binary Log

> This ties together File 15 (ACID) and File 20 (MVCC) — those files referenced these logs; this file explains each properly.
> Sources: MySQL 8.0 Reference Manual — InnoDB Redo Log / Binary Log, GeeksforGeeks

---

## 1. Redo Log — Durability's mechanism

### 1.1 Purpose
- Guarantees **Durability** (File 15): once a transaction commits, its changes survive a crash — even if the modified data page itself hasn't been physically flushed from the buffer pool (File 21) to the actual data files yet.

### 1.2 How it works — Write-Ahead Logging (WAL)
- Before a change is applied, InnoDB first writes a small, sequential record of that change to the redo log **on disk**.
- The redo log is written **sequentially** (fast — no random disk seeking) — much faster than immediately flushing full modified data pages randomly across the data files.
- On commit, MySQL only needs the redo log entry to be safely on disk — the actual data page can be flushed later, whenever convenient (Section 4 in File 21).
- If MySQL crashes, on restart it **replays** the redo log forward from the last checkpoint, reconstructing any committed changes that hadn't yet been flushed to the actual data files.

### 1.3 Interview question
- Why does InnoDB write to the redo log before modifying the actual data page, rather than just writing the data page directly? *(Write-Ahead Logging — sequential log writes are much faster than random writes to data pages; durability is achieved cheaply this way, with the actual page flush deferred.)*

---

## 2. Undo Log — Atomicity and MVCC's mechanism

### 2.1 Purpose
- Serves **two** distinct roles:
  1. **Atomicity/Rollback** (File 15) — if a transaction needs to be undone (`ROLLBACK`, or a crash mid-transaction), the undo log records how to reverse each change.
  2. **MVCC** (File 20) — old row versions needed by other transactions' Read Views are reconstructed from the undo log.

### 2.2 How it works
- Before modifying a row, InnoDB records the **previous value** in the undo log.
- `ROLLBACK` walks the undo log backward, restoring each previous value.
- A concurrent transaction under Repeatable Read, wanting to see an older snapshot (Section 2.3, File 20), also reads through the undo log to reconstruct that earlier version.

### 2.3 Interview question
- Name the two distinct purposes the undo log serves. *(Rolling back a transaction's changes, and reconstructing old row versions for MVCC's consistent reads.)*

---

## 3. Binary Log (binlog) — Replication and Point-in-Time Recovery

### 3.1 Purpose — a fundamentally different job from redo/undo
- Redo and undo logs are **InnoDB-internal** mechanisms for crash recovery and MVCC.
- The **binary log** is MySQL-server-wide (not engine-specific) and records changes for **replication** (copying changes to replica servers) and **point-in-time recovery** (restoring a backup, then replaying binlog changes up to a specific moment).

### 3.2 Statement-based vs Row-based logging
| Format | Records | Tradeoff |
|--------|-----------|------------|
| Statement-based (SBS) | The actual SQL statement executed | Compact, but can behave inconsistently for non-deterministic statements (e.g., involving `NOW()`, `RAND()`) |
| Row-based (RBS) | The actual row changes (before/after values) | Larger log size, but perfectly consistent regardless of non-determinism — **MySQL's default since 5.7** |
| Mixed | Switches between the two automatically as appropriate | A practical middle ground |

### 3.3 Examples
```sql
-- Check binlog status and format
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'binlog_format';

-- View available binlog files
SHOW BINARY LOGS;

-- Inspect binlog contents (via command line tool, not plain SQL)
-- mysqlbinlog mysql-bin.000001
```

### 3.4 Interview question
- Why is row-based binlog format generally safer than statement-based? *(Statement-based replays the exact SQL, which can produce different results on a replica if the statement is non-deterministic, e.g. uses `NOW()`; row-based replicates the actual resulting data changes directly, avoiding that risk.)*

---

## 4. All three logs, side by side

| | Redo Log | Undo Log | Binary Log |
|---|------------|-------------|----------------|
| Scope | InnoDB-internal | InnoDB-internal | MySQL server-wide |
| Purpose | Durability / crash recovery | Rollback + MVCC | Replication + point-in-time recovery |
| Records | Physical changes to be redone | Previous values, to be undone | Logical changes (statements or row diffs) |
| Written when | Before a change is applied (WAL) | Before a change is applied | On transaction commit |
| Survives across | Server restarts (used to replay committed-but-unflushed changes) | Purged once no longer needed by any transaction | Kept as long as configured (for replication/PITR) |

---

## 5. How they work together during a transaction (recap tying File 15, 20, and this file together)

```sql
START TRANSACTION;
UPDATE students SET marks = 95 WHERE student_id = 1;
-- 1. Undo log: records the OLD value (91.50) — enables rollback + MVCC snapshots for other transactions
-- 2. Redo log: records the NEW change (WAL) — ensures durability once committed
COMMIT;
-- 3. On commit, the redo log entry is guaranteed durable; the actual data page may be flushed later
-- 4. The binary log also records this change, for replication to any replica servers
```

---

## 🧠 Quick Revision
- **Redo log** — Write-Ahead Logging; guarantees Durability; replayed on crash recovery to restore committed-but-unflushed changes.
- **Undo log** — enables `ROLLBACK` (Atomicity) AND supplies old row versions for MVCC (File 20) — two jobs, one log.
- **Binary log** — server-wide, not InnoDB-specific; powers replication and point-in-time recovery; row-based format (MySQL's default) is safer than statement-based for non-deterministic statements.
- Redo/undo are internal crash-recovery/transaction mechanisms; binlog is an external-facing replication/recovery tool — a genuinely important distinction interviewers check for.

---
## 📎 Sources
- MySQL 8.0 Reference Manual — InnoDB Redo Log — https://dev.mysql.com/doc/refman/8.0/en/innodb-redo-log.html
- MySQL 8.0 Reference Manual — The Binary Log — https://dev.mysql.com/doc/refman/8.0/en/binary-log.html
- GeeksforGeeks — MySQL Logging — https://www.geeksforgeeks.org/mysql-logging/

---

## 📝 Interview Q&A — Answered

**Q: Why does InnoDB write to the redo log before modifying the actual data page, rather than just writing the data page directly?**
A: Write-Ahead Logging — sequential log writes are much faster than random writes scattered across data files; durability is achieved cheaply this way, with the actual page flush deferred to whenever convenient.

**Q: Name the two distinct purposes the undo log serves.**
A: Rolling back a transaction's changes (Atomicity), and reconstructing old row versions needed by other transactions' consistent reads (MVCC).

**Q: Why is row-based binlog format generally safer than statement-based?**
A: Statement-based replays the exact SQL, which can produce different results on a replica if the statement is non-deterministic (e.g. uses `NOW()` or `RAND()`). Row-based replicates the actual resulting data changes directly, avoiding that risk.

**Q: What's the key difference in scope between the redo/undo logs and the binary log?**
A: Redo and undo logs are InnoDB-internal mechanisms for crash recovery and transaction rollback/MVCC. The binary log is MySQL server-wide (not engine-specific) and powers replication and point-in-time recovery.
