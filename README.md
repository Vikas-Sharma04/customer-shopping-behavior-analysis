# Customer Shoping Analysis

## Overview
This project analyzes customer shopping behavior using transaction data to uncover trends in revenue, product performance, purchase frequency, and customer segments. The work includes data preparation, exploratory analysis, SQL query examples, and a Jupyter notebook to reproduce the analysis.

## Tech Stack
- Python (data analysis and preprocessing)
- Jupyter Notebook
- PostgreSQL (database storage and SQL querying)
- Power BI (data visualization and dashboarding)
- Excel/CSV (data source format and tabular export)
- SQL (data querying and analysis)
- Python libraries:
  - `pandas` for data manipulation
  - `sqlalchemy` for database connection
  - `psycopg2-binary` for PostgreSQL integration

## Data Analysis Workflow
1. Load the dataset from `customer_shopping_behavior.csv`.
2. Inspect the data with `head()`, `info()`, and `describe()`.
3. Clean missing values, including imputing missing review ratings by category.
4. Normalize and rename columns for consistency.
5. Create derived features such as:
   - `age_group` (customer age segment)
   - `purchase_frequency_days` (numeric purchase frequency)
6. Drop redundant columns and prepare the dataset for reporting.

## SQL Insights
The `customer_behavior_sql_queries.sql` file includes questions such as:
- Total revenue by gender
- Discount users who spend above average
- Top 5 products by average rating
- Purchase amount comparison for Standard vs Express shipping
- Revenue and spend behavior for subscribers vs non-subscribers
- Products with the highest discount rate
- Customer segments based on previous purchases
- Top products by category
- Subscription behavior among repeat buyers
- Revenue contribution by age group

## How to Run
1. Open `Customer_Shopping_Behavior_Analysis.ipynb` in Jupyter Notebook or JupyterLab.
2. Ensure the `customer_shopping_behavior.csv` file is available in the same directory.
3. Run the notebook cells sequentially to reproduce the data preparation and analysis.
4. Optional: load the cleaned dataset into PostgreSQL using the provided SQLAlchemy example in the notebook.

## Notes
- The notebook includes a sample PostgreSQL connection block for loading the cleaned dataset into a database.
- The SQL file is ready to run against a `customer` table with the same schema as the CSV dataset.

## Purpose
This project is designed to help business stakeholders understand customer purchase patterns, evaluate promotional effectiveness, and identify opportunities for enhanced personalization and revenue growth.
