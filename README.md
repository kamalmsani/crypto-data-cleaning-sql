# Crypto Data Cleaning (SQL)

SQL data cleaning and practice queries on a crypto daily summary dataset, using MySQL Workbench.

## About the data
The data comes from a daily crypto market summary (JSON file, 9 November 2026). I flattened it in Power BI and exported it to CSV, then imported it into MySQL as `datacleaning.crypto_daily` (90 rows).

Columns: measure_name, Section, Value, value_number.

## What I did
- Imported the CSV with the Table Data Import Wizard
- Renamed the columns to clean names (fixed a hidden character in the first column name)
- Found 5 rows with an empty measure_name using `IS NULL` and `LENGTH()`
- Filled the empty names from the Section column using `UPDATE`
- Counted rows per Section using `GROUP BY` (6 single rows, 37 distribution, 47 payload = 90)
- Found the biggest values using `ORDER BY` and `LIMIT`. The total volume (9.79T micro USDC) matches my Power BI dashboard.

## File
- `crypto data cleaning.sql` - the cleaning query - crypto sql analysis.sql
- analysis queries using JOIN, GROUP BY, COUNT, MAX, MIN and ORDER BY

## Tools
MySQL Workbench, SQL, Power BI
