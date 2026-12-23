# Parks and Recreation Database Project

A MySQL database for a made-up Parks and Recreation department, with scripts to build it, load the data and run reports on it.

## The tables

### Employee demographics
![Employee Demographics Table](media/table_view/employee_demographics.gif)

### Employee salary
![Employee Salary Table](media/table_view/employee_salary.gif)

### Parks departments
![Parks Departments Table](media/table_view/parks_departments.gif)

## Contents

- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Database setup](#database-setup)
- [Analytical insights](#analytical-insights)
- [Media](#media)
- [License](#license)

## Project structure

```
C:.
│   .gitattributes
│   LICENSE
│   README.md
│
├───csv_files
│       employee_demographics.csv
│       employee_salary.csv
│       parks_departments.csv
│
├───database
│   │   create_database.sql
│   │   README.md
│   │
│   ├───create_tables
│   │       create_parks_departments.sql
│   │       create_employee_demographics.sql
│   │       create_employee_salary.sql
│   │
│   └───insert_data
│           insert_parks_departments.sql
│           insert_employee_demographics.sql
│           insert_employee_salary.sql
│
├───media
│   └───table_view
│           employee_demographics.gif
│           employee_salary.gif
│           parks_departments.gif
│
└───sql_queries_and_analytical_insights
    ├───employee_demography
    │       analytical_insights.md
    │       demography_queries.sql
    │
    ├───employee_salary
    │       analytical_insights.md
    │       salary_queries.sql
    │
    └───parks_departments
            analytical_insights.md
            departments_queries.sql
```

## Getting started

Clone the repository:

```bash
git clone https://github.com/odeyshus/sql-first-setup.git
```

## Database setup

Run the scripts in this order.

### 1. Create the database

```sql
source database/create_database.sql;
```

### 2. Create the tables

1. `parks_departments`:
   ```sql
   source database/create_tables/create_parks_departments.sql;
   ```

2. `employee_demographics`:
   ```sql
   source database/create_tables/create_employee_demographics.sql;
   ```

3. `employee_salary`:
   ```sql
   source database/create_tables/create_employee_salary.sql;
   ```

### 3. Insert the data

Load the tables in the same order:

1. `parks_departments`:
   ```sql
   source database/insert_data/insert_parks_departments.sql;
   ```

2. `employee_demographics`:
   ```sql
   source database/insert_data/insert_employee_demographics.sql;
   ```

3. `employee_salary`:
   ```sql
   source database/insert_data/insert_employee_salary.sql;
   ```

## Analytical insights

The `sql_queries_and_analytical_insights` folder has one subfolder per table: employee demography, employee salary and parks departments. Each holds the SQL queries and an `analytical_insights.md` report on what they found.

## Media

The `media` folder holds the GIFs of each table shown at the top of this page.

## License

MIT. See [LICENSE](LICENSE).
