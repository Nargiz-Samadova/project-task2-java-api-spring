# First REST API

## About the Project

An educational REST API for managing products. It supports creating, reading, updating and deleting products through HTTP endpoints. Spring Data JPA stores products in an H2 in-memory database, and Swagger UI provides an interface for exploring the API.

## Technologies Used

- Java 21
- Spring Boot 4.2.1 (declared in `pom.xml`)
- Spring Web MVC
- Spring Data JPA and Hibernate
- H2 Database
- springdoc-openapi 3.2.1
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
```

## How to Run

Install JDK 21. The project includes the Maven Wrapper, so a separate Maven installation is not required. From the repository root, run

```bash
./mvnw spring-boot:run
```

On Windows, run

```powershell
.\mvnw.cmd spring-boot:run
```

Open [Swagger UI](http://localhost:8080/swagger-ui/index.html). Press Ctrl+C to stop the application.

Run tests with

```bash
./mvnw test
```

In IntelliJ IDEA, open `pom.xml`, select JDK 21 and run `FirstRestApiSpringApplication`.

## REST API Endpoints

| Method | Path | Action | Success |
| --- | --- | --- | --- |
| POST | `/api/v1/products` | Create a product | 201 |
| GET | `/api/v1/products` | List products | 200 |
| GET | `/api/v1/products/{id}` | Find a product | 200 |
| PUT | `/api/v1/products/{id}` | Update a product | 200 |
| DELETE | `/api/v1/products/{id}` | Delete a product | 204 |

GET by ID, PUT and DELETE return 404 when the product does not exist. An empty product list is returned as `[]`.

### Example Requests

Send POST with `Content-Type: application/json`.

```json
{"name":"MacBook"}
```

Example response

```json
{"id":1,"name":"MacBook"}
```

Use the ID returned by POST for subsequent requests. To update that product, send PUT to `/api/v1/products/1` with

```json
{"id":1,"name":"iPhone"}
```

The URL ID selects the product. The mapper changes its name. A missing product can return

```json
{"message":"Product with 1 not found"}
```

## Swagger UI

With the application running, open [Swagger UI](http://localhost:8080/swagger-ui/index.html). Select an operation, click **Try it out**, enter any required values and click **Execute**. The OpenAPI document is available at [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs).

## Database Configuration

The application uses the in-memory database `jdbc:h2:mem:testdb` with SQL logging enabled. Data is lost when the application stops.

Open [H2 Console](http://localhost:8080/console/) and use driver `org.h2.Driver`, JDBC URL `jdbc:h2:mem:testdb`, user `sa` and an empty password. To view products, run

```sql
SELECT * FROM PRODUCTS;
```

## Screenshots and Use Cases

### Create a product

POST returns the created product.

![Create a product](screenshots/01-create-product.png)

### List products

GET returns the product collection.

![List products](screenshots/02-get-all.png)

### Find by ID

GET retrieves the selected product.

![Find by ID](screenshots/03-get-by-id.png)

### Update a product

PUT changes the product name.

![Update a product](screenshots/04-put-update.png)

### Read the updated product

GET displays the updated product.

![Read the updated product](screenshots/05-get-updated.png)

### Delete a missing product

DELETE returns 404 when the product does not exist.

![Delete a missing product](screenshots/06-delete-404.png)

### H2 Console

The products table is displayed after running the SQL query.

![H2 Console](screenshots/07-h2-console.png)

## Learning Outcomes

- Build CRUD endpoints with Spring MVC.
- Use JPA entities and Spring Data repositories.
- Map request and response objects through a service layer.
- Handle missing products with a controller advice.
- Explore the API with Swagger UI and inspect records in H2 Console.
