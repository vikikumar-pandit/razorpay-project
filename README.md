# Razorpay Project — Microservices Architecture

A Spring Boot microservices platform inspired by Razorpay's payment ecosystem. This project demonstrates modern Java microservices patterns including service discovery, centralized configuration, API gateway, payment processing with saga/orchestration, and full observability.

## Architecture Overview

The system consists of the following services:

| Service | Role | Key Features |
|---------|------|--------------|
| **api-gateway-service** | API Gateway | Spring Cloud Gateway, Eureka client, OpenFeign, JWT authentication, route filtering |
| **discovery-service** | Service Registry | Eureka Server for service discovery |
| **config-service** | Centralized Config | Spring Cloud Config Server |
| **payment-service** | Core Payment Processing | JPA persistence, Redis caching, Kafka eventing, Saga pattern, state machine, payment processors |
| **merchant-service** | Merchant Management | JPA, Redis, Kafka, Eureka client |
| **operations-service** | Operations & Monitoring | JPA, Redis, Kafka, Eureka client |
| **vault-service** | Secrets & Vault Integration | JPA, Redis, Eureka client, encryption config |
| **common-lib** | Shared Library | DTOs, exceptions, configs, audit, encryption |

## Technology Stack

- **Framework**: Spring Boot 4.1.0, Spring Cloud 2025.1.2
- **Build**: Maven
- **Container**: Docker, Kubernetes
- **Messaging**: Apache Kafka
- **Cache**: Redis
- **Database**: PostgreSQL (via K8s)
- **Observability**: Zipkin (tracing), Prometheus (metrics), Grafana (dashboards)
- **Security**: JWT (jjwt), Spring Security
- **Serialization**: Jackson

## Project Structure

```
razorpay-project/
├── api-gateway-service/     # API Gateway with routing & auth
├── common-lib/              # Shared DTOs, exceptions, configs
├── config-service/          # Spring Cloud Config Server
├── discovery-service/       # Eureka Server
├── k8s/                     # Kubernetes manifests
├── merchant-service/        # Merchant management service
├── observability/           # Zipkin, Prometheus, Grafana configs
├── operations-service/      # Operations service
├── payment-service/         # Core payment processing
├── vault-service/           # Secrets/vault integration
└── README.md               # This file
```

## Getting Started

### Prerequisites

- Java 25
- Maven 4.x
- Docker (for local observability services)
- Kubernetes (for full cluster deployment)

### Local Development

1. **Start observability services**:
   ```bash
   cd observability
   docker-compose up -d
   ```
   Zipkin available at `http://localhost:9411`
   Prometheus at `http://localhost:9090`
   Grafana at `http://localhost:3000` (admin/admin)

2. **Run individual services**:
   ```bash
   cd api-gateway-service
   mvn spring-boot:run
   ```
   Repeat for each service.

3. **Access the system**:
   - API Gateway: `http://localhost:8080`
   - Eureka Dashboard: `http://localhost:8761` (discovery-service)
   - Payment endpoints via gateway

## Kubernetes Deployment

Deploy using kustomize:

```bash
cd k8s
kubectl apply -k .
```

This will deploy:
- Namespace `razorpay-core`
- Infra: PostgreSQL, Redis
- Services: all microservices
- Observability stack: Zipkin, Prometheus, Grafana
- Secrets from `k8s-secrets.env`

## Key Features

### Payment Service
- Saga pattern for distributed transactions
- Payment state machine with transitions
- Multiple payment processor adapters
- Outbox pattern for reliable event publishing
- Idempotency key support

### API Gateway
- Route-based filtering
- JWT token validation
- External API key lookup
- Public route whitelisting

### Observability
- Distributed tracing via Zipkin
- Metrics export to Prometheus
- Grafana dashboards for service health
- Spring Boot Actuator endpoints

### Security
- JWT-based authentication
- API key validation
- Route protection via gateway filter
- Secure configuration via Kubernetes Secrets

## Development Guidelines

- Follow the package naming convention: `com.codingshuttle.razorpay.<service_name>`
- Use the shared `common-lib` for DTOs and configs
- All services register with Eureka for discovery
- Configuration centralized via Config Service
- Employ saga pattern for multi-service transactions
- All new entities should have proper JPA mappings

## License

See individual service POMs for license headers. Generally Apache 2.0 compatible.