# E-Commerce Order Analytics System

## Overview

The E-Commerce Order Analytics System is a Python and SQL based project developed to simulate a real-world e-commerce analytics workflow. The project generates sample order data, performs data cleaning and validation, stores the cleaned data in a SQLite database, and generates business insights using SQL queries.

The project demonstrates data preprocessing, SQL analytics, database integration, and edge case testing.

## Technologies Used

- Python
- Pandas
- SQLite
- Jupyter Notebook

---

## Project Phases

### Phase 1: Data Generation

Generated four CSV files with at least 500 records each.

- customers.csv
- products.csv
- orders.csv
- order_items.csv

Intentional data issues were introduced, including:

- Missing customer IDs
- Invalid email addresses
- Incorrect date formats
- Product names with extra spaces and mixed case
- Negative quantities for returned items

---

### Phase 2: Data Cleaning

Performed data cleaning and validation using Pandas.

Functions implemented:

- clean_orders()
- clean_products()
- validate_emails()
- check_referential_integrity()

Generated cleaned datasets:

- customers_clean.csv
- products_clean.csv
- orders_clean.csv
- order_items_clean.csv

---

### Phase 3: SQL Analysis

Loaded cleaned data into a SQLite database and performed business analysis.

Implemented SQL concepts:

- Joins
- Aggregate Functions
- GROUP BY
- Window Functions
- Common Table Expressions (CTEs)
- Subqueries
- DENSE_RANK()
- LAG()
- NTILE()

Business reports include:

- Revenue by category
- Top customers
- Monthly order analysis
- Return analysis
- Running revenue
- Customer segmentation
- Cohort analysis
- Product ranking
- Frequently bought together products

---

### Phase 4: Python + SQL Integration

Developed a command-line reporting tool that:

- Connects to SQLite database
- Accepts report type
- Accepts date range
- Generates summary reports
- Displays top products
- Compares revenue with previous period

---

### Phase 5: Edge Case Handling

Implemented test cases for:

- Invalid order references
- Discount greater than 100%
- Zero quantity
- Future order dates

---

## How to Run

1. Run **01_Data_Generation.ipynb**
2. Run **02_Data_Cleaning.ipynb**
3. Run **03_SQL_Analysis.ipynb**
4. Run **04_Python_SQL_Integration.ipynb**
5. Run **05_Edge_Case_Handling.ipynb**

---

## Learning Outcomes

Through this project, the following concepts were practiced:

- Data Generation
- Data Cleaning
- Data Validation
- SQLite Database Management
- SQL Query Writing
- Window Functions
- Common Table Expressions
- Customer Analytics
- Revenue Analysis
- Python and SQL Integration
- Edge Case Testing

---

## Author

**Imran Alam**

B.Tech Information Technology

SKIT, Jaipur
