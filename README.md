# Student Information System (SIS)

A simple, desktop-based management application developed using **Java (Swing)**, **MySQL**, and **NetBeans IDE**. This project demonstrates basic database connectivity via JDBC and implements core **CRUD (Create, Read, Update, Delete)** operations to manage student profiles efficiently.

---

## 🚀 Features

* **Add Student**: Insert new student records with fields for First Name, Last Name, Age, and Email.
* **View Students**: View a dynamically updated table of all registered students directly from the database.
* **Update Student**: Modify existing student information effortlessly.
* **Delete Student**: Permanently remove student records from the system using their unique Student ID.
* **Graphical User Interface**: An intuitive Java Swing layout designed for hassle-free interaction.

---

## 🛠️ Prerequisites & Environment

Before running the application, ensure your environment meets the following specifications:

* **Java Development Kit (JDK)**: Version 8 or later
* **IDE**: NetBeans IDE
* **Database Management**: MySQL Server & MySQL Workbench (v8.0.11 or v8.0.25)
* **Driver Dependency**: MySQL JDBC Driver (`Connector/J`)

---

## ⚙️ Setup and Installation

### 1. Database Configuration

Open MySQL Workbench, log in with your root credentials, and execute the initialization script to build your schema and table structures.

### 2. Project Properties Setup

1. Open the project in NetBeans.
2. Open the project properties and navigate to the **Libraries** category.
3. Use the **Add JAR/Folder** option to import your downloaded `mysql-connector-java-x.x.xx.jar` file.

### 3. Connection Adjustment

Open the database connection manager class and update the connection string with your specific local database configuration and your MySQL root password.

---

## 📝 Evaluation Criteria Met

* **Database Connection**: Establishes a reliable connection to the local MySQL instance.
* **Full CRUD Lifecycle**: Successfully handles data insertion, data retrieval lists, modifications, and deletions.
* **Code Architecture**: Maintains clean, organized separation between the UI layout logic and backend data access operations.
* **Functional GUI**: Employs interactive Swing buttons and action listeners that refresh data dynamically upon every user action.

---

## 🔗 Resources

* **Course Instructor:** Engr. Jamie Eduardo Rosal, MSCpE
* **Reference Repository:** GitHub Java CRUD Sample
* **Video Reference:** YouTube Live Coding Demo
