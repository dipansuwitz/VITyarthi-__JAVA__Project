# Dipansu Bhakat (24BAI10759)
## Campus Course & Records Manager (CCRM)
1.  Project Description

The Campus Course & Records Manager (CCRM) is a Java-based application designed to simplify academic record management within a campus environment.

It provides a structured and efficient way to manage:

Student information
Course details
Enrollment processes

The project follows clean architectural practices and object-oriented principles, ensuring scalability and ease of future enhancements.

## 2.  Key Features
 Maintain and organize student records
 Manage course offerings and details
 Handle student enrollments efficiently
 Backup and restore data
 Modular and extensible design
## 3.  System Architecture

The project is organized using a layered structure for better maintainability and separation of concerns:

CCRM-Java-Project/
 ├─ edu/ccrm/
 │   ├─ cli/        → User interface (entry point)
 │   ├─ config/     → Application configuration
 │   ├─ domain/     → Core entities (Student, Course, etc.)
 │   ├─ service/    → Business logic layer
 │   └─ util/       → Utility and helper classes
 ├─ screenshots/
 └─ README.md

## 4.  Technology Stack
Language: Java (17+)
IDE: VS Code / Eclipse
Concepts Used:
Object-Oriented Programming
Design Patterns
File Handling (NIO API)

## 5.  Execution Guide
5.1 Prerequisites
Java Development Kit (JDK 17 or higher)
Any Java-supported IDE
5.2 Steps to Run
Open the project folder in your IDE

Navigate to:

edu/ccrm/cli/MainMenu.java
Run the file
## 6. Core Concepts Implemented

This project demonstrates the following concepts:

1. Encapsulation – Protecting class data
2. Inheritance – Reusing code through class hierarchy
3. Abstraction – Simplified interfaces
4. Polymorphism – Flexible method behavior
5. Immutable Objects – Safe and consistent data
6. Enums – Fixed constant values
7. Lambda Expressions – Cleaner and concise code
8. Design Patterns – Builder & Singleton
9. File Handling – Java NIO API
10. Date & Time API – Modern date management


## 7.  Java Environment Overview
7.1 Java Editions
Java SE → Standard applications (used here)
Jakarta EE → Enterprise & web applications
Java ME → Embedded systems
7.2 Platform Components
JVM → Executes bytecode
JRE → Runtime environment
JDK → Complete development toolkit
## 8.  Setup Instructions (Windows)
Install JDK from the official Oracle website
Configure the JAVA_HOME environment variable

 Verify Installation:
java -version
javac -version
## 9.  Compilation & Execution (Manual Method)
javac -d . $(find edu -name "*.java")
java edu.ccrm.cli.MainMenu
## 10.  IDE Support
🔹 VS Code
Open project folder
Run MainMenu.java
🔹 Eclipse
Create a new Java project
Import source files
Run the main class
## 11.  Optional Configuration

Enable assertions for debugging:

java -ea edu.ccrm.cli.MainMenu
## 12. Demonstration

The repository includes screenshots showing:

Project setup
CLI execution
Backup functionality
## 13.  Future Enhancements
Database integration (JDBC)
Web-based interface
REST API development
Advanced reporting system
## 14.  Conclusion

CCRM is a foundational academic project that demonstrates strong programming and design principles. Its modular structure allows easy scalability and makes it suitable for further real-world development.