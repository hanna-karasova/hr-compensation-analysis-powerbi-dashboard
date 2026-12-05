# HR Compensation Analysis: Power BI Dashboard

> End-to-end analysis of employee pay data for an HR Director: **data cleaning → SQL → Power BI dashboard → business recommendations.**
> Junior Data Analyst technical assignment (GoIT).

**Tools:** Python (pandas) · Google Sheets · SQL (SQLite, DBeaver) · Power BI · DAX

[![LinkedIn post](https://img.shields.io/badge/LinkedIn-carousel%20post-0A66C2?logo=linkedin)](https://lnkd.in/p/e25FMTFv)

![HR Compensation Dashboard](dashboard/screenshots/dashboard_overview.png)

---

## Business question

An HR Director has a raw export of 200 employee records (department, job title, salary, hire date, gender, city, status).
The data is messy, and the questions are practical: **who earns what, where is the payroll concentrated, is pay linked to tenure, is there a gender pay gap, and can the numbers be trusted?**

## Key results

| Metric (active employees) | Value |
|---|---|
| Active employees | **156** (of 199 records after de-duplication) |
| Payroll (FOP) | **7,840,000 UAH** |
| Average salary | 51,579 UAH |
| Median salary | **45,000 UAH** |
| Average tenure | 5.3 years |
| Gender pay gap (median) | 9.4% |

### What the data says

1. **Six salaries move the whole picture.** With the IQR rule the upper fence is 87,000 UAH. Six salaries sit above it, and two are extreme: 300,000 (Data Analyst) and 250,000 (Recruiter). Calculating both scenarios, with and without outliers:
   - Payroll: 7.84M → 6.92M UAH (−12%)
   - Average salary: 51,579 → 47,390 UAH (−8%)
   - Average salary in IT: 71,393 → 60,240 UAH (−16%)
   - Odesa goes from the highest-paid city (64,440) to the middle of the list (50,864, third of six)

   The median (45,000) is far more stable than the average.
2. **Tenure barely affects pay.** Correlation between tenure and salary is r ≈ −0.05; the trend line is flat (−516 UAH/year with outliers, −241 without). Pay follows job title instead (median ≈ 29,000 for a Sales Representative vs 79,000 for a Finance Manager).
3. **The gender gap is unstable, not proven.** Company-wide average pay is almost identical with all data (women 51,420 vs men 51,439); without outliers men earn about 5% more (47,893 vs 45,479). By department the picture flips:
   - With all data, women in HR earn about 47% less than men, while women in IT earn about 58% more than men.
   - Without outliers, the gaps shrink to 14.5% (HR, women earn less) and 8% (IT, women earn more).

   With only 3–11 people per group, one salary can flip the conclusion, so these numbers are not evidence of unequal pay.
4. **Location and department gaps are mostly role mix.** Odesa has the highest average (64,440) with all data, but drops to 50,864 without outliers.
5. **Data quality is a finding in itself.** 40 spellings of 8 departments, 5 date formats, one ID shared by 3 different people, 6 invalid salaries. See [Data quality](#data-cleaning-summary).

### Recommendations

1. Verify the outliers and questionable records with payroll before making decisions.
2. Compare pay within the same job title and grade, not across departments.
3. Add dropdowns, a single date format and unique IDs to the HR system so the problems do not return.

Full write-up: the `Summary` sheet in [`docs/HR_Compensation_Analysis.xlsx`](docs/HR_Compensation_Analysis.xlsx).

---

## Project walkthrough

### 1. Data cleaning (Python + Google Sheets)

Raw data: 200 rows × 11 columns, with the original sheet left untouched.
Cleaning was done **twice**, in Python ([`python/1_clean_employees.py`](python/1_clean_employees.py)) and in spreadsheet formulas (`cleaned_formulas` sheet), and the results match.

- Standardised `department_name`, `city`, `gender`, `employment_status` using the reference tables.
- Converted `salary` to numbers (`"76 000 грн"`, `"48,000"`, `"UAH 44000"` → `76000`) and `hire_date` to `yyyy-mm-dd`.
- Reconciled `department_id` against `department_name`; validated `employee_id` (`E` + 4 digits, unique).
- Removed 1 exact duplicate (200 → **199 rows**). ID conflicts were **flagged, not deleted**.
- Flagged salary outliers (IQR rule) and added `needs_review`, `issue_flags`, `review_notes`, `review_priority`.

#### Data cleaning summary

| | |
|---|---|
| Records flagged for review | **111** (24 High, 34 Medium, 53 Low priority) |
| Logged cell-level changes | 993 (see [`data/cleaned/cleaning_log.csv`](data/cleaned/cleaning_log.csv)) |
| Ambiguous `dd/mm` vs `mm/dd` dates | 37 (read as `dd/mm`, marked in `hire_date_ambiguous`) |
| Invalid salaries (blank / zero / negative) | 6, left empty, not guessed |

Questionable records are flagged with a review priority instead of being deleted.

### 2. SQL analysis (SQLite)

Eight queries with comments, all in [`sql/task2_queries.sql`](sql/task2_queries.sql); results are in [`sql/results/`](sql/results/).
A ready SQLite database is in [`sql/hr_compensation.db`](sql/hr_compensation.db) (table `employees`).

| # | Query | Technique |
|---|---|---|
| 1 | Active employees list | filtering, sorting |
| 2 | Headcount, avg/min/max salary, payroll per department | `GROUP BY`, aggregates |
| 3 | Payroll and average salary per city + share of total | window function `SUM(SUM()) OVER ()` |
| 4 | Employees paid below their job-title average | CTE + join |
| 5 | Gender pay gap per department | conditional aggregation |
| 6 | Hiring dynamics by quarter | date functions |
| 7 | Top-3 job titles by payroll | `ORDER BY … LIMIT` |
| 8 | Salary outliers (IQR rule) | CTEs, interpolated quartiles (same as Excel `QUARTILE.INC`) |

**Outlier criterion:** Tukey's rule. A salary is an outlier if it is above `Q3 + 1.5 × IQR` (here Q1 = 37,000, Q3 = 57,000, so the upper fence is **87,000**) or below `Q1 − 1.5 × IQR`; "extreme" means beyond `3 × IQR`.

The same 8 queries are repeated in pandas ([`python/2_analysis_pandas.py`](python/2_analysis_pandas.py)) to cross-check the two tools, plus three extra calculations: with/without outliers, tenure vs salary, company-wide gender gap. Output: [`python/analysis_pandas_results.xlsx`](python/analysis_pandas_results.xlsx).

### 3. Power BI dashboard

File: [`dashboard/HR_Dashboard.pbix`](dashboard/HR_Dashboard.pbix) (open with Power BI Desktop).

- **6 KPIs:** active employees, average salary, median salary, payroll (FOP), average tenure, gender pay gap (median).
- **Charts:** payroll by department, average salary by city, average salary by department (vs company average), top-3 job titles by payroll, salary vs tenure (scatter with trend line), median salary by job title.
- **Filters:** department, city, gender, job title, plus a salary-outlier toggle.

| Salary vs tenure, with outliers | Salary vs tenure, without outliers |
|---|---|
| ![with](dashboard/screenshots/salary_vs_tenure_with_outliers.png) | ![without](dashboard/screenshots/salary_vs_tenure_without_outliers.png) |

### 4. Summary

Findings, limitations, additional data that would help and next steps are in the `Summary` sheet of the workbook.

**Main limitations:** small sample (199 records, 3–11 people per gender per department); outliers and invalid values are unconfirmed; 37 ambiguous dates affect tenure and hiring trend; currency assumed UAH; performance-score scale is undocumented (43 values outside an assumed 1–5 scale were kept and flagged).

### Data model & DAX

One table, `employees` (199 rows), loaded from the cleaned CSV (the 11 base columns; review flags are in the full file in `data/cleaned/`). Two calculated columns and twelve measures; every KPI is limited to **active** employees. Full code: [`dashboard/dax_measures.dax`](dashboard/dax_measures.dax).

| Name | Type | What it does |
|---|---|---|
| `Tenure (yrs)` | Column | Years from `hire_date` to 30 Oct 2026 (days / 365.25) |
| `Salary group` | Column | `No valid salary` / `Outlier (> 87,000)` / `Within IQR range`; drives the outlier toggle |
| `Active Employees` | Measure | `COUNTROWS` where status = Active |
| `Avg Salary`, `Median Salary` | Measure | Average / median salary of active staff |
| `FOP` | Measure | Payroll: `SUM(salary)` of active staff |
| `FOP % of Total` | Measure | Share of payroll within the current filter (`ALLSELECTED`) |
| `Avg Tenure (yrs)` | Measure | Average of `Tenure (yrs)` for active staff |
| `Median Salary Male` / `Female` | Measure | Median salary by gender |
| `Gender Pay Gap (median)` | Measure | `(male median − female median) / male median` |
| `Company Avg Salary`, `Bar Color` | Measure | Company average and conditional colour for the department chart |
| `Trend Slope (UAH per year)` | Measure | Least-squares slope of salary vs tenure, calculated with `SUMX` |

Note: the dashboard's gap is **median-based** (9.4%), while the SQL query 5 uses **averages** per department. The two answer slightly different questions.

---

## Repository structure

```
hr-compensation-analysis-powerbi-dashboard/
├── README.md
├── task/
│   └── task_description.md             # original assignment (English translation)
├── data/
│   ├── raw/                            # employees_raw.csv, reference_tables.csv
│   └── cleaned/                        # employees_cleaned.csv, cleaning_log.csv
├── python/
│   ├── 1_clean_employees.py            # cleaning: raw → cleaned
│   ├── 2_analysis_pandas.py            # 8 queries in pandas + 3 extras
│   └── analysis_pandas_results.xlsx
├── sql/
│   ├── task2_queries.sql               # 8 commented queries
│   ├── hr_compensation.db              # SQLite database
│   └── results/                        # query outputs (CSV)
├── dashboard/
│   ├── HR_Dashboard.pbix
│   ├── dax_measures.dax                # all measures and calculated columns
│   └── screenshots/
├── docs/
│   ├── HR_Compensation_Analysis.xlsx   # full workbook (all sheets)
│   └── linkedin_carousel.pdf
└── LICENSE
```

## How to reproduce

```bash
pip install pandas openpyxl

# 1. Cleaning. Needs an Excel file with sheets "employees_raw" and "reference_tables"
#    (the workbook in docs/ contains both).
python python/1_clean_employees.py docs/HR_Compensation_Analysis.xlsx
#    -> employees_cleaned.csv, employees_cleaned.xlsx

# 2. Pandas analysis
python python/2_analysis_pandas.py employees_cleaned.csv
#    -> analysis_pandas_results.xlsx
```

SQL: open `sql/hr_compensation.db` in DBeaver or DB Browser for SQLite and run `sql/task2_queries.sql`.
Dashboard: open `dashboard/HR_Dashboard.pbix` in Power BI Desktop.

## Links

- [LinkedIn carousel post](https://lnkd.in/p/e25FMTFv) · [PDF](docs/linkedin_carousel.pdf)
- [Complete solution workbook (Google Sheets)](https://docs.google.com/spreadsheets/d/1NsulhLIrqDvpi6qP7umV02EyMKTKa4MD/edit?usp=sharing)
- [Original raw data (Google Sheets)](https://docs.google.com/spreadsheets/d/1BBYXCpgijEQirIuPXC3qGoPRIX3b9bLP/edit?usp=sharing)
- [HR_Dashboard.pbix on Google Drive](https://drive.google.com/file/d/1IscRAXkwHElLpdP4TPr3KAy2cPsOCM9u/view?usp=sharing)

## About the data

The dataset is synthetic, provided by GoIT for a training assignment; all names and figures are fictional. Publishing the work on GitHub and LinkedIn is permitted by GoIT. Currency is assumed to be UAH; tenure is calculated as of 30 Oct 2026.

## Author

**Hanna Karasova**, Junior Data Analyst
[LinkedIn](https://www.linkedin.com/in/hanna-karasova)

## License

Code is released under the [MIT License](LICENSE). The dataset and assignment text belong to GoIT.
