
# Global Layoffs - Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of global layoffs using MySQL. The objective is to identify patterns and trends in layoffs across companies, industries, countries, and years.

## Tools & Technologies
- MySQL
- MySQL Workbench
- SQL

## SQL Concepts Used
- Aggregate Functions (SUM, MAX, MIN)
- GROUP BY and ORDER BY
- Filtering using WHERE
- Date Functions (YEAR, SUBSTRING)
- Common Table Expressions (CTEs)
- Window Functions
- DENSE_RANK()
- PARTITION BY
- Rolling Totals

## Analysis Performed
1. Identified companies with the highest total layoffs.
2. Analyzed layoffs by industry and country.
3. Examined yearly and monthly layoff trends.
4. Identified companies with 100% reported workforce layoffs.
5. Calculated cumulative monthly layoffs using CTEs and window functions.
6. Ranked the top 5 companies by layoffs for each year.

## Project Structure
```text
global-layoffs-sql-eda/
├── SQL/
│   └── Exploratory_Data_Analysis.sql
├── Screenshots/
│   ├── Basic EDA.png
│   ├── Company Ranking.png
│   └── Rolling Total.png
└── README.md
```

## Key Learnings
- Practiced SQL-based exploratory data analysis.
- Improved understanding of CTEs and window functions.
- Used ranking and aggregation techniques to analyze real-world data.

## Screenshots

### 1. Basic Exploratory Data Analysis
![Basic EDA](Screenshots/Basic%20EDA.png)

### 2. Monthly Rolling Total
![Rolling Total](Screenshots/Rolling%20Total.png)

### 3. Company Ranking
![Company Ranking](Screenshots/Company%20Ranking.png)
