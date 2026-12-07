# User Auth Service

User Auth provides account and authentication capabilities for the ecommerce platform. It is one of five independently maintained Java/Spring Boot microservices.

## Platform services

| Service | Responsibility | Repository |
| --- | --- | --- |
| Product Catalog | Product and category management, imports, and search | [ProductCatalogService_Aug26](https://github.com/KunalKurve/ProductCatalogService_Aug26) |
| **User Auth** (this repository) | User registration, authentication, and session/token handling | [UserAuthService_Aug26](https://github.com/KunalKurve/UserAuthService_Aug26) |
| Notification | Kafka-driven welcome email notifications | [NotificationService_Aug26](https://github.com/KunalKurve/NotificationService_Aug26) |
| Payment | Payment initiation and payment-provider integrations | [PaymentService_Aug26](https://github.com/KunalKurve/PaymentService_Aug26) |
| Service Discovery | Eureka registry for service registration and discovery | [ServiceDiscovery_Aug26](https://github.com/KunalKurve/ServiceDiscovery_Aug26) |

These are separate repositories; this repository does not provide a top-level launcher or deployment orchestrator.

## This service

The service exposes authentication and user-related REST controllers, persists user and session data with Spring Data JPA, and uses JWT for token handling. It also includes a Kafka producer used by the platform's welcome-email flow. The project targets Java 17 and uses Spring Boot.

## Requirements and configuration

- Java 17
- MySQL, Kafka, and the Eureka service registry

Review [`src/main/resources/application.properties`](src/main/resources/application.properties) for the application settings. Configure service endpoints and credentials for your environment, and do not commit secrets.

## Run locally

From the repository root:

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`. Run tests with `./mvnw test`.

## Related services

- [Product Catalog](https://github.com/KunalKurve/ProductCatalogService_Aug26)
- [Notification](https://github.com/KunalKurve/NotificationService_Aug26)
- [Payment](https://github.com/KunalKurve/PaymentService_Aug26)
- [Service Discovery](https://github.com/KunalKurve/ServiceDiscovery_Aug26)
