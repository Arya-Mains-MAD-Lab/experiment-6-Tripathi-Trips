# Flutter SQLite Database App

## Overview

This project is a simple Flutter application that demonstrates the use of a local SQLite database using the `sqflite` package. The app initializes a database and creates a table to store student information.

It showcases how to set up and connect to a local database in Flutter.

---

## Features

* Local database creation using SQLite
* Table creation for storing student data
* Use of `sqflite` package for database operations
* Simple UI to confirm database initialization
* Asynchronous database handling

---

## Technologies Used

* Flutter
* Dart
* sqflite (SQLite database)
* path package

---

## Project Structure

* `main.dart`

  * Contains the entire application logic
  * Includes:

    * `MyApp`: Root widget
    * `DBPage`: Main screen handling database initialization

---

## How It Works

1. The app launches with the DBPage screen.
2. The `initState()` method calls `initDB()`.
3. The `initDB()` function:

   * Retrieves the database path
   * Opens or creates the database named `student.db`
   * Executes a SQL query to create a table:

     ```
     CREATE TABLE student(id INTEGER PRIMARY KEY, name TEXT)
     ```
4. Once completed, the app displays a confirmation message on the screen.

---

## How to Run

1. Install Flutter on your system.
2. Add the required dependencies in `pubspec.yaml`:

   ```
   dependencies:
     sqflite: ^2.0.0
     path: ^1.8.0
   ```
3. Replace the content of `main.dart` with this code.
4. Run the following command:

   ```
   flutter run
   ```
5. Launch the app on an emulator or physical device.

---

## Future Improvements

* Implement insert, update, delete, and fetch operations
* Display stored data in a list view
* Add user input forms
* Improve UI/UX design
* Add database version upgrades and migrations

---

## Student Information

* Name: Sidharth Tripathi
* Roll Number: 23EACCA047
* Branch: Al
* Batch: BETA
