# ApexPlanet Data Analytics Internship – Task 1

## Project Overview
This project is part of my Data Analytics Internship at ApexPlanet Software Pvt. Ltd.

The objective of this task is to understand the dataset, perform data inspection, identify data quality issues, and clean the data using Python.

## Objective
- Understand the structure of the dataset.
- Identify missing values and duplicate records.
- Handle missing values appropriately.
- Standardize text and date formats.
- Detect potential outliers.
- Validate data consistency.
- Prepare a clean dataset for further analysis.

## Tools and Technologies
- Python
- Pandas
- NumPy
- JupyterLab
- Microsoft Excel
- GitHub

## Dataset Information
The dataset contains customer and sales transaction information, including:
- Order ID
- Order Date
- Customer ID
- Customer Name
- Age
- Gender
- City
- Product
- Category
- Quantity
- Unit Price
- Total Sales

## Data Cleaning Steps
1. Loaded and inspected the dataset.
2. Checked missing values.
3. Filled missing Age values using the median.
4. Replaced missing City values with "Unknown".
5. Checked duplicate records.
6. Standardized text columns.
7. Converted Order Date into datetime format.
8. Created Year, Month, and Day columns.
9. Checked potential outliers.
10. Validated sales calculations.

## Project Structure
- `Dataset/` – Cleaned dataset
- `Scripts/` – Python cleaning script
- `Reports/` – Data dictionary and data quality report
- `README.md` – Project documentation

## Current Status
Task 1 – Data Immersion and Wrangling: Completed.

## Key Findings
- Original dataset: 1,000 rows and 12 columns.
- Missing values were identified and handled.
- No exact duplicate rows were found.
- Potential sales outliers were retained for further investigation.
- One Order_ID appears across multiple records and requires business-rule clarification.

## Final Output
The cleaned dataset contains 1,000 rows and 15 columns, including three additional date-related columns.

## Conclusion
This task helped me understand data inspection, data cleaning, data validation, and documentation using Python and Pandas.
