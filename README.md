# Spring Boot E-commerce Project - Amigo's Bakery

## Overview

This is a fully-featured E-commerce web application built using Spring Boot, Spring MVC, Thymeleaf, and MySQL. The project covers core backend and frontend development concepts, including user authentication, product management, shopping cart, order handling, and admin dashboard. It is suitable for both learning and resume-building.[3][1]

## Features

- User Registration & Login (Spring Security)
- Product Catalog with Categories
- Advanced Search and Filter
- Shopping Cart Management
- Order Placement and History
- Payment Integration (example: Stripe or placeholder)
- Admin Dashboard for user, product, and order management
- Complaint Submission & Resolution[2][1][3]

## Tech Stack

- **Backend:** Java, Spring Boot, Spring MVC, Spring Data JPA, Hibernate, Spring Security
- **Frontend:** Thymeleaf, HTML, CSS, Bootstrap, JavaScript
- **Database:** MySQL
- **Build Tool:** Maven

## Roles & Actors

| Role       | Capabilities                                                                |
|------------|----------------------------------------------------------------------------|
| Admin      | Manages users, products, categories, orders, complaints, and reports[1] |
| Customer   | Registers, logs in, browses products, places/cancels orders, submits complaints[1] |
| Global User| Submits complaints without registering[1]                               |

## Folder Structure

```
src
 ├─ main
 │   ├─ java/com/ecommerce/
 │   │   ├─ controller/
 │   │   ├─ model/
 │   │   ├─ repository/
 │   │   ├─ service/
 │   │   └─ security/
 │   └─ resources/
 │       ├─ static/
 │       │   ├─ css/
 │       │   └─ js/
 │       └─ templates/
 └─ test
     └─ java/com/ecommerce/
```

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.8+
- MySQL Server running

### Database Setup

Create a database (e.g. `ecommerce_db`) and update the connection URL in `src/main/resources/application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce_db
spring.datasource.username=root
spring.datasource.password=yourpassword
```

### Build & Run

```bash
# Clone the repository
git clone <project-url>
cd <project-directory>

# Build the project
mvn clean install

# Run the project
mvn spring-boot:run
```

Access the application at `http://localhost:8081`.

### Admin Credentials (Example)

Default admin credentials (set in data.sql or via database):
- Username: `admin`
- Password: `admin123`

Change these after first login for security.

## Usage

- Customers can browse products, add to cart, checkout, and view orders.
- Admins can add/update/delete products and categories, manage users, view orders and complaints.
- Global Users can submit complaints without registration.

## API Endpoints (Example)

| Endpoint                  | Method | Description                        |
|---------------------------|--------|------------------------------------|
| /register                 | POST   | Register a new user                |
| /login                    | POST   | User login                         |
| /products                 | GET    | Get product list                   |
| /cart                     | POST   | Add item to cart                   |
| /order                    | POST   | Place an order                     |
| /admin/product/add        | POST   | Add product (admin)                |
| /admin/orders             | GET    | Get all orders (admin)             |
| /complaint                | POST   | Submit a complaint                 |


## Deployment

Instructions for deployment to cloud (example: Heroku/AWS) may be added. Ensure environment variables for database and security secrets are set up.

## Contribution

Contributions are welcome! Follow the typical GitHub flow: fork, branch, pull request.

##
