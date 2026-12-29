# 📚 Java Library Management System

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![JDBC](https://img.shields.io/badge/JDBC-007396?style=for-the-badge&logo=java&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Layered-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

## 📖 Overview

Engineered a modular enterprise application using core Java and JDBC, following strict layered architecture. Implemented Design Patterns (DAO, Singleton) for robust database persistence and built a custom audit logging system. Applied Clean Code principles and advanced OOP concepts (Inheritance, Polymorphism) to ensure high cohesion and low coupling.

This system provides a seamless and scalable approach to managing library operations, including book inventory, e-book handling, member registration, and borrowing workflows.

## ✨ Features

* **Book & Inventory Management:** Comprehensive tracking of physical books and e-books.
* **Member Registration:** Robust member lifecycle and record management.
* **Borrowing Workflow:** Advanced borrowing system tracking due dates and active loans.
* **Custom Audit Logging:** Integrated custom logging mechanism to trace critical operations and maintain data integrity.
* **Database Persistence:** Reliable and structured data handling via DAO and JDBC.

## 🛠️ Tech Stack

* **Language:** Core Java
* **Database:** H2 (embedded), through JDBC
* **Design Patterns:** DAO (Data Access Object), Singleton
* **Principles:** Object-Oriented Programming (Inheritance, Polymorphism), Clean Code, High Cohesion, Low Coupling

## 🏗️ Architecture

The application is built on a strict **Layered Architecture** to enforce separation of concerns:

- `models/` - Domain entities capturing the core business objects (`Book`, `EBook`, `Member`, `Borrowing`, etc.).
- `dao/` - Data Access Objects responsible for persistent storage and database communication.
- `services/` - Business logic and validation, plus `AuditService`, which logs operations to `audit.csv`.
- `main/` - The presentation/entry point orchestrating the user interactions.
- `config/` - System configuration and database connection settings.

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
