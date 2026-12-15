# HR Employee Attrition Analysis

## Problem
Why are employees leaving, and what can HR do to keep them?

## Dataset
IBM HR Analytics Employee Attrition dataset: 1,470 employees, 35 columns (Kaggle).

## Tools Used
- MySQL (SQL analysis)
- Python: Pandas, Matplotlib, Seaborn (cleaning and charts)
- Power BI (dashboard)

## What I Did
1. Loaded the data in Python and dropped 4 columns that add no information (EmployeeCount, EmployeeNumber, Over18, StandardHours).
2. Loaded the data into MySQL and wrote SQL queries (CASE, GROUP BY, CTE, window functions) to measure attrition by department, overtime, business travel, job role, tenure and marital status.
3. Made charts in Python to explore the data.
4. Built a Power BI dashboard with KPI cards, charts and slicers.

## Dashboard
![HR Attrition Dashboard](dashboard.png)

## Key Insights
1. 237 of 1,470 employees left, so overall attrition is 16.12%.
2. Sales has the highest department attrition (20.63%), compared with 13.84% in Research & Development.
3. Employees who work overtime leave at 30.53%, about 3 times the rate of those who do not (10.44%).
4. Employees who left earned about 30% less per month on average (4,787 vs 6,833).
5. Frequent travelers leave at 24.91%, compared with 8.00% for non-travelers.
6. Sales Representatives have the highest job role attrition (39.76%).
7. Employees in their first year leave at 34.88%, compared with 10.38% for those with 10+ years.

## Recommendations
1. Review overtime workload and set limits, especially in Sales.
2. Improve onboarding and support for new employees in their first year.
3. Review pay and travel requirements for high-risk groups.

## Files in this Repository
- analysis.ipynb: data