# System Architecture & Design

Overview of system boundaries, component responsibilities, design patterns, and data flow for the Liftoff recruitment automation platform.

---

## 1. High-Level System Architecture

```
[Candidate / Web Client] ──► [Next.js 15 Web Dashboard] ──► [Microsoft Entra ID / NextAuth]
                                     │
                                     ▼
                            [C# Backend Web API]
                             (.NET 10 Minimal API)
                                     │
                ┌────────────────────┼────────────────────┐
                ▼                    ▼                    ▼
     [GradRecruitmentDbContext] [Azure Service Bus]  [Strategy Evaluator]
          (PostgreSQL 16)      ("cv-processing") (IHardGateEvaluator)
                                     │
                                     ▼
                           [Worker Microservice]
                          (Polly Exponential Retry)
                                     │
                                     ▼
                          [Python Hiring Agent AI]
                         (PyMuPDF + RAG + Ollama/Gemini)
```

---

## 2. Architectural Design Patterns

### A. Clean Architecture & Vertical Slice Architecture
The backend is structured around **Vertical Slice Architecture** under `Application/Features/`. Instead of grouping by technical function, code is co-located by business domain feature:
- `Application/Features/SendApplication/`
- `Application/Features/ClaimApplicationOwnership/`
- `Application/Features/IngestEvaluation/`
- `Application/Features/GetApplications/`
- `Application/Features/ShortlistApplication/`

### B. CQRS with MediatR
Commands (state mutations) and Queries (data retrieval) are strictly separated using MediatR:
- **Commands**: Encapsulate write requests with FluentValidation pipeline behaviors (`ValidationBehavior<TRequest, TResponse>`).
- **Queries**: Fast read queries served via EF Core or specialized query services (`DashboardQueryService.cs`).

### C. Hard-Gate Strategy Pattern
Hard-gate education screening employs the **Strategy Pattern** ([HardGateEvaluator.cs](file:///Users/josephmonakedi/lift%20off%20project/Liftoff/backend/src/Application/Evaluation/HardGateEvaluator.cs)):
- `IHardGateEvaluator` & `IHardGateEvaluationStrategy` interfaces.
- Concrete strategies: `FormalEducationHardGateStrategy`, `SelfTaughtHardGateStrategy`, `UnrelatedEducationHardGateStrategy`.

---

## 3. Data Processing Flow

1. **Submission**: Candidate submits CV and application details (`POST /api/applications/send`).
2. **Persistence**: Backend saves initial `ApplicationRecord` with status `PROCESSING`.
3. **Enqueue**: Backend publishes `CvProcessingMessage` to Azure Service Bus queue.
4. **Worker Pick-up**: Background Worker picks up queue message and calls Python Hiring Agent AI service.
5. **AI RAG & Scoring**: Hiring Agent parses CV PDF via PyMuPDF, executes RAG evaluation with LLM, and calculates weighted scores.
6. **Webhook Callback**: Hiring Agent POSTs evaluation back to `POST /internal/evaluation`.
7. **Dashboard Update**: Record is updated with evaluation summary, score, and flags for recruiter review.
