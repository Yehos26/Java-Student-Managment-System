# 🎓 Student Management System

[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.0-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-Build-blue.svg)](https://maven.apache.org/)
[![Testing](https://img.shields.io/badge/Testing-Comprehensive-yellow.svg)](#-testing-paradigm)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A robust and modern **Student Management System** built with Spring Boot, focused on demonstrating advanced software testing methodologies. This application provides a full CRUD (Create, Read, Update, Delete) interface for managing student records while maintaining a high standard of code quality through a comprehensive 5-level testing suite.

---

## 🚀 Features

- **Full CRUD Operations**: Create, read, update, and delete student records easily.
- **Advanced Search**: Filter students by name, email, or student number using custom JPQL queries.
- **Responsive UI**: A clean, modern interface built with **Thymeleaf** and **Bootstrap 5**.
- **Data Persistence**: Supports both **H2 (In-memory)** for development/testing and **MySQL** for production.
- **Automated Validation**: Integrated form validation for data integrity (e.g., unique email and student numbers).

---

## 🛠 Tech Stack

- **Backend**: Java 17, Spring Boot 3.5.0
- **Data Access**: Spring Data JPA, Hibernate, MySQL, H2 Database
- **Frontend**: Thymeleaf, Bootstrap 5, HTML/CSS
- **Tools**: Lombok, Maven, WebDriverManager
- **Testing**: JUnit 5, Mockito, Selenium WebDriver, AssertJ, JaCoCo

---

## 🧪 Testing Paradigm

This project is specifically designed to showcase a "Testing Pyramid" approach. It includes over 80% code coverage across five distinct testing layers:

### 1. Unit Tests 🧩
- **Focus**: Service and Repository layers.
- **Method**: Mockito for mocking dependencies.
- **Goal**: Verify business logic isolation.

### 2. Integration Tests 🔗
- **Focus**: Controller-to-Service interaction.
- **Method**: `MockMvc` and `@WebMvcTest`.
- **Goal**: Ensure endpoints respond correctly to HTTP requests.

### 3. UI Tests 🖥️
- **Focus**: Frontend elements and responsiveness.
- **Method**: Selenium WebDriver (Headless Chrome).
- **Goal**: Verify that layout, buttons, and forms are rendered correctly.

### 4. Regression Tests 🔄
- **Focus**: Key "Happy Path" scenarios.
- **Method**: Tagged JUnit tests (`@Tag("regression")`).
- **Goal**: Ensure new changes haven't broken existing functionality.

### 5. End-to-End (E2E) Tests 🏁
- **Focus**: Full user journeys from browser to database.
- **Method**: Selenium WebDriver with a real Spring context.
- **Goal**: Validate the entire system workflow.

---

## 🏁 Getting Started

### Prerequisites
- **Java 17** or higher
- **Maven** (optional, wrapper included)
- **Google Chrome** (for UI/E2E tests)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/student-management.git
   cd student-management
   ```

2. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```
   The app will be available at `http://localhost:8080`.

### Running Tests
Execute all tests and generate a coverage report:
```bash
./mvnw clean test jacoco:report
```
View the coverage report at: `target/site/jacoco/index.html`.

---

## 📁 Project Structure

```text
src/
├── main/
│   ├── java/com/example/studentManagment/
│   │   ├── controller/   # Web Endpoints
│   │   ├── model/        # JPA Entities
│   │   ├── repository/   # Data Access
│   │   └── service/      # Business Logic
│   └── resources/
│       ├── templates/    # Thymeleaf Views
│       └── application.properties
└── test/
    └── java/com/example/studentManagment/
        ├── controller/   # Integration Tests
        ├── e2e/          # End-to-End Tests
        ├── regression/   # Regression Tests
        ├── repository/   # Unit Tests (DB)
        ├── service/      # Unit Tests (Logic)
        └── ui/           # UI Tests (Selenium)
```

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---
*Developed for educational purposes in Java Testing modules.*
