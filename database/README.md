# Parks and Recreation database setup

These scripts create the Parks and Recreation database, its three tables (employee demographics, employee salary and parks departments) and their data.

```
database/
│
├── create_database.sql
├── create_tables/
│   ├── create_parks_departments.sql
│   ├── create_employee_demographics.sql
│   ├── create_employee_salary.sql
│
├── insert_data/
│   ├── insert_parks_departments.sql
│   ├── insert_employee_demographics.sql
│   ├── insert_employee_salary.sql
│
└── README.md
```

## Before you start

You need MySQL installed and an account that can create databases and tables. You can run the scripts from MySQL Workbench or the command line.

## Setup

### 1. Create the database

```sql
source database/create_database.sql;
```

### 2. Create the tables, in this order

1. Parks departments
   ```sql
   source database/create_tables/create_parks_departments.sql;
   ```

2. Employee demographics
   ```sql
   source database/create_tables/create_employee_demographics.sql;
   ```

3. Employee salary
   ```sql
   source database/create_tables/create_employee_salary.sql;
   ```

### 3. Insert the data, in the same order

1. Parks departments
   ```sql
   source database/insert_data/insert_parks_departments.sql;
   ```

2. Employee demographics
   ```sql
   source database/insert_data/insert_employee_demographics.sql;
   ```

3. Employee salary
   ```sql
   source database/insert_data/insert_employee_salary.sql;
   ```

## If something fails

- Check the SQL syntax and that you are still connected to the database.
- If an insert fails, check that the script in `insert_data` matches the table it fills.

## Next

The queries and reports are in the `sql_queries_and_analytical_insights` folder.
