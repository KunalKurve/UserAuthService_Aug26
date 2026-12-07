# User Auth Service

User Auth provides account registration, authentication, user lookup, roles, and token/session operations for the ecommerce platform. It is a Java 17 and Spring Boot service in a five-repository microservice system.

## Platform services

| Service | Responsibility | Repository |
| --- | --- | --- |
| Product Catalog | Product/category management, imports, and search | [ProductCatalogService_Aug26](https://github.com/KunalKurve/ProductCatalogService_Aug26) |
| **User Auth** (this repository) | Registration, login, roles, and user/token operations | [UserAuthService_Aug26](https://github.com/KunalKurve/UserAuthService_Aug26) |
| Notification | Kafka-driven welcome email notifications | [NotificationService_Aug26](https://github.com/KunalKurve/NotificationService_Aug26) |
| Payment | Payment initiation and provider integrations | [PaymentService_Aug26](https://github.com/KunalKurve/PaymentService_Aug26) |
| Service Discovery | Eureka registry | [ServiceDiscovery_Aug26](https://github.com/KunalKurve/ServiceDiscovery_Aug26) |

## Application overview

The REST controllers delegate to authentication and user services, which store users, roles, and login sessions through Spring Data JPA and MySQL. Passwords are encoded with BCrypt. Login creates a signed JWT containing the user ID and roles, saves a corresponding session, and returns the token in an `auth_token` cookie. The `validateToken` operation checks that a session exists and validates token expiry.

The signup flow publishes an email payload to Kafka topic `signup`; the Notification service consumes that topic to send the welcome message. Seller registration creates a seller-role user, and the admin operation assigns an admin role. The `/users/{id}` lookup returns the user profile and role data used by the catalog service's role-aware storage implementation.

## REST API

| Method | Path | Purpose / request fields |
| --- | --- | --- |
| `POST` | `/auth/signup` | Create a user; `username`, `email`, `password` |
| `POST` | `/auth/login` | Authenticate; `email`, `password`; returns an `auth_token` cookie |
| `POST` | `/auth/registerSeller` | Register a seller; `username`, `email`, `password` |
| `POST` | `/auth/make-Admin` | Assign the admin role after credential verification; `email`, `password` |
| `POST` | `/auth/validateToken` | Validate a token; `token` |
| `GET` | `/users/{id}` | Retrieve a user's profile and roles |

Requests and responses use JSON except for the login token, which is also returned as a cookie.

## Technology and dependencies

- Java 17 and Spring Boot
- Spring Web, Spring Security, and Spring Data JPA
- MySQL for user, role, and session persistence
- JJWT for signed JWT creation and validation
- Spring Kafka for signup notifications
- Eureka client for service discovery

## Requirements and configuration

Provide MySQL, Kafka, and the Eureka registry, then configure the connection and registry settings in [`src/main/resources/application.properties`](src/main/resources/application.properties). Keep database passwords, JWT signing keys, and broker credentials out of committed files.

The current code uses a 10-second JWT lifetime for testing and generates its signing key at application startup. Spring Security currently permits all requests; token validation is exposed as an explicit endpoint rather than a global authorization filter. Review these settings before production use.

## Run and test

From the repository root:

```bash
./mvnw spring-boot:run
./mvnw test
```

On Windows, use `mvnw.cmd` in place of `./mvnw`.

## Related services

- [Product Catalog](https://github.com/KunalKurve/ProductCatalogService_Aug26)
- [Notification](https://github.com/KunalKurve/NotificationService_Aug26)
- [Payment](https://github.com/KunalKurve/PaymentService_Aug26)
- [Service Discovery](https://github.com/KunalKurve/ServiceDiscovery_Aug26)
