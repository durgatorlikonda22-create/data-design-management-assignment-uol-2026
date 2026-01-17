# Oracle Live SQL Usage Guide

This document explains how to set up and query the sample database provided in this repository.

## 1. Accessing the Environment
* Go to [Oracle Live SQL](https://livesql.oracle.com/).
* Click **Start Coding Now**.
* Sign in with your Oracle Single Sign-On account.

## 2. Setting Up the Database
Copy the contents of `data-design-management-sql-queries.sql` into the worksheet. This script performs the following:
* **Creates Tables**: `customers` and `scooters`.
* **Establishes Relationships**: Links customers to scooters via Foreign Keys.
* **Seeds Data**: Inserts sample records for testing.

## 3. Executing Queries
You can run queries in two ways:
1. **Run All**: Click the 'Run' button without selecting text to execute the entire script.
2. **Selective Run**: Highlight a specific `SELECT` statement and click 'Run' to see only those results.

## 4. Verifying the Schema
Use the **Schema Browser** in the left-hand navigation menu to view the table structures and constraints visually.
