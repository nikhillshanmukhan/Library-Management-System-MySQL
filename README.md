# Library Management System — MySQL

A relational database project that models common library operations, including books, branches, employees, customers, book issuance and returns.

## Overview
The database is designed to manage:
- Book details, categories, rental prices and availability.
- Library branches and their contact information.
- Employees and branch responsibilities.
- Customer details and registration dates.
- Book issue and return records.

## Database schema
The project includes tables for:
- `Branch`
- `Employee`
- `Books`
- `Customer`
- `IssueStatus`
- `ReturnStatus`

The SQL script includes sample records and queries for retrieving available books, employee information, customer issue history, category counts and branch-level summaries.

## Repository contents
- `Library_Management_System.sql` — schema, sample data and SQL exercises.
- `Screenshots/` — screenshots of query outputs.
- `README.md` — project documentation.

## Run locally
1. Install MySQL Server and a SQL client such as MySQL Workbench.
2. Open `Library_Management_System.sql`.
3. Review the script and execute it in your local MySQL environment.
4. Run the included queries and compare results with the screenshots.

Use a test database and review any existing database names before execution.

## Skills demonstrated
Relational schema design, SQL querying, joins, aggregation, filtering and working with sample operational data.

## License
No license is currently specified.
