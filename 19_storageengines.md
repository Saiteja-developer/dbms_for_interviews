# 19 — Storage Engines

> This begins the MySQL Internals track — implementation detail sitting on top of the DBMS theory (Files 11-18).
> Sources: MySQL 8.0 Reference Manual — Storage Engines, GeeksforGeeks

---

## 1. What is a storage engine?

- The component that actually handles **how data is stored, retrieved, indexed, and locked** on disk — MySQL's SQL layer sits on top and is engine-agnostic; you can choose different engines per table.
- Set at table creation:
```sql
CREATE TABLE students (...) ENGINE = InnoDB;
```

---

## 2. InnoDB vs MyISAM — the comparison that matters most

| Feature | InnoDB (default since MySQL 5.5) | MyISAM (legacy) |
|---------|----------------------------------|---------------------|
| Transactions (ACID) | ✅ Full support | ❌ None |
| Foreign keys | ✅ Enforced | ❌ Not enforced (silently ignored) |
| Locking granularity | Row-level | Table-level |
| Crash recovery | ✅ Automatic, via redo/undo logs | ❌ Poor — tables can be left corrupted |
| MVCC (concurrent reads without blocking writes) | ✅ Yes | ❌ No |
| Full-text search | ✅ Yes (since 5.6) | ✅ Yes (its original strength) |
| Storage | Clustered on PRIMARY KEY | Data and indexes stored separately |
| Typical use today | Default choice for virtually everything | Rare legacy use, or read-only/archival tables |

## 3. Examples

```sql
-- 1. Explicitly specifying InnoDB (also the default if omitted)
CREATE TABLE students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50)
) ENGINE = InnoDB;

-- 2. Creating a MyISAM table (rare today, but recognizable)
CREATE TABLE legacy_logs (
    log_id INT PRIMARY KEY AUTO_INCREMENT,
    message TEXT
) ENGINE = MyISAM;

-- 3. Checking a table's current engine
SHOW TABLE STATUS WHERE Name = 'students';

-- 4. Converting an existing table's engine
ALTER TABLE legacy_logs ENGINE = InnoDB;

-- 5. Listing all engines available on this MySQL server
SHOW ENGINES;

-- 6. Checking the server's default engine
SHOW VARIABLES LIKE 'default_storage_engine';
```

## 4. Why InnoDB became the default

- Foreign keys, transactions, and row-level locking are essential for virtually any real application with concurrent users — MyISAM's table-level locking makes it a poor fit for write-heavy concurrent workloads.
- MyISAM's lack of crash recovery is a serious risk — a server crash mid-write can leave a MyISAM table corrupted, requiring manual repair (`REPAIR TABLE`).

## 5. Interview questions
- Why would you ever still choose MyISAM today? *(Rare — mostly legacy compatibility, or specific read-heavy/archival cases prior to InnoDB's full-text search support catching up; not a common modern choice.)*
- Does MyISAM enforce FOREIGN KEY constraints you define on it? *(No — MySQL will let you declare them, but they're silently not enforced.)*
- What happens to a MyISAM table's data integrity after an unclean server shutdown, compared to InnoDB? *(MyISAM has no crash recovery mechanism and can be left corrupted; InnoDB uses its redo log to automatically recover to a consistent state.)*

---

## 🧠 Quick Revision
- **InnoDB** — ACID transactions, foreign keys, row-level locking, crash recovery, MVCC — the default and correct choice for almost everything.
- **MyISAM** — no transactions, no FK enforcement, table-level locking, no crash recovery — legacy engine.
- Engine is set per table via `ENGINE = ...`; check with `SHOW TABLE STATUS` or `SHOW ENGINES`.

---
## 📎 Sources
- MySQL 8.0 Reference Manual — Storage Engines — https://dev.mysql.com/doc/refman/8.0/en/storage-engines.html
- GeeksforGeeks — InnoDB vs MyISAM — https://www.geeksforgeeks.org/difference-between-innodb-and-myisam-in-mysql/

---

## 📝 Interview Q&A — Answered

**Q: Why would you ever still choose MyISAM today?**
A: Rarely — mostly legacy compatibility, or narrow read-heavy/archival cases; not a common modern choice given InnoDB's caught up on full-text search too.

**Q: Does MyISAM enforce FOREIGN KEY constraints you define on it?**
A: No — MySQL lets you declare them syntactically, but they're silently not enforced.

**Q: What happens to a MyISAM table's data integrity after an unclean server shutdown, compared to InnoDB?**
A: MyISAM has no automatic crash recovery mechanism and can be left corrupted, requiring manual `REPAIR TABLE`. InnoDB uses its redo log to automatically recover to a consistent state on restart.

**Q: What's the main reason InnoDB replaced MyISAM as MySQL's default engine?**
A: Row-level locking, full ACID transaction support, foreign key enforcement, and automatic crash recovery — all essential for real concurrent, reliable applications.
