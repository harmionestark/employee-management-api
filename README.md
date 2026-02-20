# Employee Management REST API

A simple Spring Boot REST API for managing employee data.
This project demonstrates backend development, API validation,
and request testing using PowerShell.

## Tech Stack
- Java
- Spring Boot
- Maven
- REST APIs
- PowerShell (Invoke-RestMethod)

## Features
- Create Employee (POST)
- Input validation with proper HTTP status codes
- Error handling for invalid requests

## API Endpoints

### Create Employee
POST `/api/employees`

Request Body:
```json
{
  "name": "Akshita",
  "email": "akshita@gmail.com",
  "department": "IT",
  "salary": 50000
}

### Responses:

200 OK – Employee created

400 Bad Request – Validation failure

500 Internal Server Error – Server issue

### How to Run
./mvnw spring-boot:run
