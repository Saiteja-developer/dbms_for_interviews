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
```sql
-- 1. Get the current date and time
SELECT NOW();

-- 2. Get just today's date
SELECT CURDATE();

-- 3. Days since admission, computed against today
SELECT name, admission_date, DATEDIFF(CURDATE(), admission_date) AS days_since_admission FROM students;

-- 4. Insert a row with the current timestamp automatically
INSERT INTO enrollments (student_id, course_id, enrollment_date) VALUES (2, 4, CURDATE());

-- 5. Flag students admitted "today" (rare in practice, but a common pattern for daily reports)
SELECT name FROM students WHERE admission_date = CURDATE();

-- 6. Default a column to the current timestamp automatically (recap from File 00)
-- created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP

-- 7. Compare NOW() precision vs CURDATE() — NOW() includes time, so equality checks against a DATE column need care
SELECT * FROM enrollments WHERE enrollment_date = CURDATE();  -- correct
-- SELECT * FROM enrollments WHERE enrollment_date = NOW();   -- almost never matches a DATE column, time part mismatches

-- 8. Current year "so far" filter
SELECT name FROM students WHERE YEAR(admission_date) = YEAR(CURDATE());
```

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
```sql
-- 1. Extract just the year of admission
SELECT name, YEAR(admission_date) AS admission_year FROM students;

-- 2. Extract just the month
SELECT name, MONTH(admission_date) AS admission_month FROM students;

-- 3. Extract just the day of month
SELECT name, DAY(admission_date) AS admission_day FROM students;

-- 4. Count students admitted per year (YEAR + GROUP BY, a very common pattern)
SELECT YEAR(admission_date) AS year, COUNT(*) AS student_count
FROM students GROUP BY YEAR(admission_date);

-- 5. Students admitted in June specifically, any year
SELECT name FROM students WHERE MONTH(admission_date) = 6;

-- 6. DATE() to strip a time component from a DATETIME/TIMESTAMP column before comparing to a DATE literal
SELECT * FROM enrollments WHERE DATE(enrollment_date) = '2023-08-01';

-- 7. Students admitted in the first half of the year (Jan-Jun)
SELECT name FROM students WHERE MONTH(admission_date) <= 6;

-- 8. Combine YEAR and MONTH for a "year-month" grouping key
SELECT CONCAT(YEAR(admission_date), '-', LPAD(MONTH(admission_date), 2, '0')) AS year_month, COUNT(*)
FROM students GROUP BY year_month;
```

### 2.3 Gotcha
- Filtering with `WHERE YEAR(admission_date) = 2023` works correctly but **can't use an index efficiently** on `admission_date` — MySQL has to compute `YEAR()` for every row. A range filter (`WHERE admission_date BETWEEN '2023-01-01' AND '2023-12-31'`) achieves the same result and can use an index — worth knowing for performance-minded interview answers.

---

## 3. DATEDIFF() — difference between two dates

### 3.1 Syntax
```sql
DATEDIFF(date1, date2)   -- returns date1 - date2, in whole days
```

### 3.2 Examples
```sql
-- 1. Days between two specific dates
SELECT DATEDIFF('2023-08-01', '2023-06-01') AS days_between;   -- 61

-- 2. Days since each student was admitted (as of today)
SELECT name, DATEDIFF(CURDATE(), admission_date) AS days_enrolled FROM students;

-- 3. Order matters — reversing the arguments flips the sign
SELECT DATEDIFF('2023-06-01', '2023-08-01') AS negative_result;   -- -61

-- 4. Days between admission and first enrollment, per student
SELECT s.name, DATEDIFF(MIN(e.enrollment_date), s.admission_date) AS days_to_first_enrollment
FROM students s JOIN enrollments e ON s.student_id = e.student_id
GROUP BY s.name, s.admission_date;

-- 5. Filter students admitted more than 365 days ago
SELECT name FROM students WHERE DATEDIFF(CURDATE(), admission_date) > 365;

-- 6. Average enrollment "age" across all students
SELECT AVG(DATEDIFF(CURDATE(), admission_date)) AS avg_days_enrolled FROM students;

-- 7. Convert a day difference into approximate years
SELECT name, ROUND(DATEDIFF(CURDATE(), admission_date) / 365, 1) AS approx_years FROM students;

-- 8. Rank students by how long they've been enrolled (DATEDIFF + ORDER BY)
SELECT name, DATEDIFF(CURDATE(), admission_date) AS days_enrolled
FROM students ORDER BY days_enrolled DESC;
```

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
```sql
-- 1. 30 days after admission (e.g. an orientation deadline)
SELECT name, DATE_ADD(admission_date, INTERVAL 30 DAY) AS orientation_deadline FROM students;

-- 2. One year after admission (expected end of first year)
SELECT name, DATE_ADD(admission_date, INTERVAL 1 YEAR) AS year_end FROM students;

-- 3. DATE_SUB — 7 days before enrollment (a reminder-window style query)
SELECT enroll_id, DATE_SUB(enrollment_date, INTERVAL 7 DAY) AS reminder_date FROM enrollments;

-- 4. Shorthand +/- INTERVAL syntax (equivalent to DATE_ADD/DATE_SUB)
SELECT name, admission_date + INTERVAL 6 MONTH AS mid_point FROM students;

-- 5. Students admitted within the last 90 days (relative filtering — very common in dashboards)
SELECT name FROM students WHERE admission_date >= DATE_SUB(CURDATE(), INTERVAL 90 DAY);

-- 6. Combine multiple intervals by chaining
SELECT admission_date + INTERVAL 1 YEAR + INTERVAL 2 MONTH AS combined_shift FROM students LIMIT 1;

-- 7. Find enrollments happening within a week of admission
SELECT s.name FROM students s
JOIN enrollments e ON s.student_id = e.student_id
WHERE e.enrollment_date <= DATE_ADD(s.admission_date, INTERVAL 7 DAY);

-- 8. Generate "this time last year" for year-over-year comparisons
SELECT name FROM students WHERE admission_date = DATE_SUB(CURDATE(), INTERVAL 1 YEAR);
```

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
```sql
-- 1. Readable full date
SELECT name, DATE_FORMAT(admission_date, '%W, %M %D %Y') AS readable_date FROM students;
-- 'Thursday, June 1st 2023'

-- 2. Common report format
SELECT name, DATE_FORMAT(admission_date, '%d-%m-%Y') AS dd_mm_yyyy FROM students;
-- '01-06-2023'

-- 3. US-style format
SELECT name, DATE_FORMAT(admission_date, '%m/%d/%Y') AS us_format FROM students;
-- '06/01/2023'

-- 4. Year-month grouping key, cleanly formatted
SELECT DATE_FORMAT(admission_date, '%Y-%m') AS year_month, COUNT(*)
FROM students GROUP BY year_month;

-- 5. Just the month name
SELECT name, DATE_FORMAT(admission_date, '%M') AS month_name FROM students;

-- 6. Just the weekday admitted on (useful to check "do most admissions happen on weekdays?")
SELECT name, DATE_FORMAT(admission_date, '%W') AS weekday FROM students;

-- 7. Compact format for filenames/logs
SELECT DATE_FORMAT(NOW(), '%Y%m%d_%H%i%s') AS timestamp_string;

-- 8. Two-digit year, short format
SELECT name, DATE_FORMAT(admission_date, '%d %b %y') AS short_date FROM students;
-- '01 Jun 23'
```

---

## 6. TIMESTAMPDIFF() — difference in a specific unit (not just days)

### 6.1 Syntax
```sql
TIMESTAMPDIFF(unit, start_datetime, end_datetime)
-- unit: DAY, WEEK, MONTH, YEAR, HOUR, MINUTE, SECOND
```

### 6.2 Examples
```sql
-- 1. Age in months since admission
SELECT name, TIMESTAMPDIFF(MONTH, admission_date, CURDATE()) AS months_enrolled FROM students;

-- 2. Age in years since admission (more accurate than DATEDIFF/365)
SELECT name, TIMESTAMPDIFF(YEAR, admission_date, CURDATE()) AS years_enrolled FROM students;

-- 3. Weeks since admission
SELECT name, TIMESTAMPDIFF(WEEK, admission_date, CURDATE()) AS weeks_enrolled FROM students;

-- 4. DATEDIFF vs TIMESTAMPDIFF — DATEDIFF only ever gives days; TIMESTAMPDIFF gives whichever unit you ask for
SELECT name,
       DATEDIFF(CURDATE(), admission_date) AS days,
       TIMESTAMPDIFF(MONTH, admission_date, CURDATE()) AS months
FROM students;

-- 5. Filter students enrolled for at least 12 months
SELECT name FROM students WHERE TIMESTAMPDIFF(MONTH, admission_date, CURDATE()) >= 12;

-- 6. Time between two enrollments in hours (useful when using DATETIME, not just DATE)
-- SELECT TIMESTAMPDIFF(HOUR, enrollment_datetime_1, enrollment_datetime_2) ...

-- 7. Difference between admission and first enrollment, in weeks
SELECT s.name, TIMESTAMPDIFF(WEEK, s.admission_date, MIN(e.enrollment_date)) AS weeks_to_enroll
FROM students s JOIN enrollments e ON s.student_id = e.student_id
GROUP BY s.name, s.admission_date;

-- 8. TIMESTAMPDIFF used for age-bucketing (grouping students by "years enrolled" range)
SELECT
    CASE
        WHEN TIMESTAMPDIFF(YEAR, admission_date, CURDATE()) < 1 THEN 'New'
        WHEN TIMESTAMPDIFF(YEAR, admission_date, CURDATE()) < 3 THEN 'Established'
        ELSE 'Senior'
    END AS student_tenure,
    COUNT(*)
FROM students GROUP BY student_tenure;
```

---

## 7. A few more useful ones (brief)

```sql
-- LAST_DAY — last day of the month for a given date
SELECT admission_date, LAST_DAY(admission_date) AS month_end FROM students;

-- DAYNAME / MONTHNAME — readable names directly (shortcut for DATE_FORMAT with %W/%M)
SELECT DAYNAME(admission_date), MONTHNAME(admission_date) FROM students;

-- WEEKDAY — 0 (Monday) to 6 (Sunday)
SELECT admission_date, WEEKDAY(admission_date) AS weekday_num FROM students;

-- EXTRACT — standard-SQL alternative to YEAR()/MONTH()/DAY()
SELECT EXTRACT(YEAR FROM admission_date) AS yr FROM students;

-- STR_TO_DATE — parsing a text string INTO a date (the reverse of DATE_FORMAT)
SELECT STR_TO_DATE('01-06-2023', '%d-%m-%Y') AS parsed_date;

-- QUARTER — which quarter of the year
SELECT admission_date, QUARTER(admission_date) AS q FROM students;
```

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
