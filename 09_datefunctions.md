# 09 — Date Functions

> DB used: `college_db` (`students.admission_date`, `enrollments.enrollment_date`).
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Working data
| student_id | name | admission_date |
|-----------:|------|------------------|
| 1 | Aditi | 2023-06-01 |
| 2 | Rahul | 2023-06-03 |
| 3 | Veeraj | 2022-06-05 |
| 4 | Sneha | 2023-06-01 |
| 5 | Kiran | 2023-07-10 |

**enrollments.enrollment_date:** 2023-08-01, 2023-08-01, 2023-08-02, 2022-08-05, 2023-08-03

---

## 1. NOW(), CURDATE(), CURTIME() — getting the current date/time

### 1.1 Syntax
```sql
NOW()         -- current date AND time, e.g. 2026-07-25 14:32:10
CURDATE()     -- current date only, e.g. 2026-07-25
CURTIME()     -- current time only, e.g. 14:32:10
CURRENT_DATE() / CURRENT_TIME() / CURRENT_TIMESTAMP()   -- standard-SQL aliases for the same things
```

### 1.2 Examples

> A note before these examples: anything using `CURDATE()`/`NOW()` gives a result that depends on **today's date** — shown below "as of" the date this was written (2026-07-26), and will genuinely be different every time you actually run it. This is unlike every other file in this series, where the data is fixed and the output never changes.

```sql
-- 1. Get the current date and time
SELECT NOW();
```
**Output (as of 2026-07-26):** `2026-07-26 14:32:10` *(exact time varies; the date won't, for the rest of today)*

```sql
-- 2. Get just today's date
SELECT CURDATE();
```
**Output (as of 2026-07-26):** `2026-07-26`

```sql
-- 3. Days since admission, computed against today
SELECT name, admission_date, DATEDIFF(CURDATE(), admission_date) AS days_since_admission FROM students;
```
**Output (as of 2026-07-26):** Aditi ≈ 1151 days, Rahul ≈ 1149 days, Veeraj ≈ 1512 days, Sneha ≈ 1151 days, Kiran ≈ 1112 days — these numbers increase by 1 every day this query is re-run.

```sql
-- 4. Insert a row with the current timestamp automatically
INSERT INTO enrollments (student_id, course_id, enrollment_date) VALUES (2, 4, CURDATE());
```
**Output:** `1 row inserted` — Rahul is enrolled in course 4 with today's date recorded as `enrollment_date`.

```sql
-- 5. Flag students admitted "today" (rare in practice, but a common pattern for daily reports)
SELECT name FROM students WHERE admission_date = CURDATE();
```
**Output:** *(0 rows — nobody in our fixed dataset happens to have an admission_date matching today; this query is meant to run daily against live, growing data, not against a static historical table like ours.)*

```sql
-- 6. Default a column to the current timestamp automatically (recap from File 00)
-- created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```
*(Not a runnable query on its own — a column-definition snippet, recapping File 00's DEFAULT CURRENT_TIMESTAMP pattern.)*

```sql
-- 7. Compare NOW() precision vs CURDATE() — NOW() includes time, so equality checks against a DATE column need care
SELECT * FROM enrollments WHERE enrollment_date = CURDATE();  -- correct
-- SELECT * FROM enrollments WHERE enrollment_date = NOW();   -- almost never matches a DATE column, time part mismatches
```
**Output:** `0 rows` for the active (uncommented) query today, since none of our enrollment dates happen to be today — but the point of this example is the *comparison*, not the row count: the commented-out `NOW()` version would fail to match even a row genuinely dated today, since `NOW()` carries a time component (e.g. `14:32:10`) that a plain `DATE` column never has.

```sql
-- 8. Current year "so far" filter
SELECT name FROM students WHERE YEAR(admission_date) = YEAR(CURDATE());
```
**Output (as of 2026):** *(0 rows — nobody in our data was admitted in 2026; this becomes non-empty only once new students are actually enrolled in the current year.)*

---

## 2. DATE(), YEAR(), MONTH(), DAY() — extracting parts of a date

### 2.1 Syntax
```sql
DATE(datetime_expr)   -- strips the time portion off a DATETIME/TIMESTAMP
YEAR(date_expr)
MONTH(date_expr)
DAY(date_expr)
```

### 2.2 Examples

**1. Extract just the year of admission:**
```sql
SELECT name, YEAR(admission_date) AS admission_year FROM students;
```
**Output:** Aditi 2023, Rahul 2023, Veeraj 2022, Sneha 2023, Kiran 2023

**2. Extract just the month:**
```sql
SELECT name, MONTH(admission_date) AS admission_month FROM students;
```
**Output:** Aditi 6, Rahul 6, Veeraj 6, Sneha 6, Kiran 7

**3. Extract just the day of month:**
```sql
SELECT name, DAY(admission_date) AS admission_day FROM students;
```
**Output:** Aditi 1, Rahul 3, Veeraj 5, Sneha 1, Kiran 10

**4. Count students admitted per year:**
```sql
SELECT YEAR(admission_date) AS year, COUNT(*) AS student_count
FROM students GROUP BY YEAR(admission_date);
```
**Output:** 2022 → 1 (Veeraj), 2023 → 4 (Aditi, Rahul, Sneha, Kiran)

**5. Students admitted in June specifically, any year:**
```sql
SELECT name FROM students WHERE MONTH(admission_date) = 6;
```
**Output:** Aditi, Rahul, Veeraj, Sneha *(Kiran, admitted in July, is excluded)*

**6. DATE() to strip a time component before comparing to a DATE literal:**
```sql
SELECT * FROM enrollments WHERE DATE(enrollment_date) = '2023-08-01';
```
**Output:** the two enrollment rows dated 2023-08-01 — both belong to Aditi (student 1), one for Data Structures, one for DBMS.

**7. Students admitted in the first half of the year (Jan-Jun):**
```sql
SELECT name FROM students WHERE MONTH(admission_date) <= 6;
```
**Output:** Aditi, Rahul, Veeraj, Sneha *(identical result to Example 5 here, since every June-or-earlier admission in our data happens to be exactly in June)*

**8. Combine YEAR and MONTH for a "year-month" grouping key:**
```sql
SELECT CONCAT(YEAR(admission_date), '-', LPAD(MONTH(admission_date), 2, '0')) AS year_month, COUNT(*)
FROM students GROUP BY year_month;
```
**Output:** `2022-06` → 1 (Veeraj), `2023-06` → 3 (Aditi, Rahul, Sneha), `2023-07` → 1 (Kiran)

### 2.3 Gotcha
- Filtering with `WHERE YEAR(admission_date) = 2023` works correctly but **can't use an index efficiently** on `admission_date` — MySQL has to compute `YEAR()` for every row. A range filter (`WHERE admission_date BETWEEN '2023-01-01' AND '2023-12-31'`) achieves the same result and can use an index — worth knowing for performance-minded interview answers.

---

## 3. DATEDIFF() — difference between two dates

### 3.1 Syntax
```sql
DATEDIFF(date1, date2)   -- returns date1 - date2, in whole days
```

### 3.2 Examples

**1. Days between two specific dates (fixed — never changes):**
```sql
SELECT DATEDIFF('2023-08-01', '2023-06-01') AS days_between;
```
**Output:** `61`

**2. Days since each student was admitted, as of today:**
```sql
SELECT name, DATEDIFF(CURDATE(), admission_date) AS days_enrolled FROM students;
```
**Output (as of 2026-07-26):** Aditi ≈ 1151, Rahul ≈ 1149, Veeraj ≈ 1512, Sneha ≈ 1151, Kiran ≈ 1112 — same values as Section 1 Example 3, and equally date-dependent.

**3. Order matters — reversing the arguments flips the sign (fixed):**
```sql
SELECT DATEDIFF('2023-06-01', '2023-08-01') AS negative_result;
```
**Output:** `-61` *(same two dates as Example 1, arguments swapped, sign flipped)*

**4. Days between admission and first enrollment, per student (fixed — both dates are stored, not "today"):**
```sql
SELECT s.name, DATEDIFF(MIN(e.enrollment_date), s.admission_date) AS days_to_first_enrollment
FROM students s JOIN enrollments e ON s.student_id = e.student_id
GROUP BY s.name, s.admission_date;
```
**Output:** Aditi 61, Rahul 60, Veeraj 61, Sneha 63 *(Kiran has no enrollment record, so the INNER JOIN drops her from this result entirely)*

**5. Filter students admitted more than 365 days ago, as of today:**
```sql
SELECT name FROM students WHERE DATEDIFF(CURDATE(), admission_date) > 365;
```
**Output (as of 2026-07-26):** all 5 students — every admission date in our data is well over a year in the past by now.

**6. Average enrollment "age" across all students, as of today:**
```sql
SELECT AVG(DATEDIFF(CURDATE(), admission_date)) AS avg_days_enrolled FROM students;
```
**Output (as of 2026-07-26):** ≈ 1215 days *(average of the 5 values from Example 2)*

**7. Convert a day difference into approximate years, as of today:**
```sql
SELECT name, ROUND(DATEDIFF(CURDATE(), admission_date) / 365, 1) AS approx_years FROM students;
```
**Output (as of 2026-07-26):** Aditi ≈ 3.2, Rahul ≈ 3.1, Veeraj ≈ 4.1, Sneha ≈ 3.2, Kiran ≈ 3.0

**8. Rank students by how long they've been enrolled, as of today:**
```sql
SELECT name, DATEDIFF(CURDATE(), admission_date) AS days_enrolled
FROM students ORDER BY days_enrolled DESC;
```
**Output (as of 2026-07-26):** Veeraj (≈1512, longest-enrolled — he was admitted earliest, in 2022), then Aditi and Sneha (tied ≈1151), Rahul (≈1149), Kiran (≈1112, shortest — most recently admitted).

---

## 4. DATE_ADD() and DATE_SUB() — shifting a date forward/backward

### 4.1 Syntax
```sql
DATE_ADD(date_expr, INTERVAL n unit)
DATE_SUB(date_expr, INTERVAL n unit)
-- unit: DAY, WEEK, MONTH, YEAR, HOUR, MINUTE, SECOND, etc.
-- shorthand: date_expr + INTERVAL n unit  /  date_expr - INTERVAL n unit
```

### 4.2 Examples

**1. 30 days after admission (fixed):**
```sql
SELECT name, DATE_ADD(admission_date, INTERVAL 30 DAY) AS orientation_deadline FROM students;
```
**Output:** Aditi 2023-07-01, Rahul 2023-07-03, Veeraj 2022-07-05, Sneha 2023-07-01, Kiran 2023-08-09

**2. One year after admission (fixed):**
```sql
SELECT name, DATE_ADD(admission_date, INTERVAL 1 YEAR) AS year_end FROM students;
```
**Output:** Aditi 2024-06-01, Rahul 2024-06-03, Veeraj 2023-06-05, Sneha 2024-06-01, Kiran 2024-07-10

**3. DATE_SUB — 7 days before enrollment (fixed):**
```sql
SELECT enroll_id, DATE_SUB(enrollment_date, INTERVAL 7 DAY) AS reminder_date FROM enrollments;
```
**Output:** for the enrollment dated 2023-08-01 → reminder 2023-07-25 (×2, both of Aditi's enrollments); 2023-08-02 → 2023-07-26 (Rahul); 2022-08-05 → 2022-07-29 (Veeraj); 2023-08-03 → 2023-07-27 (Sneha).

**4. Shorthand +/- INTERVAL syntax (fixed):**
```sql
SELECT name, admission_date + INTERVAL 6 MONTH AS mid_point FROM students;
```
**Output:** Aditi 2023-12-01, Rahul 2023-12-03, Veeraj 2022-12-05, Sneha 2023-12-01, Kiran 2024-01-10

**5. Students admitted within the last 90 days, as of today:**
```sql
SELECT name FROM students WHERE admission_date >= DATE_SUB(CURDATE(), INTERVAL 90 DAY);
```
**Output (as of 2026-07-26):** *(0 rows — every admission date in our fixed dataset is years in the past, well outside any 90-day window from today)*

**6. Combine multiple intervals by chaining (fixed):**
```sql
SELECT admission_date + INTERVAL 1 YEAR + INTERVAL 2 MONTH AS combined_shift FROM students LIMIT 1;
```
**Output:** `2024-08-01` *(taking the first row, Aditi's 2023-06-01, shifted forward 1 year + 2 months)*

**7. Find enrollments happening within a week of admission (fixed):**
```sql
SELECT s.name FROM students s
JOIN enrollments e ON s.student_id = e.student_id
WHERE e.enrollment_date <= DATE_ADD(s.admission_date, INTERVAL 7 DAY);
```
**Output:** *(0 rows — every student's earliest enrollment happens roughly 60 days after admission, per Section 3 Example 4, far outside a 7-day window)*

**8. Generate "this time last year" for year-over-year comparisons, as of today:**
```sql
SELECT name FROM students WHERE admission_date = DATE_SUB(CURDATE(), INTERVAL 1 YEAR);
```
**Output (as of 2026-07-26, meaning "exactly 2025-07-26"):** *(0 rows — nobody was admitted on that specific date in our fixed dataset)*

---

## 5. DATE_FORMAT() — formatting a date as readable text

### 5.1 Syntax
```sql
DATE_FORMAT(date_expr, format_string)
```
| Format specifier | Meaning | Example |
|-------------------|---------|---------|
| `%Y` | 4-digit year | 2023 |
| `%y` | 2-digit year | 23 |
| `%M` | Full month name | June |
| `%m` | 2-digit month | 06 |
| `%D` | Day with suffix | 1st |
| `%d` | 2-digit day | 01 |
| `%W` | Full weekday name | Thursday |

### 5.2 Examples

**1. Readable full date (fixed):**
```sql
SELECT name, DATE_FORMAT(admission_date, '%W, %M %D %Y') AS readable_date FROM students;
```
**Output:** Aditi → `Thursday, June 1st 2023`, Rahul → `Saturday, June 3rd 2023`, Veeraj → `Sunday, June 5th 2022`, Sneha → `Thursday, June 1st 2023`, Kiran → `Monday, July 10th 2023`

**2. Common report format (fixed):**
```sql
SELECT name, DATE_FORMAT(admission_date, '%d-%m-%Y') AS dd_mm_yyyy FROM students;
```
**Output:** Aditi `01-06-2023`, Rahul `03-06-2023`, Veeraj `05-06-2022`, Sneha `01-06-2023`, Kiran `10-07-2023`

**3. US-style format (fixed):**
```sql
SELECT name, DATE_FORMAT(admission_date, '%m/%d/%Y') AS us_format FROM students;
```
**Output:** Aditi `06/01/2023`, Rahul `06/03/2023`, Veeraj `06/05/2022`, Sneha `06/01/2023`, Kiran `07/10/2023`

**4. Year-month grouping key, cleanly formatted (fixed):**
```sql
SELECT DATE_FORMAT(admission_date, '%Y-%m') AS year_month, COUNT(*)
FROM students GROUP BY year_month;
```
**Output:** identical grouping to Section 2 Example 8 — `2022-06` → 1, `2023-06` → 3, `2023-07` → 1.

**5. Just the month name (fixed):**
```sql
SELECT name, DATE_FORMAT(admission_date, '%M') AS month_name FROM students;
```
**Output:** Aditi June, Rahul June, Veeraj June, Sneha June, Kiran July

**6. Just the weekday admitted on (fixed):**
```sql
SELECT name, DATE_FORMAT(admission_date, '%W') AS weekday FROM students;
```
**Output:** Aditi Thursday, Rahul Saturday, Veeraj Sunday, Sneha Thursday, Kiran Monday

**7. Compact format for filenames/logs, as of right now:**
```sql
SELECT DATE_FORMAT(NOW(), '%Y%m%d_%H%i%s') AS timestamp_string;
```
**Output (as of 2026-07-26, 14:32:10):** `20260726_143210` *(the exact value depends on the second the query runs)*

**8. Two-digit year, short format (fixed):**
```sql
SELECT name, DATE_FORMAT(admission_date, '%d %b %y') AS short_date FROM students;
```
**Output:** Aditi `01 Jun 23`, Rahul `03 Jun 23`, Veeraj `05 Jun 22`, Sneha `01 Jun 23`, Kiran `10 Jul 23`

---

## 6. TIMESTAMPDIFF() — difference in a specific unit (not just days)

### 6.1 Syntax
```sql
TIMESTAMPDIFF(unit, start_datetime, end_datetime)
-- unit: DAY, WEEK, MONTH, YEAR, HOUR, MINUTE, SECOND
```

### 6.2 Examples

**1. Age in months since admission, as of today:**
```sql
SELECT name, TIMESTAMPDIFF(MONTH, admission_date, CURDATE()) AS months_enrolled FROM students;
```
**Output (as of 2026-07-26):** Aditi ≈ 37, Rahul ≈ 37, Veeraj ≈ 49, Sneha ≈ 37, Kiran ≈ 36

**2. Age in years since admission, as of today:**
```sql
SELECT name, TIMESTAMPDIFF(YEAR, admission_date, CURDATE()) AS years_enrolled FROM students;
```
**Output (as of 2026-07-26):** Aditi 3, Rahul 3, Veeraj 4, Sneha 3, Kiran 3

**3. Weeks since admission, as of today:**
```sql
SELECT name, TIMESTAMPDIFF(WEEK, admission_date, CURDATE()) AS weeks_enrolled FROM students;
```
**Output (as of 2026-07-26):** Aditi ≈ 164, Rahul ≈ 164, Veeraj ≈ 216, Sneha ≈ 164, Kiran ≈ 158

**4. DATEDIFF vs TIMESTAMPDIFF side by side, as of today:**
```sql
SELECT name,
       DATEDIFF(CURDATE(), admission_date) AS days,
       TIMESTAMPDIFF(MONTH, admission_date, CURDATE()) AS months
FROM students;
```
**Output (as of 2026-07-26):** e.g. Aditi → `days ≈ 1151`, `months ≈ 37` — the same underlying gap, expressed in two different units.

**5. Filter students enrolled for at least 12 months, as of today:**
```sql
SELECT name FROM students WHERE TIMESTAMPDIFF(MONTH, admission_date, CURDATE()) >= 12;
```
**Output (as of 2026-07-26):** all 5 students — everyone was admitted well over a year ago by now.

**6. Time between two enrollments in hours (illustrative, not runnable against our schema — `enrollment_date` is a DATE, not a DATETIME, so there's no time component to measure in hours here.)**

**7. Difference between admission and first enrollment, in weeks (fixed — both dates are stored):**
```sql
SELECT s.name, TIMESTAMPDIFF(WEEK, s.admission_date, MIN(e.enrollment_date)) AS weeks_to_enroll
FROM students s JOIN enrollments e ON s.student_id = e.student_id
GROUP BY s.name, s.admission_date;
```
**Output:** Aditi 8, Rahul 8, Veeraj 8, Sneha 9 *(consistent with the day-counts from Section 3 Example 4 — 60-63 days is 8-9 weeks; Kiran is absent, same reason as before.)*

**8. TIMESTAMPDIFF used for age-bucketing, as of today:**
```sql
SELECT
    CASE
        WHEN TIMESTAMPDIFF(YEAR, admission_date, CURDATE()) < 1 THEN 'New'
        WHEN TIMESTAMPDIFF(YEAR, admission_date, CURDATE()) < 3 THEN 'Established'
        ELSE 'Senior'
    END AS student_tenure,
    COUNT(*)
FROM students GROUP BY student_tenure;
```
**Output (as of 2026-07-26):** `Senior` → 5 *(every student has been enrolled 3+ years by now, so all 5 land in the same bucket — this query would show more interesting variation on a table with recently-admitted students too)*

---

## 7. A few more useful ones (brief)

```sql
-- LAST_DAY — last day of the month for a given date
SELECT admission_date, LAST_DAY(admission_date) AS month_end FROM students;
```
**Output:** Aditi 2023-06-01 → 2023-06-30, Rahul 2023-06-03 → 2023-06-30, Veeraj 2022-06-05 → 2022-06-30, Sneha 2023-06-01 → 2023-06-30, Kiran 2023-07-10 → 2023-07-31

```sql
-- DAYNAME / MONTHNAME — readable names directly (shortcut for DATE_FORMAT with %W/%M)
SELECT DAYNAME(admission_date), MONTHNAME(admission_date) FROM students;
```
**Output:** matches Section 5 Examples 5 and 6 exactly, just retrieved via dedicated functions instead of `DATE_FORMAT` — e.g. Aditi → `Thursday`, `June`.

```sql
-- WEEKDAY — 0 (Monday) to 6 (Sunday)
SELECT admission_date, WEEKDAY(admission_date) AS weekday_num FROM students;
```
**Output:** Aditi (Thursday) → 3, Rahul (Saturday) → 5, Veeraj (Sunday) → 6, Sneha (Thursday) → 3, Kiran (Monday) → 0

```sql
-- EXTRACT — standard-SQL alternative to YEAR()/MONTH()/DAY()
SELECT EXTRACT(YEAR FROM admission_date) AS yr FROM students;
```
**Output:** identical to Section 2 Example 1 — Aditi 2023, Rahul 2023, Veeraj 2022, Sneha 2023, Kiran 2023.

```sql
-- STR_TO_DATE — parsing a text string INTO a date (the reverse of DATE_FORMAT)
SELECT STR_TO_DATE('01-06-2023', '%d-%m-%Y') AS parsed_date;
```
**Output:** `2023-06-01` *(a proper DATE value, parsed from the day-month-year text string)*

```sql
-- QUARTER — which quarter of the year
SELECT admission_date, QUARTER(admission_date) AS q FROM students;
```
**Output:** Aditi/Rahul/Veeraj/Sneha (all June) → Q2; Kiran (July) → Q3

---

## 8. Combined realistic example

```sql
-- A tenure report: readable admission date, days enrolled, and a tenure bucket
SELECT
    name,
    DATE_FORMAT(admission_date, '%d %M %Y') AS admission_readable,
    DATEDIFF(CURDATE(), admission_date) AS days_enrolled,
    CASE
        WHEN TIMESTAMPDIFF(YEAR, admission_date, CURDATE()) < 1 THEN 'New'
        WHEN TIMESTAMPDIFF(YEAR, admission_date, CURDATE()) < 3 THEN 'Established'
        ELSE 'Senior'
    END AS tenure
FROM students
ORDER BY days_enrolled DESC;
```

**Output (as of 2026-07-26):**
| name | admission_readable | days_enrolled | tenure |
|------|--------------------------|-------------------|--------|
| Veeraj | 05 June 2022 | ≈1512 | Senior |
| Aditi | 01 June 2023 | ≈1151 | Senior |
| Sneha | 01 June 2023 | ≈1151 | Senior |
| Rahul | 03 June 2023 | ≈1149 | Senior |
| Kiran | 10 July 2023 | ≈1112 | Senior |
*(The `days_enrolled` figures will have grown by the time you read this — but the readable dates, sort order, and "Senior" bucket assignment stay correct regardless of exactly when the query runs, since everyone already clears the 3-year threshold.)*

---

## 🧠 Quick Revision

- **NOW()** = date+time; **CURDATE()** = date only — mixing them up when comparing to a DATE column is a common bug.
- **YEAR/MONTH/DAY** extract parts, but wrapping an indexed column in them (`WHERE YEAR(col) = ...`) blocks index usage — prefer a range filter for performance.
- **DATEDIFF** always returns whole **days**, `date1 - date2` (order matters, can go negative).
- **DATE_ADD/DATE_SUB** (or `+ INTERVAL` / `- INTERVAL` shorthand) shift a date by a chosen unit.
- **DATE_FORMAT** turns a date into custom-formatted text — `%Y %M %D %W` etc.
- **TIMESTAMPDIFF** gives a difference in *any* unit (not just days like DATEDIFF) — more flexible for "months/years enrolled" style calculations.
- **LAST_DAY, DAYNAME, MONTHNAME, WEEKDAY, EXTRACT, STR_TO_DATE, QUARTER** — smaller utility functions worth recognizing by name.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Date and Time Functions — https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html
- GeeksforGeeks SQL Date Functions — https://www.geeksforgeeks.org/mysql-date-time-functions/

---

## 📝 Interview Q&A — Answered

**Q: Difference between NOW() and CURDATE()?**
A: `NOW()` returns the current date AND time; `CURDATE()` returns just the date. Comparing a DATE column to `NOW()` almost never matches, since the time portion rarely lines up.

**Q: Why does `WHERE YEAR(admission_date) = 2023` hurt performance?**
A: Wrapping an indexed column in a function forces MySQL to compute that function for every row, which blocks normal index usage. A range filter (`admission_date BETWEEN '2023-01-01' AND '2023-12-31'`) gets the same rows while staying index-friendly.

**Q: DATEDIFF vs TIMESTAMPDIFF?**
A: `DATEDIFF` always returns a difference in whole days. `TIMESTAMPDIFF` returns a difference in whichever unit you specify (DAY, WEEK, MONTH, YEAR, etc.) — more flexible for things like "years enrolled."

**Q: What does `DATEDIFF('2023-06-01', '2023-08-01')` return, and why?**
A: A negative number — `DATEDIFF` computes `date1 - date2`, so reversing the argument order flips the sign.

**Q: How would you format a date as DD-MM-YYYY?**
A: `DATE_FORMAT(date_column, '%d-%m-%Y')`.
