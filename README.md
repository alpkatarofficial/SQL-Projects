# SQL & Data Analytics Portfolio
Welcome to my SQL portfolio, where I share hands-on exploratory data analysis and business reporting projects built on multi-table relational datasets. Drawing on two years of experience in digital marketing and a transition into data analytics, I focus on structuring clear business questions, validating table granularity before joining, and translating raw operational data into reliable metrics across sales, customers, products, suppliers, and store operations[cite: 1, 2, 3, 4, 5].

Feel free to connect with me via: 
LinkedIn [Suleyman Alp Katar](https://www.linkedin.com/in/s-alp-katar/), Email: [suleymanalpkatar@outlook.com](mailto:suleymanalpkatar@outlook.com)

- ## Tools Used
- **PostgreSQL**: Querying, exploring, and analyzing multi-table relational warehouse datasets[cite: 1, 2, 3, 4, 5].
- **Beekeeper Studio**: Writing, testing, and organizing modular SQL scripts and validation checks.

## Table of Contents

- [Projects](#projects)
  - [Project 1: Retail Data Warehouse Exploratory Data Analytics](#project-1-retail-data-warehouse-exploratory-data-analytics)
- [Skills Demonstrated](#skills-demonstrated)
- [Contact](#contact)

## Projects:
### Project 1: Retail Data Warehouse Exploratory Data Analytics
In this project, I used PostgreSQL to explore a 12-table retail data warehouse spanning sales, orders, payments, products, suppliers, employees, and shipments across five sequential SQL scripts. I used CTEs, window functions, NULLIF, and ::numeric casting to evaluate key business metrics, product and supplier performance, and store-level payroll efficiency while guarding against join fan-out and grain mismatches. Most notably, isolating aggregation grains caught how joining payments to order_items inflates revenue from ~3B to ~6.44B and how joining orders to employees on store_id distorts headcount and revenue.   

A closer look at how grain isolation keeps store revenue and payroll metrics accurate shows up in the visual below:

[View my SQL code for this project](https://github.com/alpkatarofficial/alpkatarofficial/blob/main/retail-warehouse-sql-eda/sql_files/05_performance_analysis.sql)

### Skills Demonstrated:
### SQL Querying & Data Integrity

- Multi-Table Joins & Grain Isolation: Using Common Table Expressions (CTEs) to aggregate metrics at their proper table grain before joining, preventing many-to-many row multiplication and join fan-out[cite: 5].
- Ranking & Window Functions: Applying window functions such as `DENSE_RANK()` alongside `GROUP BY` aggregations to evaluate top and bottom performers across customers, products, categories, and suppliers[cite: 5].
- Safe Arithmetic & Edge-Case Handling: Using `NULLIF`, `COALESCE`, explicit `::numeric` type casting, and `LEFT JOIN` validation checks to avoid division-by-zero errors, integer truncation, and silent `NULL` dropouts[cite: 4, 5].
- Executive KPI Consolidation: Combining standalone metrics into unified summary reports with `UNION ALL` and structured date-boundary filtering[cite: 3, 4].

### Analytical Skills
- Data Quality Auditing: Investigating anomalies—such as unmatched paid orders lacking line items or inflated headcount from `store_id` joins—and documenting table cardinality directly inside SQL scripts[cite: 5].
- Business-Focused EDA: Organizing exploratory workflows progressively from schema and dimension checks to date boundaries, core business measures, and entity-level performance analysis[cite: 1, 2, 3, 4, 5].

### Contact
Feel free to connect with me via: 
 - LinkedIn https://www.linkedin.com/in/s-alp-katar/,
 - Email: suleymanalpkatar@outlook.com


