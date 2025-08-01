# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Spring Boot application with clean architecture implementing a User management API. Uses Maven for dependency management, H2 in-memory database, and follows clean code principles with proper separation of concerns.

## Development Commands

**Build and run:**
```bash
mvn spring-boot:run
```

**Build only:**
```bash
mvn clean compile
```

**Run tests:**
```bash
mvn test
```

**Package application:**
```bash
mvn clean package
```

**Run packaged jar:**
```bash
java -jar target/spring-boot-clean-1.0.0.jar
```

## Architecture

Clean architecture with proper layer separation:

**Domain Layer (`domain/`):**
- `User.java` - Core entity with JPA annotations

**DTO Layer (`dto/`):**
- `UserCreateRequest.java` - Request DTO for user creation
- `UserResponse.java` - Response DTO for API responses

**Repository Layer (`repository/`):**
- `UserRepository.java` - JPA repository interface

**Service Layer (`service/`):**
- `UserService.java` - Business logic and validation

**Controller Layer (`controller/`):**
- `UserController.java` - REST API endpoints

**Exception Handling (`exception/`):**
- Custom exceptions with global handler for consistent error responses

## API Endpoints

- `GET /api/users` - Get all users
- `GET /api/users/{id}` - Get user by ID
- `POST /api/users` - Create new user
- `DELETE /api/users/{id}` - Delete user

## Database

- H2 in-memory database (development)
- Console available at: http://localhost:8080/h2-console
- Connection: `jdbc:h2:mem:testdb`, user: `sa`, password: `password`

## Testing

Unit tests using JUnit 5 and Mockito in `src/test/java/`