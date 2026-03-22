# Inventory Management REST API

A RESTful API built with Java Spring Boot and MySQL for managing product inventory.

## Tech Stack
- Java 24
- Spring Boot 4.0.4
- Spring Data JPA / Hibernate
- MySQL
- Maven
- Lombok

## Project Structure
```
src/main/java/com/abinas/inventory/
├── entity/          # Database models
├── repository/      # Database operations
├── service/         # Business logic
└── controller/      # REST API endpoints
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/products | Get all products |
| GET | /api/products/{id} | Get product by ID |
| POST | /api/products | Create new product |
| PUT | /api/products/{id} | Update product |
| DELETE | /api/products/{id} | Delete product |

## Setup & Run

1. Create MySQL database
```sql
CREATE DATABASE inventory_db;
```

2. Update `application.properties` with your MySQL credentials

3. Run the application
```
mvn spring-boot:run
```

API runs on `http://localhost:8081`