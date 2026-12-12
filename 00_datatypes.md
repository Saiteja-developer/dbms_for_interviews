# 00 — MySQL Datatypes

> Every column needs a datatype. It decides **what can be stored, how much space it takes, and how safe your data is.**
> **Format:** every example = **Question → Query → Output → Why**.
> 🎯 = asked a lot in interviews. 💼 = habit for real jobs.
> Sources: MySQL 8.0 Reference Manual — Data Types, GeeksforGeeks

---

## 1. Whole numbers (integers)

| Type | Storage | Signed range | Unsigned range |
|---|---|---|---|
| `TINYINT` | 1 byte | -128 to 127 | 0 to 255 |
| `SMALLINT` | 2 bytes | -32,768 to 32,767 | 0 to 65,535 |
| `MEDIUMINT` | 3 bytes | about ±8.3 million | 0 to about 16.7 million |
| `INT` | 4 bytes | about ±2.1 billion | 0 to about 4.29 billion |
| `BIGINT` | 8 bytes | about ±9.2 × 10¹⁸ | 0 to about 1.8 × 10¹⁹ |

**Rule of thumb:** pick the smallest type that safely fits the biggest value you will ever store. `UNSIGNED` removes negatives and doubles the positive range.

### 🎯 Example — what happens when a value does not fit?
**Question:** `age` is `TINYINT UNSIGNED`. What if someone inserts 300?
```sql
CREATE TABLE age_demo (age TINYINT UNSIGNED);
INSERT INTO age_demo VALUES (25);     -- works
INSERT INTO age_demo VALUES (300);    -- fails
```
**Output:** first insert OK. Second: ❌ **Error 1264: Out of range value for column 'age'**

**Why:** in MySQL's default strict mode, a too-big value is rejected, so bad data never gets in. Use `TINYINT` only when you are sure about the limit. A column that could pass 127 or 255 is a bug waiting to happen.

> 💼 **At work:** `INT` is the safe default for ids. Use `BIGINT` only for tables that can really pass about 2 billion rows (logs, events).
> `INT(11)` is **not** a size limit. The number only affected display with `ZEROFILL`, and it is deprecated since MySQL 8.0.19. Just write `INT`.

---

## 2. 🎯 DECIMAL vs FLOAT / DOUBLE

| Type | What it is |
|---|---|
| `DECIMAL(M, D)` | `DECIMAL` stores an **exact** value, where M is the total number of digits and D is the number after the point, so use it for money, marks and anything that must be exact. |
| `FLOAT` / `DOUBLE` | `FLOAT` (4 bytes) and `DOUBLE` (8 bytes) store an **approximate** value as a binary fraction, so use them for scientific or sensor data where a tiny error is acceptable. |

### Example 1 — reading `DECIMAL(5,2)`
**Question:** What is the biggest value `marks DECIMAL(5,2)` can hold?

**Output:** `999.99` (5 digits in total, 2 of them after the point)

```sql
CREATE TABLE marks_demo (marks DECIMAL(5,2));                  -- a scratch table, so real data stays clean
INSERT INTO marks_demo VALUES (1000.00);                       -- ❌ Error 1264: Out of range
INSERT INTO marks_demo VALUES (91.456);                        -- stored as 91.46 (rounded)
```
**Why:** `DECIMAL` rejects values that are too big and rounds extra decimals.
> `DECIMAL(5,2)` would also allow 150.00 as "marks". If marks must stay within 0–100, add a rule: `CHECK (marks BETWEEN 0 AND 100)` (enforced from MySQL 8.0.16).

### Example 2 — 🎯 why not FLOAT for money?
**Question:** Is `0.1 + 0.2` equal to `0.3`?
```sql
SELECT 0.1 + 0.2 = 0.3                AS exact_decimal,
       0.1E0 + 0.2E0 = 0.3E0          AS floating_point;
```
| exact_decimal | floating_point |
|---:|---:|
| 1 | 0 |

**Why:** plain `0.1` and `0.2` are exact decimals, so they add up properly. The `E0` forces floating point (like a `FLOAT`/`DOUBLE` column), and it stores 0.1 and 0.2 as binary approximations that add up to 0.30000000000000004. So a total can drift from the true answer.

> 🎯 **Interview one-liner:** money and marks → `DECIMAL`. Measurements → `FLOAT`/`DOUBLE`.

---

## 3. BOOLEAN

```sql
scholarship BOOLEAN DEFAULT FALSE
```
**Question:** What does MySQL really store for TRUE and FALSE?
```sql
SELECT TRUE, FALSE;
```
**Output:** `1`, `0`

**Why:** `BOOLEAN` is just a nickname for `TINYINT(1)`. There is no real true/false type, so you will see 0 and 1 in results.

---

## 4. Text types

### 🎯 CHAR vs VARCHAR

| CHAR(n) | VARCHAR(n) |
|---|---|
| `CHAR(n)` always reserves space for exactly `n` characters, and shorter values are padded with spaces (the spaces are removed again when you read the value). | `VARCHAR(n)` stores only what is needed, plus 1 or 2 bytes to remember the length. |
| Use it when **every value has the same length**, such as a 2-letter country code, a grade, or a fixed-length hash. | Use it for **names, cities, emails**, which are different lengths for every row. This is the default choice. |
| Using it for names wastes space on padding. | The small length byte costs almost nothing, so it saves space overall. |

### Example — too long for the column
**Question:** `name` is `VARCHAR(5)`. What if we insert 'Veeraj' (6 letters)?
```sql
CREATE TABLE name_demo (name VARCHAR(5));
INSERT INTO name_demo VALUES ('Aditi');     -- 5 letters: OK
INSERT INTO name_demo VALUES ('Veeraj');    -- 6 letters: ❌
```
**Output:** ❌ **Error 1406: Data too long for column 'name'**

**Why:** `n` is a hard limit on characters. 💼 Size it realistically (`VARCHAR(50)` for a name). Do not use 255 for everything out of habit.

### TEXT family (long text)

| Type | Max size |
|---|---|
| `TINYTEXT` | 255 bytes |
| `TEXT` | 65,535 bytes (about 64 KB) |
| `MEDIUMTEXT` | about 16 MB |
| `LONGTEXT` | about 4 GB |

- Use `TEXT` for bios, descriptions and comments.
- To index a `TEXT` column you must give a prefix length: `INDEX(bio(100))`.
- If a value always stays under about 255 characters, prefer `VARCHAR`. It is easier to index fully.

### ENUM and SET
```sql
gender        ENUM('M', 'F', 'Other')          -- exactly ONE value from the list
day_available SET('Mon', 'Wed', 'Fri')         -- ZERO or MORE values from the list
```
- Both are stored as numbers inside, so they are compact and fast.
- Adding a new option later needs `ALTER TABLE`.
- 🎯 **Interview angle:** if the list may grow, many teams use a small lookup table with a foreign key instead of `ENUM`.

---

## 5. 🎯 Date and time types

| Type | Storage | Range | Time zone? |
|---|---|---|---|
| `DATE` | 3 bytes | 1000-01-01 to 9999-12-31 | No |
| `TIME` | 3 bytes | -838:59:59 to 838:59:59 | No |
| `DATETIME` | 5 bytes (8 bytes before MySQL 5.6.4) | 1000-01-01 00:00:00 to 9999-12-31 23:59:59 | No |
| `TIMESTAMP` | 4 bytes | 1970-01-01 to **2038-01-19** | Yes (stored in UTC) |
| `YEAR` | 1 byte | 1901 to 2155 | No |

*(Storage grows by 1–3 bytes if you ask for fractional seconds, e.g. `DATETIME(6)`.)*

### 🎯 Example — DATETIME vs TIMESTAMP (the classic question)
**Question:** We save the same time in both types, then view it from India's time zone. What do we see?
```sql
CREATE TABLE tz_demo (dt DATETIME, ts TIMESTAMP);

SET time_zone = '+00:00';                                            -- we are in UTC while saving
INSERT INTO tz_demo VALUES ('2024-01-01 10:00:00', '2024-01-01 10:00:00');

SET time_zone = '+05:30';                                            -- now we read from India
SELECT * FROM tz_demo;
```
| dt | ts |
|---|---|
| 2024-01-01 10:00:00 | 2024-01-01 **15:30:00** |

**Why:** `DATETIME` returns exactly what you saved. `TIMESTAMP` is stored in UTC and shown in the reader's time zone, so it shifted by 5 hours 30 minutes.

| DATETIME | TIMESTAMP |
|---|---|
| Stores exactly the value you give, with no time zone conversion, so it suits fixed times such as an exam slot. | Is stored in UTC and converted for each viewer, so it suits `created_at` and `updated_at` columns. |
| Works up to the year 9999. | Stops at 2038-01-19, because of its 32-bit limit. |
| Uses 5 bytes. | Uses 4 bytes. |

### 💼 Auto-filled audit columns
```sql
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
```
`created_at` is set on insert. `updated_at` changes by itself every time the row is updated.

---

## 6. Binary types (brief)

- `BINARY(n)` / `VARBINARY(n)` work like CHAR / VARCHAR, but for raw bytes instead of text.
- `BLOB` types store files and images inside the database. 💼 This is rarely recommended. Usually you store a file path or URL and keep the file in storage such as S3.

---

## 7. Which datatype should I use?

| You need to store... | Use |
|---|---|
| A whole-number ID | `INT` (`BIGINT` only if truly huge) |
| Money, marks, exact values | `DECIMAL(M,D)` |
| Scientific or approximate measurements | `FLOAT` / `DOUBLE` |
| A short fixed-length code | `CHAR(n)` |
| Names, cities, emails | `VARCHAR(n)` sized realistically |
| Long free text | `TEXT` |
| A true/false flag | `BOOLEAN` |
| A date only | `DATE` |
| A date and time that must not shift | `DATETIME` |
| A record of when something happened (UTC-based) | `TIMESTAMP` |
| A small fixed list of allowed values | `ENUM`, or a lookup table if the list may grow |

---

## 8. Applying this to `college_db`

```sql
CREATE TABLE departments (
    department_id   INT PRIMARY KEY AUTO_INCREMENT,
    department_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE students (
    student_id      INT PRIMARY KEY AUTO_INCREMENT,
    name            VARCHAR(50) NOT NULL,
    age             TINYINT UNSIGNED,           -- never above 255, never negative
    department_id   INT,
    marks           DECIMAL(5,2),               -- exact, not FLOAT
    city            VARCHAR(50),
    admission_date  DATE,                       -- date only, no time needed
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);
```
**Question:** Why `TINYINT UNSIGNED` for age, not `INT`?
**Answer:** age never goes above 255 and is never negative, so 1 byte is enough, and `UNSIGNED` rejects negative ages. Across millions of rows that saves real space.

---

## 9. 🎯 Interview drill

**D1.** What is the largest value in `DECIMAL(6,2)`?
**D2.** You insert 200 into a `TINYINT` (signed) column. What happens?
**D3.** Which type for a student's phone number: `INT` or `VARCHAR`?
**D4.** Which type for `created_at` that should be the same moment for users in any country?

<details>
<summary>Answers</summary>

| # | Answer | Why |
|---|---|---|
| D1 | **9999.99** | 6 digits in total, 2 after the point, so 4 before it. |
| D2 | **Error 1264, out of range** | A signed `TINYINT` stops at 127. Use `TINYINT UNSIGNED` (up to 255) or `SMALLINT`. |
| D3 | **VARCHAR** | A phone number is an identifier, not a quantity. It can start with 0 or +, and you never add or average phone numbers. |
| D4 | **TIMESTAMP** | It is stored in UTC and shown in each viewer's time zone. |

</details>

---

## 🧠 Quick Revision

- Integers: `TINYINT` → `BIGINT`. Pick the smallest that fits. `UNSIGNED` doubles the positive range. A value that does not fit gives Error 1264.
- `DECIMAL` = exact (money, marks). `FLOAT`/`DOUBLE` = approximate (measurements).
- `BOOLEAN` = `TINYINT(1)`. Results show 0 and 1.
- `CHAR(n)` = fixed length codes. `VARCHAR(n)` = normal text. A value longer than `n` gives Error 1406.
- `TEXT` = long text, and it needs a prefix length to be indexed.
- `ENUM` = one value from a fixed list. Changing the list needs `ALTER TABLE`.
- `DATETIME` = no time zone conversion, no 2038 limit. `TIMESTAMP` = UTC-based, shifts by time zone, ends in 2038.
- Phone numbers and zip codes go in `VARCHAR`: you never calculate with them, and they can start with 0 or +. Row ids stay `INT` because they are keys, not quantities.

---

## 📝 Interview Q&A

**Q: Why not use FLOAT for currency?**
`FLOAT` and `DOUBLE` store approximate binary values, so small errors creep in (`0.1 + 0.2` is not exactly `0.3`). `DECIMAL` stores the exact value.

**Q: When would you use CHAR over VARCHAR?**
Only when every value has the same length, such as a 2-letter state code. For names and cities use `VARCHAR`.

**Q: Why TINYINT for age instead of INT?**
Age never passes 255, so 1 byte is enough (add `UNSIGNED` to block negatives). It saves space across millions of rows.

**Q: DATETIME vs TIMESTAMP?**
`TIMESTAMP` is stored in UTC and converted to the session time zone, is limited to 2038, and uses 4 bytes. `DATETIME` stores the value as given, has no 2038 limit, and uses 5 bytes.

**Q: What does `INT(11)` mean?**
Nothing about size. The number is only a display width, and it is deprecated since MySQL 8.0.19. `INT` is always 4 bytes.

**Q: Is BOOLEAN a real type in MySQL?**
No. It is a synonym for `TINYINT(1)`, so `TRUE` is 1 and `FALSE` is 0.

**Q: ENUM or a lookup table?**
`ENUM` is compact and quick for a short list that never changes. A lookup table with a foreign key is better when the list can grow.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Data Types — https://dev.mysql.com/doc/refman/8.0/en/data-types.html
- MySQL 8.0 Reference Manual — Data Type Storage Requirements — https://dev.mysql.com/doc/refman/8.0/en/storage-requirements.html
- GeeksforGeeks MySQL Data Types — https://www.geeksforgeeks.org/mysql-data-types/
