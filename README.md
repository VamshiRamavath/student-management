# student-management

## Project Overview

The Student Management System is a Java-based web application developed using Spring Boot. It provides RESTful APIs to manage student and course information, perform database operations, validate user inputs, handle exceptions, and secure application endpoints.

The application demonstrates backend development using Java, Spring Boot, Spring Data JPA, Hibernate, MySQL, and Spring Security.

## Technologies Used

- **Programming Language:** Java 21
- **Framework:** Spring Boot
- **Backend:** Spring Web, Spring Data JPA
- **Database:** MySQL 8.0
- **ORM:** Hibernate
- **Build Tool:** Maven
- **Security:** Spring Security
- **Testing:** JUnit, MockMvc, cURL
- **IDE:** IntelliJ IDEA

## Project Configuration

| Configuration | Details |
|---|---|
| Project Name | student-management |
| Language | Java |
| Build Tool | Maven |
| Group ID | com.example.ucs067 |
| Artifact ID | student-management |
| Package Name | com.example.ucs067.studentmanagement |
| JDK | Oracle OpenJDK 21 |
| Java Version | 21 |
| Packaging | Jar |
| Configuration | Properties |
| Server Port | 8081 |

## Key Features and Implementations

### 1. Spring Boot Application Setup

- Created a Spring Boot application using IntelliJ IDEA.
- Configured Java 21 and Maven.
- Integrated Spring Web and Spring Boot DevTools.
- Configured application properties and server port.
- Implemented the main application class.

### 2. RESTful Web Services

- Created REST controllers using `@RestController`.
- Implemented GET requests using `@GetMapping`.
- Developed REST API endpoints.
- Tested API responses through browser and cURL.

**Example Endpoint:**

```http
GET http://localhost:8081/hello
```

**Response:**

```text
Hello, Spring Boot!
```

### 3. CRUD Operations

Implemented Create, Read, Update, and Delete operations for student records.

| HTTP Method | Operation | Endpoint |
|---|---|---|
| GET | Retrieve all students | `/students` |
| GET | Retrieve student by ID | `/students/{id}` |
| POST | Add a new student | `/students` |
| PUT | Update student details | `/students/{id}` |
| DELETE | Delete a student | `/students/{id}` |

### 4. MySQL Database Integration

- Integrated MySQL with Spring Boot.
- Configured database connectivity using `application.properties`.
- Created JPA entities using `@Entity`.
- Implemented repository interfaces using `JpaRepository`.
- Used Hibernate for ORM operations.
- Performed database CRUD operations.

**Database:** `studentdb`

**Table:** `students`

### 5. Spring Data JPA – Query Methods, Pagination and Sorting

- Implemented derived query methods.
- Used `findByName()` for searching student records.
- Implemented pagination to retrieve records in pages.
- Implemented sorting to organize student information.
- Integrated repository methods with REST APIs.

### 6. Student and Course Relationship

Implemented a One-to-Many relationship between Student and Course entities using Spring Data JPA.

**Relationship Structure:**

```text
Student
   |
   | One-to-Many
   |
 Course
```

**Implementation:**
- Created Student and Course entities.
- Used `@OneToMany` and `@ManyToOne` annotations.
- Established entity relationships.
- Created `CourseRepository`.
- Implemented course-related database operations.

### 7. Input Validation and Exception Handling

Implemented input validation and centralized exception handling using Spring Boot.

**Validation Annotations:**
- `@NotBlank`
- `@Email`
- `@Positive`
- `@Valid`

**Exception Handling:**
- Created `GlobalExceptionHandler`.
- Used `@RestControllerAdvice`.
- Implemented `@ExceptionHandler`.
- Returned meaningful error messages for invalid requests.
- Handled HTTP 400 Bad Request responses.

### 8. REST API Testing

Tested REST API endpoints using cURL and automated testing tools.

**Testing Tools:**
- Windows Command Prompt
- cURL
- JUnit
- MockMvc

**Testing Operations:**
- GET requests
- POST requests
- PUT requests
- DELETE requests
- HTTP status code verification
- API response validation

**Common HTTP Status Codes:**

| Status Code | Description |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 404 | Not Found |
| 500 | Internal Server Error |

### 9. Spring Security – Basic Authentication

Implemented HTTP Basic Authentication using Spring Security to protect REST API endpoints.

**Implementation:**
- Integrated Spring Security.
- Created `SecurityConfig.java`.
- Configured `SecurityFilterChain`.
- Implemented HTTP Basic Authentication.
- Configured public and protected endpoints.
- Tested authentication using cURL.

**Authentication Testing:**

Public endpoint:

```bash
curl -i http://localhost:8081/hello
```

Protected endpoint:

```bash
curl -i http://localhost:8081/students
```

Authenticated request:

```bash
curl -i -u admin:YOUR_PASSWORD http://localhost:8081/students
```

**Expected Responses:**

| Scenario | HTTP Response |
|---|---|
| Public endpoint | 200 OK |
| No credentials | 401 Unauthorized |
| Valid credentials | 200 OK |
| Invalid credentials | 401 Unauthorized |

## Project Structure

```text
student-management/
│
├── .mvn/
│   └── wrapper/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/studentmanagement/
│   │   │       ├── controller/
│   │   │       │   └── HelloController.java
│   │   │       │
│   │   │       ├── exception/
│   │   │       │   └── GlobalExceptionHandler.java
│   │   │       │
│   │   │       ├── repository/
│   │   │       │   ├── StudentRepository.java
│   │   │       │   └── CourseRepository.java
│   │   │       │
│   │   │       ├── config/
│   │   │       │   └── SecurityConfig.java
│   │   │       │
│   │   │       ├── Student.java
│   │   │       ├── Course.java
│   │   │       └── StudentManagementApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## Installation and Setup

### Prerequisites

- Java JDK 21
- IntelliJ IDEA
- Maven
- MySQL Server 8.0 or compatible version

### Step 1: Clone the Repository

```bash
git clone https://github.com/VamshiRamavath/student-management.git
```

### Step 2: Open the Project

Open the cloned project in IntelliJ IDEA.

### Step 3: Create the Database

Execute the following SQL command in MySQL:

```sql
CREATE DATABASE studentdb;
```

### Step 4: Configure Database Properties

Configure the MySQL connection in `application.properties`.

```properties
spring.application.name=student-management
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Set `DB_USERNAME` and `DB_PASSWORD` as environment variables before running the application.

### Step 5: Run the Application

Open `StudentManagementApplication.java` and click the Run button in IntelliJ IDEA.

Alternatively, run:

```bash
mvn spring-boot:run
```

### Step 6: Access the Application

Open the following URL:

```text
http://localhost:8081/hello
```

Use cURL to test the student and course REST APIs.

## Learning Outcomes

- Understanding Spring Boot application development.
- Developing RESTful web services.
- Implementing CRUD operations.
- Integrating MySQL databases.
- Working with Spring Data JPA and Hibernate.
- Implementing entity relationships.
- Applying input validation and exception handling.
- Testing APIs using cURL, JUnit and MockMvc.
- Implementing authentication using Spring Security.

## Author

**Ramavath Vamshi**

GitHub: [VamshiRamavath](https://github.com/VamshiRamavath)

## GitHub Repository

[Student Management System](https://github.com/VamshiRamavath/student-management)