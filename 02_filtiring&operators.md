# 02 — Filtering & Operators

> **Database:** `college_db` (`departments`, `students`), continuing from File 01.
> **How to read this file:** every example has the same 4 parts:
> 1. **Question** — what we want, in plain English
> 2. **Query** — the SQL that answers it
> 3. **Output** — the exact rows returned (checked by running every query on the data in Section 0)
> 4. **Why** — one line on how the answer comes out
>
> Hard topics (NULL, precedence, NOT IN, CASE) get more examples. Easy topics get fewer.
>
> **Who this is for:** freshers preparing for SQL interviews, and juniors writing filters in a real job.
> - 🎯 = **interviewers ask this a lot.**
> - 💼 **At work** = a habit that saves you from bugs or slow queries in a real project.
>
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Setup — the data used everywhere in this file

We add two columns to `students` so that LIKE, REGEXP and BETWEEN have something to filter.

```sql
ALTER TABLE students ADD email VARCHAR(100);
ALTER TABLE students ADD admission_date DATE;

UPDATE students SET email = 'aditi@college.edu',  admission_date = '2023-06-01' WHERE student_id = 1;
UPDATE students SET email = 'rahul@college.edu',  admission_date = '2023-06-03' WHERE student_id = 2;
UPDATE students SET email = 'veeraj@college.edu', admission_date = '2022-06-05' WHERE student_id = 3;
UPDATE students SET email = 'sneha@college.edu',   admission_date = '2023-06-01' WHERE student_id = 4;   -- Sneha already exists from File 01

INSERT INTO students (name, age, department_id, marks, city, email, admission_date)
VALUES
  ('Kiran', 16, 2, 60.00, 'Delhi',     'kiran@gmail.com',   '2023-07-10'),
  ('Meera', NULL, 1, NULL, 'Hyderabad', NULL,                '2023-06-01');
```

**The table (6 rows):**

| student_id | name | age | department_id | marks | city | email | admission_date |
|---:|---|---|---:|---:|---|---|---|
| 1 | Aditi | 17 | 1 | 91.50 | Hyderabad | aditi@college.edu | 2023-06-01 |
| 2 | Rahul | 16 | 2 | 78.20 | Chennai | rahul@college.edu | 2023-06-03 |
| 3 | Veeraj | 18 | 1 | 88.00 | Hyderabad | veeraj@college.edu | 2022-06-05 |
| 4 | Sneha | 17 | 1 | 95.75 | Mumbai | sneha@college.edu | 2023-06-01 |
| 5 | Kiran | 16 | 2 | 60.00 | Delhi | kiran@gmail.com | 2023-07-10 |
| 6 | Meera | **NULL** | 1 | **NULL** | Hyderabad | **NULL** | 2023-06-01 |

`departments`: (1, CSE), (2, ECE)

---

## The one rule that explains Meera (read this first)

**Meera is on purpose.** Her `age`, `marks` and `email` are `NULL`. Watch what happens to her in every section.

- `NULL` means **"unknown"**. It is not 0 and not an empty string.
- Any comparison with an unknown value gives **UNKNOWN**, not TRUE or FALSE. Example: `NULL > 85` is UNKNOWN.
- `WHERE` keeps a row **only if the condition is TRUE**. UNKNOWN rows are dropped, just like FALSE rows.

How AND, OR, NOT behave with UNKNOWN:

| Expression | Result | Reason |
|---|---|---|
| `TRUE AND UNKNOWN` | UNKNOWN | one side is not sure, so the whole thing is not sure |
| `FALSE AND UNKNOWN` | FALSE | AND is already false, so the unknown side does not matter |
| `TRUE OR UNKNOWN` | TRUE | OR is already true, so the unknown side does not matter |
| `FALSE OR UNKNOWN` | UNKNOWN | the unknown side could still decide the result |
| `NOT UNKNOWN` | UNKNOWN | the opposite of "not sure" is still "not sure" |

---

## 1. AND, OR, NOT — combining conditions

**Idea:** `AND` = both must be true. `OR` = at least one must be true. `NOT` = flip true and false.

```sql
SELECT columns FROM table_name WHERE condition1 AND condition2;
SELECT columns FROM table_name WHERE condition1 OR  condition2;
SELECT columns FROM table_name WHERE NOT condition;
```

### Example 1 — AND
**Question:** Which CSE students (department 1) scored above 85?
```sql
SELECT name, marks FROM students WHERE department_id = 1 AND marks > 85;
```
| name | marks |
|---|---|
| Aditi | 91.50 |
| Veeraj | 88.00 |
| Sneha | 95.75 |

**Why:** Meera is in CSE too, but `NULL > 85` is UNKNOWN, so `TRUE AND UNKNOWN` drops her.

### Example 2 — OR
**Question:** Which students live in Delhi or Chennai?
```sql
SELECT name, city FROM students WHERE city = 'Delhi' OR city = 'Chennai';
```
| name | city |
|---|---|
| Rahul | Chennai |
| Kiran | Delhi |

**Why:** a row stays if either city check is true. (Example 1 in Section 2 shows a shorter way to write this with `IN`.)

### Example 3 — NOT
**Question:** Which students are NOT in ECE (department 2)?
```sql
SELECT name FROM students WHERE NOT department_id = 2;
```
**Output:** Aditi, Veeraj, Sneha, Meera

**Why:** `NOT` flips the check. Same as `department_id <> 2`.

### Example 4 — the precedence trap (the most important one in this section)
**Question:** Which students from ECE **or** CSE scored above 90?

**Wrong attempt** — no brackets:
```sql
SELECT name FROM students
WHERE department_id = 2 OR department_id = 1 AND marks > 90;
```
**Output:** Aditi, Rahul, Sneha, Kiran  ← Rahul (78.20) and Kiran (60.00) should NOT be here.

**Why it went wrong:** `AND` is done before `OR`, so MySQL read it as
`department_id = 2  OR  (department_id = 1 AND marks > 90)`. Every ECE student passes automatically.

**Correct** — brackets say what we mean:
```sql
SELECT name FROM students
WHERE (department_id = 2 OR department_id = 1) AND marks > 90;
```
**Output:** Aditi, Sneha

### Example 5 — NOT with brackets, and the NULL surprise
**Question:** Which students are NOT "CSE students with marks above 80"?
```sql
SELECT name FROM students WHERE NOT (marks > 80 AND department_id = 1);
```
**Output:** Rahul, Kiran

**Why:**
- Aditi, Veeraj, Sneha: the inside is TRUE, so `NOT` makes it FALSE. Dropped.
- Rahul, Kiran: the inside is FALSE, so `NOT` makes it TRUE. Kept.
- Meera: inside is `UNKNOWN AND TRUE = UNKNOWN`, and `NOT UNKNOWN` is still UNKNOWN. Dropped, even though she is not "a CSE student with marks above 80".

### Rules to remember
- Order: `NOT` first, then `AND`, then `OR`.
- **Always use brackets** when you mix `AND` and `OR`. Do not rely on memory.

> 💼 **At work:** a missing bracket does not cause an error. It silently returns wrong rows, so nobody notices until a report looks odd. Brackets also make code review easier, because the next person does not have to remember precedence.
> `<>` and `!=` both mean "not equal" in MySQL. `<>` is the standard SQL form, so prefer it.

---

## 2. 🎯 IN and NOT IN — matching against a list

**Idea:** `IN (a, b, c)` is a short way to write `= a OR = b OR = c`.

```sql
SELECT columns FROM table_name WHERE column IN (value1, value2, ...);
SELECT columns FROM table_name WHERE column NOT IN (value1, value2, ...);
SELECT columns FROM table_name WHERE column IN (SELECT column FROM other_table WHERE condition);
```

### Example 1 — IN
**Question:** Which students live in Delhi, Chennai or Mumbai?
```sql
SELECT name, city FROM students WHERE city IN ('Delhi', 'Chennai', 'Mumbai');
```
| name | city |
|---|---|
| Rahul | Chennai |
| Sneha | Mumbai |
| Kiran | Delhi |

**Why:** same as three `OR` checks, but shorter and easier to read.

### Example 2 — NOT IN
**Question:** Which students do NOT live in Hyderabad or Delhi?
```sql
SELECT name, city FROM students WHERE city NOT IN ('Hyderabad', 'Delhi');
```
| name | city |
|---|---|
| Rahul | Chennai |
| Sneha | Mumbai |

### Example 3 — IN with a subquery (a list built by another query)
**Question:** Which students are in the CSE department? (We know the name, not the id.)
```sql
SELECT name FROM students
WHERE department_id IN (SELECT department_id FROM departments WHERE department_name = 'CSE');
```
**Output:** Aditi, Veeraj, Sneha, Meera

**Why:** the inner query returns `1`, so this becomes `department_id IN (1)`.

### Example 4 — the NOT IN + NULL trap (a very common interview question)
**Question:** Which students are NOT in department 1? (Expected answer: Rahul, Kiran.)

First, with a clean list:
```sql
SELECT name FROM students WHERE department_id NOT IN (1);
```
**Output:** Rahul, Kiran  ✔

Now the same query, but the list also contains a `NULL`:
```sql
SELECT name FROM students WHERE department_id NOT IN (1, NULL);
```
**Output:** *(0 rows)* ✘

**Why:** for Rahul, `NOT IN (1, NULL)` means `2 <> 1 AND 2 <> NULL`. That is `TRUE AND UNKNOWN = UNKNOWN`, so he is dropped. **One NULL in the list kills every row.**

**Where this happens in real life:** `NOT IN (SELECT some_column ...)` where that column has even one NULL. The query worked for months, then one NULL row arrives and a report goes empty.

**Safe version — `NOT EXISTS`** (the usual interview answer; fully covered in the Subqueries file):
```sql
-- Question: students who are NOT in the CSE department
SELECT name FROM students s
WHERE NOT EXISTS (
    SELECT 1 FROM departments d
    WHERE d.department_id = s.department_id AND d.department_name = 'CSE'
);
```
**Output:** Rahul, Kiran

**Why:** `NOT EXISTS` only asks "is there a matching row?" (yes or no). It never compares against NULL, so a NULL cannot break it. The other fix is to add `WHERE some_column IS NOT NULL` inside the subquery.

> 💼 **At work:** treat `NOT IN (subquery)` as a warning sign. Use `NOT EXISTS`, or make sure the subquery column can never be NULL.

---

## 3. BETWEEN — range filtering

**Idea:** `BETWEEN a AND b` means "from a to b, **including both a and b**".

```sql
SELECT columns FROM table_name WHERE column BETWEEN value1 AND value2;
SELECT columns FROM table_name WHERE column NOT BETWEEN value1 AND value2;
```

### Example 1 — numbers
**Question:** Which students scored from 70 to 90?
```sql
SELECT name, marks FROM students WHERE marks BETWEEN 70 AND 90;
```
| name | marks |
|---|---|
| Rahul | 78.20 |
| Veeraj | 88.00 |

**Why:** it is a shortcut for `marks >= 70 AND marks <= 90`.

### Example 2 — proving both ends are included
**Question:** Which students scored from 60 to 78.20? (Kiran has exactly 60.00 and Rahul has exactly 78.20.)
```sql
SELECT name, marks FROM students WHERE marks BETWEEN 60 AND 78.20;
```
| name | marks |
|---|---|
| Rahul | 78.20 |
| Kiran | 60.00 |

**Why:** both boundary values are inside the range.

### Example 3 — dates
**Question:** Who was admitted in June 2023?
```sql
SELECT name, admission_date FROM students
WHERE admission_date BETWEEN '2023-06-01' AND '2023-06-30';
```
| name | admission_date |
|---|---|
| Aditi | 2023-06-01 |
| Rahul | 2023-06-03 |
| Sneha | 2023-06-01 |
| Meera | 2023-06-01 |

**Why:** Veeraj (2022) is a year early. Kiran (July 2023) is a month late.

> **Real-life tip:** this works here because `admission_date` is a `DATE`. For a `DATETIME` column, `BETWEEN ... AND '2023-06-30'` stops at midnight and misses the rest of June 30. Safer: `>= '2023-06-01' AND < '2023-07-01'`.

### Example 4 — NOT BETWEEN
**Question:** Which students are outside the 70–90 band?
```sql
SELECT name, marks FROM students WHERE marks NOT BETWEEN 70 AND 90;
```
| name | marks |
|---|---|
| Aditi | 91.50 |
| Sneha | 95.75 |
| Kiran | 60.00 |

**Why:** Meera is missing because `NULL NOT BETWEEN 70 AND 90` is UNKNOWN.

### Rules to remember
- Both ends are included.
- Reversed bounds give **no error and no rows**: `marks BETWEEN 90 AND 70` returns an empty result. Always write the smaller value first.
- Works on numbers, dates and text (`name BETWEEN 'A' AND 'M'`).

---

## 4. LIKE — pattern matching on text

**Idea:** search for text that "looks like" a pattern. Two special symbols:

| Symbol | Meaning | Example |
|---|---|---|
| `%` | any number of characters (even zero) | `'A%'` = starts with A |
| `_` | exactly one character | `'R____'` = R + 4 more = 5 letters |

```sql
SELECT columns FROM table_name WHERE column LIKE 'pattern';
SELECT columns FROM table_name WHERE column NOT LIKE 'pattern';
```

### Example 1 — starts with
**Question:** Which names start with A?
```sql
SELECT name FROM students WHERE name LIKE 'A%';
```
**Output:** Aditi

### Example 2 — ends with
**Question:** Which names end with the letter a?
```sql
SELECT name FROM students WHERE name LIKE '%a';
```
**Output:** Sneha, Meera

**Why:** Aditi ends with **i**, so she does not match. Only the letter `a` counts here (Section 5 shows how to match "any vowel").

### Example 3 — contains
**Question:** Which names contain "ee" anywhere?
```sql
SELECT name FROM students WHERE name LIKE '%ee%';
```
**Output:** Veeraj, Meera

**Why:** V-**ee**-raj and M-**ee**-ra. The `%` on both sides allows anything before and after.

### Example 4 — exact length with `_`
**Question:** Which names are exactly 5 letters long and start with R?
```sql
SELECT name FROM students WHERE name LIKE 'R____';   -- R + four underscores
```
**Output:** Rahul

### Example 5 — real-life use: filtering by email domain
**Question:** Which students have a college email address?
```sql
SELECT name, email FROM students WHERE email LIKE '%@college.edu';
```
| name | email |
|---|---|
| Aditi | aditi@college.edu |
| Rahul | rahul@college.edu |
| Veeraj | veeraj@college.edu |
| Sneha | sneha@college.edu |

### Example 6 — NOT LIKE and the NULL trap
**Question:** Which students do NOT have a college email address?
```sql
SELECT name FROM students WHERE email NOT LIKE '%@college.edu';
```
**Output:** Kiran

**Why:** Meera has no email at all, and `NULL NOT LIKE ...` is UNKNOWN, so she is dropped. If you want her too, say so:
```sql
WHERE email IS NULL OR email NOT LIKE '%@college.edu'   -- gives Kiran, Meera
```

### Rules to remember
- LIKE ignores upper/lower case by default in MySQL (`'a%'` and `'A%'` give the same rows). For an exact-case match, use `LIKE BINARY 'A%'`.
- To search for a real `%` or `_`, put a backslash before it: `LIKE '50\%'`.
- 🎯 A pattern that **starts** with `%` (like `'%ee%'`) cannot use an index, so MySQL checks every row. `'A%'` can use an index.

> 💼 **At work:** on a table with millions of rows, a search box built on `LIKE '%text%'` gets slow. Common fixes are "starts with" matching (`'text%'`) where the product allows it, or a `FULLTEXT` index for real word search.

---

## 5. REGEXP — when LIKE is not enough

**Idea:** `LIKE` has only two symbols. `REGEXP` (regular expressions) can say things like "starts with A **or** R" or "ends with any vowel".

```sql
SELECT columns FROM table_name WHERE column REGEXP 'pattern';
SELECT columns FROM table_name WHERE column NOT REGEXP 'pattern';   -- RLIKE is another name for REGEXP
```

**Symbols you need (these cover most real work):**

| Symbol | Meaning | Example |
|---|---|---|
| `^` | start of text | `'^A'` = starts with A |
| `$` | end of text | `'a$'` = ends with a |
| `.` | any one character | `'a.i'` matches "adi" |
| `[ ]` | any one character from the set | `'[AR]'` = an A or an R |
| `[^ ]` | any one character NOT in the set | `'[^aeiou]'` = a non-vowel |
| `\|` | OR | `'Rahul\|Kiran'` = either name |
| `( )` | group parts together | `'(gmail\|yahoo)'` |
| `{n}` | exactly n times | `'.{5}'` = any 5 characters |
| `\\.` | a real dot (a plain `.` means "any character") | `'\\.com'` |

### Example 1 — starts with A or R
**Question:** Which names start with A or R?
```sql
SELECT name FROM students WHERE name REGEXP '^[AR]';
```
**Output:** Aditi, Rahul

**Why:** `[AR]` means "one letter, either A or R". With LIKE you would need `name LIKE 'A%' OR name LIKE 'R%'`.

### Example 2 — ends with any vowel
**Question:** Which names end with a vowel?
```sql
SELECT name FROM students WHERE name REGEXP '[aeiou]$';
```
**Output:** Aditi, Sneha, Meera

**Why:** this is wider than Section 4 Example 2, which only found names ending in the letter `a`. Aditi ends in `i`, and now she is caught.

### Example 3 — exact length
**Question:** Which names are exactly 5 letters long?
```sql
SELECT name FROM students WHERE name REGEXP '^.{5}$';
```
**Output:** Aditi, Rahul, Sneha, Kiran, Meera

**Why:** `^` and `$` pin both ends. `.{5}` is "any character, 5 times". Veeraj has 6 letters, so he is out.

### Example 4 — one of several options, with a real dot
**Question:** Which students use a Gmail or Yahoo address?
```sql
SELECT name, email FROM students WHERE email REGEXP '@(gmail|yahoo)\\.com$';
```
| name | email |
|---|---|
| Kiran | kiran@gmail.com |

**Why:** `(gmail|yahoo)` allows either word. `\\.` is a real dot. (In a MySQL string you type two backslashes to send one to the regex engine.)

### Example 5 — case matters?
**Question:** Which names start with a **lowercase** a?
```sql
SELECT name FROM students WHERE name REGEXP '^a';              -- Aditi  (case ignored by default)
SELECT name FROM students WHERE REGEXP_LIKE(name, '^a', 'c');  -- (0 rows)  'c' = case-sensitive
```
**Why:** by default REGEXP ignores case, just like LIKE. Add the `'c'` option to `REGEXP_LIKE` when case must match.

### LIKE vs REGEXP

| LIKE | REGEXP |
|---|---|
| LIKE understands only `%` and `_`, so it is simple and easy to read for "starts with", "ends with" and "contains". | REGEXP understands full patterns such as `^`, `$`, `[ ]`, `\|` and `{n}`, so it can say things LIKE cannot. |
| LIKE can use an index when the pattern does not start with `%`. | REGEXP almost never uses an index, so MySQL checks every row. |
| Use LIKE first for simple searches. | Use REGEXP only when LIKE cannot express the pattern. |

---

## 6. 🎯 IS NULL and IS NOT NULL

**Idea:** to test for "unknown", use `IS NULL`. Never use `= NULL`.

```sql
SELECT columns FROM table_name WHERE column IS NULL;
SELECT columns FROM table_name WHERE column IS NOT NULL;
```

### Example 1 — find the missing values
**Question:** Whose marks have not been entered yet?
```sql
SELECT name FROM students WHERE marks IS NULL;
```
**Output:** Meera

### Example 2 — the mistake everyone makes once
**Question:** What happens if we write the same thing with `=`?
```sql
SELECT name FROM students WHERE marks = NULL;
```
**Output:** *(0 rows)*

**Why:** `marks = NULL` is UNKNOWN for every row, so nothing is TRUE. `<> NULL` fails in the same way. Use `IS NULL` / `IS NOT NULL`.

### Example 3 — several NULL checks
**Question:** Which students are missing their age or their email?
```sql
SELECT name FROM students WHERE age IS NULL OR email IS NULL;
```
**Output:** Meera

### Example 4 — NULL-safe equals `<=>` (MySQL only)
**Question:** Can `NULL = NULL` ever be true?
```sql
SELECT NULL = NULL, NULL <=> NULL, 1 <=> 1;
```
| `NULL = NULL` | `NULL <=> NULL` | `1 <=> 1` |
|---|---|---|
| NULL | 1 | 1 |

**Why:** plain `=` gives UNKNOWN when either side is NULL. `<=>` treats two NULLs as equal. So `marks <=> NULL` works the same as `marks IS NULL`.

### Example 5 — NULL and counting
**Question:** How many students are there, and how many have marks?
```sql
SELECT COUNT(*) AS total_students, COUNT(marks) AS students_with_marks FROM students;
```
| total_students | students_with_marks |
|---:|---:|
| 6 | 5 |

**Why:** `COUNT(*)` counts rows. `COUNT(column)` counts only rows where that column is not NULL.

### Example 6 — 💼 showing a default instead of NULL in a report
**Question:** Show every student's marks, but print 0 where marks are missing.
```sql
SELECT name, COALESCE(marks, 0) AS marks_or_zero FROM students;
```
| name | marks_or_zero |
|---|---:|
| Aditi | 91.50 |
| Rahul | 78.20 |
| Veeraj | 88.00 |
| Sneha | 95.75 |
| Kiran | 60.00 |
| Meera | 0.00 |

**Why:** `COALESCE(a, b, ...)` returns the first value that is not NULL. This changes only what you **see**. The stored value is still NULL.

> 💼 **At work:** decide on purpose what a missing value means. "Not graded yet" is different from "scored 0". Do not hide that difference with a default unless the report really needs it.

---

## 7. 🎯 CASE — if / else inside a query

**Idea:** CASE lets SQL choose a value per row, like `if / else if / else`. It checks the `WHEN`s **from top to bottom and stops at the first match**. If nothing matches and there is no `ELSE`, the result is `NULL`.

```sql
-- Simple CASE: compare ONE column to exact values
CASE column
    WHEN value1 THEN result1
    WHEN value2 THEN result2
    ELSE default_result
END

-- Searched CASE: each WHEN is its own condition (use this one most often)
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE default_result
END
```

### Example 1 — simple CASE: id to label
**Question:** Show each student with a readable department name instead of 1 or 2.
```sql
SELECT name,
       CASE department_id
           WHEN 1 THEN 'CSE'
           WHEN 2 THEN 'ECE'
           ELSE 'Other'
       END AS department_label
FROM students;
```
| name | department_label |
|---|---|
| Aditi | CSE |
| Rahul | ECE |
| Veeraj | CSE |
| Sneha | CSE |
| Kiran | ECE |
| Meera | CSE |

### Example 2 — searched CASE: marks to grade
**Question:** Give each student a grade: A (90+), B (75+), C (60+), otherwise D. Show "Not Graded" if marks are missing.
```sql
SELECT name, marks,
       CASE
           WHEN marks IS NULL THEN 'Not Graded'
           WHEN marks >= 90   THEN 'A'
           WHEN marks >= 75   THEN 'B'
           WHEN marks >= 60   THEN 'C'
           ELSE 'D'
       END AS grade
FROM students;
```
| name | marks | grade |
|---|---|---|
| Aditi | 91.50 | A |
| Rahul | 78.20 | B |
| Veeraj | 88.00 | B |
| Sneha | 95.75 | A |
| Kiran | 60.00 | C |
| Meera | NULL | Not Graded |

**Why:** the `IS NULL` check comes first so Meera never reaches the number checks.

### Example 3 — order matters (a common mistake)
**Question:** What if the *lowest* grade check is written first?
```sql
SELECT name,
       CASE
           WHEN marks >= 60 THEN 'C'
           WHEN marks >= 75 THEN 'B'
           WHEN marks >= 90 THEN 'A'
           ELSE 'D'
       END AS grade
FROM students;
```
**Output:** all five graded students get `C` (Aditi with 91.50 as well), and Meera gets `D`.

**Why:** `91.50 >= 60` is already TRUE on the first line, so CASE stops there. **Write the strictest condition first.** Meera falls to `ELSE` because her `marks >= 60` is UNKNOWN.

### Example 4 — CASE inside ORDER BY: your own sort order
**Question:** List students with Hyderabad first, then Chennai, then every other city. Inside each group, sort by name.
```sql
SELECT name, city FROM students
ORDER BY CASE city
             WHEN 'Hyderabad' THEN 1
             WHEN 'Chennai'   THEN 2
             ELSE 3
         END,
         name;
```
| name | city |
|---|---|
| Aditi | Hyderabad |
| Meera | Hyderabad |
| Veeraj | Hyderabad |
| Rahul | Chennai |
| Kiran | Delhi |
| Sneha | Mumbai |

**Why:** CASE turns each city into a sort key (1, 2 or 3). `, name` sorts inside each group. Without it, the order inside a group is not guaranteed.

### Example 5 — CASE + SUM: count different groups in one query
**Question:** In one query, how many students got an A, how many scored below 90, and how many have no marks?
```sql
SELECT
    SUM(CASE WHEN marks >= 90      THEN 1 ELSE 0 END) AS a_grade_count,
    SUM(CASE WHEN marks < 90       THEN 1 ELSE 0 END) AS below_a_count,
    SUM(CASE WHEN marks IS NULL    THEN 1 ELSE 0 END) AS not_graded_count
FROM students;
```
| a_grade_count | below_a_count | not_graded_count |
|---:|---:|---:|
| 2 | 3 | 1 |

**Why:** each CASE gives 1 for a matching row and 0 for the rest, and `SUM` adds them up. 2 + 3 + 1 = 6 students. You will use this "conditional counting" pattern again and again in the Aggregate Functions file.

---

## 8. 💼 Writing filters that run fast

**Idea:** an index works like the index at the back of a book. It lets MySQL jump straight to the matching rows. But if you **wrap the column** in a function or maths, MySQL cannot use the index and must check every row. **Keep the bare column on the left, and do the work on the right.**

*(This only matters when the column actually has an index. On a 6-row table you will not feel it, but on millions of rows it is the difference between milliseconds and minutes. Put `EXPLAIN` before a query to see whether MySQL plans to use an index.)*

### Example 1 — dates
**Question:** Who was admitted in 2023?

Slow — the function runs on every row:
```sql
SELECT name FROM students WHERE YEAR(admission_date) = 2023;
```
Fast — a plain range on the bare column:
```sql
SELECT name FROM students
WHERE admission_date >= '2023-01-01' AND admission_date < '2024-01-01';
```
**Output (both):** Aditi, Rahul, Sneha, Kiran, Meera

**Why:** same rows, but the second query lets MySQL jump to the 2023 section of the index. The `< '2024-01-01'` end also stays correct for `DATETIME` columns (see the BETWEEN tip in Section 3).

### Example 2 — maths on the column
**Question:** Which students would pass 95 after a 5-mark bonus?

Slow: `WHERE marks + 5 > 95`
Fast: `WHERE marks > 90`

**Output (both):** Aditi, Sneha

**Why:** move the maths to the other side, so the column stays untouched.

### Quick guide

| Slow habit | Better habit |
|---|---|
| `WHERE YEAR(date_col) = 2023` runs a function on every row, so the index on `date_col` is ignored. | Use a range: `date_col >= '2023-01-01' AND date_col < '2024-01-01'`. |
| `WHERE col + 5 > 95` does maths on the column. | Move the maths to the value side: `col > 90`. |
| `LIKE '%text'` or `LIKE '%text%'` starts with a wildcard, so no index can be used. | Use `LIKE 'text%'` when "starts with" is enough, or a `FULLTEXT` index for word search. |
| `REGEXP` is used for a simple "starts with" check. | Use `LIKE 'A%'` for simple cases and keep REGEXP for patterns LIKE cannot express. |
| `NOT IN (subquery)` is slow on big lists and breaks on NULL. | Use `NOT EXISTS`. |

---

## 9. Everything together

**Question:** From students living in a city that starts with H or C, admitted in 2023, who already have marks: show name, marks, city and a status ("Excellent" for 90+, "Needs Improvement" otherwise). Highest marks first.

```sql
SELECT name, marks, city,
       CASE
           WHEN marks >= 90 THEN 'Excellent'
           ELSE 'Needs Improvement'
       END AS status
FROM students
WHERE (city LIKE 'H%' OR city LIKE 'C%')
  AND admission_date BETWEEN '2023-01-01' AND '2023-12-31'
  AND marks IS NOT NULL
ORDER BY marks DESC;
```
| name | marks | city | status |
|---|---|---|---|
| Aditi | 91.50 | Hyderabad | Excellent |
| Rahul | 78.20 | Chennai | Needs Improvement |

**How the rows shrink, one filter at a time:**

| Filter | Who is left | Who was dropped |
|---|---|---|
| (start) | all 6 students | — |
| `city LIKE 'H%' OR city LIKE 'C%'` | Aditi, Rahul, Veeraj, Meera | Sneha (Mumbai), Kiran (Delhi) |
| `admission_date BETWEEN '2023-01-01' AND '2023-12-31'` | Aditi, Rahul, Meera | Veeraj (admitted 2022) |
| `marks IS NOT NULL` | Aditi, Rahul | Meera (no marks) |
| `ORDER BY marks DESC` | Aditi, Rahul | (only changes the order) |

---

## 10. 🎯 Interview drill — "What does this return?"

Interviewers love these. Work out the answer on paper first, then open the answer.

**D1.** `SELECT COUNT(*) FROM students WHERE marks <> 88;`
**D2.** `SELECT name FROM students WHERE marks > 80 OR marks <= 80;` — how many rows: 5 or 6?
**D3.** `SELECT name FROM students WHERE NOT (age = 17);`
**D4.** `SELECT name FROM students WHERE age IN (16, NULL);`
**D5.** `SELECT name FROM students WHERE marks BETWEEN 90 AND 70;`

<details>
<summary>Answers</summary>

| # | Answer | Why |
|---|---|---|
| D1 | **4** | Aditi, Rahul, Sneha, Kiran. Veeraj has exactly 88, and Meera's NULL gives UNKNOWN, so both are dropped. |
| D2 | **5 rows** (not 6) | It looks like "every possible value", but Meera's `marks` is NULL, so both sides are UNKNOWN and she never appears. |
| D3 | **Rahul, Veeraj, Kiran** | Meera's `NOT (NULL = 17)` is UNKNOWN, so she is dropped. |
| D4 | **Rahul, Kiran** | `IN` still matches the real value 16. The NULL in the list only hurts `NOT IN`. |
| D5 | **0 rows** | The bounds are reversed. There is no error, only an empty result. |

</details>

---

## 11. Practice — try before you look

**Q1.** Students who do **not** live in Hyderabad and scored above 75.
**Q2.** Students whose name has exactly 6 letters (use LIKE).
**Q3.** Students with **no** email or a non-college email.
**Q4.** Students admitted in June 2023 who do **not** live in Hyderabad.

<details>
<summary>Answers</summary>

```sql
-- Q1  → Rahul, Sneha
SELECT name FROM students WHERE city <> 'Hyderabad' AND marks > 75;

-- Q2  → Veeraj
SELECT name FROM students WHERE name LIKE '______';   -- 6 underscores

-- Q3  → Kiran, Meera
SELECT name FROM students WHERE email IS NULL OR email NOT LIKE '%@college.edu';

-- Q4  → Rahul, Sneha
SELECT name FROM students
WHERE admission_date BETWEEN '2023-06-01' AND '2023-06-30' AND city <> 'Hyderabad';
```
</details>

---

## 🧠 Quick Revision

- **NULL** = unknown. Comparing with it gives UNKNOWN, and `WHERE` keeps only TRUE. Use `IS NULL` / `IS NOT NULL`.
- **AND / OR / NOT** — `NOT` first, then `AND`, then `OR`. Use brackets whenever you mix AND and OR.
- **IN / NOT IN** — shorter than many ORs. One `NULL` in a `NOT IN` list returns zero rows.
- **BETWEEN** — includes both ends. Smaller value first, or you get nothing.
- **LIKE** — `%` = any length, `_` = one character. Case-insensitive by default. A leading `%` is slow.
- **REGEXP** — full patterns (`^ $ [ ] | { }`). Use it only when LIKE cannot do the job.
- **CASE** — first matching `WHEN` wins, so put the strictest condition first. No `ELSE` means `NULL`. `SUM(CASE ...)` counts groups in one query.
- **Speed** — keep the column bare on the left (`date_col >= ...`, not `YEAR(date_col) = ...`). Avoid a leading `%` in LIKE. Prefer `NOT EXISTS` to `NOT IN (subquery)`.
- **Habit** — "`a OR NOT a`" does not cover every row when `a` can be NULL. Always ask: "what happens to the NULL rows?"

---

## 📝 Interview Q&A

**Q: What is the order of AND, OR, NOT?**
`NOT` first, then `AND`, then `OR`. Use brackets to be safe. (Section 1, Example 4.)

**Q: What does `WHERE a = 1 OR a = 2 AND b > 5` mean? How do you write "a is 1 or 2, and b > 5"?**
It means `a = 1 OR (a = 2 AND b > 5)`. For the second meaning write `WHERE (a = 1 OR a = 2) AND b > 5`.

**Q: Why can `NOT IN` return zero rows?**
If the list has a `NULL`, each comparison `x <> NULL` is UNKNOWN, so no row can be TRUE. Use `NOT EXISTS` or remove NULLs from the list. (Section 2, Example 4.)

**Q: Is BETWEEN inclusive? What if the bounds are reversed?**
Inclusive on both ends. Reversed bounds (`BETWEEN 90 AND 70`) return no rows and no error.

**Q: Difference between `%` and `_`?**
`%` matches any number of characters (including none). `_` matches exactly one.

**Q: Why is a leading `%` in LIKE slow?**
MySQL cannot use an index to jump to a starting point, so it reads every row.

**Q: Is LIKE case-sensitive in MySQL?**
Not by default. Use `LIKE BINARY` for case-sensitive matching.

**Q: When do you use REGEXP instead of LIKE?**
When you need "A or R", "any vowel", "exactly n characters" and similar. For simple searches, LIKE is easier and can use an index.

**Q: Why does `WHERE column = NULL` return nothing?**
`= NULL` is always UNKNOWN. Use `IS NULL`.

**Q: Why is `WHERE YEAR(order_date) = 2023` slow, and how do you fix it?**
The function runs on every row and stops MySQL from using the index on `order_date`. Use a range instead: `order_date >= '2023-01-01' AND order_date < '2024-01-01'`. (Section 8.)

**Q: `NOT IN` or `NOT EXISTS` — which do you pick and why?**
`NOT EXISTS`. A single NULL in the `NOT IN` list makes the whole condition UNKNOWN and returns nothing, while `NOT EXISTS` is not affected by NULLs. (Section 2, Example 4.)

**Q: `WHERE marks > 80 OR marks <= 80` — does it return every row?**
No. Rows where `marks` is NULL are dropped, because both checks are UNKNOWN. (Section 10, D2.)

**Q: What is the difference between `COUNT(*)` and `COUNT(column)`?**
`COUNT(*)` counts all rows. `COUNT(column)` skips rows where the column is NULL. (Section 6, Example 5.)

**Q: How do you show a default value in place of NULL?**
`COALESCE(column, default)` returns the first non-NULL value. It changes only the output, not the stored data. (Section 6, Example 6.)

**Q: What does `<=>` do?**
It is MySQL's NULL-safe equals: `NULL <=> NULL` is TRUE, while `NULL = NULL` is UNKNOWN.

**Q: Simple CASE vs searched CASE?**
Simple CASE compares one column to exact values. Searched CASE has a separate condition in each `WHEN`, so it can handle ranges.

**Q: What if no WHEN matches and there is no ELSE?**
The result is `NULL`.

**Q: How do you count several groups in one query?**
`SUM(CASE WHEN condition THEN 1 ELSE 0 END)` once per group. (Section 7, Example 5.)

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Operators, Pattern Matching, Regular Expressions, CASE — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks SQL Tutorial — https://www.geeksforgeeks.org/sql-tutorial/
