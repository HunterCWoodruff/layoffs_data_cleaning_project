# World Layoffs — SQL Data Cleaning Project

A MySQL project that takes a raw, messy real-world dataset of global company layoffs and cleans it into an analysis-ready table using SQL — handling duplicates, inconsistent formatting, null/blank values, and irrelevant records.

---

## Project Overview

This project focuses entirely on **data cleaning**, the first step before any analysis or visualization. The dataset tracks company layoffs from around the world starting in 2021, including company name, location, industry, number and percentage of employees laid off, date, company funding stage, country, and total funds raised.

The goal was to take this raw data and produce a clean, standardized, analysis-ready table — while preserving the original raw data untouched, the way you would in a real production environment.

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

## Key SQL Techniques Used

- `ROW_NUMBER()` window function with multi-column `PARTITION BY` for duplicate detection
- Common Table Expressions (CTEs)
- Self-joins to backfill missing categorical data from related rows
- `TRIM()` (including `TRAILING`) for string cleanup
- `STR_TO_DATE()` for string-to-date conversion and `ALTER TABLE ... MODIFY COLUMN` for type correction
- Staging-table workflow to preserve raw data integrity

## Tools Used

- **MySQL Workbench** — table import, querying, and data cleaning

## Repository Structure

```
layoffs_data_cleaning_project/
├── README.md
├── data/
│   └── layoffs_raw.csv/
│   └── layoffs_clean.csv/
└── sql/
    └── data_cleaning.sql
```

## Why This Approach Matters

Rather than cleaning the raw table directly, all work was done on a staging copy — mirroring how this would be handled in a production environment where raw data often feeds other downstream processes and must remain untouched. Deduplication, standardization, and null-handling decisions were made deliberately (e.g., choosing *not* to fabricate missing numeric values), reflecting real trade-offs a data analyst has to weigh rather than blanket rules.

## Next Steps

This cleaned dataset is used as the foundation for a follow-up **exploratory data analysis** project, identifying trends and patterns in layoffs by industry, location, company stage, and time period.
