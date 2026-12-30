# Bike Auto Workshop Management System

A complete management system for motorcycle workshops, built with **PHP** and **Microsoft SQL Server 2014**.

## Workflow
Customer → Bike → Job Card → Invoice → Payment → Reports

## Modules
- Dashboard with live workshop numbers
- Customers and Bikes (owner, number plate, colour, year)
- Job Cards with services + spare parts, automatic totals and printable job card
- Spare Parts inventory with automatic stock reduction and low-stock alerts
- Services & Labour price list
- Invoices generated from job cards, printable bills
- Payments with partial payment and live balance (Paid / Partial / Unpaid)
- Expenses and profit Reports for any date range
- Workshop Settings and secure login (bcrypt password hashing)

## Tech Stack
PHP · SQL Server 2014 · PDO (sqlsrv) prepared statements · Bootstrap 5 · HTML/CSS · JavaScript · XAMPP (Apache)

## Database
21 tables, 26 foreign keys. Business rules are enforced in code and schema:
stock decreases once per job, balances are always calculated (never typed),
and records with invoice history cannot be deleted.

Developed by **Gulzar Ali** — https://gulzarstack.github.io/

## Screenshots

![Cover](Bike-Workshop-Post-Cover.webp)

![Dashboard](screenshots/01-Dashboard.jpg)
![Customers](screenshots/02-Customers.jpg)
![Bikes](screenshots/03-Bikes.jpg)
![Job Cards](screenshots/04-Job-Cards.jpg)
![Spare Parts](screenshots/05-Spare-Parts.jpg)
![Services and Labour](screenshots/06-Services-Labour.jpg)
![Invoices](screenshots/07-Invoices.jpg)
![Payments](screenshots/08-Payments.jpg)
![Expenses](screenshots/09-Expenses.jpg)
![Reports](screenshots/10-Reports.jpg)
