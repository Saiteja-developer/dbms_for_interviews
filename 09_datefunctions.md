# 09 — Date Functions

> **Database:** `college_db` (`students.admission_date`, `enrollments.enrollment_date`).
> **Format:** every example = **Question → Query → Output → Why**.
> **Fixed "today":** `CURDATE()` changes every day, so its output would change too. In the examples we pretend **today is `2024-01-01`** and write that date in the query. In real code, replace `'2024-01-01'` with `CURDATE()`.
> 🎯 = asked a lot in interviews. 💼 = habit for real jobs.
> Sources: MySQL 8.0 Reference Manual, GeeksforGeeks

---

## 0. Data used (the first 5 students)

By now `students` also holds Meera and Arjun. To keep every output short and easy to check, we query a small **view** that holds only the first 5 students:
```sql
CREATE VIEW students5 AS SELECT * FROM students WHERE student_id <= 5;
```
Every query below uses `students5` instead of `students`. On your full table the counts would be higher (all 7 students).

| student_id | name | admission_date | weekday |
|---:|---|---|---|
| 1 | Aditi | 2023-06-01 | Thursday |
| 2 | Rahul | 2023-06-03 | Saturday |
| 3 | Veeraj | 2022-06-05 | Sunday |
| 4 | Sneha | 2023-06-01 | Thursday |
| 5 | Kiran | 2023-07-10 | Monday |

`enrollments.enrollment_date`: Aditi 2023-08-01 (twice), Rahul 2023-08-02, Veeraj 2022-08-05, Sneha 2023-08-03. Kiran has none.

---

## 1. NOW, CURDATE, CURTIME — "right now"

| Function | Gives | Example |
|---|---|---|
| `NOW()` | date **and** time | `2024-01-01 14:32:10` |
| `CURDATE()` | date only | `2024-01-01` |
| `CURTIME()` | time only | `14:32:10` |

🎯 **`NOW()` vs `CURDATE()` gotcha:** `WHERE enrollment_date = NOW()` almost never matches a `DATE` column, because `NOW()` carries a time (`14:32:10`) that a date does not have. Compare a date to `CURDATE()`.
💼 To stamp rows automatically: `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`.

---

## 2. YEAR, MONTH, DAY — pulling out parts

**Question:** How many students were admitted in each year?
```sql
SELECT YEAR(admission_date) AS admission_year, COUNT(*) AS students
FROM students5
GROUP BY YEAR(admission_date)
ORDER BY admission_year;
```
| admission_year | students |
|---:|---:|
| 2022 | 1 |
| 2023 | 4 |

**Question:** How many were admitted in each month?
```sql
SELECT DATE_FORMAT(admission_date, '%Y-%m') AS ym, COUNT(*) AS students
FROM students5 GROUP BY ym ORDER BY ym;
```
| ym | students |
|---|---:|
| 2022-06 | 1 |
| 2023-06 | 3 |
| 2023-07 | 1 |

**Why:** `MONTH(admission_date)` alone would mix June 2022 and June 2023. Group by year **and** month (the `'%Y-%m'` format does both).
> ⚠️ Do not name a column `year_month`. It is a **reserved word** in MySQL and gives a syntax error. We used `ym`.

### 🎯 Filter by year the fast way
**Question:** Who was admitted in 2023?
```sql
SELECT name FROM students5 WHERE YEAR(admission_date) = 2023;                                  -- works, but slow on big tables

SELECT name FROM students5 WHERE admission_date >= '2023-01-01' AND admission_date < '2024-01-01';   -- fast
```
**Output (both):** Aditi, Rahul, Sneha, Kiran

**Why:** wrapping the column in `YEAR()` makes MySQL compute it for every row and ignore the index on `admission_date`. A plain range lets MySQL use the index. (Same idea as File 02, Section 8.)
> The `< '2024-01-01'` ending is also safe for `DATETIME` columns.

---

## 3. 🎯 DATEDIFF — days between two dates

```sql
DATEDIFF(date1, date2)    -- date1 minus date2, in whole DAYS
```

### Example 1 — and the order matters
**Question:** How many days from 1 June 2023 to 1 August 2023? And what if the order is swapped?
```sql
SELECT DATEDIFF('2023-08-01', '2023-06-01') AS forward,
       DATEDIFF('2023-06-01', '2023-08-01') AS backward;
```
| forward | backward |
|---:|---:|
| 61 | -61 |

### Example 2 — days between two columns
**Question:** How many days passed between each student's admission and their first enrollment?
```sql
SELECT s.name, DATEDIFF(MIN(e.enrollment_date), s.admission_date) AS days_to_first_enrollment
FROM students5 s
JOIN enrollments e ON s.student_id = e.student_id
GROUP BY s.student_id, s.name, s.admission_date
ORDER BY s.student_id;
```
| name | days_to_first_enrollment |
|---|---:|
| Aditi | 61 |
| Rahul | 60 |
| Veeraj | 61 |
| Sneha | 63 |

**Why:** `MIN` picks each student's earliest enrollment. Kiran is missing because the INNER JOIN drops students with no enrollment (use LEFT JOIN to keep him with NULL).

### Example 3 — "as of today"
**Question:** How many days has each student been with us? (Today = 2024-01-01)
```sql
SELECT name, DATEDIFF('2024-01-01', admission_date) AS days_enrolled   -- real code: CURDATE()
FROM students5 ORDER BY days_enrolled DESC;
```
| name | days_enrolled |
|---|---:|
| Veeraj | 575 |
| Aditi | 214 |
| Sneha | 214 |
| Rahul | 212 |
| Kiran | 175 |

---

## 4. DATE_ADD and DATE_SUB — move a date

```sql
DATE_ADD(date, INTERVAL n unit)       date + INTERVAL n unit      -- shorthand
DATE_SUB(date, INTERVAL n unit)       date - INTERVAL n unit
-- unit: DAY, WEEK, MONTH, YEAR, HOUR, MINUTE, SECOND ...
```

**Question:** Give each student a deadline 30 days after admission, and a "one-year mark".
```sql
SELECT name, admission_date,
       DATE_ADD(admission_date, INTERVAL 30 DAY)  AS deadline,
       admission_date + INTERVAL 1 YEAR           AS one_year_mark
FROM students5;
```
| name | admission_date | deadline | one_year_mark |
|---|---|---|---|
| Aditi | 2023-06-01 | 2023-07-01 | 2024-06-01 |
| Rahul | 2023-06-03 | 2023-07-03 | 2024-06-03 |
| Veeraj | 2022-06-05 | 2022-07-05 | 2023-06-05 |
| Sneha | 2023-06-01 | 2023-07-01 | 2024-06-01 |
| Kiran | 2023-07-10 | 2023-08-09 | 2024-07-10 |

**💼 Common use — "in the last N days":**
```sql
SELECT name FROM students5 WHERE admission_date >= CURDATE() - INTERVAL 90 DAY;
```
The column stays bare on the left, so the index can be used.

---

## 5. 🎯 DATE_FORMAT — dates as text

```sql
DATE_FORMAT(date, 'format')
```

| Code | Meaning | Example |
|---|---|---|
| `%Y` / `%y` | 4-digit / 2-digit year | 2023 / 23 |
| `%m` / `%d` | 2-digit month / day | 06 / 01 |
| `%M` / `%b` | month name / short month name | June / Jun |
| `%W` | weekday name | Thursday |
| `%D` | day with suffix | 1st |
| `%H:%i:%s` | hour:minute:second | 14:32:10 |

**Question:** Show admission dates as `DD-MM-YYYY` and in a friendly form.
```sql
SELECT name,
       DATE_FORMAT(admission_date, '%d-%m-%Y')       AS dd_mm_yyyy,
       DATE_FORMAT(admission_date, '%W, %M %D %Y')   AS friendly
FROM students5;
```
| name | dd_mm_yyyy | friendly |
|---|---|---|
| Aditi | 01-06-2023 | Thursday, June 1st 2023 |
| Rahul | 03-06-2023 | Saturday, June 3rd 2023 |
| Veeraj | 05-06-2022 | Sunday, June 5th 2022 |
| Sneha | 01-06-2023 | Thursday, June 1st 2023 |
| Kiran | 10-07-2023 | Monday, July 10th 2023 |

**Reverse direction — text to date:** `STR_TO_DATE('01-06-2023', '%d-%m-%Y')` → `2023-06-01`. Use it when importing dates written in a non-standard format.
> 💼 **At work:** keep dates as real `DATE` columns and format only when you **show** them. Storing dates as text breaks sorting and date maths.

---

## 6. 🎯 TIMESTAMPDIFF — difference in any unit

```sql
TIMESTAMPDIFF(unit, start, end)     -- unit: YEAR, MONTH, WEEK, DAY, HOUR, MINUTE, SECOND
```
`DATEDIFF` only gives days. `TIMESTAMPDIFF` gives full months, years, hours... (whole completed units).

**Question:** How many full months and years has each student been enrolled? (Today = 2024-01-01)
```sql
SELECT name,
       TIMESTAMPDIFF(MONTH, admission_date, '2024-01-01') AS months,
       TIMESTAMPDIFF(YEAR,  admission_date, '2024-01-01') AS years
FROM students5 ORDER BY student_id;
```
| name | months | years |
|---|---:|---:|
| Aditi | 7 | 0 |
| Rahul | 6 | 0 |
| Veeraj | 18 | 1 |
| Sneha | 7 | 0 |
| Kiran | 5 | 0 |

**Why:** Rahul: 3 June → 1 Jan is 6 months and a few days, so only 6 *full* months count.

### 🎯 Age or tenure — the right way
**Question:** Group students into "New" (under 1 year) and "Established" (1 to under 3 years).
```sql
SELECT CASE WHEN TIMESTAMPDIFF(YEAR, admission_date, '2024-01-01') < 1 THEN 'New'
            WHEN TIMESTAMPDIFF(YEAR, admission_date, '2024-01-01') < 3 THEN 'Established'
            ELSE 'Senior' END AS tenure,
       COUNT(*) AS students
FROM students5 GROUP BY tenure ORDER BY students DESC;
```
| tenure | students |
|---|---:|
| New | 4 |
| Established | 1 |

**Why:** `TIMESTAMPDIFF(YEAR, birth_date, CURDATE())` is the correct way to compute an **age**. `DATEDIFF(...) / 365` is only an approximation, because of leap years.

---

## 7. Handy small functions

| Function | What it gives | Example |
|---|---|---|
| `LAST_DAY(date)` | last day of that month | `LAST_DAY('2023-06-03')` → `2023-06-30` |
| `DAYNAME(date)` / `MONTHNAME(date)` | names | `DAYNAME('2023-06-01')` → `Thursday` |
| `WEEKDAY(date)` | 0 = Monday ... 6 = Sunday | `WEEKDAY('2023-06-01')` → `3` |
| `QUARTER(date)` | 1 to 4 | `QUARTER('2023-07-10')` → `3` |
| `EXTRACT(YEAR FROM date)` | standard-SQL version of `YEAR()` | `EXTRACT(YEAR FROM '2023-06-01')` → `2023` |
| `DATE(datetime)` | drops the time part | `DATE('2023-06-01 14:32:10')` → `2023-06-01` |

---

## 8. 🎯 Interview drill — "What does this return?"

**D1.** `SELECT DATEDIFF('2023-06-01', '2023-08-01');`
**D2.** `SELECT '2023-06-30' + INTERVAL 1 DAY;`
**D3.** `SELECT LAST_DAY('2024-02-10');`
**D4.** Why is `WHERE DATE_FORMAT(admission_date, '%Y') = '2023'` a poor filter?

<details>
<summary>Answers</summary>

| # | Answer | Why |
|---|---|---|
| D1 | **-61** | First date minus second date, so swapping the order flips the sign. |
| D2 | **2023-07-01** | MySQL rolls over to the next month correctly. |
| D3 | **2024-02-29** | 2024 is a leap year. |
| D4 | It wraps the column in a function | MySQL cannot use the index. Use `admission_date >= '2023-01-01' AND admission_date < '2024-01-01'`. |

</details>

---

## 9. Practice

**Q1.** Which students were admitted on a weekend?
**Q2.** Show each student's admission month name and the last day of that month.
**Q3.** List students admitted in the 30 days before 2023-07-01.

<details>
<summary>Answers</summary>

```sql
-- Q1 → Rahul (Saturday), Veeraj (Sunday)
SELECT name FROM students5 WHERE WEEKDAY(admission_date) IN (5, 6);

-- Q2 → Aditi June 2023-06-30 ... Kiran July 2023-07-31
SELECT name, MONTHNAME(admission_date) AS month_name, LAST_DAY(admission_date) AS month_end
FROM students5;

-- Q3 → Aditi, Rahul, Sneha
SELECT name FROM students5
WHERE admission_date >= '2023-07-01' - INTERVAL 30 DAY AND admission_date < '2023-07-01';
```
</details>

---

## 🧠 Quick Revision

- **NOW()** = date + time. **CURDATE()** = date only. Compare a `DATE` column with `CURDATE()`, not `NOW()`.
- **YEAR / MONTH / DAY** extract parts. For filtering, use a date range instead, so indexes still work.
- **DATEDIFF(a, b)** = `a − b` in days (can be negative).
- **DATE_ADD / DATE_SUB** (or `± INTERVAL n unit`) move dates. Keep the column bare in `WHERE`.
- **DATE_FORMAT** = date to text. **STR_TO_DATE** = text to date.
- **TIMESTAMPDIFF(unit, start, end)** = whole units (months, years...). Use it for ages.
- Do not name a column `year_month` (reserved word).

---

## 📝 Interview Q&A

**Q: `NOW()` vs `CURDATE()`?**
`NOW()` returns date and time, `CURDATE()` returns the date only. A `DATE` column rarely equals `NOW()` because of the time part.

**Q: Why is `WHERE YEAR(col) = 2023` slow?**
The function runs on every row and blocks the index. Use `col >= '2023-01-01' AND col < '2024-01-01'`.

**Q: `DATEDIFF` vs `TIMESTAMPDIFF`?**
`DATEDIFF` returns days only. `TIMESTAMPDIFF` returns whole units of your choice (year, month, week...).

**Q: How do you calculate someone's age?**
`TIMESTAMPDIFF(YEAR, birth_date, CURDATE())`. Dividing days by 365 is only approximate.

**Q: How do you show a date as DD-MM-YYYY?**
`DATE_FORMAT(col, '%d-%m-%Y')`.

**Q: How do you turn the text `'01-06-2023'` into a date?**
`STR_TO_DATE('01-06-2023', '%d-%m-%Y')`.

---

## 📎 Sources
- MySQL 8.0 Reference Manual — Date and Time Functions — https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html
- GeeksforGeeks MySQL Date and Time Functions — https://www.geeksforgeeks.org/mysql-date-time-functions/
