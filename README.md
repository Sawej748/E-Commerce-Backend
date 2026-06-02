# 🛒 E-Commerce Backend API

A robust E-Commerce Backend application built using Spring Boot and MySQL. This project provides REST APIs for managing products, users, carts, and orders.

## --> Tech Stack

- Java 17
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- REST APIs

---

## --> Features

### --> User Management
- User Registration
- User Details Management
- User Retrieval APIs

### --> Product Management
- Add Product
- Update Product
- Delete Product
- View Products

### --> Cart Management
- Add Items to Cart
- Update Cart
- Remove Cart Items

### -->  Order Management
- Place Order
- View User Orders
- View All Orders

---

## ---> Project Structure

```text
src
├── controller
├── dto
├── model
├── repo
├── service
└── resources
```

---

## ---> Database Configuration

Update your `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## ---> Run Locally

Clone the project:

```bash
git clone https://github.com/Sawej748/E-Commerce-Backend.git
```

Move into project directory:

```bash
cd E-Commerce-Backend
```

Run the application:

```bash
mvn spring-boot:run
```

---

## --> API Endpoints

### Product APIs

| Method | Endpoint |
|----------|----------|
| GET | /products |
| POST | /products |
| PUT | /products/{id} |
| DELETE | /products/{id} |

### User APIs

| Method | Endpoint |
|----------|----------|
| GET | /users |
| POST | /users |

### Order APIs

| Method | Endpoint |
|----------|----------|
| POST | /orders/place/{userId} |
| GET | /orders/all-orders |
| GET | /orders/user/{userId} |

---

## ---> Learning Outcomes

- REST API Development
- Layered Architecture
- DTO Design Pattern
- Spring Data JPA
- Database Integration
- Maven Build Management

---

##  Author

** sawej shekh **

GitHub: https://github.com/Sawej748

---

⭐ If you found this project useful, consider giving it a star.
