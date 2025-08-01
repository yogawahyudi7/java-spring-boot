# User Management API

A clean and simple Spring Boot REST API for managing users. Built with modern Java practices and clean architecture principles.

## ✨ Features

- **CRUD Operations**: Create, read, and delete users
- **Clean Architecture**: Well-structured layers for maintainability
- **In-Memory Database**: H2 database for quick development and testing
- **Exception Handling**: Consistent error responses across all endpoints
- **Unit Testing**: Comprehensive test coverage with JUnit 5

## 🚀 Quick Start

### Prerequisites
- Java 17 or higher
- Maven 3.6+

### Running the Application

1. **Clone and navigate to the project**
   ```bash
   cd java
   ```

2. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

3. **Access the API**
   - Base URL: `http://localhost:8080`
   - H2 Console: `http://localhost:8080/h2-console`

## 📚 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/users` | Get all users |
| `GET` | `/api/users/{id}` | Get user by ID |
| `POST` | `/api/users` | Create a new user |
| `DELETE` | `/api/users/{id}` | Delete user by ID |

### Example Usage

**Create a user:**
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name": "John Doe", "email": "john@example.com"}'
```

**Get all users:**
```bash
curl http://localhost:8080/api/users
```

**Get specific user:**
```bash
curl http://localhost:8080/api/users/1
```

**Delete a user:**
```bash
curl -X DELETE http://localhost:8080/api/users/1
```

## 🛠️ Development

### Available Commands

```bash
# Build the project
mvn clean compile

# Run tests
mvn test

# Package the application
mvn clean package

# Run the packaged jar
java -jar target/spring-boot-clean-1.0.0.jar
```

### Database Access

The application uses H2 in-memory database:

- **Console URL**: `http://localhost:8080/h2-console`
- **JDBC URL**: `jdbc:h2:mem:testdb`
- **Username**: `sa`
- **Password**: `password`

## 🏗️ Project Structure

```
src/
├── main/java/com/example/
│   ├── Application.java              # Main application class
│   ├── controller/
│   │   └── UserController.java       # REST endpoints
│   ├── service/
│   │   └── UserService.java          # Business logic
│   ├── repository/
│   │   └── UserRepository.java       # Data access
│   ├── domain/
│   │   └── User.java                 # User entity
│   ├── dto/
│   │   ├── UserCreateRequest.java    # Request DTO
│   │   └── UserResponse.java         # Response DTO
│   └── exception/
│       ├── GlobalExceptionHandler.java
│       ├── UserAlreadyExistsException.java
│       └── UserNotFoundException.java
└── test/java/com/example/
    └── service/
        └── UserServiceTest.java       # Unit tests
```

## ⚡ Quick Examples

### Creating Your First User

1. Start the application: `mvn spring-boot:run`
2. Open your browser or API client
3. POST to `http://localhost:8080/api/users` with:
   ```json
   {
     "name": "Alice Smith",
     "email": "alice@example.com"
   }
   ```
4. Check the response - you'll get back the created user with an ID
5. Visit `http://localhost:8080/api/users` to see all users

### Testing

Run the test suite:
```bash
mvn test
```

Tests cover the service layer with proper mocking and validation scenarios.

## 🔧 Configuration

The application uses `application.yml` for configuration. Key settings:

- **Server Port**: 8080
- **Database**: H2 in-memory
- **JPA**: Hibernate with DDL auto-creation

## 📝 Notes

- This is a development-ready application with an in-memory database
- Data will be lost when the application stops
- Perfect for learning, prototyping, and development
- Ready to be extended with additional features

## 🤝 Contributing

1. Make sure tests pass: `mvn test`
2. Follow the existing code structure and patterns
3. Add tests for new functionality

---

**Happy coding!** 🎉