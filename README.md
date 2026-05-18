# Event-Driven Order Processing System (RabbitMQ Deployment)

This repository contains the orchestration blueprints for a decoupled, event-driven microservices architecture. The underlying services (API Gateway and Background Workers) are distributed as pre-built, containerized images via Docker Hub (`idanshaul96/myapps`). 

This repository provides the configuration required to pull and deploy the complete cluster locally without needing the source code.

## 🏗️ Architectural Core
* **Decoupled Workflows:** Isolates the HTTP ingestion layer from downstream calculations using RabbitMQ as the central message broker.
* **Fault-Tolerant Bootstrap:** Integrated connection recovery loops ensure background workers wait gracefully for the broker network to fully stabilize before establishing communication channels.

## 🚀 Deployment & How to Run

### 1. Pull the Images from Docker Hub
Download the official pre-compiled microservice images directly to your local machine:
```bash
docker-compose -f docker-compose-producer.yml pull
docker-compose -f docker-compose-consumer.yml pull
```

### 2. Launch Infrastructure & API Ingestion Gateway
Spin up the central RabbitMQ broker along with the Producer API service:
```bash
docker-compose -f docker-compose-producer.yml up -d
```

### 3. Launch the Background Workers
Once the broker status is stable, scale up the consuming worker infrastructure:
```bash
docker-compose -f docker-compose-consumer.yml up -d
```

## 🔌 API Verification & Endpoints

### 1. Create an Order (Producer - Port 5000)
* **Endpoint:** `POST http://localhost:5000/create-order`
* **Payload:**
  ```json
  {
    "orderId": "test-rabbit",
    "numberOfItems": 4
  }
  ```
* **Response (200 OK):**
  ```json
  {
    "message": "Order created successfully",
    "orderId": "test-rabbit",
    "status": "new"
  }
  ```

### 2. Retrieve Processed Details (Consumer - Port 5001)
* **Endpoint:** `GET http://localhost:5001/order-details?orderId=test-rabbit`
* **Response Output:**
  ```json
  {
    "orderId": "test-rabbit",
    "totalAmount": 643.57,
    "currency": "USD",
    "status": "new",
    "shippingCost": 12.87
  }
  ```

## 📊 Monitoring Logs
To verify that messages flow asynchronously across network lines, monitor the background consumer output:
```bash
docker-compose -f docker-compose-consumer.yml logs consumer
```
```text
[CONSUMER] Connected! Waiting for messages with routing key: 'new'...
[CONSUMER] Processed Order: test-rabbit | Shipping Cost: $12.87 (Routing Key: new)
```