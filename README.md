# MINI Project (PBLJ): Online Student Management System Using Spring and Hibernate

## Project Overview

The **Online Student Management System** is a Spring and Hibernate-based mini project that provides a comprehensive solution for managing students, their enrolled courses, and fee payments. This system offers a user-friendly interface (console or web) to perform various administrative operations while ensuring data consistency through robust transaction management.

## Objective

To develop a Spring and Hibernate-based mini project that demonstrates:

- **Dependency Injection** using Spring Java-based configuration
- **CRUD Operations** using Hibernate ORM
- **Transaction Management** for fee payment and refund operations
- **Integration of Spring + Hibernate** for real-world data management

## Features

The system allows users (admin or staff) to:

1. **Student Management**
   - Add new students
   - Update student information
   - Delete student records
   - View student details

2. **Course Management**
   - Enroll students in courses
   - View enrolled courses
   - Manage course information

3. **Fee Management**
   - Process fee payments
   - Handle refund operations
   - Ensure data consistency through transaction management
   - Track payment history

## Technologies Used

- **Spring Framework** - Dependency Injection and Application Configuration
- **Hibernate ORM** - Database Operations and Object-Relational Mapping
- **Java** - Core Programming Language
- **MySQL/PostgreSQL** - Database Management System
- **Maven** - Build and Dependency Management

## Key Concepts Demonstrated

### 1. Dependency Injection
- Java-based configuration using `@Configuration` and `@Bean`
- Component scanning with `@Component`, `@Service`, `@Repository`
- Autowiring dependencies

### 2. CRUD Operations
- **Create**: Add new students and courses
- **Read**: Retrieve student and course information
- **Update**: Modify existing records
- **Delete**: Remove records from the database

### 3. Transaction Management
- Declarative transaction management using `@Transactional`
- ACID properties enforcement
- Rollback on exceptions
- Fee payment and refund processing with data consistency

## System Architecture

The application follows a layered architecture:

- **Presentation Layer**: Console/Web Interface
- **Service Layer**: Business Logic
- **Data Access Layer**: Hibernate DAO/Repository
- **Database Layer**: MySQL/PostgreSQL

## Getting Started

### Prerequisites

- JDK 8 or higher
- Maven 3.x
- MySQL/PostgreSQL database
- IDE (Eclipse/IntelliJ IDEA/NetBeans)

### Installation

1. Clone the repository
```bash
git clone https://github.com/TanSehgal/MINI-project-java-Online-Student-Management-System.git
```

2. Configure database connection in `application.properties` or configuration file

3. Build the project
```bash
mvn clean install
```

4. Run the application
```bash
mvn spring-boot:run
```

## Database Schema

The system uses the following main entities:

- **Student**: Student information (ID, Name, Email, Contact, etc.)
- **Course**: Course details (ID, Name, Description, Duration, etc.)
- **Enrollment**: Student-Course relationship
- **Payment**: Fee payment records (ID, Student, Amount, Date, Status, etc.)

## Future Enhancements

- Web-based UI using Spring MVC
- RESTful API development
- Authentication and Authorization
- Report generation
- Email notifications
- Advanced search and filtering

## Contributors

TanSehgal

## License

This project is developed as an academic mini project for learning purposes.

---

**Note**: This is a mini project created for educational purposes to demonstrate Spring Framework and Hibernate integration with emphasis on Dependency Injection, CRUD operations, and Transaction Management.
