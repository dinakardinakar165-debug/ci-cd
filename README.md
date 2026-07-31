# Multi-Cloud Kubernetes Microservices Deployment Platform

This project is an e-commerce/order-management backend used to learn professional Cloud and DevOps engineering by building the real pieces: microservices, Docker, PostgreSQL, tests, and later Kubernetes, Helm, Terraform, CI/CD, monitoring, logging, and cloud deployments.

## Current Implementation

Implemented locally:

- User Service: FastAPI, PostgreSQL-ready SQLAlchemy persistence, CRUD, duplicate email protection.
- Product Service: FastAPI, PostgreSQL-ready SQLAlchemy persistence, CRUD, validation.
- Order Service: FastAPI, PostgreSQL-ready SQLAlchemy persistence, CRUD, verifies users and products before creating orders.
- API Gateway: Express proxy on port `8080` with request IDs, logging, timeouts, and `/api/*` routing.
- Docker Compose: starts PostgreSQL, Redis, all services, and the gateway.
- Tests: pytest for Python services and Node test runner for the gateway.

PostgreSQL stores the application data. Redis is included now as platform infrastructure and will be used later where caching adds real value.

## Local Start

```powershell
docker compose up --build
```

Gateway checks:

```powershell
curl http://localhost:8080/health
curl http://localhost:8080/api/users
curl http://localhost:8080/api/products
curl http://localhost:8080/api/orders
```

Example workflow:

```powershell
curl -X POST http://localhost:8080/api/users -H "Content-Type: application/json" -d "{\"name\":\"Dina\",\"email\":\"dina@example.com\"}"
curl -X POST http://localhost:8080/api/products -H "Content-Type: application/json" -d "{\"name\":\"Keyboard\",\"description\":\"Mechanical keyboard\",\"price\":89.99,\"stock\":10}"
curl -X POST http://localhost:8080/api/orders -H "Content-Type: application/json" -d "{\"user_id\":1,\"product_id\":1,\"quantity\":2}"
```

## Local Stop

```powershell
docker compose down
```

To remove database data too:

```powershell
docker compose down -v
```

## Architecture

```mermaid
flowchart TD
    Client --> Gateway["API Gateway :8080"]
    Gateway --> User["User Service :8001"]
    Gateway --> Product["Product Service :8002"]
    Gateway --> Order["Order Service :8003"]
    Order --> User
    Order --> Product
    User --> Postgres[(PostgreSQL)]
    Product --> Postgres
    Order --> Postgres
    Gateway -. future cache .-> Redis[(Redis)]
```

