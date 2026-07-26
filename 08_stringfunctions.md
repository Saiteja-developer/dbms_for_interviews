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

`courses` (course_name only, relevant to this file): Data Structures, Digital Electronics, DBMS, Robotics, Advanced Databases

---

## 1. CONCAT and CONCAT_WS — joining strings together

### 1.1 Syntax
```sql
CONCAT(str1, str2, ...)
CONCAT_WS(separator, str1, str2, ...)   -- "with separator", auto-inserts it between each part
```

### 1.2 Examples

**1. Combine name and city into one string:**
```sql
SELECT CONCAT(name, ' - ', city) AS name_city FROM students;
```
**Output:** Aditi - Hyderabad, Rahul - Chennai, Veeraj - Hyderabad, Sneha - Mumbai, Kiran - Delhi

**2. Build a greeting message:**
```sql
SELECT CONCAT('Hello, ', name, '!') AS greeting FROM students;
```
**Output:** Hello, Aditi!, Hello, Rahul!, Hello, Veeraj!, Hello, Sneha!, Hello, Kiran!

**3. Combine 3+ values:**
```sql
SELECT CONCAT(name, ' (', city, ') - ', email) AS full_info FROM students;
```
**Output:** `Aditi (Hyderabad) - aditi@college.edu` *(and similarly one row per student)*

**4. CONCAT with a NULL value — the whole result becomes NULL:**
```sql
SELECT CONCAT(name, ' - ', NULL) AS result FROM students;
```
**Output:** `NULL` for every one of the 5 rows, even though `name` and `' - '` are perfectly valid.

**5. CONCAT_WS handles NULLs gracefully:**
```sql
SELECT CONCAT_WS(' - ', name, city, NULL, email) AS info FROM students;
```
**Output:** `Aditi - Hyderabad - aditi@college.edu` *(the NULL argument is simply skipped, not propagated — contrast directly with Example 4)*

**6. Build a course code from parts:**
```sql
SELECT CONCAT('CRS-', course_id, '-', UPPER(LEFT(course_name, 3))) AS course_code FROM courses;
```
**Output:** CRS-1-DAT (Data Structures), CRS-2-DIG (Digital Electronics), CRS-3-DBM (DBMS), CRS-4-ROB (Robotics), CRS-5-ADV (Advanced Databases)

**7. CONCAT inside a WHERE-style search:**
```sql
SELECT name FROM students WHERE CONCAT(name, city) LIKE '%Hyd%';
```
**Output:** Aditi, Veeraj *(both in Hyderabad)*

**8. CONCAT_WS with a comma, for CSV-style export strings:**
```sql
SELECT CONCAT_WS(',', student_id, name, city, email) AS csv_row FROM students;
```
**Output:** `1,Aditi,Hyderabad,aditi@college.edu`, `2,Rahul,Chennai,rahul@college.edu`, and so on for each student.

### 1.3 Gotcha
- **`CONCAT` with any NULL argument returns NULL entirely** (Example 4) — this is a very common real-world bug (a missing middle name silently nulling out someone's full name). Use `CONCAT_WS` (Example 5) or wrap nullable columns in `COALESCE(column, '')` when NULLs are possible.

---

## 2. LENGTH and CHAR_LENGTH — measuring string size

### 2.1 Syntax
```sql
LENGTH(str)         -- byte length
CHAR_LENGTH(str)     -- character count (matters for multi-byte characters like emojis/non-English text)
```

### 2.2 Examples

**1. Length of each student's name:**
```sql
SELECT name, LENGTH(name) AS name_length FROM students;
```
**Output:** Aditi 5, Rahul 5, Veeraj 6, Sneha 5, Kiran 5

**2. Find students with short names (under 6 characters):**
```sql
SELECT name FROM students WHERE LENGTH(name) < 6;
```
**Output:** Aditi, Rahul, Sneha, Kiran *(Veeraj, at 6 characters, is the only one excluded)*

**3. Length of email addresses:**
```sql
SELECT email, LENGTH(email) AS email_length FROM students;
```
**Output:** aditi@college.edu → 17, rahul@college.edu → 17, veeraj@college.edu → 18, sneha@college.edu → 17, kiran@gmail.com → 15

**4. Compare LENGTH vs CHAR_LENGTH on plain ASCII text:**
```sql
SELECT name, LENGTH(name) AS byte_len, CHAR_LENGTH(name) AS char_len FROM students;
```
**Output:** identical values in both columns for every row (e.g. Aditi: 5/5, Veeraj: 6/6) — since all our names are plain ASCII, byte count and character count never diverge here.

**5. Order students by name length:**
```sql
SELECT name FROM students ORDER BY LENGTH(name) DESC;
```
**Output:** Veeraj (6) first, then Aditi, Rahul, Sneha, Kiran (all tied at 5, relative order among ties unspecified).

**6. Find the longest course name:**
```sql
SELECT course_name FROM courses ORDER BY LENGTH(course_name) DESC LIMIT 1;
```
**Output:** Digital Electronics *(20 characters — longer than Advanced Databases at 18, Data Structures at 16, Robotics at 8, DBMS at 4)*

**7. Validate a fixed-length code field:**
```sql
SELECT name FROM students WHERE LENGTH(LEFT(city, 2)) = 2;
```
**Output:** all 5 students — every city name in our data is at least 2 characters long, so this condition happens to be trivially true here; it would start excluding rows only if a city were a single character or empty.

**8. Using LENGTH to check for empty strings vs NULL:**
```sql
SELECT name FROM students WHERE LENGTH(email) = 0;
```
**Output:** *(0 rows — nobody has an empty-string email in this data; note this check would NOT catch a NULL email, since `LENGTH(NULL)` is itself NULL, not 0)*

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

**1. First 3 letters of each name:**
```sql
SELECT name, SUBSTRING(name, 1, 3) AS short_name FROM students;
```
**Output:** Adi, Rah, Vee, Sne, Kir

**2. SUBSTRING without a length — everything from a starting position onward:**
```sql
SELECT name, SUBSTRING(name, 2) AS from_second_char FROM students;
```
**Output:** diti, ahul, eeraj, neha, iran

**3. LEFT — same as SUBSTRING(str, 1, n), but more readable:**
```sql
SELECT name, LEFT(name, 3) AS initials FROM students;
```
**Output:** Adi, Rah, Vee, Sne, Kir *(identical to Example 1 — LEFT is just a more readable spelling of the same operation)*

**4. RIGHT — last few characters, e.g. checking a domain suffix:**
```sql
SELECT email, RIGHT(email, 4) AS ending FROM students;
```
**Output:** .edu, .edu, .edu, .edu, .com *(the first four students are on college.edu, Kiran is on gmail.com)*

**5. Negative start — count from the end of the string:**
```sql
SELECT name, SUBSTRING(name, -3) AS last_3_chars FROM students;
```
**Output:** Aditi → iti, Rahul → hul, Veeraj → raj, Sneha → eha, Kiran → ran

**6. Extracting the username part of an email (before the @):**
```sql
SELECT email, SUBSTRING(email, 1, LOCATE('@', email) - 1) AS username FROM students;
```
**Output:** aditi, rahul, veeraj, sneha, kiran

**7. Extracting the domain part of an email (after the @):**
```sql
SELECT email, SUBSTRING(email, LOCATE('@', email) + 1) AS domain FROM students;
```
**Output:** college.edu, college.edu, college.edu, college.edu, gmail.com

**8. Combine LEFT and UPPER for generating short codes:**
```sql
SELECT name, UPPER(LEFT(name, 2)) AS student_code FROM students;
```
**Output:** AD, RA, VE, SN, KI

### 3.3 Points to remember
- SQL string positions are **1-indexed**, not 0-indexed like most programming languages — `SUBSTRING(name, 1, 3)` starts at the *first* character, not the second (Example 1).
- A negative `start` value counts backward from the end of the string (Example 5).

---

## 4. TRIM (and LTRIM, RTRIM) — removing unwanted characters

### 4.1 Syntax
```sql
TRIM([{BOTH | LEADING | TRAILING} [remstr] FROM] str)
LTRIM(str)   -- removes leading spaces only
RTRIM(str)   -- removes trailing spaces only
```

### 4.2 Examples

**1. Basic TRIM — remove leading/trailing spaces (default behavior):**
```sql
SELECT TRIM('  Aditi  ') AS cleaned;
```
**Output:** `Aditi`

**2. LTRIM — only leading spaces removed:**
```sql
SELECT LTRIM('  Aditi  ') AS result;
```
**Output:** `Aditi  ` *(trailing spaces remain — notice the two trailing spaces are still there, even though they're invisible in plain text)*

**3. RTRIM — only trailing spaces removed:**
```sql
SELECT RTRIM('  Aditi  ') AS result;
```
**Output:** `  Aditi` *(leading spaces remain)*

**4. TRIM a specific character, not just spaces:**
```sql
SELECT TRIM('*' FROM '***Aditi***') AS cleaned;
```
**Output:** `Aditi`

**5. TRIM LEADING only, a specific character:**
```sql
SELECT TRIM(LEADING '0' FROM '007Aditi') AS cleaned;
```
**Output:** `7Aditi` *(only the two leading zeros are stripped; the trailing content — including any zero that might appear later in the string — would be untouched)*

**6. TRIM TRAILING only, a specific character:**
```sql
SELECT TRIM(TRAILING '.' FROM 'Aditi...') AS cleaned;
```
**Output:** `Aditi`

**7. Cleaning up user-entered data before storing/comparing:**
```sql
SELECT name FROM students WHERE TRIM(name) = 'Aditi';
```
**Output:** Aditi *(matches regardless of any accidental leading/trailing spaces in the stored value — in our current clean data there's nothing to strip, but the query is defensive against messier real-world input)*

**8. TRIM combined with CONCAT to normalize inconsistent spacing:**
```sql
SELECT CONCAT(TRIM(name), ' - ', TRIM(city)) AS cleaned_info FROM students;
```
**Output:** Aditi - Hyderabad, Rahul - Chennai, Veeraj - Hyderabad, Sneha - Mumbai, Kiran - Delhi *(same visible result as Section 1's Example 1 here, since our data has no stray whitespace to clean — the value of TRIM shows up on messier imported data.)*

### 4.3 Points to remember
- Plain `TRIM(str)` with no other arguments removes **spaces**, from both ends, by default.
- To remove a custom character (not spaces), you must specify it: `TRIM('*' FROM str)` (Example 4).
- Very commonly used to clean up messy imported/user-entered data before comparisons or storage.

---

## 5. UPPER and LOWER — changing case

### 5.1 Syntax
```sql
UPPER(str)   -- also UCASE(str)
LOWER(str)   -- also LCASE(str)
```

### 5.2 Examples

**1. All names in uppercase:**
```sql
SELECT UPPER(name) AS name_upper FROM students;
```
**Output:** ADITI, RAHUL, VEERAJ, SNEHA, KIRAN

**2. All emails in lowercase:**
```sql
SELECT LOWER(email) AS email_lower FROM students;
```
**Output:** identical to the stored values — every email in our data is already lowercase, so this is a no-visible-op here; it matters as a normalization step when input might arrive mixed-case.

**3. Case-insensitive comparison made explicit:**
```sql
SELECT name FROM students WHERE LOWER(city) = 'hyderabad';
```
**Output:** Aditi, Veeraj

**4. UPPER combined with LEFT — generating an initial-based code:**
```sql
SELECT UPPER(LEFT(name, 1)) AS initial FROM students;
```
**Output:** A, R, V, S, K

**5. Title-case-style formatting:**
```sql
SELECT CONCAT(UPPER(LEFT(name, 1)), LOWER(SUBSTRING(name, 2))) AS title_case_name FROM students;
```
**Output:** Aditi, Rahul, Veeraj, Sneha, Kiran *(visually identical to the original here since every name is already single-word title case — this pattern actually does something on input like `'aditi'` or `'ADITI'`, both of which it would normalize to `'Aditi'`.)*

**6. Standardizing data before a duplicate check:**
```sql
SELECT UPPER(TRIM(city)) AS clean_city FROM students;
```
**Output:** HYDERABAD, CHENNAI, HYDERABAD, MUMBAI, DELHI

**7. Case-insensitive DISTINCT-style grouping using UPPER:**
```sql
SELECT UPPER(city) AS city_group, COUNT(*) FROM students GROUP BY UPPER(city);
```
**Output:**
| city_group | COUNT(*) |
|---------------|-------------|
| HYDERABAD | 2 |
| CHENNAI | 1 |
| MUMBAI | 1 |
| DELHI | 1 |

**8. UPPER used to normalize course names before comparing user input:**
```sql
SELECT course_name FROM courses WHERE UPPER(course_name) = UPPER('dbms');
```
**Output:** DBMS *(matches regardless of how the user typed their search term)*

---

## 6. REPLACE — substituting text

### 6.1 Syntax
```sql
REPLACE(str, from_str, to_str)
```

### 6.2 Examples

**1. Replace part of a string:**
```sql
SELECT REPLACE(email, '@college.edu', '@alumni.edu') AS new_email FROM students;
```
**Output:** aditi@alumni.edu, rahul@alumni.edu, veeraj@alumni.edu, sneha@alumni.edu, **kiran@gmail.com** *(unchanged — his address doesn't contain the matched substring at all)*

**2. Fix a common data-entry mistake across a column:**
```sql
SELECT REPLACE(city, 'Bengaluru', 'Bangalore') AS standardized_city FROM students;
```
**Output:** no visible change for any row — none of our 5 students happen to have "Bengaluru" recorded, so every value passes through unmodified. This is still a correct, safe query to run across a whole table even when it doesn't affect every row.

**3. Remove a character entirely by replacing it with an empty string:**
```sql
SELECT REPLACE(name, 'a', '') AS no_a FROM students;
```
**Output:** Aditi *(unchanged — the capital 'A' doesn't match lowercase 'a', since REPLACE is case-sensitive)*, Rahul → Rhul, Veeraj → Veerj, Sneha → Sneh, Kiran → Kirn.

**4. Replace spaces with underscores (building a "slug"):**
```sql
SELECT REPLACE(course_name, ' ', '_') AS course_slug FROM courses;
```
**Output:** Data_Structures, Digital_Electronics, DBMS, Robotics, Advanced_Databases

**5. Case matters — REPLACE is case-sensitive by default:**
```sql
SELECT REPLACE('Hyderabad', 'hyderabad', 'XXX') AS result;
```
**Output:** `Hyderabad` *(no change — the lowercase search pattern doesn't match the capitalized stored text)*

**6. Chained REPLACE calls for multiple substitutions:**
```sql
SELECT REPLACE(REPLACE(course_name, 'Data', 'DATA'), 'Electronics', 'ELECTRONICS') AS emphasized FROM courses;
```
**Output:** DATA Structures, Digital ELECTRONICS, DBMS *(unchanged, no match)*, Robotics *(unchanged)*, and — worth noticing — **Advanced DATAbases**, not "Advanced Databases" with the whole word emphasized. The first `REPLACE` matches the substring `'Data'` *anywhere* it appears, including inside "Databases," which is a genuine gotcha: REPLACE has no concept of word boundaries.

**7. Using REPLACE inside an UPDATE to fix data in bulk:**
```sql
UPDATE students SET city = REPLACE(city, 'Bengaluru', 'Bangalore') WHERE city LIKE '%Bengaluru%';
```
**Output:** `0 rows affected` — consistent with Example 2, nobody's city matches "Bengaluru" in this data, so the WHERE clause filters out every row before any UPDATE even happens.

**8. Masking part of sensitive data:**
```sql
SELECT REPLACE(email, SUBSTRING(email, 1, 3), '***') AS masked_email FROM students;
```
**Output:** Aditi → `***ti@college.edu` (first 3 chars "adi" masked), Rahul → `***ul@college.edu`, Veeraj → `***raj@college.edu` (first 3 "vee" masked), Sneha → `***ha@college.edu`, Kiran → `***an@gmail.com`.

---

## 7. A few more useful ones (brief)

```sql
-- LOCATE / POSITION — find where a substring starts (1-indexed, 0 if not found)
SELECT LOCATE('@', email) AS at_position FROM students;
```
**Output:** Aditi 6, Rahul 6, Veeraj 7, Sneha 6, Kiran 6 *(Veeraj's is 7 because "veeraj" itself is 6 characters, one longer than the others)*

```sql
-- REVERSE — flips a string
SELECT REVERSE(name) FROM students;
```
**Output:** itidA, luhaR, jareeV, ahenS, nariK

```sql
-- LPAD / RPAD — pad a string to a fixed length
SELECT LPAD(student_id, 5, '0') AS padded_id FROM students;
SELECT RPAD(name, 10, '.') AS padded_name FROM students;
```
**Output:** `padded_id`: 00001, 00002, 00003, 00004, 00005. `padded_name`: Aditi....., Rahul....., Veeraj...., Sneha....., Kiran..... *(each padded out to exactly 10 characters)*

```sql
-- REPEAT — repeats a string n times
SELECT REPEAT('=', 10) AS divider;
```
**Output:** `==========` *(a single row — this query has no FROM table)*

```sql
-- FIELD — returns the 1-based position of a value within a list (useful for custom sort orders)
SELECT name, city, FIELD(city, 'Hyderabad', 'Chennai', 'Mumbai') AS city_priority
FROM students ORDER BY city_priority;
```
**Output (in this order):** Kiran (Delhi, priority 0 — not found in the list, FIELD returns 0), Aditi (Hyderabad, 1), Veeraj (Hyderabad, 1), Rahul (Chennai, 2), Sneha (Mumbai, 3). *(0 sorts before 1 in ascending order, so the one city NOT in our priority list ends up first — worth watching for if that's not the intended behavior.)*

---

## 8. Combined realistic example

```sql
SELECT
    UPPER(TRIM(name)) AS clean_name,
    CONCAT_WS(' | ', TRIM(city), LOWER(email)) AS contact_summary,
    LPAD(student_id, 4, '0') AS student_code
FROM students;
```

**Output:**
| clean_name | contact_summary | student_code |
|---------------|---------------------------------------|------------------|
| ADITI | Hyderabad \| aditi@college.edu | 0001 |
| RAHUL | Chennai \| rahul@college.edu | 0002 |
| VEERAJ | Hyderabad \| veeraj@college.edu | 0003 |
| SNEHA | Mumbai \| sneha@college.edu | 0004 |
| KIRAN | Delhi \| kiran@gmail.com | 0005 |

---

## 🧠 Quick Revision

- **CONCAT** — any NULL argument nulls the entire result; use **CONCAT_WS** to skip NULLs safely.
- **LENGTH** = bytes; **CHAR_LENGTH** = characters — they diverge on multi-byte (non-ASCII) text.
- **SUBSTRING/LEFT/RIGHT** — SQL strings are 1-indexed; negative start in SUBSTRING counts from the end.
- **TRIM** — removes spaces by default; specify a character explicitly (`TRIM('*' FROM str)`) to remove something else.
- **UPPER/LOWER** — useful for case-insensitive comparisons and normalization, even though MySQL's default collation is often already case-insensitive.
- **REPLACE** — case-sensitive by default; has no concept of word boundaries (can match inside a larger word, e.g. "Data" inside "Databases"); can be chained for multiple substitutions.
- **LOCATE**, **REVERSE**, **LPAD/RPAD**, **REPEAT**, **FIELD** — smaller but genuinely useful utility functions worth recognizing.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — String Functions — https://dev.mysql.com/doc/refman/8.0/en/string-functions.html
- GeeksforGeeks SQL String Functions — https://www.geeksforgeeks.org/sql-string-functions/

---

## 📝 Interview Q&A — Answered

**Q: What happens if CONCAT receives a NULL argument?**
A: The entire result becomes NULL — one missing value nulls out the whole concatenated string. Use `CONCAT_WS` instead, which skips NULLs rather than propagating them. (Section 1, Examples 4 vs 5.)

**Q: Difference between LENGTH and CHAR_LENGTH?**
A: `LENGTH` counts bytes; `CHAR_LENGTH` counts characters — they give the same result for plain ASCII text but diverge on multi-byte (non-English/emoji) text.

**Q: Are SQL string positions 0-indexed or 1-indexed?**
A: 1-indexed — `SUBSTRING(name, 1, 3)` starts at the very first character, not the second.

**Q: What does TRIM remove by default?**
A: Leading and trailing spaces. To remove a different character, it must be specified explicitly: `TRIM('*' FROM str)`.

**Q: Is REPLACE case-sensitive in MySQL?**
A: Yes, by default — `REPLACE('Hyderabad', 'hyderabad', 'X')` makes no change, since the case doesn't match. (Section 6, Example 5.)

**Q: Does REPLACE respect word boundaries?**
A: No — it matches the target substring anywhere it appears, even inside a larger word. Section 6 Example 6 shows `REPLACE(course_name, 'Data', 'DATA')` turning "Advanced Databases" into "Advanced DATAbases," not just emphasizing a standalone word "Data."

**Q: How would you extract the domain part of an email address?**
A: `SUBSTRING(email, LOCATE('@', email) + 1)` — find the position of `@` with `LOCATE`, then take everything after it. (Section 3, Example 7.)
