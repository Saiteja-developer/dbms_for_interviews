# 07 — Window Functions

> DB used: `college_db`. We add one more student here (`Arjun`, marks tied with Veeraj) specifically to demonstrate how RANK/DENSE_RANK handle ties — something you can't show without a tie in the data.
> A window function computes a value **across a set of related rows** without collapsing them into one row — unlike GROUP BY, every original row stays in the output.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Schema addition + working data

```sql
INSERT INTO students (name, age, department_id, marks, city, email, admission_date)
VALUES ('Arjun', 17, 2, 88.00, 'Bangalore', 'arjun@college.edu', '2023-06-02');
```

**students with marks, ordered by marks DESC (tie-broken by student_id):**
| student_id | name | department_id | marks |
|-----------:|------|----------------|-------|
| 4 | Sneha | 1 | 95.75 |
| 1 | Aditi | 1 | 91.50 |
| 3 | Veeraj | 1 | 88.00 |
| 7 | Arjun | 2 | 88.00 |
| 2 | Rahul | 2 | 78.20 |
| 5 | Kiran | 2 | 60.00 |
| 6 | Meera | 1 | NULL |

- Note the **tie**: Veeraj and Arjun both scored 88.00 — this is deliberate, so RANK/DENSE_RANK/ROW_NUMBER visibly differ below.

---

## 1. The basic anatomy: OVER(), PARTITION BY, ORDER BY

### 1.1 Syntax
```sql
window_function() OVER (
    [PARTITION BY column1, ...]
    [ORDER BY column2 [ASC|DESC], ...]
    [frame_clause]
)
```
- `PARTITION BY` — splits rows into groups; the window function restarts for each group (like GROUP BY, but rows aren't collapsed).
- `ORDER BY` (inside OVER) — controls the order rows are processed in, which matters for ranking/LAG/LEAD/running totals.
- Both are optional — omitting `PARTITION BY` treats the whole result set as one big partition.

---

## 2. ROW_NUMBER() — 8 examples

### 2.1 Syntax
```sql
ROW_NUMBER() OVER ([PARTITION BY col] ORDER BY col [ASC|DESC])
```
- Assigns a strictly increasing, unique integer to every row — **ties get different numbers**, broken arbitrarily unless you order by more columns.

### 2.2 Examples

```sql
-- 1. Basic row numbering by marks, highest first
SELECT name, marks, ROW_NUMBER() OVER (ORDER BY marks DESC) AS rn
FROM students WHERE marks IS NOT NULL;
```
| name | marks | rn |
|------|-------|----|
| Sneha | 95.75 | 1 |
| Aditi | 91.50 | 2 |
| Veeraj | 88.00 | 3 |
| Arjun | 88.00 | 4 |
| Rahul | 78.20 | 5 |
| Kiran | 60.00 | 6 |

- Notice Veeraj and Arjun are **tied at 88.00**, but ROW_NUMBER still gives them different numbers (3 and 4) — order between exact ties is otherwise undefined unless a tiebreaker column is added to ORDER BY.

```sql
-- 2. ROW_NUMBER restarted per department (PARTITION BY)
SELECT name, department_id, marks,
       ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY marks DESC) AS rn
FROM students WHERE marks IS NOT NULL;
```
| name | department_id | marks | rn |
|------|----------------|-------|----|
| Sneha | 1 | 95.75 | 1 |
| Aditi | 1 | 91.50 | 2 |
| Veeraj | 1 | 88.00 | 3 |
| Arjun | 2 | 88.00 | 1 |
| Rahul | 2 | 78.20 | 2 |
| Kiran | 2 | 60.00 | 3 |

- The row number **resets to 1 for each department** — this is exactly what PARTITION BY does.

```sql
-- 3. Classic use case: finding the top N per group (top scorer per department)
SELECT * FROM (
    SELECT name, department_id, marks,
           ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY marks DESC) AS rn
    FROM students WHERE marks IS NOT NULL
) ranked
WHERE rn = 1;
```
**Output:** Sneha (dept 1), Arjun (dept 2) — the top scorer in each department.

```sql
-- 4. Row number with a secondary tiebreaker column (deterministic order for ties)
SELECT name, marks, ROW_NUMBER() OVER (ORDER BY marks DESC, student_id ASC) AS rn
FROM students WHERE marks IS NOT NULL;
```
**Output:** Sneha 1, Aditi 2, Veeraj 3, Arjun 4, Rahul 5, Kiran 6 — same numbers as Example 1 here, but now the Veeraj/Arjun tie is broken *deterministically* by `student_id` (Veeraj's id 3 comes before Arjun's id 7), instead of being left to chance.

```sql
-- 5. Removing duplicates using ROW_NUMBER (a very common real-world pattern)
-- e.g. if enrollments accidentally had duplicate rows for the same (student_id, course_id):
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY student_id, course_id ORDER BY enroll_id) AS rn
    FROM enrollments
) dedup
WHERE rn = 1;
```
**Output:** all 5 enrollment rows, unchanged — our data happens to have no duplicate `(student_id, course_id)` pairs, so every row is already `rn = 1`. On real messy data, only the first `enroll_id` per pair would survive this filter.

```sql
-- 6. Pagination using ROW_NUMBER — "page 2" of students, 3 per page
SELECT * FROM (
    SELECT name, marks, ROW_NUMBER() OVER (ORDER BY student_id) AS rn
    FROM students
) paged
WHERE rn BETWEEN 4 AND 6;
```
**Output:** Sneha (rn 4), Kiran (rn 5), Meera (rn 6) — ordering by `student_id` (1-7), rows 4 through 6 are students 4, 5, 6.

```sql
-- 7. ROW_NUMBER ordered ascending instead of descending
SELECT name, marks, ROW_NUMBER() OVER (ORDER BY marks ASC) AS rn_lowest_first
FROM students WHERE marks IS NOT NULL;
```
**Output:** Kiran 1, Rahul 2, then Veeraj/Arjun as 3 and 4 (tied at 88.00, order between them arbitrary), Aditi 5, Sneha 6.

```sql
-- 8. ROW_NUMBER combined with a WHERE filter on the base table
SELECT name, marks, ROW_NUMBER() OVER (ORDER BY marks DESC) AS rn
FROM students WHERE department_id = 1 AND marks IS NOT NULL;
```
**Output:** Sneha 1, Aditi 2, Veeraj 3 — only dept-1 students reach the window function at all, since the base-table `WHERE` runs first.

### 2.3 Interview question
- Why can't you filter directly on `ROW_NUMBER() = 1` in the same query's WHERE clause? *(Window functions are evaluated after WHERE in logical order — you must wrap the query in a subquery/CTE and filter in the outer layer.)*

---

## 3. RANK() — 8 examples

### 3.1 Syntax
```sql
RANK() OVER ([PARTITION BY col] ORDER BY col [ASC|DESC])
```
- Ties get the **same rank**; the next rank after a tie **skips** ahead by the number of tied rows.

### 3.2 Examples

```sql
-- 1. Basic RANK by marks
SELECT name, marks, RANK() OVER (ORDER BY marks DESC) AS rnk
FROM students WHERE marks IS NOT NULL;
```
| name | marks | rnk |
|------|-------|-----|
| Sneha | 95.75 | 1 |
| Aditi | 91.50 | 2 |
| Veeraj | 88.00 | 3 |
| Arjun | 88.00 | 3 |
| Rahul | 78.20 | **5** |
| Kiran | 60.00 | 6 |

- Both Veeraj and Arjun get rank **3** (tied), and Rahul's rank **jumps to 5** — rank 4 is "used up" by the tie. This gap is the defining trait of `RANK()`.

```sql
-- 2. RANK partitioned by department
SELECT name, department_id, marks,
       RANK() OVER (PARTITION BY department_id ORDER BY marks DESC) AS rnk
FROM students WHERE marks IS NOT NULL;
```
**Output:** dept 1 — Sneha 1, Aditi 2, Veeraj 3. dept 2 — Arjun 1, Rahul 2, Kiran 3. *(No ties occur within either department alone, so RANK behaves identically to ROW_NUMBER here — the tie only shows up in the un-partitioned, overall ranking.)*

```sql
-- 3. Filtering to top 2 ranks per department (handles ties correctly, unlike LIMIT)
SELECT * FROM (
    SELECT name, department_id, marks,
           RANK() OVER (PARTITION BY department_id ORDER BY marks DESC) AS rnk
    FROM students WHERE marks IS NOT NULL
) r WHERE rnk <= 2;
```
**Output:** Sneha, Aditi (dept 1); Arjun, Rahul (dept 2) — using RANK here (rather than LIMIT 2) means the result would still correctly include *both* tied rows if two students shared 2nd place.

```sql
-- 4. RANK ascending — who has the "worst" rank
SELECT name, marks, RANK() OVER (ORDER BY marks ASC) AS rnk_lowest
FROM students WHERE marks IS NOT NULL;
```
**Output:** Kiran 1, Rahul 2, Veeraj 3, Arjun 3, Aditi 5, Sneha 6 — same tie-and-skip behavior as before, just measured from the bottom up.

```sql
-- 5. RANK on course credits (ties expected — DS and DBMS both have 4 credits)
SELECT course_name, credits, RANK() OVER (ORDER BY credits DESC) AS rnk
FROM courses;
```
**Output:** Data Structures 1, DBMS 1, Digital Electronics 3, Robotics 3 — two courses tie for rank 1 (both 4 credits), so rank 2 is skipped entirely, landing the next pair at rank 3.

```sql
-- 6. Combine RANK with a normal WHERE filter first
SELECT name, marks, RANK() OVER (ORDER BY marks DESC) AS rnk
FROM students WHERE department_id = 1 AND marks IS NOT NULL;
```
**Output:** Sneha 1, Aditi 2, Veeraj 3 — no ties within this filtered dept-1-only set.

```sql
-- 7. RANK used to find "2nd place" cleanly, ties included
SELECT * FROM (
    SELECT name, marks, RANK() OVER (ORDER BY marks DESC) AS rnk
    FROM students WHERE marks IS NOT NULL
) r WHERE rnk = 2;
```
**Output:** Aditi *(the sole occupant of rank 2 in the overall ranking)*

```sql
-- 8. Multiple RANK columns in one query (rank overall AND rank within department, side by side)
SELECT name, department_id, marks,
       RANK() OVER (ORDER BY marks DESC) AS overall_rank,
       RANK() OVER (PARTITION BY department_id ORDER BY marks DESC) AS dept_rank
FROM students WHERE marks IS NOT NULL;
```
**Output:**
| name | department_id | overall_rank | dept_rank |
|------|------------------|-------------------|--------------|
| Sneha | 1 | 1 | 1 |
| Aditi | 1 | 2 | 2 |
| Veeraj | 1 | 3 | 3 |
| Arjun | 2 | 3 | 1 |
| Rahul | 2 | 5 | 2 |
| Kiran | 2 | 6 | 3 |
*(Arjun is a good example of why both columns matter: overall rank 3 (tied with Veeraj), but dept rank 1 — he's the top of his own department despite not being top-3 college-wide.)*

---

## 4. DENSE_RANK() — 8 examples

### 4.1 Syntax
```sql
DENSE_RANK() OVER ([PARTITION BY col] ORDER BY col [ASC|DESC])
```
- Ties get the same rank too, but the next rank **does not skip** — it's always "previous rank + 1."

### 4.2 The three side by side (the exact comparison interviewers ask for)

```sql
SELECT name, marks,
       ROW_NUMBER() OVER (ORDER BY marks DESC) AS row_num,
       RANK()       OVER (ORDER BY marks DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY marks DESC) AS dense_rnk
FROM students WHERE marks IS NOT NULL;
```
| name | marks | row_num | rnk | dense_rnk |
|------|-------|---------|-----|------------|
| Sneha | 95.75 | 1 | 1 | 1 |
| Aditi | 91.50 | 2 | 2 | 2 |
| Veeraj | 88.00 | 3 | 3 | 3 |
| Arjun | 88.00 | 4 | 3 | 3 |
| Rahul | 78.20 | 5 | **5** | **4** |
| Kiran | 60.00 | 6 | 6 | 5 |

- **ROW_NUMBER**: always 1,2,3,4,5,6 — never repeats, ignores ties.
- **RANK**: repeats on ties (3,3), then **skips** to 5.
- **DENSE_RANK**: repeats on ties (3,3), but continues **without skipping** (4, not 5).

### 4.3 More examples

```sql
-- 3. DENSE_RANK partitioned per department
SELECT name, department_id, marks,
       DENSE_RANK() OVER (PARTITION BY department_id ORDER BY marks DESC) AS dense_rnk
FROM students WHERE marks IS NOT NULL;
```
**Output:** dept 1 — Sneha 1, Aditi 2, Veeraj 3. dept 2 — Arjun 1, Rahul 2, Kiran 3. *(Same as RANK's partitioned version, since no ties occur within either department alone.)*

```sql
-- 4. Using DENSE_RANK to get the "top 2 distinct scores" (not top 2 rows — a subtly different, common interview ask)
SELECT * FROM (
    SELECT name, marks, DENSE_RANK() OVER (ORDER BY marks DESC) AS dense_rnk
    FROM students WHERE marks IS NOT NULL
) d WHERE dense_rnk <= 2;
```
**Output:** Sneha (95.75, dense_rnk 1), Aditi (91.50, dense_rnk 2) — notice Veeraj and Arjun (both 88.00) are dense_rnk 3 and correctly excluded, since "top 2 distinct scores" means only 2 score *values*, not 2 rows.

```sql
-- 5. DENSE_RANK on course credits
SELECT course_name, credits, DENSE_RANK() OVER (ORDER BY credits DESC) AS dense_rnk
FROM courses;
```
**Output:** Data Structures 1, DBMS 1, Digital Electronics 2, Robotics 2 — compare directly to RANK's Example 5, where the tied pair jumped to rank 3; here it continues at 2 with no gap.

```sql
-- 6. Second-highest DISTINCT value using DENSE_RANK (cleaner than the LIMIT/OFFSET trick from File 01)
SELECT DISTINCT marks FROM (
    SELECT marks, DENSE_RANK() OVER (ORDER BY marks DESC) AS dense_rnk
    FROM students WHERE marks IS NOT NULL
) d WHERE dense_rnk = 2;
```
**Output:** `91.50`

```sql
-- 7. DENSE_RANK ascending
SELECT name, marks, DENSE_RANK() OVER (ORDER BY marks ASC) AS dense_rnk_lowest
FROM students WHERE marks IS NOT NULL;
```
**Output:** Kiran 1, Rahul 2, Veeraj 3, Arjun 3, Aditi 4, Sneha 5 — 5 distinct rank levels total for 6 rows, since Veeraj/Arjun share one level.

```sql
-- 8. Comparing dense rank counts vs actual row counts per department
SELECT department_id, MAX(dense_rnk) AS distinct_score_levels
FROM (
    SELECT department_id, DENSE_RANK() OVER (PARTITION BY department_id ORDER BY marks DESC) AS dense_rnk
    FROM students WHERE marks IS NOT NULL
) d
GROUP BY department_id;
```
**Output:** department 1 → 3 distinct score levels; department 2 → 3 distinct score levels *(in this case both departments have exactly as many distinct scores as students, since neither has an internal tie — the interesting case would be a department where this number is smaller than its row count.)*

### 4.4 Interview questions
- Explain the difference between ROW_NUMBER, RANK, and DENSE_RANK using an example with a tie.
- If you want "top 2 distinct scores" rather than "top 2 rows," which function should you use? *(DENSE_RANK.)*

---

## 5. LAG() — accessing the previous row — 8 examples

### 5.1 Syntax
```sql
LAG(column [, offset [, default]]) OVER ([PARTITION BY col] ORDER BY col)
```
- `offset` (default 1) — how many rows back to look.
- `default` (default NULL) — what to return when there's no such previous row (e.g. the very first row).

### 5.2 Examples

```sql
-- 1. Previous student's marks, in marks-descending order
SELECT name, marks, LAG(marks) OVER (ORDER BY marks DESC) AS prev_marks
FROM students WHERE marks IS NOT NULL;
```
| name | marks | prev_marks |
|------|-------|-------------|
| Sneha | 95.75 | NULL |
| Aditi | 91.50 | 95.75 |
| Veeraj | 88.00 | 91.50 |
| Arjun | 88.00 | 88.00 |
| Rahul | 78.20 | 88.00 |
| Kiran | 60.00 | 78.20 |

- The very first row (Sneha) has no previous row, so `LAG` returns `NULL` by default there.

```sql
-- 2. Difference from the previous (next-higher) student's marks
SELECT name, marks,
       marks - LAG(marks) OVER (ORDER BY marks DESC) AS gap_from_above
FROM students WHERE marks IS NOT NULL;
```
**Output:** Sneha: NULL, Aditi: -4.25, Veeraj: -3.50, Arjun: 0.00, Rahul: -9.80, Kiran: -18.20 *(each value is negative or zero since every student scores at or below the one before them in this descending order — Arjun's 0.00 reflects his tie with Veeraj.)*

```sql
-- 3. Custom default instead of NULL for the first row
SELECT name, marks, LAG(marks, 1, 0) OVER (ORDER BY marks DESC) AS prev_marks_or_zero
FROM students WHERE marks IS NOT NULL;
```
**Output:** Sneha: 0 *(instead of NULL)*, Aditi: 95.75, Veeraj: 91.50, Arjun: 88.00, Rahul: 88.00, Kiran: 78.20

```sql
-- 4. LAG with an offset of 2 (two rows back, not one)
SELECT name, marks, LAG(marks, 2) OVER (ORDER BY marks DESC) AS marks_two_ranks_above
FROM students WHERE marks IS NOT NULL;
```
**Output:** Sneha: NULL, Aditi: NULL, Veeraj: 95.75, Arjun: 91.50, Rahul: 88.00, Kiran: 88.00 *(the first two rows have no "two rows back" to reference)*

```sql
-- 5. LAG partitioned by department — previous student's marks WITHIN the same department only
SELECT name, department_id, marks,
       LAG(marks) OVER (PARTITION BY department_id ORDER BY marks DESC) AS prev_in_dept
FROM students WHERE marks IS NOT NULL;
```
**Output:** dept 1 — Sneha: NULL, Aditi: 95.75, Veeraj: 91.50. dept 2 — Arjun: NULL, Rahul: 88.00, Kiran: 78.20 *(each partition restarts with its own NULL at the top.)*

```sql
-- 6. LAG on enrollment_date — how long between a student's consecutive enrollments
SELECT student_id, course_id, enrollment_date,
       DATEDIFF(enrollment_date, LAG(enrollment_date) OVER (PARTITION BY student_id ORDER BY enrollment_date)) AS days_since_last
FROM enrollments;
```
**Output:** student 1's two enrollments are both dated 2023-08-01, so the second one shows `days_since_last = 0` and the first shows `NULL`. Every other student has only one enrollment, so all of theirs show `NULL` too (nothing to compare against within their own partition).

```sql
-- 7. Flagging a "drop" — where a student's marks decreased vs the row before (needs a time-ordered context; illustrative)
SELECT name, marks,
       CASE WHEN marks < LAG(marks) OVER (ORDER BY student_id) THEN 'Dropped' ELSE 'Same or Up' END AS trend
FROM students WHERE marks IS NOT NULL;
```
**Output:** ordered by student_id (1,2,3,4,5,7 — Meera/6 excluded): Aditi: Same or Up (no prior row), Rahul: Dropped (78.20 < 91.50), Veeraj: Same or Up (88.00 not < 78.20), Sneha: Same or Up, Kiran: Dropped (60.00 < 95.75), Arjun: Same or Up.

```sql
-- 8. LAG used to compare a row to the previous one for de-duplication logic
SELECT student_id, course_id, enrollment_date,
       CASE WHEN course_id = LAG(course_id) OVER (PARTITION BY student_id ORDER BY enrollment_date)
            THEN 'Possible duplicate' ELSE 'OK' END AS check_flag
FROM enrollments;
```
**Output:** every row shows `'OK'` — our enrollment data happens to have no back-to-back duplicate course entries for the same student, which is itself a useful (clean) negative-case result to see.

---

## 6. LEAD() — accessing the next row — 8 examples

### 6.1 Syntax
```sql
LEAD(column [, offset [, default]]) OVER ([PARTITION BY col] ORDER BY col)
```
- Mirror of LAG — looks **forward** instead of backward.

### 6.2 Examples

```sql
-- 1. Next student's marks, in marks-descending order
SELECT name, marks, LEAD(marks) OVER (ORDER BY marks DESC) AS next_marks
FROM students WHERE marks IS NOT NULL;
```
| name | marks | next_marks |
|------|-------|-------------|
| Sneha | 95.75 | 91.50 |
| Aditi | 91.50 | 88.00 |
| Veeraj | 88.00 | 88.00 |
| Arjun | 88.00 | 78.20 |
| Rahul | 78.20 | 60.00 |
| Kiran | 60.00 | NULL |

- The last row (Kiran) has no next row, so `LEAD` returns `NULL` there.

```sql
-- 2. Gap to the next-lower student's marks
SELECT name, marks, marks - LEAD(marks) OVER (ORDER BY marks DESC) AS gap_to_next
FROM students WHERE marks IS NOT NULL;
```
**Output:** Sneha: 4.25, Aditi: 3.50, Veeraj: 0.00, Arjun: 9.80, Rahul: 18.20, Kiran: NULL *(mirror image of LAG's Example 2 — positive gaps this time, since we're subtracting the next-lower value.)*

```sql
-- 3. LEAD with a custom default for the last row
SELECT name, marks, LEAD(marks, 1, 0) OVER (ORDER BY marks DESC) AS next_marks_or_zero
FROM students WHERE marks IS NOT NULL;
```
**Output:** Sneha: 91.50, Aditi: 88.00, Veeraj: 88.00, Arjun: 78.20, Rahul: 60.00, Kiran: 0 *(instead of NULL)*

```sql
-- 4. LEAD with offset 2
SELECT name, marks, LEAD(marks, 2) OVER (ORDER BY marks DESC) AS marks_two_ranks_below
FROM students WHERE marks IS NOT NULL;
```
**Output:** Sneha: 88.00, Aditi: 88.00, Veeraj: 78.20, Arjun: 60.00, Rahul: NULL, Kiran: NULL

```sql
-- 5. LEAD partitioned by department
SELECT name, department_id, marks,
       LEAD(marks) OVER (PARTITION BY department_id ORDER BY marks DESC) AS next_in_dept
FROM students WHERE marks IS NOT NULL;
```
**Output:** dept 1 — Sneha: 91.50, Aditi: 88.00, Veeraj: NULL. dept 2 — Arjun: 78.20, Rahul: 60.00, Kiran: NULL

```sql
-- 6. LAG and LEAD together — showing previous, current, and next in one row
SELECT name, marks,
       LAG(marks) OVER (ORDER BY marks DESC) AS prev_marks,
       marks AS current_marks,
       LEAD(marks) OVER (ORDER BY marks DESC) AS next_marks
FROM students WHERE marks IS NOT NULL;
```
**Output:**
| name | prev_marks | current_marks | next_marks |
|------|--------------|-------------------|---------------|
| Sneha | NULL | 95.75 | 91.50 |
| Aditi | 95.75 | 91.50 | 88.00 |
| Veeraj | 91.50 | 88.00 | 88.00 |
| Arjun | 88.00 | 88.00 | 78.20 |
| Rahul | 88.00 | 78.20 | 60.00 |
| Kiran | 78.20 | 60.00 | NULL |

```sql
-- 7. LEAD on enrollment dates — days until the student's NEXT enrollment
SELECT student_id, course_id, enrollment_date,
       DATEDIFF(LEAD(enrollment_date) OVER (PARTITION BY student_id ORDER BY enrollment_date), enrollment_date) AS days_to_next
FROM enrollments;
```
**Output:** student 1's first enrollment (course 1, 2023-08-01) shows `days_to_next = 0` (the next one, course 3, is the same date); the second shows `NULL` (nothing after it). Every other student's single enrollment shows `NULL`.

```sql
-- 8. Identify the last row per partition using LEAD IS NULL
SELECT name, department_id, marks
FROM (
    SELECT name, department_id, marks,
           LEAD(marks) OVER (PARTITION BY department_id ORDER BY marks DESC) AS next_marks
    FROM students WHERE marks IS NOT NULL
) x
WHERE next_marks IS NULL;   -- the lowest scorer in each department
```
**Output:** Veeraj (dept 1's lowest of the three), Kiran (dept 2's lowest)

---

## 7. NTILE() — splitting rows into buckets — 6 examples

### 7.1 Syntax
```sql
NTILE(n) OVER ([PARTITION BY col] ORDER BY col)
```
- Divides the rows into `n` roughly equal-sized groups, numbered 1 to `n`. If rows don't divide evenly, earlier groups get the extra rows.

### 7.2 Examples

```sql
-- 1. Split students into 3 performance tiers by marks
SELECT name, marks, NTILE(3) OVER (ORDER BY marks DESC) AS tier
FROM students WHERE marks IS NOT NULL;
```
| name | marks | tier |
|------|-------|------|
| Sneha | 95.75 | 1 |
| Aditi | 91.50 | 1 |
| Veeraj | 88.00 | 2 |
| Arjun | 88.00 | 2 |
| Rahul | 78.20 | 3 |
| Kiran | 60.00 | 3 |

```sql
-- 2. NTILE(2) — split into top half / bottom half
SELECT name, marks, NTILE(2) OVER (ORDER BY marks DESC) AS half
FROM students WHERE marks IS NOT NULL;
```
**Output:** top half (1) — Sneha, Aditi, Veeraj. bottom half (2) — Arjun, Rahul, Kiran. *(6 rows split evenly, 3 and 3.)*

```sql
-- 3. NTILE partitioned by department (quartiles/tiers within each department)
SELECT name, department_id, marks, NTILE(2) OVER (PARTITION BY department_id ORDER BY marks DESC) AS dept_half
FROM students WHERE marks IS NOT NULL;
```
**Output:** dept 1 (3 rows, split 2/1) — Sneha & Aditi → half 1, Veeraj → half 2. dept 2 (3 rows, split 2/1) — Arjun & Rahul → half 1, Kiran → half 2.

```sql
-- 4. Labeling tiers with CASE for readability
SELECT name, marks,
       CASE NTILE(3) OVER (ORDER BY marks DESC)
           WHEN 1 THEN 'Top Tier'
           WHEN 2 THEN 'Mid Tier'
           ELSE 'Needs Support'
       END AS performance_band
FROM students WHERE marks IS NOT NULL;
```
**Output:** Sneha & Aditi → "Top Tier"; Veeraj & Arjun → "Mid Tier"; Rahul & Kiran → "Needs Support" *(directly relabeling Example 1's tier numbers as readable text.)*

```sql
-- 5. Uneven division example — NTILE(4) on 6 rows (some groups get 2, some get 1)
SELECT name, marks, NTILE(4) OVER (ORDER BY marks DESC) AS quartile
FROM students WHERE marks IS NOT NULL;
```
**Output:** quartile 1 — Sneha, Aditi (2 rows). quartile 2 — Veeraj, Arjun (2 rows). quartile 3 — Rahul (1 row). quartile 4 — Kiran (1 row). *(6 rows into 4 groups: 2, 2, 1, 1 — the first two groups absorb the remainder.)*

```sql
-- 6. Filtering to only the top tier
SELECT * FROM (
    SELECT name, marks, NTILE(3) OVER (ORDER BY marks DESC) AS tier
    FROM students WHERE marks IS NOT NULL
) t WHERE tier = 1;
```
**Output:** Sneha, Aditi

### 7.3 Interview question
- With 6 rows and `NTILE(4)`, how are the rows distributed across the 4 groups? *(2,2,1,1 — earlier groups absorb the remainder.)*

---

## 8. Aggregate functions as window functions (bonus — very commonly tested)

### 8.1 Syntax
```sql
AGG_FUNC(column) OVER ([PARTITION BY col] [ORDER BY col])
```
- The same `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` you already know from File 03 — but with `OVER()`, they **don't collapse rows**.

### 8.2 Examples

```sql
-- 1. Department average shown next to every individual student (GROUP BY would collapse this to 1 row per dept)
SELECT name, department_id, marks,
       AVG(marks) OVER (PARTITION BY department_id) AS dept_avg
FROM students WHERE marks IS NOT NULL;
```
| name | department_id | marks | dept_avg |
|------|----------------|-------|----------|
| Sneha | 1 | 95.75 | 91.75 |
| Aditi | 1 | 91.50 | 91.75 |
| Veeraj | 1 | 88.00 | 91.75 |
| Arjun | 2 | 88.00 | 75.40 |
| Rahul | 2 | 78.20 | 75.40 |
| Kiran | 2 | 60.00 | 75.40 |

```sql
-- 2. Running total of marks (ORDER BY inside OVER makes it cumulative, not a flat total)
SELECT name, marks, SUM(marks) OVER (ORDER BY marks DESC) AS running_total
FROM students WHERE marks IS NOT NULL;
```
**Output:** Sneha: 95.75, Aditi: 187.25, Veeraj: 275.25, Arjun: 363.25, Rahul: 441.45, Kiran: 501.45 *(each row adds its own marks to the running sum of everyone before it — notably different from `SUM(marks) OVER ()` with no ORDER BY, which would just show the flat total 501.45 on every row.)*

```sql
-- 3. Running count
SELECT name, marks, COUNT(*) OVER (ORDER BY marks DESC) AS running_count
FROM students WHERE marks IS NOT NULL;
```
**Output:** Sneha: 1, Aditi: 2, Veeraj: 3, Arjun: 4, Rahul: 5, Kiran: 6

```sql
-- 4. Each student's marks vs department max, without a self-join or correlated subquery
SELECT name, department_id, marks,
       MAX(marks) OVER (PARTITION BY department_id) AS dept_max
FROM students WHERE marks IS NOT NULL;
```
**Output:** every dept-1 row shows `dept_max = 95.75` (Sneha's score); every dept-2 row shows `dept_max = 88.00` (Arjun's score) — same shape as Example 1's `dept_avg`, just with MAX instead of AVG.

```sql
-- 5. Percentage of department total each student contributes
SELECT name, department_id, marks,
       ROUND(marks / SUM(marks) OVER (PARTITION BY department_id) * 100, 1) AS pct_of_dept_total
FROM students WHERE marks IS NOT NULL;
```
**Output:**
| name | department_id | marks | pct_of_dept_total |
|------|------------------|-------|-------------------------|
| Sneha | 1 | 95.75 | 34.8 |
| Aditi | 1 | 91.50 | 33.2 |
| Veeraj | 1 | 88.00 | 32.0 |
| Arjun | 2 | 88.00 | 38.9 |
| Rahul | 2 | 78.20 | 34.6 |
| Kiran | 2 | 60.00 | 26.5 |
*(dept 1's marks sum to 275.25; dept 2's sum to 226.20 — each student's percentage is their share of their own department's total, and each department's column adds up to 100.0.)*

---

## 9. Frame clauses (brief) — controlling exactly which rows are included

```sql
SUM(marks) OVER (ORDER BY marks DESC ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING) AS moving_sum
```
- By default, when `ORDER BY` is present, the frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (a running total).
- `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` — a moving/rolling window of 3 rows (previous, current, next) — useful for moving averages.
- Not usually needed for basic interview questions, but recognizing this syntax shows deeper understanding.

---

## 🧠 Quick Revision

- Window functions **don't collapse rows** (unlike GROUP BY) — every original row survives, with an extra computed column.
- **ROW_NUMBER** — always unique, ignores ties. **RANK** — ties share a rank, next rank skips. **DENSE_RANK** — ties share a rank, no skipping.
- **LAG/LEAD** — access previous/next row's value; both default to `NULL` at the boundary, override with a 3rd argument.
- **NTILE(n)** — splits rows into n roughly-equal buckets; earlier buckets absorb any remainder.
- **Aggregate + OVER()** — same functions as File 03, but keeps every row instead of collapsing into one per group.
- Can't filter directly on a window function's result in the same query's WHERE — wrap in a subquery/CTE and filter in the outer layer.
- `PARTITION BY` = groups (like GROUP BY, but no collapsing); `ORDER BY` inside `OVER()` = row processing order (matters for ranking/running totals/LAG/LEAD).

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Window Functions — https://dev.mysql.com/doc/refman/8.0/en/window-functions.html
- GeeksforGeeks SQL Window Functions — https://www.geeksforgeeks.org/window-functions-in-sql/

---

## 📝 Interview Q&A — Answered

**Q: Why can't you filter directly on `ROW_NUMBER() = 1` in the same query's WHERE clause?**
A: Window functions are evaluated after WHERE in logical execution order — the row number doesn't exist yet at the WHERE stage. Wrap the query in a subquery/CTE and filter in the outer layer instead.

**Q: Explain the difference between ROW_NUMBER, RANK, and DENSE_RANK using an example with a tie.**
A: For two tied rows in 3rd place: ROW_NUMBER gives them different numbers (e.g. 3 and 4, ignoring the tie). RANK gives both rank 3, then skips to rank 5 for the next row. DENSE_RANK gives both rank 3, then continues at rank 4 with no gap.

**Q: If you want "top 2 distinct scores" rather than "top 2 rows," which function should you use?**
A: `DENSE_RANK` — since it doesn't skip ranks on ties, filtering `dense_rnk <= 2` reliably captures exactly the top 2 distinct score values, however many rows share them.

**Q: With 6 rows and `NTILE(4)`, how are the rows distributed across the 4 groups?**
A: 2, 2, 1, 1 — the earlier groups absorb the remainder when rows don't divide evenly.

**Q: What does `PARTITION BY` do differently from `GROUP BY`?**
A: `PARTITION BY` (used inside `OVER()`) restarts a window function's calculation per group, but keeps every original row in the output. `GROUP BY` collapses all rows in a group down into a single summary row.
