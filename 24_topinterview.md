# 24 — Top Interview Questions (Consolidated)

> Every interview question flagged across Files 00-23, pulled together with crisp answers for last-minute revision. Organized in the same order as the files themselves.
> Use this as a final pass, not a first read — the individual files have the full context/examples behind each answer.

---

## Datatypes (File 00)

**Q: Why not use FLOAT for storing money?**
A: FLOAT/DOUBLE store approximate binary values — rounding errors accumulate (e.g. 0.1+0.2 ≠ 0.3 exactly). DECIMAL stores exact digit-for-digit values, required for currency/marks.

**Q: CHAR vs VARCHAR — when would you use CHAR?**
A: CHAR is fixed-length (always pads to n bytes); use it only when every value truly is the same length (e.g. a 2-letter state code). VARCHAR is the default for normal variable-length text.

**Q: DATETIME vs TIMESTAMP?**
A: TIMESTAMP is stored in UTC and converted per session timezone, capped at 2038, 4 bytes. DATETIME stores exactly what's given (no timezone conversion), no such range limit, 8 bytes.

**Q: Is BOOLEAN a real type in MySQL?**
A: No — it's an alias for TINYINT(1); TRUE/FALSE are stored as 1/0.

---

## SQL Basics / DDL / DML (File 01)

**Q: Difference between DELETE, TRUNCATE, and DROP?**
A: DELETE (DML) removes rows with optional WHERE, rollback-able, fires triggers. TRUNCATE (DDL) removes all rows, no WHERE, resets AUTO_INCREMENT, generally not rollback-able. DROP removes the entire table/object and its data permanently.

**Q: Does AUTO_INCREMENT reuse deleted IDs?**
A: No — the counter always moves forward, even if rows are deleted.

**Q: What do ON DELETE CASCADE / SET NULL / RESTRICT do?**
A: CASCADE deletes dependent child rows too. SET NULL sets the child's FK column to NULL. RESTRICT (default-like behavior) blocks the parent delete while children exist.

**Q: Why does DDL auto-commit in MySQL?**
A: DDL statements implicitly commit any open transaction — running one mid-transaction makes everything before it permanent, breaking a later ROLLBACK.

**Q: Logical order of SQL execution?**
A: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.

---

## Filtering & Operators (File 02)

**Q: Why does `WHERE x = NULL` always return zero rows?**
A: NULL means "unknown" — comparing anything to unknown with `=` never evaluates to TRUE. Use `IS NULL`.

**Q: Why can NOT IN silently return zero rows?**
A: If the subquery/list contains a NULL, every `<>` comparison against it evaluates to UNKNOWN, breaking the whole condition. Use NOT EXISTS instead when NULLs might be present.

**Q: Operator precedence between AND/OR/NOT?**
A: NOT binds tightest, then AND, then OR loosest — always parenthesize when mixing AND/OR.

**Q: Why does a leading `%` in LIKE hurt performance?**
A: MySQL can't use an index to jump to a starting point — it must scan every row.

---

## Aggregate Functions (File 03)

**Q: COUNT(*) vs COUNT(column)?**
A: COUNT(*) counts all rows including NULLs; COUNT(column) skips NULL values in that column.

**Q: What does SUM() return with no matching rows?**
A: NULL, not 0 — wrap with COALESCE(SUM(col), 0) if a guaranteed number is needed.

**Q: Does AVG divide by total rows or non-NULL rows?**
A: Only non-NULL rows — both the sum and the divisor exclude NULLs.

**Q: Why can't WHERE filter on COUNT(*) > 5?**
A: WHERE runs before GROUP BY/aggregation in logical order — use HAVING instead.

---

## JOINs (File 04)

**Q: How do you simulate FULL OUTER JOIN in MySQL?**
A: `LEFT JOIN ... UNION ... RIGHT JOIN` (UNION removes the duplicate matched rows both halves produce).

**Q: What's the self-join `<` vs `<>` gotcha?**
A: Using `<>` produces duplicate mirrored pairs and self-pairs; `<` (on a unique/ID column) gives each unique pair exactly once.

**Q: Why does filtering the right table in WHERE after a LEFT JOIN silently turn it into an INNER JOIN?**
A: WHERE runs after the join has filled unmatched rows with NULL — `NULL = value` is never true, so unmatched rows get filtered out. Put the condition in ON instead to preserve LEFT JOIN behavior.

**Q: JOIN vs subquery — when to use which?**
A: JOIN when you need columns from both tables or expect multiple matches; subquery (IN/EXISTS) for a pure existence/membership check.

---

## Subqueries (File 05)

**Q: Why is NOT EXISTS generally safer than NOT IN?**
A: NOT EXISTS only checks row existence and is unaffected by NULLs in the subquery result; NOT IN can silently break if the list contains NULL.

**Q: What does `x > ALL (empty subquery)` evaluate to?**
A: TRUE for every row — "greater than every value in an empty set" is vacuously true. The mirror case: ANY against an empty subquery is always FALSE.

**Q: `> ANY` vs `> ALL`?**
A: `> ANY` = greater than the minimum of the list. `> ALL` = greater than the maximum of the list.

**Q: What's a correlated subquery?**
A: A subquery that references a column from the outer query, conceptually re-evaluated per outer row — as opposed to an uncorrelated subquery, which runs once independently.

---

## CTEs (File 06)

**Q: Can a CTE be reused across multiple separate queries?**
A: No — it only lives for the single statement it's attached to (unlike a VIEW).

**Q: Why UNION ALL instead of UNION in a recursive CTE?**
A: A well-formed hierarchy naturally shouldn't produce duplicate rows, so UNION ALL avoids the unnecessary de-duplication overhead.

**Q: What stops a recursive CTE from running forever?**
A: The recursive part returning zero new rows naturally stops it; `cte_max_recursion_depth` (default 1000) is MySQL's safety net for runaway/circular data.

---

## Window Functions (File 07)

**Q: ROW_NUMBER vs RANK vs DENSE_RANK on a tie?**
A: ROW_NUMBER always gives unique sequential numbers even on ties. RANK gives ties the same rank, then skips the next rank by the tie count. DENSE_RANK gives ties the same rank with no skip.

**Q: Why can't you filter directly on a window function's result in the same query's WHERE?**
A: Window functions evaluate after WHERE in logical order — wrap the query in a subquery/CTE and filter in the outer layer.

**Q: With 6 rows and NTILE(4), how are rows distributed?**
A: 2,2,1,1 — earlier groups absorb the remainder.

---

## String Functions (File 08)

**Q: What happens if CONCAT gets a NULL argument?**
A: The entire result becomes NULL. Use CONCAT_WS to skip NULLs instead.

**Q: LENGTH vs CHAR_LENGTH?**
A: LENGTH counts bytes; CHAR_LENGTH counts characters — they diverge on multi-byte (non-ASCII) text.

**Q: Is REPLACE case-sensitive?**
A: Yes, by default.

---

## Date Functions (File 09)

**Q: Why does `WHERE YEAR(admission_date) = 2023` hurt performance?**
A: Wrapping an indexed column in a function forces MySQL to compute it per row, blocking index usage — a range filter (`BETWEEN '2023-01-01' AND '2023-12-31'`) achieves the same result and can use an index.

**Q: DATEDIFF vs TIMESTAMPDIFF?**
A: DATEDIFF always returns whole days. TIMESTAMPDIFF returns a difference in any unit you specify (DAY, MONTH, YEAR, etc.) — more flexible.

---

## Advanced SQL (File 10)

**Q: UNION vs UNION ALL — performance difference?**
A: UNION removes duplicates via a de-dup pass (slower); UNION ALL keeps everything (faster).

**Q: Does a VIEW store data?**
A: No — it stores a query, re-run every time you SELECT from it.

**Q: BEFORE vs AFTER triggers?**
A: BEFORE can modify the incoming row (via NEW.column) before it's written — used for validation/cleaning. AFTER runs once the change is already committed within the transaction — used for logging/auditing.

**Q: Does a trigger fire once per statement or once per row?**
A: Once per row affected.

---

## DBMS Architecture (File 11)

**Q: Is every DBMS an RDBMS?**
A: No — RDBMS specifically requires tabular structure with enforced relationships (keys); not every DBMS enforces this.

**Q: Logical vs physical data independence?**
A: Logical — conceptual-level (schema) changes don't break the external level (views/app queries). Physical — internal-level (storage/index) changes don't require touching the conceptual schema at all.

---

## Keys (File 12)

**Q: How do Super Key, Candidate Key, Primary Key, and Alternate Key relate?**
A: Super Key = any uniquely-identifying column combo (can have redundant columns). Candidate Key = a minimal super key. Primary Key = the one candidate key chosen as the main identifier. Alternate Key = any candidate key not chosen as primary.

**Q: Can a foreign key column contain NULL?**
A: Yes — unlike a primary key, which cannot.

**Q: Why prefer a surrogate key (AUTO_INCREMENT ID) over a natural key (email)?**
A: Stability — natural values can change or contain data-entry errors; changing a PK value cascades painfully through every FK referencing it, while a surrogate key never needs to change.

---

## ER Model (File 13)

**Q: How do you implement a many-to-many relationship?**
A: A junction/linking table with foreign keys to both sides (e.g. `enrollments` between `students` and `courses`).

**Q: In a 1:N relationship, which side gets the foreign key?**
A: The "many" side.

**Q: How do you enforce a strict 1:1 relationship at the schema level?**
A: Add a UNIQUE constraint to the foreign key column, not just a plain FK.

---

## Normalization (File 14)

**Q: What are the three anomalies normalization fixes?**
A: Insertion anomaly (can't add data without unrelated data present), Update anomaly (duplicated data requires multiple updates to stay consistent), Deletion anomaly (deleting one fact accidentally destroys another).

**Q: 1NF, 2NF, 3NF, BCNF in one line each?**
A: 1NF — atomic values only, no repeating groups. 2NF — 1NF + no partial dependency (relevant only with composite keys). 3NF — 2NF + no transitive dependency. BCNF — every determinant must be a super key (catches overlapping-candidate-key edge cases 3NF misses).

**Q: When would you intentionally denormalize?**
A: Read-heavy reporting/analytics workloads, trading update complexity for faster reads — generally not appropriate for frequently-updated transactional tables.

---

## Transactions & ACID (File 15)

**Q: Explain ACID.**
A: Atomicity — all-or-nothing execution. Consistency — only valid, constraint-respecting states are ever committed. Isolation — concurrent transactions don't see each other's uncommitted work. Durability — committed data survives a crash.

**Q: Which log backs Atomicity, and which backs Durability?**
A: Atomicity → undo log. Durability → redo log.

**Q: Does MyISAM support ACID transactions?**
A: No — only InnoDB does among MySQL's common engines; ROLLBACK is effectively a no-op on MyISAM.

---

## Concurrency Control (File 16)

**Q: Dirty read vs lost update vs non-repeatable read vs phantom read?**
A: Dirty read — reads another transaction's uncommitted data. Lost update — one transaction's write silently overwritten by another. Non-repeatable read — same row gives a different value on re-read within one transaction. Phantom read — same range query returns a different row count on re-run.

**Q: MySQL/InnoDB's default isolation level?**
A: Repeatable Read — notably stricter than many other RDBMSs, which default to Read Committed.

**Q: How does InnoDB resolve a deadlock?**
A: Auto-detects via a wait-for graph, then rolls back the transaction that's done the least work (cheapest to undo) as the "victim."

**Q: InnoDB vs MyISAM locking granularity?**
A: InnoDB locks at the row level; MyISAM locks at the table level.

---

## Indexing & B+ Trees (File 17)

**Q: Why B+ Tree over B-Tree for database indexes?**
A: B+ Tree keeps data only in linked leaf nodes — internal nodes stay small (more keys per page, shorter tree, fewer disk reads), and the linked leaves make range queries (BETWEEN, ORDER BY, >) fast without re-traversing the tree.

**Q: Clustered vs non-clustered index?**
A: Clustered — actual data physically ordered by it; InnoDB always uses the PRIMARY KEY; only one per table. Non-clustered/secondary — separate structure pointing back (via the PK value, in InnoDB) to the row; many allowed per table.

**Q: Leftmost prefix rule for composite indexes?**
A: An index on (a,b,c) only helps queries that filter starting from `a` — skipping straight to `b` or `c` alone can't use it.

**Q: What's a covering index?**
A: An index containing every column a query needs, so MySQL never has to look up the actual row data.

---

## Query Optimization (File 18)

**Q: What is the N+1 query problem, and the fix?**
A: Looping and issuing one query per row (N+1 total queries) instead of a single JOIN that retrieves everything in one round trip.

**Q: Why avoid wrapping an indexed column in a function inside WHERE?**
A: It forces MySQL to compute the function per row, blocking index usage — a range condition achieves the same filter while staying index-friendly.

---

## Storage Engines (File 19)

**Q: Why did InnoDB become MySQL's default over MyISAM?**
A: Row-level locking (vs table-level), full ACID transaction support, foreign key enforcement, and automatic crash recovery — all essential for real concurrent applications.

**Q: Does MyISAM enforce FOREIGN KEY constraints you declare on it?**
A: No — MySQL lets you declare them, but they're silently not enforced.

---

## MVCC (File 20)

**Q: What two hidden columns does InnoDB use for MVCC?**
A: DB_TRX_ID (which transaction last modified this row version) and DB_ROLL_PTR (pointer into the undo log for the previous version).

**Q: Does a plain SELECT ever get blocked by a concurrent UPDATE in InnoDB?**
A: No — MVCC serves it a consistent snapshot (Read View) instead of blocking.

---

## Buffer Pool (File 21)

**Q: Why doesn't InnoDB use plain LRU for buffer pool eviction?**
A: A single large sequential scan would flood the cache with one-time-use pages and evict genuinely hot data — the young/old sublist split protects against this.

**Q: What is a dirty page?**
A: A page modified in memory but not yet flushed to disk; durability in the meantime is guaranteed by the redo log.

---

## Redo/Undo/Binary Logs (File 22)

**Q: Why does InnoDB write to the redo log before modifying the actual data page?**
A: Write-Ahead Logging — sequential log writes are much faster than random writes to data pages; durability is achieved cheaply, with the actual page flush deferred.

**Q: What two jobs does the undo log do?**
A: Enables ROLLBACK (Atomicity) and supplies old row versions for MVCC's consistent reads.

**Q: Why is row-based binlog format generally safer than statement-based?**
A: Statement-based replays the exact SQL, which can differ on a replica for non-deterministic statements (e.g. NOW()); row-based replicates the actual resulting data changes directly.

---

## EXPLAIN & Execution Plans (File 23)

**Q: Most important column in EXPLAIN output?**
A: `type` — reveals the access method; `ALL` (full table scan) is the biggest red flag.

**Q: What does `Using filesort` mean, and how do you fix it?**
A: A sort couldn't be satisfied by index order — often fixable with a composite index matching the ORDER BY, so the index's stored order already satisfies it.

**Q: EXPLAIN vs EXPLAIN ANALYZE?**
A: EXPLAIN shows the planned/estimated strategy without running the query; EXPLAIN ANALYZE actually executes it and reports real row counts and timing.

---

## 🧠 How to use this file
- Treat this as a rapid-fire self-check, not your primary study material — if any answer here doesn't immediately make sense, go back to that file's full explanation and worked examples.
- A good drill: cover the answers, read only the questions in order, and see how many you can answer cold before checking.

---
## 📎 Sources
- Consolidated from Files 00-23 of this repository — see each individual file for full explanations, syntax, and worked examples.