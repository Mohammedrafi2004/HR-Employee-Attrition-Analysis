HR Employee Attrition Analysis Using MySQL

Project Overview :
This project analyzes employee attrition data using SQL in MySQL. The goal is to explore employee turnover patterns and examine how attrition rates vary across departments, salary bands, overtime status, job satisfaction, work-life balance, age groups, and time since the last promotion.

Tools Used :
- MySQL
- MySQL Workbench
- SQL
  
Database and Table
- Database: hr_emp
- Table: hr_emp_attrition
The SQL script creates the database, selects it, and queries the employee attrition table.

Analysis Performed :
The project includes the following analyses :
1. Overall attrition rate – calculates the total number of employees, employees who left, and the overall attrition rate.
2. Attrition by department – compares employee counts and attrition percentages across departments.
3. Salary and attrition – groups employees into monthly-income bands and compares attrition percentages.
4. Overtime and attrition – examines attrition among employees based on overtime status.
5. Job satisfaction and attrition – compares attrition percentages across job-satisfaction ratings.
6. Work-life balance and attrition – examines attrition across work-life-balance ratings.
7. Age-group analysis – groups employees by age and calculates attrition percentages and average monthly income.
8. Promotion gap analysis – compares attrition percentages based on years since the last promotion.
9. Employee attrition profile – groups results by department, job role, and overtime status, and returns the 15 highest attrition-percentage groups among groups with at least 10 employees.

SQL Concepts Used :
- CREATE DATABASE and USE
- SELECT and FROM
- COUNT() and SUM()
- CASE expressions
- ROUND() and AVG()
- GROUP BY and HAVING
- ORDER BY
- LIMIT
- INFORMATION_SCHEMA.COLUMNS
- ALTER TABLE and CHANGE COLUMN

Column Name Check :
The SQL script includes a check of column names in INFORMATION_SCHEMA.COLUMNS and an ALTER TABLE statement to rename the imported first column from ï»¿Age to Age.
Project Files :
- hr_attrition_analysis.sql – SQL script containing the database setup, analysis queries, column-name check, and column rename.

How to Run :
1. Open MySQL Workbench and connect to your MySQL server.
2. Open hr_attrition_analysis.sql.
3. Make sure the source employee attrition table is available in the hr_emp database and is named hr_emp_attrition.
4. Execute the script. If the table has not been imported, import the dataset first.
5. Review the result grids for each analysis query.

Note :
The SQL script expects the table hr_emp_attrition to exist in the hr_emp database. The script does not include the original dataset or a table-import process.
Conclusion :
This project uses SQL queries to explore employee attrition patterns across several HR-related factors. It demonstrates practical use of aggregation, conditional logic, grouping, sorting, and table modification in MySQL.
