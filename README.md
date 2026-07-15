# SQL Data Cleaning & Exploratory Data Analysis (Layoffs Dataset)

## 📌 Project Overview

This project demonstrates the complete **Data Cleaning** and **Exploratory Data Analysis (EDA)** process using SQL on a real-world layoffs dataset.

The objective is to transform raw, inconsistent data into a clean dataset and extract meaningful business insights through SQL queries.

---

## 🛠️ Technologies Used

- MySQL 8.0
- SQL Window Functions
- Common Table Expressions (CTEs)

---

## 📂 Dataset

The dataset contains information about company layoffs, including:

- Company
- Location
- Industry
- Total Laid Off
- Percentage Laid Off
- Date
- Company Stage
- Country
- Funds Raised (Millions)

---

# Data Cleaning Process

The following cleaning steps were performed:

### 1. Created a Staging Table

- Created a duplicate table to avoid modifying the original dataset.
- Inserted all records into the staging table.

---

### 2. Removed Duplicate Records

Used:

- `ROW_NUMBER()`
- `PARTITION BY`
- CTEs

Duplicate rows were identified and deleted while preserving the original records.

---

### 3. Standardized Data

Performed several standardization tasks:

- Removed leading and trailing spaces using `TRIM()`
- Standardized industry names (e.g., Crypto-related values)
- Removed unnecessary punctuation from country names
- Converted date strings into SQL `DATE` format

---

### 4. Handled Missing Values

- Replaced blank values with `NULL`
- Filled missing industries using self-joins based on company names
- Removed rows where both `total_laid_off` and `percentage_laid_off` were missing

---

### 5. Removed Unnecessary Columns

Dropped helper columns (such as `row_num`) after completing the cleaning process.

---

# Exploratory Data Analysis (EDA)

The cleaned dataset was analyzed to answer several business questions.

### Analysis Performed

- Maximum layoffs recorded
- Companies with the highest layoffs
- Industries most affected
- Countries with the highest layoffs
- Layoffs by funding stage
- Year-wise layoffs
- Company-wise yearly layoffs
- Top 5 companies with the highest layoffs each year
- Companies with 100% workforce laid off

---

## SQL Concepts Used

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- UPDATE
- DELETE
- ALTER TABLE
- JOIN
- Common Table Expressions (CTEs)
- Window Functions
- ROW_NUMBER()
- DENSE_RANK()
- Aggregate Functions
- Date Functions
- String Functions

---

## Key Learning Outcomes

- Data cleaning using SQL
- Detecting and removing duplicate records
- Handling NULL and missing values
- Data standardization techniques
- SQL window functions
- Exploratory data analysis using SQL
- Writing optimized SQL queries

---

## Project Structure

```
Data_cleaning_and_analysis.sql
│
├── Data Cleaning
│   ├── Create Staging Table
│   ├── Remove Duplicates
│   ├── Standardize Data
│   ├── Handle Missing Values
│   └── Remove Unnecessary Columns
│
└── Exploratory Data Analysis
    ├── Company Analysis
    ├── Industry Analysis
    ├── Country Analysis
    ├── Year-wise Analysis
    └── Top Companies Ranking
```

---

## Skills Demonstrated

- SQL
- MySQL
- Data Cleaning
- Data Analysis
- Data Transformation
- Window Functions
- CTEs
- Business Insight Generation

---

⭐ If you found this project helpful, consider giving it a star!
