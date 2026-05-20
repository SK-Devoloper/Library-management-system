# 📚 Library Management System – Java Swing + OOP

[![Java](https://img.shields.io/badge/Java-21%2B-blue)](https://www.oracle.com/java/)
[![Swing](https://img.shields.io/badge/GUI-Java%20Swing-orange)](https://docs.oracle.com/javase/tutorial/uiswing/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

> A fully functional, GUI-based **Library Management System** built with **Java Swing** and **Object-Oriented Programming** principles. Supports multiple item types (Book, EBook, Magazine, Journal), member management, automatic fine calculation, and persistent file-based storage.

---

## 📖 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [OOP Concepts Demonstrated](#oop-concepts-demonstrated)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Screenshots](#screenshots)
- [Team Members](#team-members)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## 📌 Overview

This **Library Management System (LMS)** is a desktop application developed as a final project for the **Object Oriented Programming (CSC241)** course at COMSATS University Islamabad. It replaces manual, spreadsheet-based library management with an automated, user-friendly Swing interface.

The system allows a **librarian** to:
- Manage books, eBooks, magazines, and journals
- Register and manage members (Regular / Premium)
- Handle book issue/return transactions
- Automatically calculate overdue fines (polymorphism-based)
- Search catalog and generate reports
- Persist all data using file handling

All code is structured following **OOP best practices** – encapsulation, inheritance, polymorphism, abstraction, and interfaces.

---

## ✨ Features

| Category | Details |
|----------|---------|
| 🔐 **Login & Dashboard** | Librarian login with role-based access; tabbed dashboard (Books, Members, Issue/Return, Reports) |
| 📚 **Multi-Type Catalog** | **Book** (Rs.5/day fine), **EBook** (no fine), **Magazine** (Rs.2/day), **Journal** (Rs.3/day) – each with unique attributes |
| 👥 **Member Management** | Regular (max 2 items) / Premium (max 5 items); track borrowed items |
| 📖 **Issue/Return System** | Checks availability & borrow limit; throws custom exceptions (`AlreadyIssuedException`, `MemberLimitException`) |
| 💰 **Automatic Fine Calculation** | Runtime polymorphism – `calculateFine(days)` overridden per item type |
| 🔍 **Search Functionality** | Search by title, author, ID, or type – results in real-time JTable |
| 📊 **Reports Panel** | View issued items, overdue items, member history; export to `.txt` |
| 💾 **File Persistence** | Saves/loads data from `books.txt`, `members.txt`, `transactions.txt`; error logging to `error.log` |
| ⚠️ **Exception Handling** | Custom exceptions and graceful error handling with user-friendly messages |

---

## 🧠 OOP Concepts Demonstrated

| Concept | Implementation |
|---------|----------------|
| **Encapsulation** | All fields `private` with controlled getters/setters; clear class responsibilities (`LibraryItem`, `Member`, `Librarian`, `Library`) |
| **Inheritance** | `LibraryItem` (abstract) → `Book`, `EBook`, `Magazine`, `Journal`<br>`Person` (abstract) → `Member`, `Librarian` |
| **Polymorphism** | Method overriding: `calculateFine(days)` returns different fine per item type; `getDetails()` returns type-specific string |
| **Abstraction** | GUI (`LibraryGUI`) separate from logic; fine logic inside item classes; data persistence inside `Library` class |
| **Interfaces** | `Issuable`, `Returnable`, `Searchable` – enforce contracts for borrowing, returning, and searching across item types |
| **File Handling** | Persistent storage using `FileReader`/`FileWriter`; transaction logging; error logging |
| **Exception Handling** | Custom exceptions (`AlreadyIssuedException`, `MemberLimitException`) + try-catch blocks |

---

## 🛠️ Technologies Used

- **Java** (JDK 21+)
- **Java Swing** (JFrame, JPanel, JTable, JTabbedPane, etc.)
- **Java AWT** (event handling, layouts)
- **File I/O** (`java.io` – `BufferedReader`, `FileWriter`, `PrintWriter`)

---

## 📁 Project Structure
Library-Management-System/
├── src/
│ ├── Main.java # Entry point (launches login)
│ ├── LibraryGUI.java # Main Swing interface (dashboard, tabs)
│ ├── Library.java # Central controller (load/save data)
│ ├── Librarian.java # Issue/return logic, fine calculation
│ ├── LibraryItem.java (abstract) # Base class for all catalog items
│ ├── Book.java # Book subclass (fine Rs.5/day)
│ ├── EBook.java # EBook subclass (no fine)
│ ├── Magazine.java # Magazine subclass (fine Rs.2/day)
│ ├── Journal.java # Journal subclass (fine Rs.3/day)
│ ├── Person.java (abstract) # Base class for Member & Librarian
│ ├── Member.java # Member details + borrow limit
│ ├── Issuable.java # Interface for issue behavior
│ ├── Returnable.java # Interface for return behavior
│ ├── Searchable.java # Interface for search behavior
│ ├── AlreadyIssuedException.java # Custom exception
│ ├── MemberLimitException.java # Custom exception
│ └── ... (other helper classes)
├── data/
│ ├── books.txt # Persistent book catalog
│ ├── members.txt # Persistent member records
│ ├── transactions.txt # Issue/return logs
│ └── error.log # Exception logs
├── README.md
└── LICENSE


---

## 🚀 How to Run

### Prerequisites
- Java JDK 21 or higher installed
- Any IDE (IntelliJ, Eclipse, VS Code) or terminal

### Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/Library-Management-System.git
   cd Library-Management-System

   javac src/*.java
