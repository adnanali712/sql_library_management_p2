# Library Management System – SQL Project

## Overview

This project is a **Library Management System** developed using SQL. It demonstrates database design, table creation, relationships using foreign keys, and basic to intermediate SQL operations such as INSERT, UPDATE, DELETE, JOIN, GROUP BY, and aggregate functions.

The system manages:

* Library branches
* Employees
* Books
* Members
* Issued books
* Returned books

---

# Database Name

`LIBRARY_MANAGEMENT`

---

# Features

* Create and manage library records
* Store branch and employee information
* Manage books and members
* Track issued and returned books
* Perform data analysis using SQL queries
* Generate reports using aggregate functions

---

# Tables Used

## 1. BRANCH

Stores branch details.

| Column Name    | Description       |
| -------------- | ----------------- |
| branch_id      | Unique branch ID  |
| manager_id     | Manager ID        |
| branch_address | Address of branch |
| contact_no     | Contact number    |

---

## 2. EMPLOYEE

Stores employee information.

| Column Name | Description      |
| ----------- | ---------------- |
| emp_id      | Employee ID      |
| emp_name    | Employee name    |
| position    | Job position     |
| salary      | Employee salary  |
| branch_id   | Branch reference |

---

## 3. BOOKS

Stores all book details.

| Column Name  | Description         |
| ------------ | ------------------- |
| isbn         | Book ISBN           |
| book_title   | Title of the book   |
| category     | Book category       |
| rental_price | Rental price        |
| status       | Availability status |
| author       | Author name         |
| publisher    | Publisher name      |

---

## 4. MEMBERS

Stores member information.

| Column Name    | Description       |
| -------------- | ----------------- |
| member_id      | Member ID         |
| member_name    | Member name       |
| member_address | Member address    |
| reg_date       | Registration date |

---

## 5. ISSUED_STATUS

Tracks issued books.

| Column Name      | Description        |
| ---------------- | ------------------ |
| issued_id        | Issue ID           |
| issued_member_id | Member reference   |
| issued_book_name | Issued book name   |
| issued_date      | Date issued        |
| issued_book_isbn | Book ISBN          |
| issued_emp_id    | Employee reference |

---

## 6. RETURN_STATUS

Tracks returned books.

| Column Name      | Description        |
| ---------------- | ------------------ |
| return_id        | Return ID          |
| issued_id        | Issued reference   |
| return_book_name | Returned book name |
| return_date      | Return date        |
| return_book_isbn | Book ISBN          |

---

# Relationships

The project uses **Foreign Keys** to maintain relationships between tables.

* Employee → Branch
* Issued Status → Members
* Issued Status → Books
* Issued Status → Employees
* Return Status → Issued Status

---

# SQL Operations Included

## Create Operations

* CREATE DATABASE
* CREATE TABLE
* ALTER TABLE

## Data Manipulation

* INSERT
* UPDATE
* DELETE

## Data Retrieval

* SELECT
* WHERE
* GROUP BY
* HAVING
* JOIN

## Data Analysis

* Aggregate functions
* Book issue statistics
* Rental income calculations

---

# Sample Tasks Performed

### Task 1 – Add New Book

Inserted a new book record into the books table.

### Task 2 – Update Member Address

Updated an existing member’s address.

### Task 3 – Delete Issued Record

Deleted a record from the issued_status table.

### Task 4 – Retrieve Books Issued by Employee

Fetched books issued by a specific employee.

### Task 5 – Members with Multiple Issued Books

Used GROUP BY and HAVING clauses.

### Task 6 – Create Summary Table

Created a new table using CTAS (Create Table As Select).

### Task 7 – Retrieve Books by Category

Filtered books based on category.

### Task 8 – Calculate Rental Income

Used aggregate functions for income analysis.

---

# Technologies Used

* SQL
* MySQL

---

# How to Run

1. Open MySQL Workbench or any SQL editor.
2. Create a new SQL file.
3. Copy the project SQL code.
4. Execute the script.
5. Run SELECT queries to verify data.

---

# Learning Outcomes

This project helps in understanding:

* Database design
* Table relationships
* Foreign keys
* CRUD operations
* SQL joins
* Aggregate functions
* Data analysis using SQL

---

# Author

Developed as a SQL Database Management Project for learning and practice purposes.
# sql_library_management_p2
