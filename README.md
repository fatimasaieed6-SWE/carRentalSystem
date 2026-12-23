# 🚗 Car Rental System

A console-based Java application for managing a car rental office, using a MySQL database through JDBC. Built as a course project for SW331.

## ✨ Features

**Admin**
- Add, view, search, update and delete cars
- View registered customers
- View the rental report
- Export the car list to CSV in a background thread

**Customer**
- Register and log in
- View available cars and search by plate, brand or model
- Rent and return cars, with the total cost calculated before confirming
- View rental history and number of rentals

## 🛠️ Built with

- Java (project configured for JDK 22)
- MySQL 8.0.16+ and MySQL Connector/J
- Apache NetBeans (Ant project)

## 🚀 Getting started

1. **Create the database:** open `database/car_rental_db.sql` in MySQL Workbench and execute the whole script.
   > ⚠️ The script drops any existing `car_rental_db` database before recreating it.
2. **Open the project:** in NetBeans, choose *File > Open Project* and select the project folder.
3. **Add the driver:** remove any missing library reference, then add your MySQL Connector/J JAR under *Libraries*.
4. **Set your credentials:** edit `USER` and `PASSWORD` in `src/database/DBConnection.java`.
5. **Run** the project (main class: `app.CarRentalApp`).

## 🔑 Demo accounts

These are sample accounts created by the database script.

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Customer | `sara` | `sara123` |

## 📝 Input formats

| Field | Format | Example |
|---|---|---|
| Car plate | 3 English letters and 4 digits | `ABC1234` |
| Phone | 10 digits starting with 05 | `0501111111` |
| License | `LIC` followed by 4 to 10 digits | `LIC1001` |

## 🗄️ Database

Four related tables (`users`, `customers`, `cars`, `rentals`), a stored function (`calc_rental_cost`) and a stored procedure (`customer_summary`).

## 📁 Project structure

| Package / folder | Contents |
|---|---|
| `src/app` | Main menus, input validation, CSV export |
| `src/model` | Users, cars, rentals and report data |
| `src/dao` | Database operations |
| `src/database` | Database connection |
| `database` | SQL script |
