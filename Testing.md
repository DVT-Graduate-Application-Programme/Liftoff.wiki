# Testing & Quality Assurance Guide

Comprehensive testing guidelines for unit tests, integration tests, and UI testing across the Liftoff platform.

---

## 1. Backend Automated Testing (.NET 10)

The backend testing suite is located in `backend/tests/Api.IntegrationTests/`. It tests API endpoints, EF Core PostgreSQL database operations, and MediatR handlers using xUnit and `Microsoft.AspNetCore.Mvc.Testing`.

### Execute Backend Tests
```bash
cd backend
dotnet test
```

### Key Integration Test Coverage
- **Candidate Ingestion Flow**: Tests `POST /api/applications/send` and graph email ingestion endpoints.
- **Idempotency Guard**: Verifies duplicate application message IDs are gracefully skipped.
- **Status Transitions**: Validates candidate status updates (`PENDING` -> `PROCESSING` -> `SHORTLISTED` / `ACCEPTED` / `REJECTED`).

---

## 2. Frontend Automated Testing (Vitest & React Testing Library)

Frontend components, custom hooks, and NextAuth.js authentication configurations are tested using Vitest and React Testing Library in `frontend/src/`.

### Execute Frontend Tests
```bash
cd frontend
npm run test
```

### Test Files
- `breadcrumbs.test.tsx`: Validates dynamic breadcrumb route parsing.
- `auth.config.test.ts`: Tests Microsoft Entra ID callback URL logic.

---

## 3. End-to-End & Manual Testing Checklist

1. **Candidate Application Submission**: Submit a new application form at `http://localhost:3000/apply`.
2. **Asynchronous Processing**: Verify job is enqueued to Azure Service Bus and picked up by Worker.
3. **AI Evaluation Webhook**: Verify evaluation callback populates total score, breakdown, and CV summary on dashboard.
4. **Recruiter Actions**: Claim ownership, shortlist, accept, reject, rate, and add notes to candidate records.