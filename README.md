# World Layoffs — SQL Data Cleaning & Exploratory Analysis

A two-part MySQL project: first cleaning a raw, messy real-world dataset of global company layoffs into an analysis-ready table, then exploring that cleaned data to surface trends across time, industry, country, and company.

---

## Project Overview

The dataset tracks company layoffs from around the world starting in March 2020 through March 2023, including company name, location, industry, number and percentage of employees laid off, date, company funding stage, country, and total funds raised.

**Part 1 — Data Cleaning:** Raw data was deduplicated, standardized, and had null/blank values addressed, producing a clean, analysis-ready staging table while preserving the original raw data untouched (the way you would in a real production environment).

**Part 2 — Exploratory Data Analysis (EDA):** Using the cleaned dataset, SQL queries were used to identify layoff trends — the largest single-day and total layoffs, which industries and countries were hit hardest, a month-by-month rolling total of layoffs over the three-year period, and a year-by-year ranking of which companies laid off the most employees.

## Data Source

- **Layoffs dataset** — company layoff records from around the world (company, location, industry, total/percentage laid off, date, funding stage, country, funds raised)

## Cleaning Process

The cleaning followed four main steps, all performed on a **staging copy** of the data (never on the raw table) so the original dataset stayed recoverable if something went wrong:

### 1. Remove Duplicates
- Since the dataset had no unique row identifier, duplicates were identified using `ROW_NUMBER()` partitioned across **every column** in the table.
- Rows with a row number greater than 1 were flagged as duplicates.
- Because MySQL doesn't allow deleting directly from a CTE, the row-numbered data was copied into a new staging table, then duplicate rows were deleted from that table directly.

### 2. Standardize the Data
- Trimmed extraneous whitespace from company names.
- Consolidated inconsistent industry labels (e.g., `Crypto`, `Crypto Currency`, `CryptoCurrency` → `Crypto`).
- Fixed a trailing period typo in country names (`United States.` → `United States`) using `TRIM(... TRAILING '.' FROM ...)`.
- Converted the `date` column from text to a proper SQL `DATE` type using `STR_TO_DATE()`, then altered the column definition to enforce the `DATE` data type going forward — enabling accurate time-series analysis later.

### 3. Handle Null and Blank Values
- Identified rows with missing `industry` values and, where the same company/location pair had another row with a populated industry, used a self-join to backfill the missing values.
- Discovered blank strings (`''`) needed to be converted to true `NULL` values first before the self-join backfill would correctly match and update them.
- Left `total_laid_off`, `percentage_laid_off`, and `funds_raised_millions` as null where no source data existed to reasonably populate them, rather than guessing or fabricating values.

### 4. Remove Unnecessary Rows and Columns
- Deleted rows where **both** `total_laid_off` and `percentage_laid_off` were null, since those records carried no usable information for the layoff-focused analysis this data will support.
- Dropped the helper `row_num` column once deduplication was complete, since it was only needed temporarily and added unnecessary overhead.

## Exploratory Data Analysis

With the cleaned dataset in place, a series of queries were used to surface trends and patterns:

- **Extremes:** Identified the largest single-day layoff (12,000 people) and the companies where 100% of staff were laid off (i.e., the company shut down entirely).
- **By company:** Ranked companies by total employees laid off across the full date range — surfacing major layoffs at large, well-known companies.
- **Date range:** Confirmed the dataset spans March 2020 (the start of COVID-19-related disruption) through March 2023.
- **By industry:** Grouped layoffs by industry, finding consumer and retail hit hardest overall.
- **By country:** Grouped layoffs by country, finding the U.S. dramatically outpaced all others, followed by India and others.
- **By year:** Aggregated total layoffs per year, showing a relatively modest 2021 followed by a sharp increase in 2022 and an even faster pace in the first three months of 2023.
- **By funding stage:** Grouped layoffs by company funding stage, finding post-IPO companies accounted for the largest share.
- **Rolling monthly total:** Built a month-by-month rolling total of layoffs using `SUBSTRING()` to extract year-month from the date and a window function to accumulate the running total — visualizing the pace of layoffs accelerating over the three-year period.
- **Year-by-year company ranking:** Used nested CTEs with `DENSE_RANK()` (partitioned by year, ordered by total laid off) to identify the top 5 companies with the largest layoffs in each year of the dataset.

## Key SQL Techniques Used

- `ROW_NUMBER()` window function with multi-column `PARTITION BY` for duplicate detection
- Common Table Expressions (CTEs), including nested/chained CTEs
- Self-joins to backfill missing categorical data from related rows
- `TRIM()` (including `TRAILING`) for string cleanup
- `STR_TO_DATE()` for string-to-date conversion and `ALTER TABLE ... MODIFY COLUMN` for type correction
- Staging-table workflow to preserve raw data integrity
- `SUBSTRING()` for extracting year-month from date values
- Window functions (`SUM() OVER`, `DENSE_RANK() OVER ... PARTITION BY`) for rolling totals and year-by-year ranking
- `GROUP BY` aggregations across multiple dimensions (company, industry, country, year, funding stage)

## Tools Used

- **MySQL Workbench** — table import, querying, and data cleaning

## Repository Structure

```
layoffs_data_cleaning_project/
├── README.md
├── data/
│   ├── layoffs_raw.csv
│   └── layoffs_clean.csv
└── sql/
    ├── data_cleaning.sql
    └── exploratory_data_analysis.sql
```

## Why This Approach Matters

Rather than cleaning the raw table directly, all work was done on a staging copy — mirroring how this would be handled in a production environment where raw data often feeds other downstream processes and must remain untouched. Deduplication, standardization, and null-handling decisions were made deliberately (e.g., choosing *not* to fabricate missing numeric values), reflecting real trade-offs a data analyst has to weigh rather than blanket rules.

Splitting the work into cleaning and EDA phases — but keeping both in this repo — mirrors how these steps often blend together in practice: the EDA phase surfaces additional issues (or confirms none exist) as it digs into distributions, rankings, and time trends that a first cleaning pass wouldn't necessarily reveal.

## Possible Extensions

- Pull in each company's total headcount to convert `percentage_laid_off` into a comparable, absolute metric
- Break out the rolling total by country or industry rather than only globally
- Visualize the rolling monthly total and year-by-year rankings in a BI tool (e.g., Tableau) for a dashboard companion to this analysis
