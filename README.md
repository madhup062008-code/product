# 🛍️ ProductAPI

A RESTful Product Management API built using **Spring Boot**, **Spring Data JPA**, and **H2 Database**. This project demonstrates CRUD (Create, Read, Update, Delete) operations for managing products.

---

## 🚀 Features

- Add a new product
- View all products
- View product by ID
- Update product details
- Delete a product
- H2 Database integration
- RESTful API architecture
- Spring Boot & Spring Data JPA

---

## 🛠️ Tech Stack

- Java 17+
- Spring Boot
- Spring Web
- Spring Data JPA
- H2 Database
- Maven
- IntelliJ IDEA / Eclipse
- Postman

---

## 📁 Project Structure

```
ProductAPI
│
├── controller
├── entity
├── repository
├── service
├── resources
│   └── application.properties
├── pom.xml
└── README.md
```

---

## ▶️ How to Run

### Clone the repository

```bash
git clone https://github.com/yourusername/ProductAPI.git
```

### Open the project

Import the project into IntelliJ IDEA or Eclipse as a Maven project.

### Run

Run

```
ProductApiApplication.java
```

or

```bash
mvn spring-boot:run
```

Application starts at

```
http://localhost:8080
```

---

# 🗄️ H2 Database

Open

```
http://localhost:8080/h2-console
```

Database Configuration

| Property | Value |
|----------|-------|
| JDBC URL | jdbc:h2:mem:productdb |
| Username | Allen |
| Password | password |

Click **Connect**.

---

## SQL Commands

Show tables

```sql
SHOW TABLES;
```

View Products

```sql
SELECT * FROM PRODUCTS;
```

---

# 📌 API Endpoints

## Home

```
GET /
```

Response

```
Welcome to Products API
```

---

## Get All Products

```
GET /api/v1/products
```

---

## Get Product by ID

```
GET /api/v1/products/{id}
```

Example

```
GET /api/v1/products/1
```

---

## Create Product

```
POST /api/v1/products
```

### Request Body

```json
{
    "productName": "Laptop",
    "price": 65000
}
```

---

## Update Product

```
PUT /api/v1/products/{id}
```

Example Body

```json
{
    "productName": "Gaming Laptop",
    "price": 72000
}
```

---

## Delete Product

```
DELETE /api/v1/products/{id}
```

---

# 🧪 Testing Using Postman

### Create Product

```
POST http://localhost:8080/api/v1/products
```

Headers

```
Content-Type: application/json
```

Body

```json
{
    "productName":"Mouse",
    "price":750
}
```

---

### Get All Products

```
GET http://localhost:8080/api/v1/products
```

---

### Update Product

```
PUT http://localhost:8080/api/v1/products/1
```

Body

```json
{
    "productName":"Gaming Mouse",
    "price":950
}
```

---

### Delete Product

```
DELETE http://localhost:8080/api/v1/products/1
```

---

# 📷 Sample Response

```json
{
    "id":1,
    "productName":"Laptop",
    "price":65000.0
}
```

---

# 📚 Learning Outcomes

- Spring Boot fundamentals
- REST API development
- Spring Data JPA
- CRUD operations
- H2 Database
- Maven project structure
- API testing with Postman

---

# 🔮 Future Enhancements

- Swagger/OpenAPI documentation
- Bean Validation
- Exception Handling
- MySQL/PostgreSQL integration
- JWT Authentication
- Docker support
- Unit & Integration Testing

---

## 👨‍💻 Author

**MADHU. P**

- B.E COMPUTER SCIENCE ENGINEERING
- Java & Spring Boot Developer
- Passionate about Backend Development and REST APIs

---

⭐ If you found this project useful, consider giving it a star.
