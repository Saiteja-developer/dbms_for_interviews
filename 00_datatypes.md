# 00 — MySQL Datatypes

> Every column in every table needs a datatype. This file covers what's available in MySQL 8.0, what each actually stores, storage size, and how to pick between similar-looking options — a very common interview topic ("why VARCHAR over CHAR here?", "why DECIMAL not FLOAT for money?").
> Sources: MySQL 8.0 Reference Manual — Data Types, GeeksforGeeks

---

## 1. Numeric Types

### 1.1 Integer types

| Type | Storage | Signed range | Unsigned range |
|------|---------|--------------|-----------------|
| `TINYINT` | 1 byte | -128 to 127 | 0 to 255 |
| `SMALLINT` | 2 bytes | -32,768 to 32,767 | 0 to 65,535 |
| `MEDIUMINT` | 3 bytes | -8,388,608 to 8,388,607 | 0 to 16,777,215 |
| `INT` / `INTEGER` | 4 bytes | -2.1B to 2.1B | 0 to 4.29B |
| `BIGINT` | 8 bytes | -9.2×10¹⁸ to 9.2×10¹⁸ | 0 to 1.8×10¹⁹ |

```sql
department_id INT PRIMARY KEY AUTO_INCREMENT,
scholarship_flag TINYINT,      -- often used as a 0/1 flag
population BIGINT UNSIGNED     -- UNSIGNED doubles the positive range, no negatives
```

**Choosing between them:** pick the smallest type that comfortably fits your expected max value. A `student_id` for a single college will never need `BIGINT` — `INT` (up to ~2.1 billion) is already overkill, but it's the conventional safe default. Using `TINYINT` for something that could realistically exceed 127 is a real bug waiting to happen.

**Gotcha:** MySQL 8.0.19+ deprecated the display-width syntax like `INT(11)` — that number was never a validation limit (many think it restricts value size — it doesn't; it only affected zero-padded display with `ZEROFILL`). Just write `INT`.

### 1.2 Fixed-point (exact) decimal — `DECIMAL(M, D)`

```sql
marks DECIMAL(5,2)   -- 5 total digits, 2 after the decimal → max 999.99
fees  DECIMAL(10,2)  -- for money: 10 digits total, 2 decimal places
```
`DECIMAL` stores the exact value, digit for digit — no rounding errors. **Always use DECIMAL for money and anything requiring exact precision** (marks, prices, salaries). This is one of the most common interview questions: *"Why not FLOAT for currency?"*

### 1.3 Floating-point (approximate) — `FLOAT`, `DOUBLE`

```sql
gpa FLOAT           -- 4 bytes, ~7 significant digits, approximate
sensor_reading DOUBLE  -- 8 bytes, ~15 significant digits, approximate
```
These store *approximations* of decimal values (binary floating-point, like most languages' `float`/`double`) — fine for scientific/measurement data where tiny rounding is acceptable, **wrong** for money (`0.1 + 0.2` famously doesn't equal `0.3` exactly in floating point).

**Interview one-liner:** DECIMAL = exact but slower/more storage; FLOAT/DOUBLE = fast and compact but approximate. Money → DECIMAL, always.

### 1.4 BOOLEAN

```sql
scholarship BOOLEAN DEFAULT FALSE;
```
MySQL doesn't have a real native boolean — `BOOLEAN`/`BOOL` is just an **alias for `TINYINT(1)`**. `TRUE` = 1, `FALSE` = 0 under the hood. Worth knowing so you're not surprised when `SELECT scholarship` returns `0`/`1` instead of `true`/`false`.

---

## 2. String Types

### 2.1 CHAR vs VARCHAR

```sql
grade CHAR(2)             -- fixed length, always uses 2 bytes of storage
name  VARCHAR(50)          -- variable length, uses only as much as needed (+1-2 bytes overhead)
```

| | CHAR(n) | VARCHAR(n) |
|---|---------|------------|
| Storage | Always exactly `n` bytes, padded with spaces | Only what's used, plus 1-2 length bytes |
| Best for | Fixed-length codes (`grade`, country codes like `IN`, `US`) | Variable-length text (`name`, `city`, `email`) |
| Speed | Slightly faster for fixed-size lookups (no length calc) | Slightly more overhead, but saves space overall |

**Interview question:** *"When would you use CHAR over VARCHAR?"* — When every value really is the same length (e.g., a 2-letter state code, an MD5 hash). Using CHAR for `name` would waste space (padding short names) and isn't meaningfully faster in modern MySQL — so `VARCHAR` is the default choice for almost all text columns.

### 2.2 TEXT family (for large text)

| Type | Max size |
|------|----------|
| `TINYTEXT` | 255 bytes |
| `TEXT` | 65,535 bytes (~64 KB) |
| `MEDIUMTEXT` | 16,777,215 bytes (~16 MB) |
| `LONGTEXT` | 4,294,967,295 bytes (~4 GB) |

```sql
bio TEXT   -- e.g. a student's long-form profile description
```
**Gotcha:** `TEXT` columns can't have a default value in older MySQL versions, and are stored/indexed differently from `VARCHAR` — indexing a `TEXT` column requires specifying a prefix length (`INDEX(bio(100))`). If a value realistically stays under ~255 characters, prefer `VARCHAR` over `TEXT` — it's more efficient and easier to index fully.

### 2.3 ENUM and SET

```sql
gender ENUM('M', 'F', 'Other');       -- exactly one value from a fixed list
day_available SET('Mon','Wed','Fri'); -- zero or more values from a fixed list
```
`ENUM` restricts a column to one value from a predefined list — stored internally as an integer, so it's compact and fast, but adding a new option later requires an `ALTER TABLE`. `SET` is similar but allows multiple values from the list at once (stored as a bitmap).

**Interview angle:** ENUM is convenient but considered a mild anti-pattern in some shops — a lookup table (a proper `genders` table with an FK) is more flexible if the list of values might grow, since ENUM changes require schema migrations.

---

## 3. Date and Time Types

| Type | Storage | Range | Stores time zone? |
|------|---------|-------|---------------------|
| `DATE` | 3 bytes | 1000-01-01 to 9999-12-31 | No |
| `TIME` | 3 bytes | -838:59:59 to 838:59:59 | No |
| `DATETIME` | 8 bytes | 1000-01-01 00:00:00 to 9999-12-31 23:59:59 | No |
| `TIMESTAMP` | 4 bytes | 1970-01-01 to 2038-01-19 (the "Y2038 problem") | Yes — stored in UTC, converted on read |
| `YEAR` | 1 byte | 1901 to 2155 | No |

```sql
admission_date DATE,
enrollment_time DATETIME,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
birth_year YEAR
```

**DATETIME vs TIMESTAMP — a classic interview question:**
- `TIMESTAMP` is stored internally in UTC and converted to your session's timezone on the way out — useful for things like `created_at`/`updated_at` that should stay consistent across users in different time zones.
- `DATETIME` stores exactly what you put in, no timezone conversion — better for things like a fixed appointment time that shouldn't shift with timezone.
- `TIMESTAMP`'s range ends in 2038 (the 32-bit epoch limit) — `DATETIME` has no such ceiling.
- `TIMESTAMP` takes less storage (4 bytes vs 8).

```sql
-- Common pattern: auto-set on insert, auto-update on every row change
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP;
```

---

## 4. Binary / Large Object Types (brief)

| Type | Use case |
|------|----------|
| `BINARY(n)` / `VARBINARY(n)` | Fixed/variable-length raw binary data (like CHAR/VARCHAR but for bytes, not text) |
| `BLOB` family (`TINYBLOB`, `BLOB`, `MEDIUMBLOB`, `LONGBLOB`) | Storing files/images directly in the DB (rarely recommended — usually better to store a file path/URL and keep the actual file in blob storage like S3) |

Not commonly asked in depth for interview prep, but worth recognizing by name.

---

## 5. Choosing a datatype — quick decision guide

| You need to store... | Use |
|---|---|
| A whole number ID | `INT` (or `BIGINT` only if truly huge scale) |
| Money / marks / anything needing exact precision | `DECIMAL(M,D)` |
| Scientific/approximate measurements | `FLOAT` / `DOUBLE` |
| Short fixed-length code | `CHAR(n)` |
| Names, cities, general text | `VARCHAR(n)` — size it realistically, don't just default to 255 everywhere |
| Long free text (bio, description) | `TEXT` |
| A true/false flag | `BOOLEAN` (really `TINYINT(1)`) |
| A date only | `DATE` |
| A date + time that shouldn't shift with timezone | `DATETIME` |
| A timestamp that should track UTC and auto-update | `TIMESTAMP` |
| A fixed small set of allowed values | `ENUM` (or a proper lookup table if the list may grow) |

---

## 6. Applying this to `college_db`

Now that we know *why*, here's the same schema from File 01, datatype choices explained:

```sql
CREATE TABLE departments (
    department_id   INT PRIMARY KEY AUTO_INCREMENT,  -- whole number ID
    department_name VARCHAR(50) NOT NULL UNIQUE       -- variable-length text, realistic size
);

CREATE TABLE students (
    student_id      INT PRIMARY KEY AUTO_INCREMENT,
    name            VARCHAR(50) NOT NULL,
    age             TINYINT UNSIGNED,                  -- age never exceeds 255, no negatives → saves space vs INT
    department_id   INT,
    marks           DECIMAL(5,2),                       -- exact precision, not FLOAT
    city            VARCHAR(50),
    admission_date  DATE,                                -- date only, no time component needed
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);
```

Notice `age` changed from `INT` (used loosely in earlier files) to `TINYINT UNSIGNED` here — this is exactly the kind of refinement an interviewer likes to see you reason through: *"why would you use TINYINT for age instead of INT?"* → because age realistically never exceeds 255, so a 1-byte type is sufficient and saves space across millions of rows, and `UNSIGNED` rules out invalid negative ages entirely.

---

## 🧠 Quick Revision

- Integers: `TINYINT` → `BIGINT`, pick the smallest that fits realistic max values; `UNSIGNED` doubles the positive range.
- `DECIMAL` = exact (money, marks); `FLOAT`/`DOUBLE` = approximate (scientific data) — never use FLOAT for currency.
- `BOOLEAN` is really `TINYINT(1)` in MySQL.
- `CHAR` = fixed-length (codes); `VARCHAR` = variable-length (default choice for text).
- `TEXT` for long free text; needs a prefix length to index.
- `ENUM`/`SET` restrict to fixed value lists; ENUM changes need a schema migration.
- `DATETIME` = no timezone conversion, no 2038 limit; `TIMESTAMP` = UTC-stored, timezone-converted, capped at 2038, smaller storage.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Data Types — https://dev.mysql.com/doc/refman/8.0/en/data-types.html
- GeeksforGeeks MySQL Data Types — https://www.geeksforgeeks.org/mysql-data-types/

---

## 📝 Interview Q&A — Answered

**Q: Why not use FLOAT for currency?**
A: FLOAT/DOUBLE store approximate binary floating-point values, so rounding errors can creep in (e.g. 0.1 + 0.2 ≠ 0.3 exactly). DECIMAL stores the exact value digit-for-digit, which is required for money and marks.

**Q: When would you use CHAR over VARCHAR?**
A: Only when every value truly is the same fixed length — e.g. a 2-letter state code or a fixed-length hash. For normal variable-length text (names, cities), VARCHAR is the default choice since CHAR wastes space padding shorter values.

**Q: Why use TINYINT for age instead of INT?**
A: Age realistically never exceeds 255, so a 1-byte TINYINT (optionally UNSIGNED to rule out negative ages) is sufficient and saves storage compared to a 4-byte INT — meaningful savings across millions of rows.

**Q: DATETIME vs TIMESTAMP — what's the difference?**
A: TIMESTAMP is stored internally in UTC and converted to the session's timezone on read, capped at the year 2038, and takes 4 bytes. DATETIME stores exactly what was inserted with no timezone conversion, has no such range limit, and takes 8 bytes.
