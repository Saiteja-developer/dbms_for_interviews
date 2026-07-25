# MySQL & DBMS Interview Preparation

Personal study repository for learning MySQL + DBMS from beginner to interview-ready, built topic by topic with AI as tutor. Every file follows the same format: definitions → full syntax → worked examples → gotchas → interview questions → quick revision summary.

All examples use one consistent, evolving schema — `college_db` (`departments`, `students`, `courses`, `enrollments`) — so concepts build on each other across files instead of resetting each time.

---

## 📚 Contents

### SQL / DQL Track (Files 00–10)

| File | Covers |
|------|--------|
| `00_Datatypes.md` | Numeric, string, date/time, boolean, binary types; how to choose between them |
| `01_SQL_Basics.md` | DDL (CREATE/ALTER/DROP/TRUNCATE/RENAME) with full syntax, constraints (PK/FK/UNIQUE/NOT NULL/AUTO_INCREMENT), DML (INSERT/UPDATE/DELETE), DQL basics (SELECT/WHERE/DISTINCT/ORDER BY/LIMIT/Aliases) |
| `02_Filtering_Data.md` | AND/OR/NOT, IN, BETWEEN, LIKE, IS NULL, CASE — with operator precedence and the NOT IN + NULL gotcha |
| `03_Aggregate_Functions.md` | COUNT, SUM, AVG, MIN, MAX, GROUP BY, HAVING |
| `04_JOINS.md` | INNER, LEFT, RIGHT, CROSS, SELF joins with worked output tables; FULL OUTER JOIN simulation; ON vs WHERE gotcha for outer joins |
| `05_Subqueries.md` | Nested queries, scalar/correlated subqueries, EXISTS, ANY, ALL |
| `06_CTE.md` | WITH (non-recursive) and Recursive CTEs, incl. a prerequisite-chain hierarchy example |
| `07_Window_Functions.md` | ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, NTILE, PARTITION BY, aggregate window functions |
| `08_String_Functions.md` | CONCAT, LENGTH, SUBSTRING, TRIM, UPPER/LOWER, REPLACE, and utility functions |
| `09_Date_Functions.md` | NOW, CURDATE, YEAR/MONTH/DAY, DATEDIFF, DATE_ADD/SUB, DATE_FORMAT, TIMESTAMPDIFF |
| `10_Advanced_SQL.md` | UNION/UNION ALL, Views, Stored Procedures, Triggers, plus DCL (GRANT/REVOKE) and TCL (COMMIT/ROLLBACK/SAVEPOINT) |

### DBMS Theory Track (Files 11–18)

| File | Covers |
|------|--------|
| `11_DBMS_Intro_Architecture.md` | DBMS vs RDBMS, 3-tier architecture, data independence, schema vs instance |
| `12_Keys.md` | Super/Candidate/Primary/Alternate/Composite/Foreign/Surrogate keys and how they relate |
| `13_ER_Model.md` | Entities, attributes, relationship cardinality (1:1, 1:N, N:N), participation constraints, weak entities |
| `14_Normalization.md` | Functional dependencies, 1NF → BCNF with before/after worked examples, denormalization |
| `15_Transactions_ACID.md` | Atomicity, Consistency, Isolation, Durability — each with a concrete example and its MySQL mechanism |
| `16_Concurrency_Control.md` | Dirty/lost/non-repeatable/phantom reads, locking, 2PL, isolation levels, deadlocks |
| `17_Indexing_BTrees.md` | Why indexes work, clustered vs non-clustered, B-Tree vs B+ Tree, leftmost prefix rule, covering indexes |
| `18_Query_Optimization.md` | Cost-based optimizer, optimization techniques, the N+1 query problem |

### MySQL Internals Track (Files 19–23)

| File | Covers |
|------|--------|
| `19_Storage_Engines.md` | InnoDB vs MyISAM |
| `20_MVCC.md` | Multi-version concurrency control — the mechanism behind Repeatable Read |
| `21_Buffer_Pool.md` | InnoDB's in-memory cache and young/old sublist LRU |
| `22_Redo_Undo_Binary_Logs.md` | Durability, rollback/MVCC, and replication logging — how they differ |
| `23_EXPLAIN_Execution_Plans.md` | Reading EXPLAIN output, the `type` and `Extra` columns, before/after optimization |

### Consolidated

| File | Covers |
|------|--------|
| `24_Top_Interview_Questions.md` | Every interview question from Files 00–23 in one place, with concise answers — for rapid-fire final revision |

---

## 🗂️ Folder structure (as data accumulates)
```
mysql-dbms-interview/
├── README.md
├── 00_Datatypes.md ... 24_Top_Interview_Questions.md
├── Practice/     ← SQL problems solved (LeetCode/HackerRank/StrataScratch)
├── Mistakes/     ← errors made and what was learned from them
└── Revision/     ← daily/weekly revision notes
```

## 📖 How to use this
1. Work through files in order (00 → 24) — each builds on the schema and concepts from the ones before it.
2. After each file, attempt the practice question count from the original study plan for that topic, logged under `Practice/`.
3. Use `24_Top_Interview_Questions.md` for spaced-repetition style revision once a topic is done — cover the answers, test recall, log any misses under `Mistakes/`.

## 🎯 Study method per topic
- **Learn** — read the file, ask follow-up questions on anything unclear.
- **Practice** — solve problems without checking the answer first.
- **Notes** — the files here ARE the notes; extend/edit them as understanding deepens.
- **Revision** — 30 min/day reviewing older files, using the interview-question sections as self-checks.