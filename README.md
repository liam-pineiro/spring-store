# Spring Store API

A robust, scalable RESTful API for an e-commerce platform built with **Spring Boot 3.4.1**, **Java 17**, and **MariaDB/MySQL**. It supports user authentication with JWT, product catalog management, shopping carts, order processing, and Stripe payments.

---

## Features

- **Authentication & Security:** Role-based access control and stateless authentication powered by Spring Security and JSON Web Tokens (`jjwt`).
- **Product Catalog Management:** Full CRUD operations for products and categories.
- **Shopping Cart & Order Processing:** Persistent cart management, checkout workflows, and order history tracking.
- **Payment Integration:** Checkout and payment processing using the official **Stripe Java SDK**.
- **Database Migrations:** Automated schema versioning and migrations managed by **Flyway**.
- **Interactive API Docs:** Built-in Swagger UI / OpenAPI 3 documentation via **SpringDoc**.
- **Clean Architecture:** DTO mapping with **MapStruct**, request validation via Jakarta Validation, and boilerplate reduction with **Lombok**.
- **Environment Management:** Native `.env` file support powered by `spring-dotenv`.

---

## Tech Stack

- **Language:** Java 17
- **Framework:** Spring Boot 3.4.1 (Spring Web, Spring Data JPA, Spring Security, Validation, Thymeleaf)
- **Database:** MariaDB / MySQL (`store_api`)
- **Migrations:** Flyway (`flyway-core`, `flyway-mysql`)
- **Security:** JWT (`io.jsonwebtoken` 0.12.6)
- **Payments:** Stripe (`stripe-java` 27.1.0)
- **Mapping & Utilities:** MapStruct 1.7.0.Beta2, Lombok 1.18.34, `spring-dotenv` 4.0.0
- **Documentation:** SpringDoc OpenAPI UI 2.7.0
- **Build Tool:** Maven (via Maven Wrapper)
- **Deployment:** Railway (Cloud hosting, managed MySQL, automated CI/CD)

---

## Getting Started

### 1. Prerequisites
- **Java 17** or higher
- **MariaDB** or **MySQL** running locally on port `3306`
- A **Stripe** developer account (for API keys)

### 2. Clone & Configure Environment
```bash
git clone https://github.com/liam-pineiro/spring-store.git
cd spring-store
cp .env.example .env
```

Open `.env` and configure your environment variables (database credentials, JWT secret key, and Stripe API keys) based on `.env.example`.

### 3. Database Setup
```bash
# Run Flyway migrations via Maven
./mvnw flyway:migrate
```

### 4. Run the Application
Start the Spring Boot server using the included Maven Wrapper:
- macOS/Linux: `./mvnw spring-boot:run`
- Windows: `mvnw.cmd spring-boot:run`
The API will start at http://localhost:8080

---

## Deployment

This project is configured for cloud deployment and was previously deployed and verified in production on **Railway** using a managed MySQL instance. *(Note: The live demo instance is currently spun down as the free trial period ended, so please follow the local setup steps above to run and test the API).*

### Deploying to Railway
If you would like to deploy your own instance on Railway:
1. Fork this repository and create a new project in Railway from your GitHub repo.
2. Provision a **MySQL** database service within the same Railway project.
3. Configure the required environment variables (referencing `.env.example` for database credentials, `JWT_SECRET`, and `STRIPE_SECRET_KEY`).
4. Railway will automatically build the project using Maven and run Flyway database migrations on startup.

---

## API Documentation & Testing

- Swagger UI: Once the server is running, explore and test all endpoints interactively at:
http://localhost:8080/swagger-ui.html
- OpenAPI Spec: Available in JSON format at http://localhost:8080/v3/api-docs
- Postman: Import the collection files located in the postman/ directory and set your environment base URL to http://localhost:8080.

---

## Project Structure

```
spring-store/
├── .mvn/wrapper/     # Maven Wrapper files            
├── postman/          # Postman collections and environment configurations
├── src/
│   ├── main/
│   │   ├── java/     # Controllers, services, entities, repositories, DTOs, security
│   │   └── resources/# Application properties, templates, and Flyway SQL migrations
│   └── test/         # Unit and integration tests
├── .env.example      # Environment variable template
├── pom.xml           # Maven dependencies and plugin configuration
└── script.sql        # Database setup script
```



