# Serena

A PHP web application with login, registration, and admin dashboard.

## Tech Stack
- Backend: PHP
- Database: MySQL (via XAMPP/WAMP)
- Frontend: HTML + CSS

## Prerequisites
- PHP 7.4+
- MySQL (via XAMPP or WAMP)
- A web server (Apache)

## Setup & Run

### 1. Start XAMPP/WAMP
Make sure Apache and MySQL are running.

### 2. Create the database
Open phpMyAdmin (http://localhost/phpmyadmin) and create a database, then import any SQL file if present.

### 3. Configure the database connection
Edit `config.php` and set your database credentials.

### 4. Deploy the project
Copy the project folder into your XAMPP `htdocs` or WAMP `www` directory.

### 5. Open in browser
**http://localhost/Serena/**

## Pages
- `index.php` / `welcome.html` — Home
- `login.php` — User login
- `register.php` — User registration
- `dashboard.php` — User dashboard
- `admin_login.php` — Admin login
- `admin_dashboard.php` — Admin dashboard
