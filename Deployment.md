# Deployment Guide

Instructions for deploying the Liftoff backend, worker, AI hiring agent, and frontend microservices across local, staging, and production environments.

---

## 1. Environment Variables Configuration

Create a `.env.development` or `.env.production` file in the project root:

```env
# Database
POSTGRES_HOST=db
POSTGRES_PORT=5432
POSTGRES_DB=gradrecruitment
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

# Database Seeding
SEED_DATABASE=true

# Service Bus
SERVICEBUS_CONNECTION_STRING=Endpoint=sb://servicebus-emulator;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=SAS_KEY_VALUE;UseDevelopmentEmulator=true;

# AI Agent Configuration
OLLAMA_BASE_URL=http://host.docker.internal:11434
GEMINI_API_KEY=your_gemini_api_key_here

# Worker Configuration
WORKER_ADMIN_API_KEY=local-dev-admin-key
```

---

## 2. Docker Deployment

### Run All Microservices
```bash
docker compose up --build -d
```

### Decoupled Database Initialization & Seeding
Database schema creation and seeding can be triggered on demand without blocking standard HTTP web server startup:

```bash
# Option A: Environment Variable
export SEED_DATABASE=true
dotnet run --project backend/src/Api/Api.csproj

# Option B: CLI Flag
dotnet run --project backend/src/Api/Api.csproj -- --seed-db
```

---

## 3. Production Release Checklist

1. **Verify SSL/TLS Certificates** on PostgreSQL and App Service domains.
2. **Set Unique Secrets**: Replace default `WORKER_ADMIN_API_KEY` and Azure connection strings.
3. **Run Verification Suite**: Execute `dotnet test` and `npm run test` before publishing container images.