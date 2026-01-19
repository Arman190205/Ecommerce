🛒 Minimal E-Commerce Backend APIA Spring Boot-based backend for a minimal e-commerce application. This project supports product management, cart operations, order placement, and includes a Mock Payment Service that simulates asynchronous payment processing using Webhooks.🚀 FeaturesProduct Management: Create and list products.Cart System: Add items, view cart, and clear cart.Order Processing: Convert cart items to orders with stock management.Mock Payment Gateway: Simulates a 3-second bank processing delay.Webhook Handling: Asynchronously updates order status (CREATED → PAID) via self-triggered webhooks.MongoDB Integration: Flexible document storage for all entities.🛠️ Tech StackLanguage: Java (JDK 17+)Framework: Spring Boot 3.xDatabase: MongoDBBuild Tool: MavenTesting: Postman⚙️ Setup & Installation1. PrerequisitesEnsure you have the following installed:Java Development Kit (JDK) 17 or higherMavenMongoDB (running locally on port 27017)2. ConfigurationThe application is pre-configured to run on port 8080.Check src/main/resources/application.properties:Propertiesserver.port=8080
spring.data.mongodb.uri=mongodb://localhost:27017/ecommerce_db
3. Run the ApplicationOpen the project in your IDE (IntelliJ/Eclipse) and run the EcommerceApplication class, or use the terminal:Bashmvn spring-boot:run
🔌 API Documentation📦 1. Product APIsMethodEndpointDescriptionPOST/api/productsCreate a new productGET/api/productsGet all available productsSample Request (Create Product):JSON{
  "name": "Gaming Laptop",
  "description": "High-performance laptop",
  "price": 50000.0,
  "stock": 10
}
🛒 2. Cart APIsMethodEndpointDescriptionPOST/api/cart/addAdd item to user's cartGET/api/cart/{userId}Get items in cartDELETE/api/cart/{userId}/clearRemove all items from cartSample Request (Add to Cart):JSON{
  "userId": "user123",
  "productId": "PRODUCT_ID_HERE",
  "quantity": 1
}
📦 3. Order APIsMethodEndpointDescriptionPOST/api/ordersCreate an order from current cartGET/api/orders/{id}Get order details & statusSample Request (Create Order):JSON{
  "userId": "user123"
}
Note: Creating an order automatically clears the cart. To create another order, you must add items to the cart again.💳 4. Payment APIs (Mock Service)MethodEndpointDescriptionPOST/api/payments/createInitiate payment for an orderSample Request:JSON{
  "orderId": "ORDER_ID_HERE",
  "amount": 50000.0
}
🧪 Testing the Complete FlowFollow this specific order to test the business logic in Postman:Create Product: POST /api/products -> Copy the returned id.Add to Cart: POST /api/cart/add using the product ID.Place Order: POST /api/orders.Response Status: CREATEDCopy the returned id (Order ID).Initiate Payment: POST /api/payments/create using the Order ID.Response: PENDINGWait 3 Seconds: The console logs will show: Mock Service: Webhook sent.Verify Status: GET /api/orders/{orderId}.Status: Should be updated to PAID.❓ TroubleshootingError: "Cart is empty"Cause: You tried to create an order (POST /api/orders) immediately after a previous order without adding new items.Fix: Call POST /api/cart/add before creating every new order.Status remains "CREATED" after paymentCause: The async thread crashed, or the webhook URL is incorrect.Fix: Check the IntelliJ console logs for errors. Ensure your server is running on localhost:8080.📂 Project Structurecom.example.ecommerce
│
├── config
│   └── RestTemplateConfig.java
├── controller
│   ├── ProductController.java
│   ├── CartController.java
│   ├── OrderController.java
│   └── PaymentController.java
├── service
│   ├── ProductService.java
│   ├── CartService.java
│   ├── OrderService.java
│   └── PaymentService.java
├── repository
│   └── [All Repositories]
├── model
│   └── [All Entities]
├── dto
│   └── [Request DTOs]
├── webhook
│   └── PaymentWebhookController.java
└── EcommerceApplication.java
