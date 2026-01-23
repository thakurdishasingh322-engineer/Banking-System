# Banking-System

Project Title: Console-Based Banking System Using Python
1. Introduction

The Banking System is a Python-based console application.

Designed to simulate basic banking operations digitally.

Provides a simple and interactive menu-driven interface.

Focuses on secure account handling and transaction management.

2. Problem Statement

Manual banking operations are time-consuming and error-prone.

Need for a basic automated system to manage banking tasks.

Requirement for secure access and persistent data storage.

Lack of simple beginner-friendly banking simulation projects.

3. Project Objectives

To develop a functional banking system using Python.

To apply Object-Oriented Programming concepts in a real-world scenario.

To store and retrieve user data securely using files.

To ensure safe and validated financial transactions.

To create a reusable and extensible banking application.

4. Scope of the Project

Supports multiple user accounts.

Enables individual account management.

Handles core banking features only (no interest or loans).

Designed for educational and learning purposes.

Can be extended with advanced banking features.

5. System Architecture

Modular architecture using classes and methods.

Separation of account-level and system-level operations.

Uses file-based storage for simplicity.

Menu-driven user interaction for ease of use.

6. Functional Requirements

Create new bank accounts.

Authenticate users using account number and PIN.

Display account balance.

Allow users to deposit funds.

Allow users to withdraw funds with balance validation.

Transfer money between existing accounts.

Save all changes automatically.

7. Non-Functional Requirements

Easy-to-use console interface.

Fast execution for small datasets.

Reliable data storage.

Code readability and maintainability.

Platform-independent execution.

8. Class Description
8.1 BankAccount Class

Stores account number, account holder name, PIN, and balance.

Implements deposit functionality.

Implements withdrawal functionality with sufficient balance check.

Returns transaction status for validation.

8.2 BankSystem Class

Maintains a dictionary of all bank accounts.

Loads existing account data during program startup.

Saves updated account data after every transaction.

Handles account creation, login, and fund transfers.

Controls application flow and menus.

9. Data Storage Design

Uses accounts.json file for data persistence.

Stores account number as the primary key.

Saves user name, PIN, and balance.

Uses JSON format for readability and easy parsing.

10. Security Features

PIN-based authentication system.

Prevents unauthorized account access.

Restricts transactions to logged-in users.

Validates all transaction inputs.

11. Input Validation

Prevents duplicate account numbers.

Ensures withdrawal amount does not exceed balance.

Ensures transfer target account exists.

Handles invalid menu selections gracefully.

12. Technologies & Tools Used

Programming Language: Python

Data Storage: JSON

Concepts Used:

Object-Oriented Programming (OOP)

File Handling

Conditional Statements

Loops

Functions and Methods

13. Testing Strategy

Manual testing using different account scenarios.

Tested deposit, withdrawal, and transfer operations.

Verified data persistence after program restart.

Checked invalid login and insufficient balance cases.

14. Advantages of the System

Simple and easy to understand.

Beginner-friendly Python project.

Demonstrates real-world banking logic.

Portable and platform-independent.

Easily extendable.

15. Limitations

Console-based interface only.

Basic security (PIN not encrypted).

No transaction history tracking.

No database integration.

No multi-user concurrency support.

16. Future Scope

Add transaction history and statements.

Encrypt PINs for improved security.

Implement interest calculation.

Add GUI using Tkinter or web interface.

Replace JSON storage with a database (MySQL / SQLite).

Introduce admin and audit features.

17. Conclusion

Successfully demonstrates core banking operations.

Provides hands-on experience with Python OOP and file handling.

Serves as a strong foundation for advanced banking applications.


