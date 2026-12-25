# java-quarkus

Small, focused Quarkus applications, one per topic, built while learning the framework for backend services.

Each folder is an independent Maven project. Open one, read its code and run it on its own.

## Modules
| Folder | Topic |
|---|---|
| `first-quarkus-app` | Project setup and a first REST endpoint |
| `crud-quarkus` | REST CRUD resource with unit and integration tests |
| `dto-dao-conversion` | Separating DTOs from persistence entities |
| `hibernate-orm-mapping` | Entity mapping with Hibernate ORM |
| `hibernate-orm-panacheentity`, `hibernate-orm-panacheRepo` | Panache active record and repository styles |
| `hibernate-validator` | Bean validation on requests |
| `exception-handling-with-quarkus` | Consistent error responses |
| `authentication-authorization-jwt` | JWT-based authentication and role checks |
| `authentication-authorization-keycloak` | OIDC login with Keycloak |
| `test-secured-api` | Testing endpoints that require authentication |
| `microprofile-configuration` | Externalized configuration |
| `microprofile-health`, `microprofile-health-and-metrics` | Health checks and metrics |
| `microprofile-restclient` | Calling another service with a typed REST client |
| `faulttolerance-restclient`, `faulttolerance-external-restclient` | Retry, timeout and fallback around remote calls |
| `cron-jobs-scheduler` | Scheduled jobs |
| `initialization-and-termination-application` | Startup and shutdown hooks |
| `logging-in-quarkus`, `profileing-in-quarkus` | Logging and configuration profiles |
| `lombok-with-quarkus` | Using Lombok in a Quarkus build |
| `testing-with-mockito`, `testing-with-rest-asssured` | Unit tests with Mockito and API tests with REST Assured |
| `leetcode` | Practice problems |

## Stack
Java 21, Quarkus 3.18 to 3.19, Maven, Hibernate ORM with Panache, MicroProfile, JUnit 5, Mockito, REST Assured.

## Run a module
```bash
cd crud-quarkus
./mvnw quarkus:dev
./mvnw test
```
Modules that need a database, Keycloak or another service say so in their `application.properties`. Use your own local values and do not commit secrets.

## Why this repo exists
Spring Boot is my main framework at work. I built these modules to compare how Quarkus handles the same concerns, such as dependency injection, configuration, security, resilience and testing.

## Next steps
- Add a short README with run steps to each module.
- Add a native-image build comparison for startup time and memory.
