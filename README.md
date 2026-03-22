# 🛒 E-Commerce Backend System

![Java](https://img.shields.io/badge/Java-17-orange?logo=java)
![Spring Boot](https://img.shields.io/badge/SpringBoot-Framework-green?logo=springboot)
![Spring Security](https://img.shields.io/badge/Security-SpringSecurity-6DB33F?logo=springsecurity)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue?logo=mysql)
![Redis](https://img.shields.io/badge/Redis-Cache-red?logo=redis)
![JWT](https://img.shields.io/badge/Auth-JWT-black)
![JUnit](https://img.shields.io/badge/Testing-JUnit5-green)
![Mockito](https://img.shields.io/badge/Mocking-Mockito-blue)
![SonarQube](https://img.shields.io/badge/CodeQuality-SonarQube-4E9BCD?logo=sonarqube)

---

## 📌 Overview

A scalable and secure **Spring Boot backend system** for an e-commerce platform.  
This project demonstrates real-world backend engineering concepts including authentication, caching, database design, and testing.

---

## ⚙️ Tech Stack

- **Backend:** Spring Boot, Spring Security
- **Database:** MySQL (JPA / Hibernate)
- **Caching:** Redis
- **Authentication:** JWT (JSON Web Tokens)
- **Testing:** JUnit, Mockito
- **Code Quality:** SonarQube

---

## ✨ Features

- 🔐 JWT-based authentication & authorization
- 👤 Role-based access control (USER / ADMIN)
- 🛍️ Product management system
- 🛒 Cart functionality (add/remove/update items)
- 📦 Order processing workflow
- ⚡ Redis caching for performance optimization
- 🧪 Unit & integration testing
- 🧹 Static code analysis using SonarQube

---

## 🏗️ Architecture


Controller → Service → Repository → Database


- Clean layered architecture
- Separation of concerns
- Scalable and maintainable design

---

## 📂 API Endpoints

### 🔐 Authentication

POST /api/auth/register
POST /api/auth/login


### 🛍️ Products

GET /api/products
POST /api/products
PUT /api/products/{id}
DELETE /api/products/{id}


### 🛒 Cart

GET /api/cart
POST /api/cart/add
DELETE /api/cart/remove/{id}


### 📦 Orders

POST /api/orders
GET /api/orders


---

## 🚀 Getting Started

### 1. Clone Repository
```bash
```
git clone https://github.com/saurabh214p/ecommerce-.git
cd ecommerce-
2. Configure Database

Update application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
3. Run Application
mvn spring-boot:run
🧪 Running Tests
mvn test
🧹 SonarQube Analysis
mvn sonar:sonar
```
📊 Key Highlights
Designed scalable REST APIs using Spring Boot
Implemented secure authentication using JWT
Optimized performance using Redis caching
Ensured code quality using SonarQube
Improved reliability with unit & integration testing
🔮 Future Enhancements
💳 Payment integration (Stripe / Razorpay)
🐳 Docker containerization
☁️ Cloud deployment (AWS / GCP)
🔁 CI/CD pipeline (GitHub Actions)
🧩 Microservices architecture