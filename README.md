# Spring Boot Banking Application

A backend Banking Application developed using **Spring Boot 3**, **Spring Data JPA**, and **MySQL**.  
This project provides RESTful APIs to perform core banking operations such as deposit, withdrawal, money transfer between accounts, and fetching account details.  
All APIs are tested using **Postman**.

---

## Tech Stack

- Java 17
- Spring Boot 3
- Spring Web (REST APIs)
- Spring Data JPA
- MySQL
- Maven
- Postman  

---

## Features

- Create a new bank account
- Get account details by ID
- Get all accounts
- Deposit money into an account
- Withdraw money with sufficient balance check
- Transfer money between two accounts
- Centralized exception handling using `@ControllerAdvice`

---

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/spring-boot-banking-application.git
cd spring-boot-banking-application

2. Configure MySQL Database
Create a database in MySQL:
CREATE DATABASE banking_app;

Update the database configuration in
src/main/resources/application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/banking_app
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect

3. Run the Application
Using Maven:
mvn spring-boot:run

The application will start on:
http://localhost:8080

API Endpoints
Base URL: /api/accounts

Create Account:
POST /api/accounts

Get Account by ID:
GET /api/accounts/{id}

Get All Accounts:
GET /api/accounts

Deposit Money:
PUT /api/accounts/deposit?accountId={id}&amount={amount}

Withdraw Money:
PUT /api/accounts/withdraw?accountId={id}&amount={amount}

Transfer Money Between Accounts:
PUT /api/accounts/transfer?fromId={fromId}&toId={toId}&amount={amount}

```

## Exception Handling
- Implemented centralized exception handling using @ControllerAdvice
- Custom exception class used for handling account-related errors
- Structured error response returned with:

      -Timestamp
      -Error message
      -Request details
      -Error code

## Testing
All REST APIs were tested using Postman by sending different request scenarios including:
- Valid requests
- Invalid account IDs
- Insufficient balance cases