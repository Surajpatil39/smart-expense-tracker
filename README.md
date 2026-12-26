# Smart Expense Tracker

Smart Expense Tracker is a web app that helps you see where your money goes. You add your balance, record what you spend, and the app keeps the total updated and shows your spending in charts.

## Why this project
Small daily expenses like tea, travel and snacks are easy to forget, and by the end of the month it is hard to say where the money went. This app keeps all of it in one place.

## Features

**Account**
- Sign up and log in
- View and edit your profile

**Money and expenses**
- Add money to your balance
- Add and delete expenses
- Create your own categories

**Reports**
- Filter expenses by date and category
- See category-wise spending in charts
- Export data as CSV or JSON

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript, Chart.js |
| Backend | Java 17, Spring Boot |
| Database | MySQL |
| Build tool | Maven |

## How it works
1. You enter an expense on the web page.
2. The page sends it to the Spring Boot backend.
3. The backend saves it in MySQL and updates your balance.
4. The dashboard and charts show the new data.

## Project structure
```
src/main/
  java/com/example/expense_tracker/
    model/        data classes such as user and expense
    repo/         database access
    controller/   handles requests from the web pages
  resources/
    static/       web pages
    application.properties
pom.xml           project dependencies
```

## Getting started

### Requirements
- JDK 17 or newer
- MySQL Server
- Git (optional)

### Setup
1. Download or clone this repository.
2. Create the database in MySQL:
   ```sql
   CREATE DATABASE expense_tracker;
   ```
3. Open a terminal in the project folder and set your MySQL password (Windows PowerShell):
   ```powershell
   $env:DB_PASSWORD="your_mysql_password"
   ```
   If your MySQL username is not `root`, set `$env:DB_USER` as well.
4. Start the app:
   ```powershell
   .\mvnw.cmd spring-boot:run
   ```
5. Open http://localhost:8080/login.html and create an account.

## Current limitations
This is a learning project, and some parts are not finished:
- Passwords are stored as plain text
- The server does not yet verify who is making a request
- Password change, account deletion, two-factor login and notifications are not fully working

Please do not use it with real personal data yet.

## Planned improvements
- Password hashing with BCrypt
- Login security using Spring Security and JWT
- Monthly budget limits with alerts
- A "Can I afford this?" check before spending
