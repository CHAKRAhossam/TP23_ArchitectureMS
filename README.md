# TP23 - Spring Cloud API Gateway

## 📋 Description

API Gateway implementation using Spring Cloud Gateway for routing, load balancing, and centralized entry point for microservices architecture.

## 🛠️ Technologies

| Technology | Purpose |
|------------|--------|
| Java 17+ | Programming Language |
| Spring Boot 3.x | Application Framework |
| Spring Cloud Gateway | API Gateway |
| Eureka Client | Service Discovery |
| WebFlux | Reactive Programming |

## 📁 Project Structure

```
TP23-Microservices/
├── gateway/                   # API Gateway
│   ├── GatewayApplication.java
│   └── application.yml        # Route configuration
├── car/                       # Car microservice
│   ├── controllers/
│   ├── entities/
│   └── services/
├── client/                    # Client microservice
└── pom.xml
```

## 🚀 Getting Started

```bash
git clone https://github.com/CHAKRAhossam/TP23_ArchitectureMS.git
cd TP23_ArchitectureMS

# Start gateway
cd gateway && mvn spring-boot:run
```

Gateway runs on `http://localhost:8888`

## 👤 Author

**CHAKRA Hossam**

## 📸 Screenshots
<img width="571" height="279" alt="image" src="https://github.com/user-attachments/assets/fe34bae1-6f4c-40b1-94bf-c889f3fb75bd" />
<img width="571" height="279" alt="image" src="https://github.com/user-attachments/assets/2848d023-516c-496a-b4c3-771717d7989f" />
<img width="571" height="279" alt="image" src="https://github.com/user-attachments/assets/e406b7c3-8915-4f28-8f8d-6bbd8353bd10" />
<img width="571" height="279" alt="image" src="https://github.com/user-attachments/assets/4982a8cb-ca88-43d2-8930-de7ea8913418" />
<img width="571" height="279" alt="image" src="https://github.com/user-attachments/assets/c26e408c-5745-47f8-a140-f29f8e835f88" />
