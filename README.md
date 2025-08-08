# Spring Boot Microservices Project

A scalable food delivery system designed using Spring Boot microservices architecture, enabling seamless integration and performance.

## 🏗️ Architecture Overview
This project adopts a microservices-based architecture, ensuring modularity, fault isolation, and scalability.

![Architecture Diagram](./screenshot/architecture.png)

## 🚀 Key Components
### Backend Services
- **API Gateway** (Port: 8080) : Single entry point for requests, handling routing and load balancing.
- **Eureka Service Discovery** (Port: 8761) : Registers and discovers microservices for load balancing and monitoring.
- **User Service** (Port: 8081) : Manages user authentication, profiles, and JWT security.
- **Restaurant Service** (Port: 8082) : Handles restaurant data, menus, and image uploads.
- **Order Service** (Port: 8083) : Processes orders, integrates with users/restaurants, and tracks order statuses.
- **Notification Service** (Port: 8084) : Sends event-driven email notifications using Kafka.

### Frontend
- Modern UI built with Angular 17.
- Features intuitive design and JWT-based authentication.

## 🛠️ Technologies Used
**Backend**
  - Java 21, Spring Boot 3.3.4, Spring Cloud 2023.0.3
  - Spring Security (JWT), MySQL, Kafka, OpenAPI (Swagger)

**Frontend**
  - Angular 17, TypeScript, RxJS, TailwindCSS
    
**DevOps & Tools**
  - Docker, Maven, Git


  
## Screenshot
![user-interface](./screenshot/restaurant.png)
![order-interface](./screenshot/order.png)
![order-interface](./screenshot/order-proress.png)
![restaurant-interface](./screenshot/user.png)
![restaurant-interface](./screenshot/mail-template.png)



