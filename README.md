# Banking System - CLI Application

A command-line interface banking application built with Spring Boot and MySQL, designed to run in Docker containers.

## Features

- User registration and authentication
- Account management (create, view accounts)
- Banking operations (deposit, withdraw, transfer)
- Transaction history tracking
- Secure password encryption with BCrypt
- MySQL database persistence

## Prerequisites

- Docker
- Docker Compose

## Running the Application

### Start the Application

```bash
# Build and start MySQL and Banking CLI containers
docker-compose up --build

# For detached mode (run in background)
docker-compose up --build -d
```

### Access the CLI

Once the containers are running, attach to the CLI container:

```bash
docker attach banking-cli
```

Or execute a new interactive session:

```bash
docker exec -it banking-cli sh
```

### Stop the Application

```bash
# Stop containers
docker-compose down

# Stop and remove volumes (clears database)
docker-compose down -v
```

## Using the Application

### 1. Authentication Menu
- Register: Create a new user account
- Login: Access your banking account
- Exit: Close the application

### 2. Main Menu (after login)
- Create Account: Open a new SAVINGS or CHECKING account
- View Accounts: List all your accounts
- Deposit Money: Add funds to an account
- Withdraw Money: Remove funds from an account
- Transfer Money: Move funds between accounts
- View Transaction History: See all transactions for an account
- Logout: Return to authentication menu

## Project Structure

```
src/main/java/com/banking/
├── BankingApplication.java      # Main application entry point
├── cli/
│   └── BankingCLI.java         # Command-line interface
├── model/
│   ├── Account.java            # Account entity
│   ├── Transaction.java        # Transaction entity
│   └── User.java               # User entity
├── repository/
│   ├── AccountRepository.java
│   ├── TransactionRepository.java
│   └── UserRepository.java
└── service/
    ├── AccountService.java
    ├── TransactionService.java
    └── UserService.java
```

## Docker Configuration

### Services

1. **MySQL Database (`banking-mysql`)**
   - Image: `mysql:8.0`
   - Port: `3307:3306` (external:internal)
   - Database: `banking_db`
   - Credentials: `pfLab` / `pfLab@2026`
   - Volume: Persistent storage for database data

2. **Banking CLI (`banking-cli`)**
   - Built from local Dockerfile
   - Interactive terminal enabled
   - Waits for MySQL to be healthy before starting
   - Network: Connected to `banking-network`

### Environment Variables

Database credentials and JPA settings are configured via environment variables in `docker-compose.yml`:
- `SPRING_DATASOURCE_URL`
- `SPRING_DATASOURCE_USERNAME`
- `SPRING_DATASOURCE_PASSWORD`
- `SPRING_JPA_HIBERNATE_DDL_AUTO`

### Volumes

- `mysql_data`: Persists MySQL database files between container restarts

## Technologies Used

- Spring Boot 3.2.0
- Spring Data JPA
- MySQL 8.0
- Hibernate
- BCrypt Password Encoding
- Lombok
- Maven
- Docker & Docker Compose

## Notes

- This is a CLI-only application (no REST API or web server)
- Passwords are encrypted using BCrypt
- Database schema is auto-created/updated by Hibernate
- The application runs entirely in Docker containers
- All data persists in Docker volumes
