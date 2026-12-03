# Excelerate Learner Enrollment Analysis (PostgreSQL + Looker Studio)

A four-week team project from the Excelerate Data Visualization Associate virtual internship. The team took learner enrollment data for a virtual internship programme, integrated and cleaned it in PostgreSQL, analysed it with SQL, and built an interactive Looker Studio dashboard with validated KPIs.

**Tools:** PostgreSQL 18, pgAdmin 4, SQL, Looker Studio
**Data:** About 37,000 enrollment records across three tables (enrollments, learners, programs)

> **Data privacy:** The data and learner details are not published in this repository. Only the method, the queries and the aggregated findings are shown.

> **Dashboard access:** The live dashboard is not public because the underlying data is row-level. Screenshots are included below, and a link is available on request.

---

## Project Overview

| Week | Focus | Status |
|---|---|---|
| 1 | Connecting a data source to Looker Studio and testing refresh behaviour | Done |
| 2 | Data integration, cleaning and validation in PostgreSQL | Done |
| 3 | KPI definitions, interactive dashboard and SQL validation | Done |
| 4 | Recorded presentation of the Week 3 dashboard and findings | Done |

---

## Week 1: Data Source and Refresh Behaviour

**Goal:** Set up the tools and test how a Looker Studio report connects to a data source and refreshes.

- Set up PostgreSQL and pgAdmin, and loaded the project data.
- Connected a Google Sheet to Looker Studio and built the first report from it.
- **Refresh test:** I changed a value in the Google Sheet from "before" to "after". The report took about 15 minutes to show the change, so a Google Sheets connection is not instant.
- **Challenge:** after installing pgAdmin, I could not connect it to PostgreSQL at first. I resolved it, then connected and loaded the data.
- The Week 1 data was not cleaned. The cleaning was done in Week 2.

---

## Week 2: Data Integration, Cleaning and Validation

**Goal:** Combine three raw tables into one analysis-ready table, clean it, and prove the result is correct, without ever editing the raw data.

### Source tables

| Table | Rows |
|---|---|
| registration_enrollments | 36,998 |
| learners_demographics | 31,412 |
| organization_programs | 32,319 |

All columns were loaded as text, so every date, number and category needed cleaning.

### Approach

1. **Raw tables were never edited.** All changes were made in new tables so that data could be compared before and after cleaning: `enrollments_integrated`, `country_map` and `enrollments_clean`.
2. **Integration.** The IDs used different prefixes and cases between tables, so learners and programs were matched on the code after the `STU` or `PRG` prefix, after trimming and upper-casing. A `LEFT JOIN` kept all 36,998 enrollment rows, with no unmatched learners or programs.
3. **Cleaning** (output table: `enrollments_clean`):
   - Country spellings and codes mapped to 11 standard country names using a lookup table (`country_map`, 22 raw spellings)
   - Gender standardised to Male, Female, Other and Unknown
   - Funding category standardised to three categories: Fully Funded, Partial Scholarship and Self-Funded
   - Two date formats (`DD/MM/YYYY` and `Mon DD, YYYY`) converted to real dates
   - Match confidence converted from text with a % sign to a number
   - Application and completion statuses standardised; "N/A" kept as "not applicable"
   - Age converted to a number only when valid; invalid values set to NULL, not guessed
   - Flag columns added for age outliers, negative lead times, match-confidence outliers, status conflicts and duplicate enrollments, so questionable rows stay visible instead of being deleted

### Before vs after cleaning

| Field | Distinct values before | After |
|---|---|---|
| Home country | 27 | 11 |
| Gender | 7 | 4 |
| Application status | 9 | 7 |
| Completion status | 6 | 4 |
| Funding category | 5 | 3 |

Row count stayed at 36,998 at every stage.

### Validation

- Row counts match across the raw, integrated and clean tables (36,998)
- No NULLs in key fields; no repeated enrollment IDs
- Key totals re-run and confirmed identical (36,998 rows; 16,651 Accepted or Enrolled; 6,717 completed)

### Findings

- Application statuses are evenly spread; Accepted (22.5%) and Enrolled (22.5%) are the largest groups.
- Of the 16,651 learners who were Accepted or Enrolled, 40.3% have completed, 40.5% are still in progress and 19.2% dropped out.
- Completion rates are similar across groups: 39.8% to 41.8% by gender, 40.0% to 41.7% by funding category and 38.0% to 43.3% by country (Rwanda lowest, Germany highest). These gaps are small, so no group is called better or worse.
- Signups are steady at about 1,156 per month from September 2023 to April 2026. April 2026 is a partial month (data ends on 8 April).

### Advanced SQL

| Technique | Question answered |
|---|---|
| Multi-table JOIN with aggregation | Enrollments, distinct learners and programs per program category |
| CTE | Completion rate by program category |
| Window function (`RANK()`) | Top 3 countries by completed learners within each funding category |
| Subquery | Countries above the overall completion rate (6 countries) |

---

## Week 3: KPI Dashboard and SQL Validation

**Goal:** Turn the cleaned table into an interactive Looker Studio dashboard, and prove that every number on it matches SQL.

### Data connection

- `enrollments_clean` was exported from PostgreSQL to CSV and uploaded to Looker Studio. **This is a snapshot, not a live link**, so the dashboard does not update when the database changes.
- Learner names were left out of the export. The dashboard only needs IDs and categories.
- Field types were fixed after upload (age, lead time and program length as numbers, categories as text).
- Both date fields were converted with calculated fields: `PARSE_DATE("%Y%m%d", REGEXP_REPLACE(signup_date, "-", ""))`. The first attempt, `PARSE_DATE("%Y-%m-%d", ...)`, returned NULL for every row. I found it by putting the original and converted dates side by side in a test table, and the date filter then worked.

### KPI definitions

| KPI | Definition |
|---|---|
| Registrations | Count of enrollment records |
| Completed | Enrollments with completion status "Completed" |
| Completion rate | Completed ÷ (Completed + In Progress + Dropped Out). "N/A" (not applicable) is excluded from the denominator |
| Enrolled learners | Distinct learners |
| Lead time | Mean and median days between signup and application |

A second reading of completion rate, Completed ÷ all registrations, gives 18.2%. The dashboard uses the first definition so that every rate has one denominator.

### Dashboard, Page 1 (Overview)

- Six KPI cards: registrations, completed, completion rate, enrolled learners, median lead time and mean lead time
- Three charts: registrations by application status, by completion outcome and by funding category
- Filters: signup date range, plus drop-downs for funding category, host country, gender, home country, degree level, application status and completion status

![Dashboard Page 1: Overview](screenshots/Dashboard_Page1_Overview.png)

**Filter tests (checked against SQL):**

Self-Funded: 7,394 registrations and 41.70% completion rate.

![Filter test: Self-Funded](screenshots/Filter_test_Self-Funded.png)

September 2023: 1,098 registrations.

![Filter test: September 2023](screenshots/Filter_test_Sep2023.png)

### Dashboard, Page 2 (Programs and Learners)

The same filters apply on both pages (they are shared across the report).

**Trends and Learners**
- Signups by month, September 2023 to April 2026 (April 2026 is a partial month, noted on the chart)
- Registrations by gender, by degree level and top 10 home countries

**Programs**
- Top 10 programs by registrations (950 to 1,023 each, 9,804 in total, 26.5% of all registrations)
- Bottom 10 programs by registrations (837 to 896 each)
- Top 10 programs by completion rate (42.13% to 44.70%, against 40.34% overall)

![Dashboard Page 2: Programs and Learners](screenshots/Dashboard_Page2_Programs_and_Learners.png)

### Validation: Page 2

| Chart | Dashboard | SQL | Match |
|---|---|---|---|
| Top 10 programs by registrations | 1,023 down to 950 | Same names and counts | Yes |
| Bottom 10 programs by registrations | 837 up to 896 | Same names and counts | Yes |
| Top 10 programs by completion rate | 44.70% down to 42.13% | Same names and rates | Yes |
| Gender | 13,853 / 13,792 / 4,712 / 4,641 | Same, total 36,998 | Yes |
| Degree level (8 spellings) | 4,778 down to 4,490 | Same, total 36,998 | Yes |
| Top 10 home countries | 6,874 down to 2,300 | Same | Yes |
| Signups by month | Highest May 2024 (1,253), lowest April 2026 (279, partial month) | Week 2 monthly query | Yes |

### Validation: dashboard vs SQL

| KPI | Dashboard | SQL / validated figure | Match |
|---|---|---|---|
| Registrations | 36,998 | 36,998 | Yes |
| Completed | 6,717 | 6,717 | Yes |
| Completion rate | 40.34% | 6,717 ÷ 16,651 = 40.34% | Yes |
| Enrolled learners | 21,799 | 21,799 | Yes |
| Mean lead time | 15.08 days | 15.08 | Yes |
| Median lead time | 7 days | 7 | Yes |
| Funding split | 14,931 / 14,673 / 7,394 | Same as Week 2 SQL | Yes |

**Filter tests**

- Date filter, 1 to 30 Sep 2023: registrations 1,098 on the dashboard and 1,098 in SQL. The status, outcome and funding bars each add up to 1,098, and the completion rate recalculates to 40.12% (193 ÷ 481).
- Funding filter, Self-Funded: registrations 7,394 and completion rate 41.70%, and every chart responded.

### Findings

- Registrations are spread evenly across application statuses (about 11% each for five of the seven statuses).
- 40.3% of learners with a recorded outcome have completed. About 40% are still in progress, so this is progress so far, not a final rate.
- Fully Funded and Partial Scholarship each have about twice as many registrations as Self-Funded, while Self-Funded has the highest completion rate (41.70%).
- Program size is fairly even: the largest program has about 22% more registrations than the smallest (1,023 against 837). No program dominates.
- Program completion rates (42.13% to 44.70% for the top 10) are only a few points above the overall 40.34%. Each program has only 375 to 432 learners who started, so small gaps between programs are not strong evidence.
- Registrations are concentrated in a few countries: Nigeria alone is 18.6% of registrations, and Nigeria, Kenya, South Africa and Ghana together are 56.1%. The other seven countries each have about 2,300 registrations.
- Gender is balanced: Male (37.4%) and Female (37.3%), with Unknown (12.7%) and Other (12.5%).
- Signups are steady at about 1,100 to 1,250 a month, with no seasonal pattern visible in the chart.

**Recommendations**

- Participation: if the aim is to broaden reach, outreach can focus on the seven smaller countries, since four countries supply over half of registrations. This is a suggestion, because the data does not show why those countries are larger.
- Completion: about 40% of learners with an outcome are still in progress, so track the same cohorts again later to see the final completion rate before judging any program or group.
- Data quality: collect gender and degree level with fixed drop-down options at sign-up, which would remove the 4,712 Unknown genders and the eight degree-level spellings.

### Limitations

- Snapshot upload, so no live refresh
- Data ends on 8 April 2026, so April 2026 is a partial month
- No monetary data, so funding is shown as a distribution only
- Some ages are missing or invalid and were set to NULL in Week 2
- This version has two pages. The brief's programs, time and learner pages were combined into one page, and age, field of study and quarterly percentage change were not built
- Degree level was not standardised in the cleaning step, so it shows 8 spellings (for example masters, Masters and M.Sc.). "Postgraduate" was left separate because it could mean masters or PhD
- Program-level completion rates rest on about 400 learners per program

---

## Week 4

As a group, we recorded and submitted a presentation of the Week 3 dashboard and findings. I covered the introduction and Week 1.

---

## Skills Demonstrated

PostgreSQL, data integration (joins and key matching), data cleaning and standardisation, validation, CTEs, window functions, subqueries, Looker Studio, teamwork on a shared deliverable.
