# 📚 Java Library Management System

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![JDBC](https://img.shields.io/badge/JDBC-007396?style=for-the-badge&logo=java&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Layered-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

## 📖 Overview

A library management app in plain Java. It keeps track of books, e-books, authors, members and borrowings, and stores them in an embedded H2 database through JDBC. There is no framework: the layers, the DAOs and the audit log are written by hand.

## ✨ Features

* **Books and e-books:** add, update, delete, list and search by title.
* **Members:** add, update, delete and list.
* **Borrowing:** borrow and return books, with a 14-day due date, active loans and each member's history.
* **Statistics:** the most popular books, by number of borrowings.
* **Audit log:** each operation is written with a timestamp to `audit.csv`.

## 🛠️ Tech Stack

* **Language:** Java 21
* **Database:** H2 (embedded), through JDBC
* **Design patterns:** DAO, Singleton

## 🏗️ Architecture

The code is split into layers:

- `models/` - domain classes (`Book`, `EBook`, `Member`, `Borrowing` and others).
- `dao/` - one class per table, with the SQL for reading and writing it.
- `services/` - business logic, plus `AuditService`, which writes `audit.csv`.
- `main/` - runnable demos.
- `config/` - the database connection and table creation.

## ⚙️ Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/alexandru-coman/java-library-manager.git
   cd java-library-manager
   ```

2. **Compile** (JDK 21; the H2 driver is in `lib/`):
   ```bash
   javac -d out -cp lib/h2-2.3.232.jar $(find src -name "*.java")
   ```

3. **Run** one of the demos:
   ```bash
   java -cp "out:lib/h2-2.3.232.jar" main.Main          # in-memory library
   java -cp "out:lib/h2-2.3.232.jar" main.DatabaseDemo  # data stored in H2
   java -cp "out:lib/h2-2.3.232.jar" main.AuditDemo     # audit log
   ```
   On Windows, use `;` instead of `:` in the classpath.

The database is an H2 file in `data/`, so there is nothing to install or configure. In IntelliJ IDEA, open the folder and add `lib/h2-2.3.232.jar` as a library.

## 📝 License

[MIT](./LICENSE)
