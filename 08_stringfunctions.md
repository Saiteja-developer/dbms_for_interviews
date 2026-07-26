# 08 — String Functions

> DB used: `college_db` (`students`, `courses`) — using `name`, `email`, `city`, `course_name` as our text data to manipulate.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Working data
| student_id | name | city | email |
|-----------:|------|------|-------|
| 1 | Aditi | Hyderabad | aditi@college.edu |
| 2 | Rahul | Chennai | rahul@college.edu |
| 3 | Veeraj | Hyderabad | veeraj@college.edu |
| 4 | Sneha | Mumbai | sneha@college.edu |
| 5 | Kiran | Delhi | kiran@gmail.com |

---

## 1. CONCAT and CONCAT_WS — joining strings together

### 1.1 Syntax
```sql
CONCAT(str1, str2, ...)
CONCAT_WS(separator, str1, str2, ...)   -- "with separator", auto-inserts it between each part
```

### 1.2 Examples
```sql
-- 1. Combine name and city into one string
SELECT CONCAT(name, ' - ', city) AS name_city FROM students;
-- 'Aditi - Hyderabad'

-- 2. Build a greeting message
SELECT CONCAT('Hello, ', name, '!') AS greeting FROM students;

-- 3. Combine 3+ values
SELECT CONCAT(name, ' (', city, ') - ', email) AS full_info FROM students;

-- 4. CONCAT with a NULL value — the whole result becomes NULL (a real gotcha)
SELECT CONCAT(name, ' - ', NULL) AS result FROM students;
-- returns NULL for every row, even though 'name' and ' - ' are valid

-- 5. CONCAT_WS handles NULLs gracefully — skips them instead of nulling the whole result
SELECT CONCAT_WS(' - ', name, city, NULL, email) AS info FROM students;
-- 'Aditi - Hyderabad - aditi@college.edu'  (the NULL is simply skipped)

-- 6. Build a course code from parts
SELECT CONCAT('CRS-', course_id, '-', UPPER(LEFT(course_name, 3))) AS course_code FROM courses;
-- e.g. 'CRS-1-DAT'

-- 7. CONCAT inside a WHERE-style search (building a combined searchable string)
SELECT name FROM students WHERE CONCAT(name, city) LIKE '%Hyd%';

-- 8. CONCAT_WS with a comma, useful for CSV-style export strings
SELECT CONCAT_WS(',', student_id, name, city, email) AS csv_row FROM students;
```

### 1.3 Gotcha
- **`CONCAT` with any NULL argument returns NULL entirely** — this is a very common real-world bug (a missing middle name silently nulling out someone's full name). Use `CONCAT_WS` or wrap nullable columns in `COALESCE(column, '')` when NULLs are possible.

---

## 2. LENGTH and CHAR_LENGTH — measuring string size

### 2.1 Syntax
```sql
LENGTH(str)         -- byte length
CHAR_LENGTH(str)     -- character count (matters for multi-byte characters like emojis/non-English text)
```

### 2.2 Examples
```sql
-- 1. Length of each student's name
SELECT name, LENGTH(name) AS name_length FROM students;

-- 2. Find students with short names (under 6 characters)
SELECT name FROM students WHERE LENGTH(name) < 6;

-- 3. Length of email addresses
SELECT email, LENGTH(email) AS email_length FROM students;

-- 4. Compare LENGTH vs CHAR_LENGTH on plain ASCII text (identical result here)
SELECT name, LENGTH(name) AS byte_len, CHAR_LENGTH(name) AS char_len FROM students;
-- for ASCII-only names, byte_len == char_len

-- 5. Order students by name length
SELECT name FROM students ORDER BY LENGTH(name) DESC;

-- 6. Find the longest course name
SELECT course_name FROM courses ORDER BY LENGTH(course_name) DESC LIMIT 1;

-- 7. Validate a fixed-length code field (e.g. checking a 2-letter city code is really 2 characters)
SELECT name FROM students WHERE LENGTH(LEFT(city, 2)) = 2;

-- 8. Using LENGTH to check for empty strings vs NULL
SELECT name FROM students WHERE LENGTH(email) = 0;   -- catches '' but NOT NULL (different from email IS NULL)
```

### 2.3 Gotcha
- `LENGTH()` counts **bytes**, not characters — for multi-byte UTF-8 text (e.g. Telugu, Hindi, emoji), `LENGTH()` and `CHAR_LENGTH()` can give different numbers. Always use `CHAR_LENGTH()` when you actually want "number of characters."

---

## 3. SUBSTRING (and SUBSTR, LEFT, RIGHT) — extracting parts of a string

### 3.1 Syntax
```sql
SUBSTRING(str, start [, length])   -- start is 1-indexed; negative start counts from the end
LEFT(str, n)                        -- first n characters
RIGHT(str, n)                       -- last n characters
```

### 3.2 Examples
```sql
-- 1. First 3 letters of each name
SELECT name, SUBSTRING(name, 1, 3) AS short_name FROM students;
-- 'Adi', 'Rah', 'Vee', ...

-- 2. SUBSTRING without a length — everything from a starting position onward
SELECT name, SUBSTRING(name, 2) AS from_second_char FROM students;
-- 'diti', 'ahul', ...

-- 3. LEFT — same as SUBSTRING(str, 1, n), but more readable
SELECT name, LEFT(name, 3) AS initials FROM students;

-- 4. RIGHT — last few characters, e.g. checking a file extension or domain suffix
SELECT email, RIGHT(email, 4) AS ending FROM students;
-- '.edu' or '.com'

-- 5. Negative start — count from the end of the string
SELECT name, SUBSTRING(name, -3) AS last_3_chars FROM students;
-- for 'Aditi' (A-d-i-t-i), the last 3 characters are 'iti'

-- 6. Extracting the username part of an email (before the @)
SELECT email, SUBSTRING(email, 1, LOCATE('@', email) - 1) AS username FROM students;
-- 'aditi', 'rahul', ...

-- 7. Extracting the domain part of an email (after the @)
SELECT email, SUBSTRING(email, LOCATE('@', email) + 1) AS domain FROM students;
-- 'college.edu', 'gmail.com', ...

-- 8. Combine LEFT and UPPER for generating short codes
SELECT name, UPPER(LEFT(name, 2)) AS student_code FROM students;
-- 'AD', 'RA', 'VE', ...
```

### 3.3 Points to remember
- SQL string positions are **1-indexed**, not 0-indexed like most programming languages — `SUBSTRING(name, 1, 3)` starts at the *first* character, not the second.
- A negative `start` value counts backward from the end of the string.

---

## 4. TRIM (and LTRIM, RTRIM) — removing unwanted characters

### 4.1 Syntax
```sql
TRIM([{BOTH | LEADING | TRAILING} [remstr] FROM] str)
LTRIM(str)   -- removes leading spaces only
RTRIM(str)   -- removes trailing spaces only
```

### 4.2 Examples
```sql
-- 1. Basic TRIM — remove leading/trailing spaces (default behavior)
SELECT TRIM('  Aditi  ') AS cleaned;   -- 'Aditi'

-- 2. LTRIM — only leading spaces removed
SELECT LTRIM('  Aditi  ') AS result;   -- 'Aditi  ' (trailing spaces remain)

-- 3. RTRIM — only trailing spaces removed
SELECT RTRIM('  Aditi  ') AS result;   -- '  Aditi' (leading spaces remain)

-- 4. TRIM a specific character, not just spaces
SELECT TRIM('*' FROM '***Aditi***') AS cleaned;   -- 'Aditi'

-- 5. TRIM LEADING only, a specific character
SELECT TRIM(LEADING '0' FROM '007Aditi') AS cleaned;   -- '7Aditi'  (wait: only leading zeros removed → '7Aditi')

-- 6. TRIM TRAILING only, a specific character
SELECT TRIM(TRAILING '.' FROM 'Aditi...') AS cleaned;   -- 'Aditi'

-- 7. Cleaning up user-entered data before storing/comparing (a realistic use)
SELECT name FROM students WHERE TRIM(name) = 'Aditi';
-- catches 'Aditi', ' Aditi', 'Aditi ' etc. as equivalent when comparing

-- 8. TRIM combined with CONCAT to normalize inconsistent spacing in imported data
SELECT CONCAT(TRIM(name), ' - ', TRIM(city)) AS cleaned_info FROM students;
```

### 4.3 Points to remember
- Plain `TRIM(str)` with no other arguments removes **spaces**, from both ends, by default.
- To remove a custom character (not spaces), you must specify it: `TRIM('*' FROM str)`.
- Very commonly used to clean up messy imported/user-entered data before comparisons or storage.

---

## 5. UPPER and LOWER — changing case

### 5.1 Syntax
```sql
UPPER(str)   -- also UCASE(str)
LOWER(str)   -- also LCASE(str)
```

### 5.2 Examples
```sql
-- 1. All names in uppercase
SELECT UPPER(name) AS name_upper FROM students;

-- 2. All emails in lowercase (common normalization before storing)
SELECT LOWER(email) AS email_lower FROM students;

-- 3. Case-insensitive comparison made explicit (belt-and-suspenders, even though MySQL is often already case-insensitive by default collation)
SELECT name FROM students WHERE LOWER(city) = 'hyderabad';

-- 4. UPPER combined with LEFT — generating an initial-based code
SELECT UPPER(LEFT(name, 1)) AS initial FROM students;

-- 5. Title-case-style formatting (MySQL has no built-in INITCAP, this is the manual way for one word)
SELECT CONCAT(UPPER(LEFT(name, 1)), LOWER(SUBSTRING(name, 2))) AS title_case_name FROM students;

-- 6. Standardizing data before a duplicate check
SELECT UPPER(TRIM(city)) AS clean_city FROM students;

-- 7. Case-insensitive DISTINCT-style grouping using UPPER
SELECT UPPER(city) AS city_group, COUNT(*) FROM students GROUP BY UPPER(city);

-- 8. UPPER used to normalize course names before comparing user input
SELECT course_name FROM courses WHERE UPPER(course_name) = UPPER('dbms');
```

---

## 6. REPLACE — substituting text

### 6.1 Syntax
```sql
REPLACE(str, from_str, to_str)
```

### 6.2 Examples
```sql
-- 1. Replace part of a string
SELECT REPLACE(email, '@college.edu', '@alumni.edu') AS new_email FROM students;

-- 2. Fix a common data-entry mistake across a column
SELECT REPLACE(city, 'Bengaluru', 'Bangalore') AS standardized_city FROM students;

-- 3. Remove a character entirely by replacing it with an empty string
SELECT REPLACE(name, 'a', '') AS no_a FROM students;

-- 4. Replace spaces with underscores (e.g. building a "slug" for a URL/filename)
SELECT REPLACE(course_name, ' ', '_') AS course_slug FROM courses;

-- 5. Case matters — REPLACE is case-sensitive by default
SELECT REPLACE('Hyderabad', 'hyderabad', 'XXX') AS result;   -- no change, 'Hyderabad' stays as is (lowercase didn't match)

-- 6. Chained REPLACE calls for multiple substitutions
SELECT REPLACE(REPLACE(course_name, 'Data', 'DATA'), 'Electronics', 'ELECTRONICS') AS emphasized FROM courses;

-- 7. Using REPLACE inside an UPDATE to fix data in bulk
UPDATE students SET city = REPLACE(city, 'Bengaluru', 'Bangalore') WHERE city LIKE '%Bengaluru%';

-- 8. Masking part of sensitive data (a simplified example — real masking needs more care)
SELECT REPLACE(email, SUBSTRING(email, 1, 3), '***') AS masked_email FROM students;
```

---

## 7. A few more useful ones (brief)

```sql
-- LOCATE / POSITION — find where a substring starts (1-indexed, 0 if not found)
SELECT LOCATE('@', email) AS at_position FROM students;

-- REVERSE — flips a string
SELECT REVERSE(name) FROM students;

-- LPAD / RPAD — pad a string to a fixed length
SELECT LPAD(student_id, 5, '0') AS padded_id FROM students;   -- '00001', '00002', ...
SELECT RPAD(name, 10, '.') AS padded_name FROM students;      -- 'Aditi.....'

-- REPEAT — repeats a string n times
SELECT REPEAT('=', 10) AS divider;

-- FIELD — returns the 1-based position of a value within a list (useful for custom sort orders)
SELECT name, city, FIELD(city, 'Hyderabad', 'Chennai', 'Mumbai') AS city_priority
FROM students ORDER BY city_priority;
```

---

## 8. Combined realistic example

```sql
-- Clean, normalize, and reformat student data in one query
SELECT
    UPPER(TRIM(name)) AS clean_name,
    CONCAT_WS(' | ', TRIM(city), LOWER(email)) AS contact_summary,
    LPAD(student_id, 4, '0') AS student_code
FROM students;
```

---

## 🧠 Quick Revision

- **CONCAT** — any NULL argument nulls the entire result; use **CONCAT_WS** to skip NULLs safely.
- **LENGTH** = bytes; **CHAR_LENGTH** = characters — they diverge on multi-byte (non-ASCII) text.
- **SUBSTRING/LEFT/RIGHT** — SQL strings are 1-indexed; negative start in SUBSTRING counts from the end.
- **TRIM** — removes spaces by default; specify a character explicitly (`TRIM('*' FROM str)`) to remove something else.
- **UPPER/LOWER** — useful for case-insensitive comparisons and normalization, even though MySQL's default collation is often already case-insensitive.
- **REPLACE** — case-sensitive by default; can be chained for multiple substitutions.
- **LOCATE**, **REVERSE**, **LPAD/RPAD**, **REPEAT**, **FIELD** — smaller but genuinely useful utility functions worth recognizing.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — String Functions — https://dev.mysql.com/doc/refman/8.0/en/string-functions.html
- GeeksforGeeks SQL String Functions — https://www.geeksforgeeks.org/sql-string-functions/

---

## 📝 Interview Q&A — Answered

**Q: What happens if CONCAT receives a NULL argument?**
A: The entire result becomes NULL — one missing value nulls out the whole concatenated string. Use `CONCAT_WS` instead, which skips NULLs rather than propagating them.

**Q: Difference between LENGTH and CHAR_LENGTH?**
A: `LENGTH` counts bytes; `CHAR_LENGTH` counts characters — they give the same result for plain ASCII text but diverge on multi-byte (non-English/emoji) text.

**Q: Are SQL string positions 0-indexed or 1-indexed?**
A: 1-indexed — `SUBSTRING(name, 1, 3)` starts at the very first character, not the second.

**Q: What does TRIM remove by default?**
A: Leading and trailing spaces. To remove a different character, it must be specified explicitly: `TRIM('*' FROM str)`.

**Q: Is REPLACE case-sensitive in MySQL?**
A: Yes, by default — `REPLACE('Hyderabad', 'hyderabad', 'X')` makes no change, since the case doesn't match.

**Q: How would you extract the domain part of an email address?**
A: `SUBSTRING(email, LOCATE('@', email) + 1)` — find the position of `@` with `LOCATE`, then take everything after it.
