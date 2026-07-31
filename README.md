# 📚 Java Library Management System (Formerly LMS2)

A robust and object-oriented Library Management System built in Java. This system allows you to manage books, e-books, members, authors, and handle the book borrowing process seamlessly.

## 🚀 Features

* **Book & Inventory Management:** Add, update, and manage both physical Books and E-Books.
* **Member Management:** Register library members and track their information.
* **Borrowing System:** Keep track of which member borrowed which book and when it is due.
* **Author & Genre Support:** Organize books by their respective authors and genres.
* **Data Access Objects (DAO):** Structured data handling for persistent storage (e.g. CSV/Database support).

## 📂 Project Structure

The project follows a clean architecture approach:
- `models/` - Contains domain entities (`Book`, `EBook`, `Member`, `Borrowing`, `Author`, etc.)
- `dao/` - Data Access Objects for handling data persistence and retrieval.
- `services/` - Business logic and core operations.
- `main/` - The entry point of the application.
- `config/` - Configuration settings.

## 🛠️ Technologies Used
- **Java** (Core Java, OOP principles)
- Standard Java Libraries

## 💡 How to Run
1. Clone this repository to your local machine.
2. Open the project in your favorite IDE (IntelliJ IDEA, Eclipse, etc.).
3. Run the `Main` class located in the `src/main` package.

## 📝 License
This project is open-source and available for educational purposes.
