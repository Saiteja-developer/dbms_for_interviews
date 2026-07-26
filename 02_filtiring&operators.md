# 02 — Filtering & Operators

> DB used: `college_db` (`departments`, `students`), continuing from File 01.
> We extend `students` with two more columns here so LIKE/REGEXP/BETWEEN have realistic data to filter on.
> Every example below is numbered, and its exact output (computed against the working data in Section 0) is shown right after it — so you can check your own understanding against a real result, not just the query text.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Extending the schema for this file

```sql
ALTER TABLE students ADD email VARCHAR(100);
ALTER TABLE students ADD admission_date DATE;
```

```sql
UPDATE students SET email = 'aditi@college.edu', admission_date = '2023-06-01' WHERE student_id = 1;
UPDATE students SET email = 'rahul@college.edu', admission_date = '2023-06-03' WHERE student_id = 2;
UPDATE students SET email = 'veeraj@college.edu', admission_date = '2022-06-05' WHERE student_id = 3;

INSERT INTO students (name, age, department_id, marks, city, email, admission_date)
VALUES
  ('Sneha', 17, 1, 95.75, 'Mumbai', 'sneha@college.edu', '2023-06-01'),
  ('Kiran', 16, 2, 60.00, 'Delhi',  'kiran@gmail.com',   '2023-07-10'),
  ('Meera', NULL, 1, NULL, 'Hyderabad', NULL, '2023-06-01');
```

**Working data for this entire file** — every output below is computed directly from this table:

| student_id | name | age | department_id | marks | city | email | admission_date |
|-----------:|------|----|----------------|-------|------|-------|-----------------|
| 1 | Aditi | 17 | 1 | 91.50 | Hyderabad | aditi@college.edu | 2023-06-01 |
| 2 | Rahul | 16 | 2 | 78.20 | Chennai | rahul@college.edu | 2023-06-03 |
| 3 | Veeraj | 18 | 1 | 88.00 | Hyderabad | veeraj@college.edu | 2022-06-05 |
| 4 | Sneha | 17 | 1 | 95.75 | Mumbai | sneha@college.edu | 2023-06-01 |
| 5 | Kiran | 16 | 2 | 60.00 | Delhi | kiran@gmail.com | 2023-07-10 |
| 6 | Meera | NULL | 1 | NULL | Hyderabad | NULL | 2023-06-01 |

`departments`: (1, CSE), (2, ECE)

---

## 1. Logical Operators — AND, OR, NOT

### 1.1 Syntax
```sql
SELECT columns FROM table_name WHERE condition1 AND condition2;
SELECT columns FROM table_name WHERE condition1 OR condition2;
SELECT columns FROM table_name WHERE NOT condition;
```

### 1.2 Examples

**Example 1 — both conditions must be true:**
```sql
SELECT name, marks FROM students WHERE department_id = 1 AND marks > 85;
```
**Output:**
| name | marks |
|------|-------|
| Aditi | 91.50 |
| Veeraj | 88.00 |
| Sneha | 95.75 |
*(Meera is dept 1 too, but her `marks` is NULL, and `NULL > 85` is unknown, not TRUE — so she's excluded.)*

**Example 2 — either condition can be true:**
```sql
SELECT name, city FROM students WHERE city = 'Delhi' OR city = 'Chennai';
```
**Output:**
| name | city |
|------|------|
| Rahul | Chennai |
| Kiran | Delhi |

**Example 3 — negation:**
```sql
SELECT name FROM students WHERE NOT department_id = 2;
```
**Output:** Aditi, Veeraj, Sneha, Meera *(everyone NOT in department 2, i.e. everyone in department 1)*

**Example 4 — combining all three:**
```sql
SELECT name, marks FROM students
WHERE department_id = 1 AND (marks > 90 OR city = 'Hyderabad');
```
**Output:**
| name | marks |
|------|-------|
| Aditi | 91.50 |
| Veeraj | 88.00 |
| Sneha | 95.75 |
| Meera | NULL |
*(Meera qualifies through `city = 'Hyderabad'` being TRUE, even though `marks > 90` is unknown for her — one TRUE side is enough for OR.)*

**Example 5 — NOT with a more complex condition:**
```sql
SELECT name FROM students WHERE NOT (marks > 80 AND department_id = 1);
```
**Output:** Rahul, Kiran
*(Aditi/Veeraj/Sneha are excluded because the inner condition IS true for them, so NOT makes it false. Meera is also excluded — her inner condition evaluates to NULL, and NOT NULL is still NULL, not TRUE.)*

**Example 6 — three ANDs chained:**
```sql
SELECT name FROM students
WHERE department_id = 1 AND marks > 80 AND city = 'Hyderabad';
```
**Output:** Aditi, Veeraj
*(Sneha fails on city = Mumbai; Meera fails on marks being NULL.)*

**Example 7 — mixing AND/OR across three conditions:**
```sql
SELECT name FROM students
WHERE (department_id = 1 OR department_id = 2) AND marks IS NOT NULL;
```
**Output:** Aditi, Rahul, Veeraj, Sneha, Kiran *(everyone except Meera, whose marks is NULL)*

### 1.3 Operator precedence — the classic gotcha
- `NOT` binds tightest, then `AND`, then `OR` binds loosest.
- `WHERE department_id = 1 OR department_id = 2 AND marks > 90` really means `WHERE department_id = 1 OR (department_id = 2 AND marks > 90)` — **not** what most people expect at first glance.
- **Always use parentheses** when mixing AND/OR in real queries — Example 4 and Example 7 above both rely on explicit parentheses for exactly this reason; don't rely on memorized precedence.

### 1.4 Interview questions
- What is operator precedence between AND, OR, NOT?
- Rewrite `WHERE a = 1 OR a = 2 AND b > 5` to make the intended logic explicit.

---

## 2. IN and NOT IN — matching against a list

### 2.1 Syntax
```sql
SELECT columns FROM table_name WHERE column IN (value1, value2, ...);
SELECT columns FROM table_name WHERE column NOT IN (value1, value2, ...);
SELECT columns FROM table_name WHERE column IN (SELECT column FROM other_table WHERE condition);
```

### 2.2 Examples

**Example 1 — instead of `city = 'Delhi' OR city = 'Chennai' OR city = 'Mumbai'`:**
```sql
SELECT name, city FROM students WHERE city IN ('Delhi', 'Chennai', 'Mumbai');
```
**Output:**
| name | city |
|------|------|
| Rahul | Chennai |
| Sneha | Mumbai |
| Kiran | Delhi |

**Example 2 — excluding specific values:**
```sql
SELECT name, city FROM students WHERE city NOT IN ('Hyderabad', 'Delhi');
```
**Output:**
| name | city |
|------|------|
| Rahul | Chennai |
| Sneha | Mumbai |
*(Everyone in Hyderabad — Aditi, Veeraj, Meera — and Kiran in Delhi are excluded.)*

**Example 3 — IN with numbers:**
```sql
SELECT name FROM students WHERE department_id IN (1, 2);
```
**Output:** Aditi, Rahul, Veeraj, Sneha, Kiran, Meera *(all 6 rows — every student is in dept 1 or 2)*

**Example 4 — IN driven by a subquery (a list built dynamically):**
```sql
SELECT name FROM students
WHERE department_id IN (SELECT department_id FROM departments WHERE department_name = 'CSE');
```
**Output:** Aditi, Veeraj, Sneha, Meera
*(The subquery resolves to `department_id = 1` since that's CSE — this is just the dept-1 students.)*

### 2.3 Gotcha — NOT IN with NULLs (very common interview trap)

**Example 5:**
```sql
-- If the list itself contains a NULL, this returns ZERO rows —
-- not "students not in departments 1 or 2" as you'd expect.
SELECT name FROM students WHERE department_id NOT IN (1, 2, NULL);
```
**Output:** *(0 rows — empty result set, even though every student's `department_id` is genuinely 1 or 2 and none of them are literally NULL)*
- `NOT IN` internally compares against every item using `<>`; comparing anything to `NULL` gives `UNKNOWN`, not `TRUE`, which silently breaks the whole condition for every row.
- Safer alternative when NULLs might be present: use `NOT EXISTS` (covered in the Subqueries file) instead of `NOT IN`.

### 2.4 Interview questions
- Why can `NOT IN` silently return zero rows if the list contains a NULL? *(See Example 5 above.)*
- How is `IN (...)` different from chaining multiple `OR` conditions? *(Same result, cleaner syntax — and MySQL can optimize IN better in many cases.)*

---

## 3. BETWEEN and NOT BETWEEN — range filtering

### 3.1 Syntax
```sql
SELECT columns FROM table_name WHERE column BETWEEN value1 AND value2;
SELECT columns FROM table_name WHERE column NOT BETWEEN value1 AND value2;
```

### 3.2 Examples

**Example 1 — numeric range (both endpoints INCLUDED):**
```sql
SELECT name, marks FROM students WHERE marks BETWEEN 70 AND 90;
```
**Output:**
| name | marks |
|------|-------|
| Rahul | 78.20 |
| Veeraj | 88.00 |

**Example 2 — same thing written with comparison operators, for comparison:**
```sql
SELECT name, marks FROM students WHERE marks >= 70 AND marks <= 90;
```
**Output:** identical to Example 1 — Rahul (78.20), Veeraj (88.00). This is exactly what BETWEEN expands to internally.

**Example 3 — date range, students admitted in June 2023:**
```sql
SELECT name, admission_date FROM students
WHERE admission_date BETWEEN '2023-06-01' AND '2023-06-30';
```
**Output:**
| name | admission_date |
|------|------------------|
| Aditi | 2023-06-01 |
| Rahul | 2023-06-03 |
| Sneha | 2023-06-01 |
| Meera | 2023-06-01 |
*(Veeraj is excluded — admitted 2022-06-05, a year too early. Kiran is excluded — admitted 2023-07-10, in July.)*

**Example 4 — NOT BETWEEN, students outside the "average" band:**
```sql
SELECT name, marks FROM students WHERE marks NOT BETWEEN 70 AND 90;
```
**Output:**
| name | marks |
|------|-------|
| Aditi | 91.50 |
| Sneha | 95.75 |
| Kiran | 60.00 |
*(Meera is excluded too — `NULL NOT BETWEEN ...` is unknown, not TRUE, same NULL logic as everywhere else.)*

**Example 5 — BETWEEN on an ID range:**
```sql
SELECT name FROM students WHERE student_id BETWEEN 2 AND 4;
```
**Output:** Rahul, Veeraj, Sneha *(student_id 2, 3, 4)*

### 3.3 Points to remember
- BETWEEN is **inclusive** on both ends — Example 1 includes both 70 and 90 as valid boundary values, though no row happens to land exactly on them here.
- Works on numbers (Examples 1-2), dates (Example 3), and even strings (alphabetical range) — e.g. `WHERE name BETWEEN 'A' AND 'M'`.
- `value1` must be less than or equal to `value2`; if reversed (`BETWEEN 90 AND 70`), it silently returns zero rows instead of erroring.

### 3.4 Interview questions
- Is BETWEEN inclusive or exclusive of its endpoints?
- What happens if you write `BETWEEN 90 AND 70` (values reversed)?

---

## 4. LIKE and NOT LIKE — pattern matching

### 4.1 Syntax
```sql
SELECT columns FROM table_name WHERE column LIKE 'pattern';
SELECT columns FROM table_name WHERE column NOT LIKE 'pattern';
```

### 4.2 Wildcards
| Wildcard | Meaning |
|----------|---------|
| `%` | Any sequence of zero or more characters |
| `_` | Exactly one character |

### 4.3 Examples

**Example 1 — starts with 'A':**
```sql
SELECT name FROM students WHERE name LIKE 'A%';
```
**Output:** Aditi

**Example 2 — ends with 'a':**
```sql
SELECT name FROM students WHERE name LIKE '%a';
```
**Output:** Sneha, Meera *(both names literally end in the letter "a" — note this is stricter than "ends in a vowel," which Section 5's REGEXP example covers)*

**Example 3 — contains 'ee' anywhere:**
```sql
SELECT name FROM students WHERE name LIKE '%ee%';
```
**Output:** Meera *("M-**ee**-ra" is the only name containing "ee")*

**Example 4 — exactly 5 characters long, starting with 'R':**
```sql
SELECT name FROM students WHERE name LIKE 'R____';   -- R + 4 underscores = 5 chars total
```
**Output:** Rahul *("Rahul" is exactly R-a-h-u-l, 5 characters)*

**Example 5 — email domain filtering, only college.edu addresses:**
```sql
SELECT name, email FROM students WHERE email LIKE '%@college.edu';
```
**Output:**
| name | email |
|------|-------|
| Aditi | aditi@college.edu |
| Rahul | rahul@college.edu |
| Veeraj | veeraj@college.edu |
| Sneha | sneha@college.edu |
*(Kiran's gmail.com address and Meera's NULL email are both excluded.)*

**Example 6 — second letter is 'a':**
```sql
SELECT name FROM students WHERE name LIKE '_a%';
```
**Output:** Rahul *("R-**a**-hul" — the only name with 'a' as its 2nd character)*

**Example 7 — negation, names that do NOT start with 'A':**
```sql
SELECT name FROM students WHERE name NOT LIKE 'A%';
```
**Output:** Rahul, Veeraj, Sneha, Kiran, Meera *(everyone except Aditi)*

**Example 8 — escaping a literal wildcard character:**
```sql
SELECT name FROM students WHERE name LIKE '50\%' ESCAPE '\\';
```
**Output:** *(0 rows — this is a syntax demonstration; none of our names literally contain the text "50%". The point is that without `ESCAPE`, a literal `%` in the pattern would be treated as the wildcard instead of a real percent sign.)*

### 4.4 Points to remember
- LIKE is case-insensitive by default under MySQL's common default collation (`utf8mb4_general_ci`/`_0900_ai_ci`) — `'a%'` and `'A%'` typically match the same rows. For case-sensitive matching, use `LIKE BINARY 'A%'` or `REGEXP` with a `BINARY` cast (Section 5, Example 7).
- `LIKE` with no wildcards at all behaves just like `=`.
- A leading `%` (Example 3 above, `'%ee%'`) prevents MySQL from using a normal index efficiently — it has to scan every row. Worth mentioning in interviews as a query-optimization point.
- For anything more complex than these two wildcards can express (e.g. "starts with A **or** R" in a single condition), see REGEXP in Section 5.

### 4.5 Interview questions
- Difference between `%` and `_` wildcards?
- Why can a leading `%` in a LIKE pattern hurt performance? *(See Example 3.)*
- Is LIKE case-sensitive in MySQL by default?

---

## 5. REGEXP — regular expression pattern matching

### 5.1 What REGEXP actually does
- `LIKE` only understands two wildcards (`%` and `_`) — fine for simple patterns, but it can't express things like "starts with A or R," "ends in any vowel," or "is exactly 5 characters long" without an awkward workaround.
- `REGEXP` (alias `RLIKE`) matches a column against a full **regular expression**, giving you the same pattern-matching power available in most programming languages.

### 5.2 Syntax
```sql
SELECT columns FROM table_name WHERE column REGEXP 'pattern';
SELECT columns FROM table_name WHERE column NOT REGEXP 'pattern';
SELECT columns FROM table_name WHERE column RLIKE 'pattern';   -- RLIKE is just an alias for REGEXP
```

### 5.3 Common pattern metacharacters
| Symbol | Meaning | Example |
|--------|---------|---------|
| `^` | Start of string | `'^A'` — starts with A |
| `$` | End of string | `'a$'` — ends with a |
| `.` | Any single character | `'a.i'` — matches "adi", "abi", etc. |
| `[...]` | Any one character from the set | `'[AR]'` — an A or an R |
| `[^...]` | Any one character NOT in the set | `'[^aeiou]'` — a non-vowel |
| `\|` | OR — matches either side | `'Rahul\|Kiran'` — either name |
| `*` | Zero or more of the previous character | `'ab*'` — "a", "ab", "abb", ... |
| `+` | One or more of the previous character | `'ab+'` — "ab", "abb", but not "a" |
| `{n,m}` | Between n and m repetitions | `'a{2,3}'` — "aa" or "aaa" |
| `[0-9]` | Any digit (character range) | `'[0-9]'` |

### 5.4 Examples

**Example 1 — starts with A or R (equivalent to two LIKE conditions OR'd together, but cleaner):**
```sql
SELECT name FROM students WHERE name REGEXP '^[AR]';
```
**Output:** Aditi, Rahul

**Example 2 — ends with any vowel:**
```sql
SELECT name FROM students WHERE name REGEXP '[aeiouAEIOU]$';
```
**Output:** Aditi, Sneha, Meera
*(Note this is broader than File 02 Example 2 under LIKE — "Aditi" ends in 'i', a vowel, but wasn't caught by `'%a'` since that pattern only checks specifically for the letter 'a'.)*

**Example 3 — contains a digit anywhere:**
```sql
SELECT name FROM students WHERE name REGEXP '[0-9]';
```
**Output:** *(0 rows — none of our names contain digits, which is exactly what you'd want this check to confirm on clean data)*

**Example 4 — match one of several exact names using OR (`|`):**
```sql
SELECT name FROM students WHERE name REGEXP 'Rahul|Kiran|Veeraj';
```
**Output:** Rahul, Veeraj, Kiran

**Example 5 — email domain check using REGEXP instead of LIKE:**
```sql
SELECT name, email FROM students WHERE email REGEXP '@college\\.edu$';
-- the backslash escapes '.' since '.' normally means "any character" in regex
```
**Output:**
| name | email |
|------|-------|
| Aditi | aditi@college.edu |
| Rahul | rahul@college.edu |
| Veeraj | veeraj@college.edu |
| Sneha | sneha@college.edu |
*(Same result as Section 4 Example 5's LIKE version — this is the REGEXP way of expressing the identical filter.)*

**Example 6 — names that are exactly 5 characters long:**
```sql
SELECT name FROM students WHERE name REGEXP '^.{5}$';
```
**Output:** Aditi, Rahul, Sneha, Kiran, Meera
*(Veeraj is the only 6-letter name, so it's the only one excluded.)*

**Example 7 — case-sensitive matching:**
```sql
SELECT name FROM students WHERE name REGEXP BINARY '^A';
```
**Output:** Aditi *(forcing `BINARY` makes the comparison case-sensitive — with our data every name is properly capitalized anyway, so the result looks the same as a case-insensitive check would, but the BINARY cast is what guarantees a lowercase 'aditi' would NOT match)*

**Example 8 — NOT REGEXP, names that do NOT start with a vowel:**
```sql
SELECT name FROM students WHERE name NOT REGEXP '^[AEIOUaeiou]';
```
**Output:** Rahul, Veeraj, Sneha, Kiran, Meera *(everyone except Aditi, the only vowel-starting name)*

### 5.5 REGEXP vs LIKE
| | LIKE | REGEXP |
|---|------|--------|
| Wildcards | `%` (any length), `_` (one char) only | Full regex: `^ $ . [] | * + {n,m}` and more |
| Can match "starts with A OR R" in one condition | No — needs `OR`/`IN` | Yes — `'^[AR]'` (Example 1) |
| Readability for simple patterns | Simpler | Overkill for a basic "starts with" check |
| Performance | Can use an index if no leading `%` | Generally **cannot** use an index at all — always a full scan |

### 5.6 Points to remember
- `REGEXP` almost never uses an index, even when `LIKE` could — reserve it for cases `LIKE` genuinely can't express (like Examples 1, 2, and 6 above), not as a general replacement.
- MySQL's regex engine (ICU-based, as of 8.0.4+) supports much more than the table above — but the basics in Section 5.3 cover the vast majority of interview and real-world needs.

### 5.7 Interview questions
- When would you reach for REGEXP instead of LIKE?
- Why does REGEXP generally perform worse than LIKE on a large indexed column?
- What does `'^[AR]'` match, and how would you write the same check using LIKE/OR instead? *(See Example 1.)*

---

## 6. IS NULL and IS NOT NULL

### 6.1 Syntax
```sql
SELECT columns FROM table_name WHERE column IS NULL;
SELECT columns FROM table_name WHERE column IS NOT NULL;
```

### 6.2 Examples

**Example 1 — students with marks not yet entered:**
```sql
SELECT name FROM students WHERE marks IS NULL;
```
**Output:** Meera

**Example 2 — students with a complete profile (marks present):**
```sql
SELECT name FROM students WHERE marks IS NOT NULL;
```
**Output:** Aditi, Rahul, Veeraj, Sneha, Kiran *(everyone except Meera)*

**Example 3 — multiple NULL checks together:**
```sql
SELECT name FROM students WHERE age IS NULL OR email IS NULL;
```
**Output:** Meera *(she's the only row with either `age` or `email` missing — in fact both are NULL for her)*

**Example 4 — NULL-safe equality operator:**
```sql
SELECT name FROM students WHERE marks <=> NULL;   -- equivalent to marks IS NULL
```
**Output:** Meera *(identical result to Example 1 — `<=>` against NULL behaves the same as `IS NULL`)*

### 6.3 Points to remember
- `= NULL` and `<> NULL` **always** return no rows — NULL is "unknown," not a comparable value with standard operators.
- `<=>` (NULL-safe equal, Example 4) is a MySQL-specific operator that *does* work with NULL directly — `a <=> b` is TRUE even when both `a` and `b` are NULL, unlike `a = b`.
- `COUNT(column)` skips NULLs; `COUNT(*)` counts every row regardless.

### 6.4 Interview questions
- Why does `WHERE column = NULL` never return rows?
- What does the `<=>` operator do differently from `=`? *(See Example 4.)*

---

## 7. CASE — conditional logic inside a query

### 7.1 Syntax — simple CASE
```sql
CASE column
    WHEN value1 THEN result1
    WHEN value2 THEN result2
    ...
    [ELSE default_result]
END
```

### 7.2 Syntax — searched CASE (more flexible, used more often)
```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ...
    [ELSE default_result]
END
```

### 7.3 Examples

**Example 1 — simple CASE, map a department_id to a readable label:**
```sql
SELECT name,
       CASE department_id
           WHEN 1 THEN 'CSE'
           WHEN 2 THEN 'ECE'
           ELSE 'Other'
       END AS department_label
FROM students;
```
**Output:**
| name | department_label |
|------|---------------------|
| Aditi | CSE |
| Rahul | ECE |
| Veeraj | CSE |
| Sneha | CSE |
| Kiran | ECE |
| Meera | CSE |

**Example 2 — searched CASE, grade bucketing from marks (very common real pattern):**
```sql
SELECT name, marks,
       CASE
           WHEN marks IS NULL THEN 'Not Graded'
           WHEN marks >= 90 THEN 'A'
           WHEN marks >= 75 THEN 'B'
           WHEN marks >= 60 THEN 'C'
           ELSE 'D'
       END AS grade
FROM students;
```
**Output:**
| name | marks | grade |
|------|-------|-------|
| Aditi | 91.50 | A |
| Rahul | 78.20 | B |
| Veeraj | 88.00 | B |
| Sneha | 95.75 | A |
| Kiran | 60.00 | C |
| Meera | NULL | Not Graded |

**Example 3 — CASE used inside WHERE (less common, but valid):**
```sql
SELECT name FROM students
WHERE CASE WHEN department_id = 1 THEN marks > 90 ELSE marks > 70 END;
```
**Output:** Aditi, Sneha, Rahul
*(For dept-1 students the bar is `marks > 90` — only Aditi and Sneha clear it. For dept-2 students the bar is `marks > 70` — only Rahul clears it; Kiran's 60.00 doesn't. Meera is excluded since her branch evaluates to `NULL > 90`, which is unknown.)*

**Example 4 — CASE used inside ORDER BY, custom sort order not matching natural sort:**
```sql
SELECT name, city FROM students
ORDER BY CASE city
             WHEN 'Hyderabad' THEN 1
             WHEN 'Chennai' THEN 2
             ELSE 3
         END;
```
**Output (in this order):**
| name | city |
|------|------|
| Aditi | Hyderabad |
| Veeraj | Hyderabad |
| Meera | Hyderabad |
| Rahul | Chennai |
| Sneha | Mumbai |
| Kiran | Delhi |
*(Hyderabad rows sort first as a group (key 1), Chennai next (key 2), everything else — Mumbai and Delhi — falls into the ELSE bucket (key 3) and keeps its relative order.)*

**Example 5 — CASE combined with aggregate functions (a pattern you'll reuse constantly later):**
```sql
SELECT
    SUM(CASE WHEN marks >= 90 THEN 1 ELSE 0 END) AS a_grade_count,
    SUM(CASE WHEN marks < 90 THEN 1 ELSE 0 END) AS below_a_count
FROM students;
```
**Output:**
| a_grade_count | below_a_count |
|----------------|-----------------|
| 2 | 3 |
*(a_grade_count = Aditi + Sneha = 2. below_a_count = Rahul + Veeraj + Kiran = 3. Meera contributes 0 to both — `NULL >= 90` and `NULL < 90` are both unknown, so her row falls through to `ELSE 0` in each CASE.)*

### 7.4 Points to remember
- CASE evaluates top to bottom and **stops at the first matching WHEN** — order your conditions from most specific to least specific (Example 2 checks `marks IS NULL` first, before any numeric comparison, for exactly this reason).
- Without an `ELSE`, unmatched rows return `NULL`.
- The "CASE + SUM" pattern from Example 5 (conditional aggregation) is extremely common in real interview questions and dashboards — worth memorizing this shape early, it reappears heavily in the Aggregate Functions file.

### 7.5 Interview questions
- Difference between simple CASE and searched CASE?
- What happens if no WHEN matches and there's no ELSE?
- How would you count rows matching different conditions in a single query without multiple queries? *(See Example 5 — CASE + SUM/COUNT pattern.)*

---

## 8. Putting operators together — realistic combined example

```sql
SELECT name, marks, city,
       CASE
           WHEN marks IS NULL THEN 'Pending'
           WHEN marks >= 90 THEN 'Excellent'
           ELSE 'Needs Improvement'
       END AS status
FROM students
WHERE department_id IN (1, 2)
  AND (city LIKE 'H%' OR city LIKE 'C%')
  AND admission_date BETWEEN '2022-01-01' AND '2023-12-31'
  AND marks IS NOT NULL
ORDER BY marks DESC;
```

**Output:**
| name | marks | city | status |
|------|-------|------|--------|
| Aditi | 91.50 | Hyderabad | Excellent |
| Veeraj | 88.00 | Hyderabad | Needs Improvement |
| Rahul | 78.20 | Chennai | Needs Improvement |

**How each filter narrowed it down, step by step:**
- `department_id IN (1, 2)` — doesn't exclude anyone yet (everyone qualifies).
- `city LIKE 'H%' OR city LIKE 'C%'` — keeps only Hyderabad/Chennai students: Aditi, Veeraj, Meera, Rahul. Drops Sneha (Mumbai) and Kiran (Delhi).
- `admission_date BETWEEN '2022-01-01' AND '2023-12-31'` — everyone remaining still qualifies (all four admission dates fall in that window).
- `marks IS NOT NULL` — drops Meera, whose marks is NULL. Left with Aditi, Veeraj, Rahul.
- `ORDER BY marks DESC` — sorts the final three by marks, highest first.

This combined pattern (IN + LIKE + BETWEEN + IS NOT NULL + CASE, all together) is exactly the shape of a realistic "write this query" interview question.

---

## 🧠 Quick Revision

- **AND/OR/NOT** — `NOT` binds tightest, `OR` loosest; always parenthesize when mixing.
- **IN / NOT IN** — cleaner than chained ORs; **NOT IN silently breaks if the list contains NULL** — use `NOT EXISTS` instead when unsure.
- **BETWEEN** — inclusive both ends; reversed bounds silently return zero rows.
- **LIKE** — `%` = any length, `_` = exactly one char; case-insensitive by default; leading `%` hurts index usage.
- **REGEXP** — full regex power (`^ $ . [] | * + {n,m}`) beyond LIKE's two wildcards; almost never uses an index, so reserve it for patterns LIKE genuinely can't express.
- **IS NULL / IS NOT NULL** — never use `=`/`<>` with NULL; `<=>` is MySQL's NULL-safe equality operator.
- **CASE** — simple (matches exact values) vs searched (matches conditions); stops at first match; CASE+SUM is a reusable pattern for conditional counting.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Operators & CASE — https://dev.mysql.com/doc/refman/8.0/en/
- GeeksforGeeks SQL Operators — https://www.geeksforgeeks.org/sql-tutorial/

---

## 📝 Interview Q&A — Answered

**Q: What is operator precedence between AND, OR, NOT?**
A: `NOT` binds tightest, then `AND`, then `OR` binds loosest — always parenthesize when mixing AND/OR to avoid relying on memorized precedence. (Section 1, Examples 4 and 7 both depend on this.)

**Q: Rewrite `WHERE a = 1 OR a = 2 AND b > 5` to make the intended logic explicit.**
A: It currently means `WHERE a = 1 OR (a = 2 AND b > 5)`. If instead you wanted "(a is 1 or 2) AND b > 5," you'd need to write `WHERE (a = 1 OR a = 2) AND b > 5` explicitly.

**Q: Why can `NOT IN` silently return zero rows if the list contains a NULL?**
A: `NOT IN` compares against every list item using `<>`; comparing anything to `NULL` evaluates to `UNKNOWN`, not `TRUE`, which silently breaks the entire condition for every row. (Section 2, Example 5 shows this directly — 0 rows returned even though every student's real department_id is 1 or 2.)

**Q: How is `IN (...)` different from chaining multiple `OR` conditions?**
A: They produce the same result, but `IN` is cleaner syntax, and MySQL's optimizer can often handle a list via `IN` more efficiently than a long chain of `OR`s.

**Q: Is BETWEEN inclusive or exclusive of its endpoints?**
A: Inclusive on both ends — `BETWEEN 70 AND 90` includes both 70 and 90 (Section 3, Example 1).

**Q: What happens if you write `BETWEEN 90 AND 70` (values reversed)?**
A: It silently returns zero rows instead of raising an error — MySQL expects the first value to be ≤ the second.

**Q: Difference between `%` and `_` wildcards?**
A: `%` matches any sequence of zero or more characters; `_` matches exactly one character. (Compare Section 4 Example 2, `'%a'`, against Example 4, `'R____'`.)

**Q: Why can a leading `%` in a LIKE pattern hurt performance?**
A: MySQL can't use an index to jump to a starting point when the pattern begins with `%` — it has to scan every row's value in full. (Section 4, Example 3, `'%ee%'`.)

**Q: Is LIKE case-sensitive in MySQL by default?**
A: No — under MySQL's common default collation, LIKE comparisons are case-insensitive. Use `LIKE BINARY` or `REGEXP` with a `BINARY` cast for case-sensitive matching.

**Q: When would you reach for REGEXP instead of LIKE?**
A: Whenever the pattern needs more power than `%`/`_` can express — e.g. "starts with A or R" (Section 5, Example 1), character classes, alternation, or repetition counts. For a simple "starts with"/"ends with"/"contains" check, LIKE is simpler and can use an index.

**Q: Why does REGEXP generally perform worse than LIKE on a large indexed column?**
A: REGEXP almost never lets MySQL use an index — it essentially always forces a full table scan to evaluate the pattern against every row, unlike LIKE without a leading `%`.

**Q: What does `'^[AR]'` match, and how would you write the same check using LIKE/OR instead?**
A: It matches any string starting with A or R (Section 5, Example 1 — matched Aditi and Rahul). Equivalent using LIKE: `WHERE name LIKE 'A%' OR name LIKE 'R%'`.

**Q: Why does `WHERE column = NULL` never return rows?**
A: NULL means "unknown" — comparing anything to unknown with `=` never evaluates to TRUE. Use `IS NULL` instead (Section 6, Example 1).

**Q: What does the `<=>` operator do differently from `=`?**
A: `<=>` is MySQL's NULL-safe equality operator — it returns TRUE when comparing two NULLs to each other, where plain `=` would return NULL/unknown. (Section 6, Example 4.)

**Q: Difference between simple CASE and searched CASE?**
A: Simple CASE compares one expression against a list of exact values (`CASE column WHEN value THEN ...`, Section 7 Example 1). Searched CASE evaluates independent boolean conditions per WHEN (`CASE WHEN condition THEN ...`, Section 7 Example 2), allowing ranges and comparisons, not just exact matches.

**Q: What happens if no WHEN matches and there's no ELSE?**
A: The CASE expression returns NULL for that row.

**Q: How would you count rows matching different conditions in a single query without multiple queries?**
A: Use CASE inside an aggregate: `SUM(CASE WHEN condition THEN 1 ELSE 0 END)` — a separate conditional count per column, all in one pass over the table. (Section 7, Example 5.)
