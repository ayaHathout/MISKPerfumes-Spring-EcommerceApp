<p align="center">
  <img src="logo.png" alt="MISK Logo"/>
</p>

<div align="center">

# 🧴 MISK – E-Commerce Backend for Perfume Store

**Spring Boot backend for the MISK perfume e-commerce platform, with JWT security, cart and checkout, and an admin API.**

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=flat&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)

</div>

---

## 📖 Overview

MISK is a full-stack e-commerce platform for selling perfumes, built as the ITI graduation project by a team of five. This repository contains the **Spring Boot backend**. The frontend is a separate Angular application: [MISK Angular Frontend](https://github.com/ayaHathout/MISKPerfumes-EcommerceApp-frontend).

## 🚀 Features

- 🔐 **Authentication & Authorization:** JWT-based login with role-based access (`USER` / `ADMIN`)
- 👤 **User Profile Management:** view and edit personal information and saved addresses
- 📦 **Product Catalog:** product details, stock tracking, filtering by name or category, and pagination
- 🛒 **Shopping Cart:** add and remove products, update quantities, and get live total cost
- 🧾 **Orders & Checkout:** cash or card payment with credit-limit validation, plus automatic confirmation emails
- 🛠️ **Admin API:** manage products (including soft delete), users, and orders
- 📝 **API Documentation:** all endpoints documented with Swagger (Springdoc OpenAPI)

## 🔐 Roles & Permissions

| Capability | USER | ADMIN |
| --- | :---: | :---: |
| Register, log in, and manage profile | ✅ | ✅ |
| Browse products and manage cart | ✅ | — |
| Place orders and receive email confirmation | ✅ | — |
| Manage products, users, and orders | — | ✅ |

## 🗄️ Database Schema

<p align="center">
  <img src="db-schema.png" alt="Database Schema"/>
</p>

## 🧰 Tech Stack

| Category | Technologies |
| --- | --- |
| Language & Framework | Java 21, Spring Boot 3.5, Spring MVC, Spring AOP |
| Security | Spring Security, JWT |
| Data | Spring Data JPA, Hibernate, MySQL |
| Integrations | Spring Mail |
| Testing | JUnit, Testcontainers |
| Tooling | Maven, Lombok, MapStruct, Springdoc OpenAPI, SLF4J + Logback |

## ✅ Prerequisites

- Java 21
- Maven 3.9+
- MySQL 8

## ⚡ Getting Started

1. **Clone the repository**

```bash
git clone https://github.com/ayaHathout/MISKPerfumes-Spring-EcommerceApp.git
cd MISKPerfumes-Spring-EcommerceApp/misk
```

2. **Configure the application** — create a MySQL database (for example `misk_db`) and update `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/misk_db
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.mail.username=YOUR_EMAIL
spring.mail.password=YOUR_APP_PASSWORD
```

3. **Run the application**

```bash
./mvnw spring-boot:run
```

4. **Explore the API** at `http://localhost:8085/swagger-ui/index.html`

## 👥 Contributors

- **[Ghaidaa Eldsoky](https://github.com/ghaidaaeldsoky)**
- **[Aya Hathout](https://github.com/ayaHathout)**
- **[Mai Nasser](https://github.com/mainasser22)**
- **[Sama Mohamed](https://github.com/sama-kamel2462)**
- **[Ahmad Taher](https://github.com/AhmadTaher1)**

---

📌 **We welcome your questions, feedback, or collaboration opportunities!**
