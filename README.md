# personal-finance-manager
A console-based application to track income, expenses, budgets, and generate financial reports

Created for academic purposes, this application is an exercise that covers topics in the roadmap to learning Spring Boot from zero to hero.
The roadmap source is https://medium.com/@sharmapraveen91/from-zero-to-spring-boot-hero-the-ultimate-java-backend-roadmap-bdb5b6bd880b, so all credits to the author concerning the topics.

## Version 1.0 - Java Foundations

Java Syntax & Basics
- Variables, data types, operators, control flow (if/else, switch, loops)
- Methods, method overloading, and basic I/O
- Object-Oriented Programming (OOP)

Classes, objects, constructors
- Encapsulation (getters/setters), inheritance, polymorphism, and abstraction
- Interfaces vs. abstract classes

# 💰 Personal Finance Manager

A console-based Java application for managing personal finances, tracking income and expenses, setting budgets, and generating financial reports. This project demonstrates core Java programming concepts and object-oriented design principles.

[![Java Version](https://img.shields.io/badge/Java-17%2B-orange)](https://www.oracle.com/java/)
[![Maven](https://img.shields.io/badge/Maven-3.6%2B-blue)](https://maven.apache.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Table of Contents

- [Features](#features)
- [Technologies](#technologies)
- [Architecture](#architecture)
- [Class Diagram](#class-diagram)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
- [Usage](#usage)
- [Key Concepts Demonstrated](#key-concepts-demonstrated)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## ✨ Features

- ✅ **Transaction Management**: Add, view, edit, and delete income and expense transactions
- 📊 **Category-Based Tracking**: Organize transactions by predefined categories (Food, Transport, Entertainment, etc.)
- 💵 **Budget Control**: Set monthly budgets per category and receive alerts when limits are exceeded
- 📈 **Financial Reports**: Generate detailed monthly and category-wise spending reports
- 💾 **Data Persistence**: Save and load transaction data from files
- 🎯 **Savings Calculation**: Track your savings rate and financial health
- 🔍 **Advanced Filtering**: Search and filter transactions by date, category, or amount
- ⚡ **Input Validation**: Robust error handling and data validation

## 🛠 Technologies

- **Java 17+**: Core programming language
- **Maven 3.6+**: Dependency management and build tool
- **JUnit 5**: Unit testing framework
- **Git**: Version control
- **GitHub**: Repository hosting and collaboration

## 🏗 Architecture

This application follows **Object-Oriented Programming (OOP)** principles with a clear separation of concerns:

- **Models**: Core business entities (Transaction, Account, Budget, User)
- **Managers**: Business logic and transaction operations
- **Reports**: Report generation and display interfaces
- **Utils**: Helper classes for validation and formatting
- **Main Application**: User interface and program flow control

## 📊 Class Diagram
```mermaid
classDiagram
    class Transaction {
        <<abstract>>
        -int id
        -double amount
        -String description
        -LocalDate date
        -Category category
        +Transaction(amount, description, category)
        +getType()* String
        +applyToAccount(Account)* void
        +getId() int
        +getAmount() double
        +getDescription() String
        +getDate() LocalDate
        +getCategory() Category
        +toString() String
    }

    class Income {
        -String source
        +Income(amount, description, category, source)
        +getType() String
        +applyToAccount(Account) void
        +getSource() String
    }

    class Expense {
        -String vendor
        +Expense(amount, description, category, vendor)
        +getType() String
        +applyToAccount(Account) void
        +getVendor() String
    }

    class Category {
        <<enumeration>>
        FOOD
        TRANSPORT
        ENTERTAINMENT
        UTILITIES
        HEALTHCARE
        SALARY
        INVESTMENT
        OTHER
    }

    class Account {
        -double balance
        -List~Transaction~ transactions
        +Account()
        +addTransaction(Transaction) void
        +removeTransaction(int) boolean
        +getBalance() double
        +getTransactions() List~Transaction~
        +getTransactionsByCategory(Category) List~Transaction~
        +getTransactionsByDateRange(LocalDate, LocalDate) List~Transaction~
        +calculateTotalIncome() double
        +calculateTotalExpenses() double
    }

    class Budget {
        -Category category
        -double limit
        -double spent
        +Budget(category, limit)
        +addExpense(double) void
        +getRemainingBudget() double
        +isExceeded() boolean
        +getCategory() Category
        +getLimit() double
        +getSpent() double
        +getPercentageUsed() double
    }

    class User {
        -String name
        -String email
        -Account account
        -Map~Category, Budget~ budgets
        +User(name, email)
        +getAccount() Account
        +setBudget(Category, double) void
        +getBudget(Category) Budget
        +checkBudgetAlerts() List~String~
    }

    class FinancialReport {
        <<interface>>
        +generate() void
        +display() void
    }

    class MonthlyReport {
        -Account account
        -int month
        -int year
        +MonthlyReport(account, month, year)
        +generate() void
        +display() void
        -calculateMonthlyIncome() double
        -calculateMonthlyExpenses() double
        -calculateSavingsRate() double
    }

    class CategoryReport {
        -Account account
        -Category category
        +CategoryReport(account, category)
        +generate() void
        +display() void
        -calculateCategoryTotal() double
        -getTopTransactions() List~Transaction~
    }

    class TransactionManager {
        -Account account
        +TransactionManager(account)
        +addIncome(amount, description, category, source) Income
        +addExpense(amount, description, category, vendor) Expense
        +updateTransaction(id, amount, description) boolean
        +deleteTransaction(id) boolean
        +findTransactionById(id) Transaction
        +getAllTransactions() List~Transaction~
        +filterByCategory(Category) List~Transaction~
        +filterByDateRange(start, end) List~Transaction~
    }

    class FinanceApp {
        -Scanner scanner
        -User user
        -TransactionManager manager
        +main(String[]) void
        -displayMenu() void
        -handleAddIncome() void
        -handleAddExpense() void
        -handleViewTransactions() void
        -handleSetBudget() void
        -handleGenerateReport() void
    }

    Transaction <|-- Income
    Transaction <|-- Expense
    Transaction --> Category
    Account "1" *-- "many" Transaction
    User "1" *-- "1" Account
    User "1" *-- "many" Budget
    Budget --> Category
    FinancialReport <|.. MonthlyReport
    FinancialReport <|.. CategoryReport
    MonthlyReport --> Account
    CategoryReport --> Account
    CategoryReport --> Category
    TransactionManager --> Account
    TransactionManager ..> Income
    TransactionManager ..> Expense
    FinanceApp --> User
    FinanceApp --> TransactionManager
```

## 📁 Project Structure
```
personal-finance-manager/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── yourname/
│   │   │           └── finance/
│   │   │               ├── models/
│   │   │               │   ├── Transaction.java
│   │   │               │   ├── Income.java
│   │   │               │   ├── Expense.java
│   │   │               │   ├── Account.java
│   │   │               │   ├── Budget.java
│   │   │               │   ├── User.java
│   │   │               │   └── Category.java
│   │   │               ├── reports/
│   │   │               │   ├── FinancialReport.java
│   │   │               │   ├── MonthlyReport.java
│   │   │               │   └── CategoryReport.java
│   │   │               ├── managers/
│   │   │               │   └── TransactionManager.java
│   │   │               ├── utils/
│   │   │               │   ├── InputValidator.java
│   │   │               │   ├── DateUtils.java
│   │   │               │   └── FileHandler.java
│   │   │               └── FinanceApp.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/
│           └── com/
│               └── yourname/
│                   └── finance/
│                       ├── models/
│                       ├── managers/
│                       └── reports/
├── .gitignore
├── pom.xml
├── README.md
└── LICENSE
```

## 🚀 Getting Started

### Prerequisites

Before running this application, ensure you have the following installed:

- **Java Development Kit (JDK) 17 or higher**
```bash
  java -version
```

- **Apache Maven 3.6 or higher**
```bash
  mvn -version
```

- **Git**
```bash
  git --version
```

### Installation

1. **Clone the repository**
```bash
   git clone https://github.com/yourusername/personal-finance-manager.git
   cd personal-finance-manager
```

2. **Build the project**
```bash
   mvn clean install
```

3. **Run tests** (optional)
```bash
   mvn test
```

### Running the Application

**Option 1: Using Maven**
```bash
mvn exec:java -Dexec.mainClass="com.yourname.finance.FinanceApp"
```

**Option 2: Using compiled JAR**
```bash
mvn package
java -jar target/personal-finance-manager-1.0-SNAPSHOT.jar
```

**Option 3: From your IDE**
- Open the project in IntelliJ IDEA or Eclipse
- Navigate to `FinanceApp.java`
- Run the main method

## 📖 Usage

### Main Menu Options
```
=== Personal Finance Manager ===
1. Add Income
2. Add Expense
3. View All Transactions
4. View Transactions by Category
5. Set Budget
6. Check Budget Status
7. Generate Monthly Report
8. Generate Category Report
9. Delete Transaction
10. Save Data
11. Load Data
0. Exit
```

### Example Workflow

1. **Add Income**
```
   Enter amount: 5000
   Enter description: Monthly Salary
   Select category: SALARY
   Enter source: Company XYZ
   ✓ Income added successfully!
```

2. **Set Budget**
```
   Select category: FOOD
   Enter budget limit: 500
   ✓ Budget set successfully!
```

3. **Add Expense**
```
   Enter amount: 150
   Enter description: Grocery Shopping
   Select category: FOOD
   Enter vendor: SuperMart
   ✓ Expense added successfully!
   ⚠ Budget remaining for FOOD: $350.00 (70%)
```

4. **Generate Monthly Report**
```
   === Monthly Report - November 2025 ===
   Total Income:    $5,000.00
   Total Expenses:  $1,250.00
   Net Savings:     $3,750.00
   Savings Rate:    75%
   
   Breakdown by Category:
   - FOOD:          $450.00 (36%)
   - TRANSPORT:     $300.00 (24%)
   - ENTERTAINMENT: $200.00 (16%)
   - UTILITIES:     $300.00 (24%)
```

## 🎓 Key Concepts Demonstrated

This project showcases essential Java programming concepts:

### Object-Oriented Programming
- **Abstraction**: Abstract `Transaction` class with concrete implementations
- **Encapsulation**: Private fields with public getters/setters and validation
- **Inheritance**: `Income` and `Expense` extend `Transaction`
- **Polymorphism**: Method overriding and runtime type determination
- **Interfaces**: `FinancialReport` interface with multiple implementations

### Java Fundamentals
- **Data Types & Variables**: Primitives and reference types
- **Control Flow**: if/else, switch statements, for/while loops
- **Methods**: Method overloading, static and instance methods
- **Collections**: Lists, Maps, and stream operations
- **Exception Handling**: Try-catch blocks and custom exceptions
- **Date/Time API**: LocalDate for date management
- **Enums**: Category enumeration

### Design Principles
- Single Responsibility Principle
- Open/Closed Principle
- Dependency Inversion
- Separation of Concerns

## 📄 License

This project is licensed under the MIT License

## 👤 Author

**Miguel Orodoñez**

- GitHub: [@miigue-scz](https://github.com/miigue-scz)
- LinkedIn: [Miguel Ordoñez](https://linkedin.com/in/miguel-oc)

---

## 🙏 Acknowledgments

- Built as a portfolio project to demonstrate Java programming skills
- Inspired by real-world financial management needs
- Thanks to the Java community for excellent documentation and resources

---

⭐ If you find this project helpful, please consider giving it a star!
Core Java APIs
- java.lang and java.util packages
- Collections Framework (List, Set, Map, Queue)
- Generics for type-safe collections
- Exception handling (checked vs. unchecked exceptions)
- Java 8+ enhancements: lambdas, streams, functional interfaces, and Optional

