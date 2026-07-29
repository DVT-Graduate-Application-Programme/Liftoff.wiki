# Azure & Infrastructure Guide

Documentation covering local container infrastructure, Azure cloud architecture, Service Bus queue orchestration, and Infrastructure as Code (IaC) via Terraform.

---

## 1. Local Infrastructure (`docker-compose.yml`)

The complete microservice ecosystem runs locally via Docker Compose.

```yaml
services:
  db:                   # PostgreSQL 16 Alpine database
  servicebus-emulator:  # Local Azure Service Bus emulator
  sqledge:              # Azure SQL Edge emulator container
  backend:              # .NET 10 Web API microservice
  worker:               # .NET 10 Azure Service Bus queue worker
  hiring-agent:         # Python FastAPI AI Evaluation agent
  frontend:             # Next.js 15 Web Dashboard
```

### Local Execution Command
```bash
# Run all services detached
docker compose up --build -d
```

---

## 2. Asynchronous Messaging Architecture

```
[Web API / SendApplication]
           │
  (Publish CvProcessingMessage)
           │
           ▼
[Azure Service Bus Queue ("cv-processing")]
           │
  (Poll & Consume Message)
           │
           ▼
[Worker Microservice (Polly Exponential Retry)]
           │
   (Post Callback Evaluation)
           │
           ▼
[Web API / POST /internal/evaluation]
```

### Key Queue Parameters
- **Queue Name**: `cv-processing`
- **DLQ (Dead-Letter Queue)**: Automatically captures messages exceeding max delivery attempts.
- **DLQ Replayer Endpoint**: `POST http://localhost:8080/admin/dead-letters/replay` (Guarded by `X-Admin-Api-Key` header with constant-time verification).

---

## 3. Azure Cloud Architecture & Terraform IaC

Production environments are provisioned using Terraform located in `infrastructure/`.

| Azure Resource | Purpose | Configuration Detail |
| :--- | :--- | :--- |
| **Azure App Service** | Hosts Web API and Next.js Frontend | Linux App Service Plan (P1v3). |
| **Azure Container Registry (ACR)** | Image repository | Private container image storage for backend & worker. |
| **Azure Database for PostgreSQL** | Relational data store | Flexible Server (PostgreSQL 16) with SSL enforced. |
| **Azure Service Bus** | Asynchronous message broker | Standard tier queue with Dead-Lettering enabled. |