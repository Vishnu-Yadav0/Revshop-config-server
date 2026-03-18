![Config Server Banner](https://raw.githubusercontent.com/Vishnu-Yadav0/Revshop-config-server/main/banner.png)

# 🗂️ RevShop — Config Server

Spring Cloud Config Server that serves environment-specific configuration to all RevShop microservices from a central Git-backed config repository. No service needs to bundle its own config files.

[![Java](https://img.shields.io/badge/Java-17-orange?style=flat-square&logo=openjdk)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?style=flat-square&logo=springboot)](https://spring.io/projects/spring-boot)
[![Spring Cloud Config](https://img.shields.io/badge/Spring%20Cloud-Config%20Server-blue?style=flat-square)](https://spring.io/projects/spring-cloud-config)
[![Docker](https://img.shields.io/badge/Docker-Containerized-blue?style=flat-square&logo=docker)](https://www.docker.com/)

---

## What it does

- Serves configuration properties to all microservices at startup
- Supports multiple profiles: `local`, `dev`, `docker`
- Backed by a **Git repository** (configrepo) so config changes are version-controlled
- Each service fetches its own config by name and active profile

## Tech Stack

| Layer | Tech |
|---|---|
| Framework | Spring Boot 3, Spring Cloud Config |
| Config Backend | Git repository |
| Container | Docker |

## Running Locally

> Start this before core services (after Eureka).

```bash
./mvnw spring-boot:run
```

## Default Port

`8888`

---

## Part of RevShop Microservices

| Service | Repo |
|---|---|
| 🌐 Frontend | [Revshop-frontend](https://github.com/Vishnu-Yadav0/Revshop-frontend) |
| ⚙️ API Gateway | [Revshop-api-gateway](https://github.com/Vishnu-Yadav0/Revshop-api-gateway) |
| 🔍 Service Discovery | [Revshop-service-discovery](https://github.com/Vishnu-Yadav0/Revshop-service-discovery) |
| 🗂️ Config Server | [Revshop-config-server](https://github.com/Vishnu-Yadav0/Revshop-config-server) |
| 👤 User Service | [Revshop-user-service](https://github.com/Vishnu-Yadav0/Revshop-user-service) |
| 🛍️ Product Catalog | [Revshop-product-catalog-service](https://github.com/Vishnu-Yadav0/Revshop-product-catalog-service) |
| 📦 Inventory | [Revshop-inventory-service](https://github.com/Vishnu-Yadav0/Revshop-inventory-service) |
| 🛒 Order/Sales | [Revshop-order-sales-service](https://github.com/Vishnu-Yadav0/Revshop-order-sales-service) |
| 💳 Payment | [Revshop-payment-service](https://github.com/Vishnu-Yadav0/Revshop-payment-service) |
| 🔔 Notification | [Revshop-notification-service](https://github.com/Vishnu-Yadav0/Revshop-notification-service) |
| 🚚 Shipping | [Revshop-shipping-service](https://github.com/Vishnu-Yadav0/Revshop-shipping-service) |
| 🤖 AI Chat | [Revshop-ai-chat-service](https://github.com/Vishnu-Yadav0/Revshop-ai-chat-service) |

