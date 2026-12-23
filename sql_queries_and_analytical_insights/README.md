# SQL queries and analytical insights

The queries and reports for the Parks and Recreation database, one folder per table.

```
sql_queries_and_analytical_insights/
├── employee_demography/
│   ├── demography_queries.sql
│   ├── analytical_insights.md
├── employee_salary/
│   ├── salary_queries.sql
│   ├── analytical_insights.md
└── parks_departments/
    ├── departments_queries.sql
    ├── analytical_insights.md
└── README.md
```

## What is in each folder

- `employee_demography`: queries that filter and group employees by age, gender, birth date and name, and a report on the results.
- `employee_salary`: queries on salary ranges, averages and spending per department, and a report on the results.
- `parks_departments`: queries on staff numbers, salaries and gender in each department, and a report on the results.

## How to use it

1. Set up the database first, using the scripts in the `database` folder.
2. Open the `.sql` file for the topic you want and run the queries in MySQL Workbench or the command line.
3. Read that folder's `analytical_insights.md` for what the queries found.

You can change the queries for your own questions, and add your own findings to the reports.

## Other folders

- `csv_files`: the raw data as CSV.
- `database`: the scripts that build and load the database.
- `media`: GIFs of each table.
