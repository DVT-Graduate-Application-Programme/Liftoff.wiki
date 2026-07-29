# AI Layer & Candidate Evaluation Service

The AI Layer automates candidate CV parsing, credential verification, and qualitative evaluation using Large Language Models (LLM) and Retrieval-Augmented Generation (RAG).

---

## 1. Architecture Overview

The AI service runs as a standalone Python FastAPI microservice located in `backend/src/AI/hiring-agent/`.

```
[Candidate Application]
        │
        ▼
[Backend Web API] ──(Enqueue Message)──► [Azure Service Bus Queue]
                                                │
                                                ▼
                                    [Worker Microservice]
                                                │
                                                ▼
                                   [Python Hiring Agent AI]
                                                │
                                (PyMuPDF Text Extraction & RAG)
                                                │
                                                ▼
                                  [LLM Provider (Ollama / Gemini)]
                                                │
                                                ▼
                                    [POST /internal/evaluation]
                                                │
                                                ▼
                                      [GradRecruitmentDbContext]
```

---

## 2. Evaluation Pipeline & Components

### A. Document Parsing & Text Extraction (`pymupdf_rag.py`)
- Extracts text from uploaded candidate PDF CVs and academic transcripts using `PyMuPDF`.
- Identifies GitHub repositories, HackerRank profile URLs, project links, and degree institutions using regex and heuristic matchers.

### B. Criteria & Scoring Strategy (`evaluation.py`)
Candidates are evaluated against predefined weighted criteria:
- **Academic Track (Max 25 pts)**: Verifies CS/IT degree level, institution credibility, academic requirements, and transcripts.
- **Open Source Contributions (Max 25 pts)**: Evaluates public GitHub repositories, commit frequency, pull requests, and package maintenance.
- **Personal & Technical Projects (Max 25 pts)**: Evaluates software architecture, stack complexity, deployment links, and code quality.
- **Production & Work Experience (Max 25 pts)**: Assesses internships, junior software roles, and industry placements.

### C. Deductions & Bonus Points
- **Bonus Points**: Awarded for active open-source library maintenance (e.g. npm/PyPI packages) or top-tier university degrees.
- **Deductions & Flags**: Prompt injection attempts, blank CVs, or missing transcripts generate explicit flags and trigger status transition to `MANUAL_REVIEW`.

---

## 3. LLM Provider Abstraction

The service abstracts LLM providers, allowing runtime switching between local models and cloud providers via configuration:

| Provider | Model | Use Case |
| :--- | :--- | :--- |
| **Ollama (Local)** | `gemma3:4b` | Local development and privacy-isolated offline testing. |
| **Google Gemini API** | `gemini-1.5-flash` / `gemini-pro` | High-accuracy production evaluations. |

---

## 4. Webhook Callback Payload (`POST /internal/evaluation`)

Once evaluation completes, the AI service POSTs structured Pydantic results back to the backend web API endpoint (`/internal/evaluation`):

```json
{
  "application_id": "a1000000-0000-0000-0000-000000000001",
  "scores": {
    "education": { "score": 25.0, "max": 25.0 },
    "open_source": { "score": 20.0, "max": 25.0 },
    "self_projects": { "score": 22.0, "max": 25.0 },
    "production": { "score": 18.0, "max": 25.0 }
  },
  "bonus_points": { "total": 5.0, "reasons": ["Maintains popular open-source library"] },
  "deductions": { "total": 0.0, "reasons": [] },
  "key_strengths": ["Strong serverless and cloud profile", "First Class CS Degree"],
  "areas_for_improvement": ["Could add automated integration test suite"],
  "ai_summary": "Exceptional full-stack candidate with strong AWS internship experience.",
  "prompt_injection_detected": false
}
```