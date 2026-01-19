# 🛒 Minimal E-Commerce Backend API

![Java](https://img.shields.io/badge/Java-17%2B-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-green)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-forestgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)

A robust backend REST API for a minimal e-commerce platform. This system handles the complete purchase lifecycle including **Product Management**, **Shopping Cart**, **Order Processing**, and **Mock Payment Integration** with asynchronous webhook handling.

---

## 🎯 Key Features

* **Product Catalog:** Create and retrieve product listings.
* **Shopping Cart:** Add items, view current cart, and auto-clear upon ordering.
* **Order Management:** Convert cart items into permanent orders with stock validation.
* **Mock Payment Service:** Simulates a 3-second bank processing delay using async threads.
* **Webhook Implementation:** Automatically updates order status from `CREATED` to `PAID` via a self-triggered webhook callback.
* **Architecture:** Clean **Controller → Service → Repository** layered architecture.

---

## 🏗️ Project Structure

The project follows a standard Spring Boot layered architecture:

```text
com.example.ecommerce
│
├── config
│   └── RestTemplateConfig.java       # Configuration for internal API calls
├── controller
│   ├── ProductController.java        # Product endpoints
│   ├── CartController.java           # Cart endpoints
│   ├── OrderController.java          # Order endpoints
│   └── PaymentController.java        # Payment initiation
├── service
│   ├── ProductService.java           # Product business logic
│   ├── CartService.java              # Cart logic
│   ├── OrderService.java             # Order processing & cart clearing
│   └── PaymentService.java           # Async mock payment logic
├── repository
│   ├── ProductRepository.java        # MongoDB Interface
│   ├── CartRepository.java
│   ├── OrderRepository.java
│   └── PaymentRepository.java
├── model
│   ├── Product.java                  # Database Entities
│   ├── CartItem.java
│   ├── Order.java
│   ├── Payment.java
│   └── User.java
├── dto
│   ├── AddToCartRequest.java         # Data Transfer Objects
│   ├── CreateOrderRequest.java
│   ├── PaymentRequest.java
│   └── PaymentWebhookRequest.java
├── webhook
│   └── PaymentWebhookController.java # Receives payment updates
└── EcommerceApplication.java

🚀 Setup & Installation
Prerequisites:

Java JDK 17+

Maven

MongoDB (Running locally on default port 27017)

Configuration (application.properties):

Properties

server.port=8080
spring.data.mongodb.uri=mongodb://localhost:27017/ecommerce_db
Run the Application:

Bash

mvn spring-boot:run
🧪 API Documentation & Testing Guide
To test the full flow, please execute the requests in this exact order.

1️⃣ Create a Product (Admin)
Endpoint: POST /api/products

JSON

{
  "name": "Gaming Laptop",
  "description": "High performance",
  "price": 50000.0,
  "stock": 10
}
Action: Copy the "id" from the response (e.g., prod123).

2️⃣ Add Item to Cart (User)
Endpoint: POST /api/cart/add

JSON

{
  "userId": "user123",
  "productId": "PASTE_PRODUCT_ID_HERE",
  "quantity": 1
}
3️⃣ Place Order (Checkout)
Endpoint: POST /api/orders

JSON

{
  "userId": "user123"
}
Response: Status will be "CREATED". Action: Copy the "id" from the response (e.g., order123). Note: This action empties the cart.

4️⃣ Initiate Payment
Endpoint: POST /api/payments/create

JSON

{
  "orderId": "PASTE_ORDER_ID_HERE",
  "amount": 50000.0
}
Response: Status will be "PENDING".

5️⃣ Verify Payment (Webhook)
Wait 3-5 seconds for the mock service to process the payment. Check your server console for the log: Mock Service: Webhook sent for Order...

Endpoint: GET /api/orders/{orderId}

Result: The status field should now be updated to "PAID".

❓ Troubleshooting
Error: java.lang.RuntimeException: Cart is empty
Reason: You tried to call POST /api/orders twice in a row.

Solution: When an order is created, the cart is cleared (purchased). You must call the Add to Cart API again before creating a new order.

Order Status is stuck on "CREATED"
Reason: The webhook might not have fired yet, or the server address is wrong.

Solution:

Ensure you waited at least 3 seconds after payment.

Check console logs for exceptions.

Ensure PaymentService.java is pointing to http://localhost:8080.

👨‍💻 Assignment Details
Project Type: Spring Boot Backend API

Database: MongoDB

Payment Integration: Mock Service (Async Implementation)
