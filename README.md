# Spring JDBC User Management

**Java Technologies · recovered coursework · October 2025**

An educational Spring Boot REST API demonstrating manually configured JDBC access, environment-specific database selection, and CRUD operations for a small user domain.

> **Preservation note:** The application source was recovered from `C:\Users\Dragos\Downloads\demo` (a directory last modified in October 2025). This is an archived learning exercise, not a production-ready identity service. The local original has been left untouched. Hard-coded example password values in the published copy's development YAML were replaced with an environment-variable expression.

## Learning objectives

1. Trace an HTTP request from a Spring MVC controller to a repository and SQL statement.
2. Explain `@Configuration`, `@Bean`, dependency injection, `@Profile`, and `@ConditionalOnExpression`.
3. Use `JdbcTemplate` and parameterized SQL without an ORM.
4. Map JDBC `ResultSet` rows to Java domain objects using `RowMapper`.
5. Distinguish an in-memory H2 development database from a PostgreSQL production configuration.
6. Understand connection pooling with HikariCP, generated keys, and transaction-manager registration.

## Architecture

```mermaid
flowchart TD
    CLIENT[HTTP client] --> MVC[UserController /api/users]
    MVC --> REPO[UserRepository]
    REPO --> JDBC[JdbcTemplate]
    JDBC --> DS{Active profile}
    DS -->|dev| H2[HikariCP + H2 in-memory]
    DS -->|prod| PG[HikariCP + PostgreSQL]
    CONFIG[DataSourceConfig] --> JDBC
    CONFIG --> DS
    CONFIG --> TX[DataSourceTransactionManager]
    MVC --> MODEL[User model]
    REPO --> MODEL
```

The **controller** deals with HTTP responses; the **repository** owns SQL; the **model** holds user data; the **configuration** constructs infrastructure objects. Neither controllers nor repositories instantiate their own database pools: Spring supplies the required dependencies.

## Source-code reading order

| Step | File | What to look for |
|---|---|---|
| 1 | [DemoApplication.java](src/main/java/com/example/demo/DemoApplication.java) | `@SpringBootApplication` and entry point |
| 2 | [DataSourceConfig.java](src/main/java/com/example/demo/config/DataSourceConfig.java) | `@Bean` definitions, Hikari connection pools, profile-specific configurations, and transactions |
| 3 | [User.java](src/main/java/com/example/demo/model/User.java) | Fields, identifiers, and timestamps |
| 4 | [UserRepository.java](src/main/java/com/example/demo/repository/UserRepository.java) | SQL CRUD, `RowMapper`, `JdbcTemplate`, and `GeneratedKeyHolder` |
| 5 | [UserController.java](src/main/java/com/example/demo/controller/UserController.java) | REST endpoints, HTTP status codes, and request handling |
| 6 | [HelloController.java](src/main/java/com/example/demo/controller/HelloController.java) | Property injection into a small GET endpoint |
| 7 | [schema.sql](src/main/resources/schema.sql) and [data-dev.sql](src/main/resources/data-dev.sql) | Database structure and development seed data |
| 8 | [application-dev.yml](src/main/resources/application-dev.yml) and [application-prod.yml](src/main/resources/application-prod.yml) | Runtime configuration |

## Running locally

Requires **Java 21+** and **Maven**. The original Maven project targets Java 21 with Spring Boot 3.5.6.

```bash
cd spring-jdbc-user-management
SPRING_PROFILES_ACTIVE=dev mvn spring-boot:run
```

On PowerShell, set `$env:SPRING_PROFILES_ACTIVE = "dev"` before executing `mvn spring-boot:run`.

The development profile uses an in-memory H2 database, so a PostgreSQL server is not required for the learning exercise. The application declares port **8081**. Its SQL initializer points to `schema.sql` and `data-dev.sql` in the resources directory. The environment variable `DB_PASSWORD` is optional for the local H2 configuration.

The production profile expects a reachable PostgreSQL instance and the corresponding configuration variables **DB_HOST**, **DB_PORT**, **DB_NAME**, **DB_USER**, and **DB_PASSWORD**. Do not store real credentials in source control.

## Explore the REST API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/hello` | Read a configurable greeting |
| GET | `/api/users` | List all users |
| GET | `/api/users/{id}` | Find one by numeric ID |
| GET | `/api/users/username/{username}` | Find one by username |
| POST | `/api/users` | Create a user (201; 409 for an existing username) |
| PUT | `/api/users/{id}` | Update an existing user |
| DELETE | `/api/users/{id}` | Delete an existing user (204) |
| GET | `/api/users/count` | Return count and database metadata |
| GET | `/api/users/health` | Check the repository's ability to count rows |

Try a read and a create request:

```bash
curl http://localhost:8081/api/users
curl -X POST http://localhost:8081/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"learner","email":"learner@example.org","fullName":"Sample Learner"}'
curl http://localhost:8081/api/users/count
```

The API uses the `User` JSON fields `id`, `username`, `email`, `fullName`, and `createdAt`.

## Tests and verification

```bash
SPRING_PROFILES_ACTIVE=dev mvn test
```

The recovered test suite contains a basic Spring application-context test; it does **not** demonstrate comprehensive CRUD coverage, concurrency behavior, or production connectivity. See the repository's GitHub Actions status for subsequent verification.

## Important limitations in the historical code

- **Not an authentication system.** Anyone with network access to the app can reach the user endpoints.
- **Actuator endpoints are broadly exposed** in the original `application.properties`; restrict them before any real deployment.
- The controller catches broad exceptions and maps some unexpected failures to HTTP 400; error handling should be refined.
- The repository checks username uniqueness in application code, but this alone does not guarantee race-free uniqueness. Enforce it at the database level.
- The production environment requires an actual PostgreSQL database, and the historical implementation has not been audited for production readiness.
- Data returned from the diagnostic endpoints includes configuration metadata; avoid leaking environment details externally.
- There are no substantive repository/controller integration tests in the recovered source.

## Provenance and relationship to later work

This source is distinct from the more recent [spring-boot-multi-environment](https://github.com/Enterprise-Architectures/spring-boot-multi-environment) laboratory, which has its own database configuration and application components. This repository deliberately preserves the earlier, handwritten `JdbcTemplate` exercise so the two approaches can be studied side by side.

The original files and dates come from the user's recovered coursework, not from a recreated assignment. Any later improvements should be documented separately from the preserved 2025 baseline.
