# Bathabile SQL Data Testing

SQL data testing on the database of Bathabile's Food Ordering System, a web-based ordering system I built for a local food business. I wrote and ran 6 SQL checks to find missing, inconsistent and invalid order data. Each bug is documented with steps to reproduce, expected and actual results, severity and environment.

This project applies what I learned about databases in my BCom Business Informatics degree at UNISA to a system I built for a real business problem.

## What I tested

- Order items (each belongs to a real order)
- Order totals (match the sum of their items)
- Duplicate orders
- Orders with no items
- Impossible values (zero or negative quantities and prices)
- Orders with no customer

## Results

- 6 test cases run
- 4 passed, 2 failed
- 2 bugs found, both high severity:
  - Order 6 has a total of 150.00, but its items add up to 70.00
  - Orders 1 to 5 have no order items

## Tools

- MySQL 8.0
- MySQL Workbench
- Microsoft Excel

## Files

- `Bathabile_SQL_Data_Testing.xlsx`: test cases with their SQL queries, bug reports and test summary
