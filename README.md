# First REST API

## About the Project

An educational REST API for managing products. It supports creating, reading, updating and deleting products through HTTP endpoints. Spring Data JPA stores products in an H2 in-memory database, and Swagger UI provides an interface for exploring the API.

## Technologies Used

- Java 21
- Spring Boot (declared in `pom.xml`)
- Spring Web MVC
- Spring Data JPA and Hibernate
- H2 Database
- springdoc-openapi / Swagger UI
- Maven

## Features

- Create, list, find, update and delete products.
- Generate product IDs through JPA.
- Separate controller, service, repository and mapping responsibilities.
- Return a JSON error message when a product is not found.
- Explore endpoints in Swagger UI and inspect data using H2 Console.

## Project Structure

The Maven project is in the repository root.

```text
src/main/java/pl/edu/vistula/firstrestapispring/
├── FirstRestApiSpringApplication.java
├── product/
│   ├── api/
│   ├── domain/
│   ├── repository/
│   ├── service/
│   └── support/
└── shared/
src/main/resources/application.properties
src/test/
pom.xml
