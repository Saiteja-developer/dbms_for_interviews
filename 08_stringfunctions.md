# 08 — String Functions

> **Database:** `college_db` (`students`, `courses`). We work on text: `name`, `city`, `email`, `course_name`.
> **Format:** every example = **Question → Query → Output → Why**. Outputs were checked by hand-running every example.
> 🎯 = asked a lot in interviews. 💼 = habit for real jobs.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Data used (the first 5 students)

By now `students` also holds Meera (no email) and Arjun. To keep every output short and easy to check, we query a small **view** that holds only the first 5 students:
```sql
CREATE VIEW students5 AS SELECT * FROM students WHERE student_id <= 5;
```
Every query below uses `students5` instead of `students`. On your full table you would also see Meera and Arjun, and Meera's `NULL` email would show up in the results (a good test of the NULL rules).

| student_id | name | city | email |
|---:|---|---|---|
| 1 | Aditi | Hyderabad | aditi@college.edu |
| 2 | Rahul | Chennai | rahul@college.edu |
| 3 | Veeraj | Hyderabad | veeraj@college.edu |
| 4 | Sneha | Mumbai | sneha@college.edu |
| 5 | Kiran | Delhi | kiran@gmail.com |

`courses.course_name`: Data Structures, Digital Electronics, DBMS, Robotics, Advanced Databases

> Position numbers in SQL strings start at **1**, not 0.

---

## 1. 🎯 CONCAT and CONCAT_WS — joining text

```sql
CONCAT(a, b, ...)
CONCAT_WS(separator, a, b, ...)     -- WS = "with separator"
```

### Example 1 — join columns
**Question:** Show each student as "name - city".
```sql
SELECT CONCAT(name, ' - ', city) AS name_city FROM students5;
```
**Output:** Aditi - Hyderabad, Rahul - Chennai, Veeraj - Hyderabad, Sneha - Mumbai, Kiran - Delhi

### Example 2 — 🎯 the NULL trap
**Question:** What if one part is NULL?
```sql
SELECT CONCAT('Aditi', ' - ', NULL)                  AS with_concat,
       CONCAT_WS(' - ', 'Aditi', NULL, 'Hyderabad')  AS with_concat_ws;
```
| with_concat | with_concat_ws |
|---|---|
| NULL | Aditi - Hyderabad |

**Why:** one NULL makes the whole `CONCAT` result NULL. `CONCAT_WS` simply skips NULL parts (and adds no extra separator).
> 💼 **At work:** a missing middle name turning a whole "full name" column into NULL is a classic bug. Use `CONCAT_WS(' ', first, middle, last)`, or `COALESCE(col, '')`.

### Example 3 — build a code
**Question:** Make a course code like `CRS-1-DAT`.
```sql
SELECT CONCAT('CRS-', course_id, '-', UPPER(LEFT(course_name, 3))) AS course_code FROM courses;
```
**Output:** CRS-1-DAT, CRS-2-DIG, CRS-3-DBM, CRS-4-ROB, CRS-5-ADV

---

## 2. LENGTH and CHAR_LENGTH

```sql
LENGTH(str)        -- number of BYTES
CHAR_LENGTH(str)   -- number of CHARACTERS
```

**Question:** Which students have a name shorter than 6 letters?
```sql
SELECT name FROM students5 WHERE CHAR_LENGTH(name) < 6;
```
**Output:** Aditi, Rahul, Sneha, Kiran (Veeraj has 6 letters, so he is out)

### 🎯 Bytes vs characters
**Question:** Do `LENGTH` and `CHAR_LENGTH` always agree?
```sql
SELECT LENGTH('é') AS bytes, CHAR_LENGTH('é') AS characters;
```
| bytes | characters |
|---:|---:|
| 2 | 1 |

**Why:** plain English letters take 1 byte each, so the two match. Accented letters, Telugu, Hindi and emoji take 2–4 bytes each. Use `CHAR_LENGTH` when you mean "how many characters".
> `LENGTH(NULL)` is NULL, not 0. To find empty or missing text, test `col IS NULL OR col = ''`.

---

## 3. 🎯 SUBSTRING, LEFT, RIGHT, LOCATE — cutting text

```sql
SUBSTRING(str, start [, length])   -- start is 1-based; a negative start counts from the end
LEFT(str, n)    RIGHT(str, n)      -- first n / last n characters
LOCATE(find, str)                  -- position of find inside str (0 if not found)
```

### Example 1 — the basics
**Question:** Show the first 3 letters, the last 3 letters, and everything from the 2nd letter.
```sql
SELECT name, LEFT(name, 3) AS first3, RIGHT(name, 3) AS last3, SUBSTRING(name, 2) AS from_2nd
FROM students5;
```
| name | first3 | last3 | from_2nd |
|---|---|---|---|
| Aditi | Adi | iti | diti |
| Rahul | Rah | hul | ahul |
| Veeraj | Vee | raj | eeraj |
| Sneha | Sne | eha | neha |
| Kiran | Kir | ran | iran |

### Example 2 — 🎯 split an email at the @
**Question:** Get the username and the domain from each email.
```sql
SELECT email,
       SUBSTRING(email, 1, LOCATE('@', email) - 1) AS username,
       SUBSTRING(email, LOCATE('@', email) + 1)    AS domain
FROM students5;
```
| email | username | domain |
|---|---|---|
| aditi@college.edu | aditi | college.edu |
| rahul@college.edu | rahul | college.edu |
| veeraj@college.edu | veeraj | college.edu |
| sneha@college.edu | sneha | college.edu |
| kiran@gmail.com | kiran | gmail.com |

**Why:** `LOCATE('@', email)` finds the `@` (position 6, or 7 for Veeraj). Username = everything before it (`position - 1` characters). Domain = everything after it (`position + 1` onward).
> 💼 **At work:** the same pattern splits file names, URLs, and "City, State" columns. A quick count of customers per email domain is `GROUP BY` on the domain expression.

---

## 4. TRIM, UPPER, LOWER — cleaning text

### Example 1 — TRIM (brackets make the spaces visible)
**Question:** What do TRIM, LTRIM and RTRIM do to `'  Aditi  '`?
```sql
SELECT CONCAT('[', TRIM('  Aditi  '),  ']') AS trimmed,
       CONCAT('[', LTRIM('  Aditi  '), ']') AS left_trimmed,
       CONCAT('[', RTRIM('  Aditi  '), ']') AS right_trimmed;
```
| trimmed | left_trimmed | right_trimmed |
|---|---|---|
| [Aditi] | [Aditi  ] | [  Aditi] |

**Why:** `TRIM` removes spaces from both ends, `LTRIM` from the left only, `RTRIM` from the right only. They never touch spaces **inside** the text.

To remove other characters: `TRIM('*' FROM '***Aditi***')` → `Aditi`, and `TRIM(LEADING '0' FROM '007')` → `7`.

### Example 2 — 🎯 compare ignoring case and stray spaces
**Question:** Find Hyderabad students even if the data is messy (' hyderabad ').
```sql
SELECT name FROM students5 WHERE LOWER(TRIM(city)) = 'hyderabad';
```
**Output:** Aditi, Veeraj

**Why:** `TRIM` removes stray spaces and `LOWER` removes case differences. On clean data it changes nothing, so it is safe on messy imports.
> MySQL's default collation already ignores case in `=`, so this matters most when you **compare in code**, **group**, or move to a case-sensitive setup. 💼 Clean data when it **enters** the table, so you do not need this in every query.

### Example 3 — title case
**Question:** Turn `'aDITI'` into `'Aditi'`.
```sql
SELECT CONCAT(UPPER(LEFT('aDITI', 1)), LOWER(SUBSTRING('aDITI', 2))) AS title_case;
```
**Output:** `Aditi`

---

## 5. 🎯 REPLACE — swap text

```sql
REPLACE(str, find, replacement)
```

### Example 1 — change an email domain
**Question:** Move every `@college.edu` address to `@alumni.edu`.
```sql
SELECT email, REPLACE(email, '@college.edu', '@alumni.edu') AS new_email FROM students5;
```
**Output:** aditi@alumni.edu, rahul@alumni.edu, veeraj@alumni.edu, sneha@alumni.edu, **kiran@gmail.com** (unchanged, no match)

**Why:** rows that do not contain the text pass through untouched. To fix real data, use `UPDATE students SET email = REPLACE(...) WHERE email LIKE '%@college.edu'`.

### Example 2 — 🎯 two gotchas
**Question:** What does REPLACE do with different case, or with a word inside a bigger word?
```sql
SELECT REPLACE('Hyderabad', 'hyderabad', 'XXX')            AS case_check,
       REPLACE('Advanced Databases', 'Data', 'DATA')        AS word_check;
```
| case_check | word_check |
|---|---|
| Hyderabad | Advanced DATAbases |

**Why:**
- It is **case-sensitive**. `hyderabad` does not match `Hyderabad`.
- It has **no idea about words**. It found `Data` inside `Databases`.
> To remove a character, replace it with an empty string: `REPLACE(name, 'a', '')` turns Rahul into Rhul.

---

## 6. A few more useful ones

### 💼 Mask an email
**Question:** Show emails with the first 3 letters hidden.
```sql
SELECT CONCAT('***', SUBSTRING(email, 4)) AS masked FROM students5;
```
**Output:** ***ti@college.edu, ***ul@college.edu, ***raj@college.edu, ***ha@college.edu, ***an@gmail.com

### LPAD — fixed-width codes
**Question:** Show student ids as 4-digit codes.
```sql
SELECT LPAD(student_id, 4, '0') AS student_code FROM students5;
```
**Output:** 0001, 0002, 0003, 0004, 0005

`RPAD` pads on the right. Other small ones: `REVERSE('Aditi')` → `itidA`, `REPEAT('=', 5)` → `=====`.

### FIELD — a custom sort order
**Question:** List students with Hyderabad first, then Chennai, then Mumbai.
```sql
SELECT name, city FROM students5
ORDER BY FIELD(city, 'Hyderabad', 'Chennai', 'Mumbai');
```
**Output:** **Kiran (Delhi)**, Aditi, Veeraj (Hyderabad), Rahul (Chennai), Sneha (Mumbai)

**Why:** `FIELD` gives the position in the list, or **0 if not found**. Delhi is not in the list, so it gets 0 and sorts **first**. If you want unknown values last, use `CASE` (File 02, Example 4).

---

## 7. Everything together

**Question:** Make a clean contact card per student: upper-case name, "city | email", and a 4-digit code.
```sql
SELECT UPPER(TRIM(name))                           AS clean_name,
       CONCAT_WS(' | ', TRIM(city), LOWER(email))  AS contact_summary,
       LPAD(student_id, 4, '0')                    AS student_code
FROM students5;
```
| clean_name | contact_summary | student_code |
|---|---|---|
| ADITI | Hyderabad \| aditi@college.edu | 0001 |
| RAHUL | Chennai \| rahul@college.edu | 0002 |
| VEERAJ | Hyderabad \| veeraj@college.edu | 0003 |
| SNEHA | Mumbai \| sneha@college.edu | 0004 |
| KIRAN | Delhi \| kiran@gmail.com | 0005 |

---

## 8. 🎯 Interview drill — "What does this return?"

**D1.** `SELECT CONCAT('SQL', NULL, 'Rocks');`
**D2.** `SELECT SUBSTRING('Hyderabad', 1, 3);`
**D3.** `SELECT LOCATE('x', 'Hyderabad');`
**D4.** `SELECT TRIM('  Hi  ') = 'Hi';`

<details>
<summary>Answers</summary>

| # | Answer | Why |
|---|---|---|
| D1 | **NULL** | One NULL makes `CONCAT` return NULL. |
| D2 | **Hyd** | Positions start at 1, so it starts at the very first letter. |
| D3 | **0** | `LOCATE` returns 0 when the text is not found. |
| D4 | **1** (TRUE) | After trimming, the strings are equal. |

</details>

---

## 9. Practice

**Q1.** Show each student's initials-style code: first 2 letters of the name in capitals, then the city's first letter (e.g. `ADH`).
**Q2.** Count students per email domain.
**Q3.** Show course names with spaces replaced by underscores.

<details>
<summary>Answers</summary>

```sql
-- Q1 → ADH, RAC, VEH, SNM, KID
SELECT CONCAT(UPPER(LEFT(name, 2)), LEFT(city, 1)) AS code FROM students5;

-- Q2 → college.edu 4, gmail.com 1
SELECT SUBSTRING(email, LOCATE('@', email) + 1) AS domain, COUNT(*) AS students
FROM students5 GROUP BY domain;

-- Q3 → Data_Structures, Digital_Electronics, DBMS, Robotics, Advanced_Databases
SELECT REPLACE(course_name, ' ', '_') AS course_slug FROM courses;
```
</details>

---

## 🧠 Quick Revision

- **CONCAT** returns NULL if any part is NULL. **CONCAT_WS** skips NULLs. Use `CONCAT_WS` or `COALESCE`.
- **LENGTH** = bytes. **CHAR_LENGTH** = characters. They differ for non-English text and emoji.
- **SUBSTRING / LEFT / RIGHT** start at position **1**. A negative start counts from the end. **LOCATE** returns 0 if not found.
- **Split at a character:** `SUBSTRING(s, 1, LOCATE(c, s) - 1)` before it, `SUBSTRING(s, LOCATE(c, s) + 1)` after it.
- **TRIM** removes spaces at both ends (not inside). **UPPER / LOWER** help normalise text.
- **REPLACE** is case-sensitive and ignores word boundaries.
- **FIELD** returns 0 for values not in the list, which sort first.

---

## 📝 Interview Q&A

**Q: What happens if `CONCAT` gets a NULL?**
The whole result is NULL. `CONCAT_WS` skips NULLs instead.

**Q: `LENGTH` vs `CHAR_LENGTH`?**
`LENGTH` counts bytes and `CHAR_LENGTH` counts characters. They differ for multi-byte text such as Hindi, Telugu or emoji.

**Q: Are SQL string positions 0-based or 1-based?**
1-based. `SUBSTRING('Hyderabad', 1, 3)` is `Hyd`.

**Q: How do you get the domain of an email?**
`SUBSTRING(email, LOCATE('@', email) + 1)`.

**Q: Is REPLACE case-sensitive? Does it respect words?**
It is case-sensitive, and it does not respect words. It replaces the text anywhere it appears, even inside a longer word.

**Q: What does `TRIM` remove by default?**
Spaces from both ends. Use `TRIM(chars FROM str)` to remove other characters.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — String Functions — https://dev.mysql.com/doc/refman/8.0/en/string-functions.html
- GeeksforGeeks MySQL String Functions — https://www.geeksforgeeks.org/sql-string-functions/
