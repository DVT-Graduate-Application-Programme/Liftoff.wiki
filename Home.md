# Liftoff Recruitment Automation Workflow — Team Wiki

Centralized knowledge base for the **Liftoff** Graduate Recruitment Automation platform. This wiki details architecture, microservices, AI evaluation pipelines, database schemas, API contracts, infrastructure, and deployment guides.

---

## System Overview

Liftoff is an AI-assisted automation layer positioned between application channels (web forms, Microsoft Graph email ingestion) and recruiter dashboards. It screens, evaluates, and ranks candidate applications so recruiters focus their attention on qualified candidates.

- **Current Architecture**: Production-ready microservice architecture (.NET 10 Minimal APIs + Worker, Python FastAPI AI Agent, Next.js 15 App Router, PostgreSQL 16, Azure Service Bus).

---

## Wiki Navigation & Documentation Matrix

| Domain | Topic / Page | Description |
| :--- | :--- | :--- |
| **Backend & Architecture** | [[Architecture]] | Clean Architecture, Vertical Slice Architecture (`Application/Features/`), CQRS, and Strategy design patterns. |
| | [[AI Layer]] | PyMuPDF extraction, multi-stage RAG evaluation, scoring weighted criteria, and Ollama/Gemini LLM provider abstraction. |
| | [[Azure and Infrastructure]] | Docker Compose containers, Azure Service Bus messaging, Polly resilience policies, and Terraform IaC specifications. |
| | [[Database Schema]] | PostgreSQL schema DDL, indexing, `ApplicationStatus` enum lifecycle, and modular aggregate seeders. |
| | [[API Contract]] | Minimal API route specifications, request/response models, candidate actions, recruiter endpoints, and webhooks. |
| **Frontend & Client** | [[Wireframes]] | UI dashboard layouts and candidate inspection sidebars. |
| | [[Microsoft Entra authentication]] | OAuth 2.0 / Entra ID configuration for NextAuth.js. |
| | [[Deployment]] | Container deployment steps, environment configuration (`SEED_DATABASE=true`), and release checklists. |
| | [[Testing]] | Automated testing suites: .NET 10 xUnit integration tests and Next.js Vitest unit tests. |

---

## Technology Stack Summary

```
   ┌───────────────────────────────────────────────────────────┐
   │                     NEXT.JS 15 FRONTEND                   │
   │            NextAuth (Entra ID) + TailwindCSS              │
   └─────────────────────────────┬─────────────────────────────┘
                                 │ HTTP REST / SSE
                                 ▼
   ┌───────────────────────────────────────────────────────────┐
   │                 C# .NET 10 WEB BACKEND API                │
   │      Vertical Slice (MediatR) + EF Core PostgreSQL        │
   └──────────────┬─────────────────────────────┬──────────────┘
                  │ Queue Msg                   │ Webhook Call
                  ▼                             ▲
   ┌──────────────────────────────┐   ┌─────────┴──────────────┐
   │    AZURE SERVICE BUS QUEUE   │   │  PYTHON HIRING AGENT   │
   │  ("cv-processing" + Worker)  ├──►│  PyMuPDF + RAG + LLM   │
   └──────────────────────────────┘   └────────────────────────┘
```