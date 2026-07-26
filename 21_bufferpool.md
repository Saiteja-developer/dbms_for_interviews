# 21 — Buffer Pool

> Sources: MySQL 8.0 Reference Manual — InnoDB Buffer Pool, GeeksforGeeks

---

## 1. What the buffer pool is

- InnoDB's **in-memory cache** for table and index data, read in fixed-size chunks called **pages** (16KB by default).
- Disk access is orders of magnitude slower than memory access — the buffer pool exists so MySQL avoids hitting disk for data it's already read recently.
- When you query a row, InnoDB checks: is the containing page already in the buffer pool? If yes ("cache hit"), no disk I/O needed. If no ("cache miss"), it's read from disk into the buffer pool first, then served.

---

## 2. Configuration

```sql
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
SET GLOBAL innodb_buffer_pool_size = 2147483648;   -- 2GB, requires appropriate privileges/config
```
- A common rule of thumb for a dedicated database server: set this to roughly **70-80% of available RAM** — large enough that most of the working dataset fits in memory, without starving the OS itself.
- On a shared/small server, or with a huge database far exceeding available RAM, tuning this becomes a genuine, common real-world DBA task.

---

## 3. Eviction — what happens when the buffer pool is full

### 3.1 Standard LRU would be naive here
- A pure "Least Recently Used" eviction policy has a real weakness: a single large one-off query (e.g., a full table scan for a report) would flood the buffer pool with pages that are read once and never again — evicting genuinely "hot" frequently-used pages in the process.

### 3.2 InnoDB's modified LRU — young and old sublists
```
[ ─────────── Young sublist (~63%) ─────────── ][ ── Old sublist (~37%) ── ]
   frequently accessed, "hot" pages                  recently loaded, unproven pages
```
- New pages enter at the **head of the OLD sublist**, not the young one.
- A page only gets promoted to the young sublist if it's accessed again **after some delay** (`innodb_old_blocks_time`) — a single scan-and-discard read doesn't count, preventing exactly the one-off-query problem above.
- Eviction happens from the **tail of the old sublist** first.

### 3.3 Interview question
- Why doesn't InnoDB use a plain LRU eviction policy for its buffer pool? *(A single large sequential scan would flood the cache with one-time-use pages and evict genuinely hot data — the young/old sublist split protects against this.)*

---

## 4. Dirty pages and flushing

### 4.1 Dirty page
- A page in the buffer pool that has been **modified in memory** but not yet written back to the actual data files on disk.

### 4.2 Why not write immediately on every change?
- Writing to disk on every single row change would be extremely slow — instead, InnoDB batches changes in memory and flushes periodically, relying on the **redo log** (File 22) to guarantee durability in the meantime (a committed transaction's redo log entry is durable even before the actual data page is flushed).

### 4.3 Checking buffer pool status
```sql
SHOW ENGINE INNODB STATUS;   -- includes buffer pool hit rate, dirty pages, etc.
SELECT * FROM information_schema.INNODB_BUFFER_POOL_STATS;
```

---

## 5. Why this matters practically

- A cold buffer pool (right after a server restart) means the **first** queries hit disk heavily until frequently-used data gets cached again — this is why a freshly restarted database server often feels temporarily slower ("cache warm-up").
- MySQL 8.0 added the ability to **save and reload buffer pool contents** across a restart (`innodb_buffer_pool_dump_at_shutdown` / `innodb_buffer_pool_load_at_startup`), specifically to avoid this cold-start penalty.

---

## 6. Interview questions
- What is the buffer pool, and why does it exist? *(In-memory cache of disk pages, avoiding slow disk I/O for frequently accessed data.)*
- What problem does InnoDB's young/old sublist LRU variant solve? *(Prevents a single large scan from evicting genuinely hot cached data.)*
- What is a dirty page? *(A modified page in memory not yet flushed to disk.)*
- Why does a database server often feel slower immediately after a restart? *(Cold buffer pool — no cached pages yet, so early queries hit disk more.)*

---

## 🧠 Quick Revision
- **Buffer pool** — InnoDB's in-memory page cache; avoids disk I/O for hot data; sized via `innodb_buffer_pool_size` (commonly ~70-80% of RAM on a dedicated server).
- Eviction uses a **modified LRU** with young/old sublists to protect against one-off large scans flooding the cache.
- **Dirty pages** — modified in memory, not yet flushed to disk; durability meanwhile is guaranteed by the redo log (File 22).
- Cold buffer pool after restart = temporary performance dip; MySQL 8.0 can persist/reload buffer pool contents across restarts to avoid this.

---
## 📎 Sources
- MySQL 8.0 Reference Manual — InnoDB Buffer Pool — https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html
- GeeksforGeeks — MySQL Buffer Pool — https://www.geeksforgeeks.org/mysql-innodb-buffer-pool/

---

## 📝 Interview Q&A — Answered

**Q: What is the buffer pool, and why does it exist?**
A: InnoDB's in-memory cache of disk pages — it exists to avoid slow disk I/O for data that's already been read recently.

**Q: Why doesn't InnoDB use a plain LRU eviction policy for its buffer pool?**
A: A single large sequential scan (e.g. a reporting query) would flood the cache with one-time-use pages and evict genuinely hot, frequently-used data. The young/old sublist split protects against this by only promoting a page to "young" if it's accessed again after a delay.

**Q: What problem does InnoDB's young/old sublist LRU variant solve specifically?**
A: Prevents a single large scan from evicting genuinely hot cached data that other queries actually depend on.

**Q: What is a dirty page?**
A: A page that's been modified in memory but not yet flushed/written back to the actual data files on disk.

**Q: Why does a database server often feel slower immediately after a restart?**
A: Cold buffer pool — no pages are cached yet, so early queries hit disk more until frequently-used data gets loaded back into memory.
