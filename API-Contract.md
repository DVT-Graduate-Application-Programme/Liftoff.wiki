## Overview v6 (Reconciled & Complete)
 
**Status:** Updated for Clean Architecture & Vertical Slice Architecture (.NET 10 Minimal APIs + MediatR). Reconciled across `Application.Features.*` endpoints, status enums (`ApplicationStatus`), worker DLQ admin endpoints, and internal AI callback webhooks.
 
> **⚠️ Status codes in the OpenAPI doc are not reliable.** Every single path in the spec — regardless of what the handler code actually does — is declared as returning only `200 OK`, with no `400`/`404`/`409`/`202` anywhere. This is a generation artifact (routes aren't annotated with `.Produces<T>(...)`), not a description of real behavior. Keep trusting the status codes inferred from source code (`Results.BadRequest`, `Results.NotFound`, `Results.Accepted`, etc.) over what the spec says, until Scalar's actual captured responses confirm otherwise.
 
> **Changelog from v4:** The normalisation intent from v4 (one endpoint per table/concern) still holds, but the real route list has grown past what v4 documented, and a few v4 endpoints don't match what's actually implemented:
> - **Ingest path is `/api/applications/ingest`**, not `/api/applications` as previously documented in this wiki — corrected below.
> - **Ingest is `multipart/form-data` or `application/x-www-form-urlencoded`**, not JSON. The OpenAPI schema shows **`cvFile`/`cvUrl` and `transcriptFile`/`transcriptUrl` as four separate fields**, not a dual-purpose single field per document — see the ⚠️ note in §1, this contradicts the earlier code read and needs a source-of-truth check.
> - **`/documents` (JSON metadata endpoint) does not appear to be implemented.** Replaced in practice by `GET /cv` and `GET /transcript`, which stream the raw PDF directly rather than returning a URL/metadata object.
> - **New endpoints confirmed** not in v4: list-all (`GET /api/applications`), per-application and global logs, `accept`/`reject` decision actions, a standalone `notes` action, `re-evaluate`, an **internal** service-to-service endpoint (`POST /internal/evaluation`), and a **previously-undiscovered `/api/resumes` resource group** — see §5.
> - **`POST /{id}/status` (Status Override)** from v4 still not present anywhere in the OpenAPI path list — see §7.
> - Dashboard filters now have confirmed camelCase query param names, matching the OpenAPI parameter list exactly.
>
> Detail lives in focused child resources, updated to match reality:
> - `/applicant`, `/screening`, `/evaluation` — unchanged from v4
> - `/cv`, `/transcript` — **replaces** `/documents`
> - `/ownership` (+ `/claim`, `/shortlist`, `/accept`, `/reject`, `/rate`, `/notes`) — expanded, request schemas now fully confirmed
> - `/logs` (per-application) and `/logs` (global) — **replaces** the planned `/audit` resource, with a caveat (§7)
> - `/re-evaluate` — confirmed, no request body
> - `/internal/evaluation` — full request schema now confirmed (§4)
> - `/api/resumes/*` — new, likely AI-layer-facing, possibly overlapping `/cv`/`/transcript` (§5)
 
---
 
# 1. Ingest API
 
### POST `/api/applications/ingest`
 
**⚠️ Path correction:** this wiki previously documented the route as `POST /api/applications`. The OpenAPI doc (operationId `IngestApplication`, tag `IngestEndpoints`) confirms the real path is **`/api/applications/ingest`**. Update any client code or Postman collections pointing at the old path.
 
**Purpose**
 
Creates a new application record from a candidate's CV and supporting documents.
 
**Content type:** `multipart/form-data` **or** `application/x-www-form-urlencoded` (OpenAPI declares both against the same `SendApplicationRequest` schema).
 
### Data Received — per `SendApplicationRequest` schema
 
| Field | Type | Nullable | What it is |
|---|---|---|---|
| `candidateName` | string | — | |
| `candidateEmail` | string | — | |
| `cvFile` | file (binary) | Yes | |
| `transcriptFile` | file (binary) | Yes | |
| `cvUrl` | string | Yes | |
| `transcriptUrl` | string | Yes | |
 
 
**⚠️ Undocumented header:** the `Idempotency-Key` header used for dedup (per the earlier code read) does **not** appear anywhere in this endpoint's OpenAPI `parameters` — likely because it's read directly off `HttpRequest.Headers` rather than bound via `[FromHeader]`, which most OpenAPI generators won't pick up automatically. Functionally it may still work, but it's invisible to anyone integrating purely from this spec/Scalar. Worth adding a `[FromHeader]`-bound parameter (or equivalent attribute) so it shows up. Also still open: how this header value relates to `ApplicationRecords.EmailMessageId` and the `UQ_EmailMessageId` constraint — see §7.
 
### Response
 
**📋 TODO — paste full body from Scalar.** OpenAPI declares only `200 OK` with no schema (see the reliability note in the Overview) — the actual handler calls `Results.Accepted(value: result)`, so treat `202 Accepted` as the real status code until Scalar's capture says otherwise. Confirmed so far: the handler reads `result.ApplicationId` off the mediator result, so the response includes at least an `applicationId` (Guid).
 
### Side Effects 
 
On successful creation, the endpoint **fire-and-forgets** two things before returning:
1. `NotifyHiringAgent(applicationId)` — POSTs `{ candidate_id }` to `http://hiring-agent:8001/notify` to kick off evaluation. Failures here are swallowed and logged, not surfaced to the caller.
2. `recruiterAssignmentService.AssignRecruiterAsync(applicationId)` — **auto-assigns a recruiter at ingest time.**
Point 2 is worth flagging: this looks like it pre-assigns ownership before any recruiter has claimed the card. Confirm whether this is intended to prefill `ClaimedByRecruiterId`, or is a separate concept from claiming — see §7.
 
### Possible Status Codes
 
* 202 Accepted
* 400 Bad Request (missing `CvFile`, or CV/transcript URL fetch failed)
* 409 Conflict (duplicate — mechanism TBC, see §7)
* 500 Internal Server Error
---
 
# 2. Application Resource
 
## 2.1 List Applications *(new — not in v4)*
 
### GET `/api/applications`
 
**Purpose**
 
Returns all application records. No query params observed in the route itself (filtering/paging may be handled elsewhere or not yet implemented — confirm).
 
### Response
```json
[
 {
    "id": "c0a24dc2-cfca-406b-bed9-95d2508c22e7",
    "emailMessageId": "manual:826016a6-cfd7-4ebb-aee9-9147336e2c07",
    "candidateName": "Test Candidate",
    "candidateEmail": "testCandidate@email.com",
    "candidateGitHubUrl": null,
    "cvAttachmentId": null,
    "transcriptAttachmentId": null,
    "status": "VALID",
    "tier": "STRONG",
    "hardGatePassed": true,
    "hardGateReason": "Academic requirement met.",
    "hiringAgentTotalScore": 76.00,
    "hiringAgentExplanation": "Total score: 76/100. Strengths: Full-stack development; Machine learning; AI/ML integration; Team leadership; Problem-solving. Improvements: Communication (written documentation); Project scope management; Database design.",
    "cvSummary": "Total score: 76/100. Strengths: Full-stack development; Machine learning; AI/ML integration; Team leadership; Problem-solving. Improvements: Communication (written documentation); Project scope management; Database design.",
    "flagsJson": [],
    "claimedByRecruiterId": "naledi.dlamini@dvt.co.za",
    "claimedAt": "2026-07-17T12:38:34.871507+00:00",
    "shortlistedByRecruiterId": null,
    "shortlistedAt": null,
    "recruiterRating": null,
    "recruiterRatingNote": null,
    "ratedByRecruiterId": null,
    "ratedAt": null,
    "createdAt": "2026-07-17T12:38:34.565129+00:00",
    "updatedAt": "2026-07-17T12:41:59.033575+00:00",
    "hiringAgentEvaluations": [
      {
        "id": "af24e73e-40e8-49c8-9d1e-6941a9a30876",
        "applicationRecordId": "c0a24dc2-cfca-406b-bed9-95d2508c22e7",
        "institutionJson": {
          "name": "University of Pretoria",
          "degreeName": "Bachelor of Science in Computer Science",
          "degree_name": "Bachelor of Science in Computer Science",
          "academicAverage": 77.03,
          "academic_average": 77.03
        },
        "categoryScoresJson": {
          "education": {
            "max": 25,
            "score": 23,
            "track": "formal_it",
            "evidence": "Bachelor of Science in Computer Science,University of Pretoria,69%, Distinction (NQF Level 7). Core module COS132 (Imperative Programming) : 80.00%,\nCOS122 (Operating systems): 66.00%, COS151 (Introduction to computer science): 79.00%, STK110 (Statistics): 89.00%, WTW148 (Calculus): 81.00%, WTW152 (Mathematical modelling): 85.00%,\nWTW146 (Linear algebra): 56.00%. Also holds a National Senior Certificate in Mathematics, HTS Klerksdorp, 2018-2022 with Distinction.",
            "academic_requirement_met": "met",
            "experience_requirement_met": "met"
          },
          "production": {
            "max": 25,
            "score": 15,
            "evidence": "Student Tutor at University of Pretoria - Tutored COS132 (Imperative Programming) and COS221 (Introduction to Databases). Software Engineer — Capstone Project at Finance Management App - Developed a full-stack application with AI/ML components. Shop the Look App - Developed a dynamic app for scanning clothing items using image recognition. Movies/Series Collection Website - Led a team of 4 developers, focusing on backend tasks and designing responsive UI/UX."
          },
          "open_source": {
            "max": 10,
            "score": 8,
            "evidence": "GitHub: B-WayneZA (https://github.com/B-WayneZA) - 37 commits across multiple repositories including Finance Management App, Shop the Look App and Movies/Series Collection Website.  Active contributor to open source projects on GitHub."
          },
          "self_projects": {
            "max": 25,
            "score": 18,
            "evidence": "Finance Management App: Full-stack application with AI/ML components, integrating Google Custom Search API and HuggingFace models. Shop the Look App: Dynamic app for scanning clothing items using image recognition and Flutter development. Movies/Series Collection Website: Netflix-style web application with user authentication, database operations, and responsive UI/UX design."
          },
          "technical_skills": {
            "max": 15,
            "score": 12,
            "evidence": "Programming Languages: Java, C++, Python, TypeScript. Web and Mobile Development: NodeJS, PHP, Flutter. Databases: MySQL, PostgreSQL, NoSQL, Supabase. Tools and Platforms: Git, Docker, HuggingFace models and Transformers. Machine Learning: Introductory Machine Learning Development (PyTorch), NumPY, OpenCV. Methodologies: Agile Development, Project Management."
          }
        },
        "evidenceJson": {
          "education": "Bachelor of Science in Computer Science,University of Pretoria,69%, Distinction (NQF Level 7). Core module COS132 (Imperative Programming) : 80.00%,\nCOS122 (Operating systems): 66.00%, COS151 (Introduction to computer science): 79.00%, STK110 (Statistics): 89.00%, WTW148 (Calculus): 81.00%, WTW152 (Mathematical modelling): 85.00%,\nWTW146 (Linear algebra): 56.00%. Also holds a National Senior Certificate in Mathematics, HTS Klerksdorp, 2018-2022 with Distinction.",
          "openSource": "GitHub: B-WayneZA (https://github.com/B-WayneZA) - 37 commits across multiple repositories including Finance Management App, Shop the Look App and Movies/Series Collection Website.  Active contributor to open source projects on GitHub.",
          "production": "Student Tutor at University of Pretoria - Tutored COS132 (Imperative Programming) and COS221 (Introduction to Databases). Software Engineer — Capstone Project at Finance Management App - Developed a full-stack application with AI/ML components. Shop the Look App - Developed a dynamic app for scanning clothing items using image recognition. Movies/Series Collection Website - Led a team of 4 developers, focusing on backend tasks and designing responsive UI/UX.",
          "selfProjects": "Finance Management App: Full-stack application with AI/ML components, integrating Google Custom Search API and HuggingFace models. Shop the Look App: Dynamic app for scanning clothing items using image recognition and Flutter development. Movies/Series Collection Website: Netflix-style web application with user authentication, database operations, and responsive UI/UX design.",
          "technicalSkills": "Programming Languages: Java, C++, Python, TypeScript. Web and Mobile Development: NodeJS, PHP, Flutter. Databases: MySQL, PostgreSQL, NoSQL, Supabase. Tools and Platforms: Git, Docker, HuggingFace models and Transformers. Machine Learning: Introductory Machine Learning Development (PyTorch), NumPY, OpenCV. Methodologies: Agile Development, Project Management."
        },
        "bonusPointsJson": {
          "total": 0,
          "breakdown": ""
        },
        "deductionsJson": {
          "promptInjectionDetected": false,
          "promptInjectionEvidence": ""
        },
        "keyStrengthsJson": [
          "Full-stack development",
          "Machine learning",
          "AI/ML integration",
          "Team leadership",
          "Problem-solving"
        ],
        "areasForImprovementJson": [
          "Communication (written documentation)",
          "Project scope management",
          "Database design"
        ],
        "gitHubProfileDataJson": null,
        "projectClassificationsJson": null,
        "aiSummary": null,
        "processedAt": "2026-07-17T12:41:58.960633+00:00"
      }
    ],
    "recruiterActions": [
      {
        "id": "04b4bed0-0ec7-494e-9ae9-bd6af2ab473e",
        "applicationRecordId": "c0a24dc2-cfca-406b-bed9-95d2508c22e7",
        "recruiterIdentity": "naledi.dlamini@dvt.co.za",
        "actionType": "CLAIM",
        "previousStatus": null,
        "newStatus": null,
        "reason": null,
        "ratingValue": null,
        "actionedAt": "2026-07-17T12:38:34.871507+00:00"
      }
    ],
    "auditLogs": []
  },
   ...

]
```
 
### Possible Status Codes
 
* 200 OK
---
 
## 2.2 Application Summary / Details
 
### GET `/api/applications/{id}`
 
**⚠️ Description mismatch with v4:** v4 describes this as a "lightweight summary/pointer" resource. The handler comment reads *"Returns the full application details for a given application ID"* and calls `GetApplicationDetailsAsync` — the name suggests this may return the complete record, not the trimmed pointer shape v4's normalisation was built around. Don't finalize the field list below until the real response is pasted in; if it does return everything, the "each child resource fetches only what it needs" rationale from v4 isn't actually being honored yet.
 
### Response
 
```json
{
  "id": "a9000000-0000-0000-0000-000000000009",
  "status": "evaluated",
  "tier": "Weak",
  "createdAt": "2026-07-13T11:28:38.317041+00:00",
  "updatedAt": "2026-07-14T11:28:38.317041+00:00",
  "hiringAgentEvaluations": [
    {
      "id": "e9000000-0000-0000-0000-000000000009",
      "applicationRecordId": "a9000000-0000-0000-0000-000000000009",
      "institutionJson": {
        "name": "University of Northampton",
        "degreeName": "BSc Information Technology",
        "academic_average": 55.3
      },
      "categoryScoresJson": {
        "total": {
          "max": 100,
          "score": 44.0
        },
        "education": {
          "max": 25,
          "score": 15.0
        },
        "production": {
          "max": 25,
          "score": 12.0
        },
        "open_source": {
          "max": 10,
          "score": 0.0
        },
        "self_projects": {
          "max": 25,
          "score": 8.0
        },
        "technical_skills": {
          "max": 15,
          "score": 9.0
        }
      },
      "evidenceJson": {
        "education": "BSc Information Technology, University of Northampton, 2:2; coursework included introductory web design and a database management module",
        "production": "Call centre agent at HSBC (part-time, 1 year) – inbound customer support; no technical responsibilities",
        "open_source": "No GitHub profile provided. No verifiable public coding history found.",
        "self_projects": "Static HTML/CSS university society website (coursework submission); claims 'some JavaScript' but no interactive or dynamic project demonstrated; no backend, no database, not deployed",
        "technical_skills": "HTML, CSS, some JavaScript (self-reported, unverified), Microsoft Office, basic SQL (from DB module); no framework or backend language declared"
      },
      "bonusPointsJson": {
        "total": 0.0,
        "breakdown": ""
      },
      "deductionsJson": {
        "total": 0.0,
        "breakdown": ""
      },
      "keyStrengthsJson": [
        "Communication and community engagement",
        "Willingness to self-learn",
        "Networking fundamentals"
      ],
      "areasForImprovementJson": [
        "No meaningful software projects",
        "No open-source presence",
        "Python skills at beginner level only"
      ],
      "gitHubProfileDataJson": null,
      "projectClassificationsJson": null,
      "aiSummary": "While showing enthusiasm, the candidate currently lacks the necessary practical experience and core competencies required for this role.",
      "processedAt": "2026-07-14T11:28:38.31705+00:00"
    }
  ],
  "recruiterActions": [],
  "auditLogs": []
}

```
 
### Possible Status Codes
 
* 200 OK
* 404 Not Found
---
 
## 2.3 Applicant
 
### GET `/api/applications/{id}/applicant`
 
Returns `CandidateName`, `CandidateEmail`, `CandidateGitHubUrl`. No route or behavior changes observed 
```json
{
  "candidateName": "Marcus Okafor",
  "candidateEmail": "marcus.okafor@example.com",
  "candidateGitHubUrl": null
}
```
---
 
## 2.4 Screening (Hard Gate)
 
### GET `/api/applications/{id}/screening`
 
Returns `HardGatePassed`, `HardGateReason` strings.
```json
{
  "hardGatePassed": true,
  "hardGateReason": null
}
```
 
---
 
## 2.5 Evaluation (Hiring Agent)
 
### GET `/api/applications/{id}/evaluation`
 
```json
{
  "id": "af24e73e-40e8-49c8-9d1e-6941a9a30876",
  "applicationRecordId": "c0a24dc2-cfca-406b-bed9-95d2508c22e7",
  "institutionJson": {
    "name": "University of Pretoria",
    "degreeName": "Bachelor of Science in Computer Science",
    "degree_name": "Bachelor of Science in Computer Science",
    "academicAverage": 77.03,
    "academic_average": 77.03
  },
  "categoryScoresJson": {
    "education": {
      "max": 25,
      "score": 23,
      "track": "formal_it",
      "evidence": "Bachelor of Science in Computer Science,University of Pretoria,69%, Distinction (NQF Level 7). Core module COS132 (Imperative Programming) : 80.00%,\nCOS122 (Operating systems): 66.00%, COS151 (Introduction to computer science): 79.00%, STK110 (Statistics): 89.00%, WTW148 (Calculus): 81.00%, WTW152 (Mathematical modelling): 85.00%,\nWTW146 (Linear algebra): 56.00%. Also holds a National Senior Certificate in Mathematics, HTS Klerksdorp, 2018-2022 with Distinction.",
      "academic_requirement_met": "met",
      "experience_requirement_met": "met"
    },
    "production": {
      "max": 25,
      "score": 15,
      "evidence": "Student Tutor at University of Pretoria - Tutored COS132 (Imperative Programming) and COS221 (Introduction to Databases). Software Engineer — Capstone Project at Finance Management App - Developed a full-stack application with AI/ML components. Shop the Look App - Developed a dynamic app for scanning clothing items using image recognition. Movies/Series Collection Website - Led a team of 4 developers, focusing on backend tasks and designing responsive UI/UX."
    },
    "open_source": {
      "max": 10,
      "score": 8,
      "evidence": "GitHub: B-WayneZA (https://github.com/B-WayneZA) - 37 commits across multiple repositories including Finance Management App, Shop the Look App and Movies/Series Collection Website.  Active contributor to open source projects on GitHub."
    },
    "self_projects": {
      "max": 25,
      "score": 18,
      "evidence": "Finance Management App: Full-stack application with AI/ML components, integrating Google Custom Search API and HuggingFace models. Shop the Look App: Dynamic app for scanning clothing items using image recognition and Flutter development. Movies/Series Collection Website: Netflix-style web application with user authentication, database operations, and responsive UI/UX design."
    },
    "technical_skills": {
      "max": 15,
      "score": 12,
      "evidence": "Programming Languages: Java, C++, Python, TypeScript. Web and Mobile Development: NodeJS, PHP, Flutter. Databases: MySQL, PostgreSQL, NoSQL, Supabase. Tools and Platforms: Git, Docker, HuggingFace models and Transformers. Machine Learning: Introductory Machine Learning Development (PyTorch), NumPY, OpenCV. Methodologies: Agile Development, Project Management."
    }
  },
  "evidenceJson": {
    "education": "Bachelor of Science in Computer Science,University of Pretoria,69%, Distinction (NQF Level 7). Core module COS132 (Imperative Programming) : 80.00%,\nCOS122 (Operating systems): 66.00%, COS151 (Introduction to computer science): 79.00%, STK110 (Statistics): 89.00%, WTW148 (Calculus): 81.00%, WTW152 (Mathematical modelling): 85.00%,\nWTW146 (Linear algebra): 56.00%. Also holds a National Senior Certificate in Mathematics, HTS Klerksdorp, 2018-2022 with Distinction.",
    "openSource": "GitHub: B-WayneZA (https://github.com/B-WayneZA) - 37 commits across multiple repositories including Finance Management App, Shop the Look App and Movies/Series Collection Website.  Active contributor to open source projects on GitHub.",
    "production": "Student Tutor at University of Pretoria - Tutored COS132 (Imperative Programming) and COS221 (Introduction to Databases). Software Engineer — Capstone Project at Finance Management App - Developed a full-stack application with AI/ML components. Shop the Look App - Developed a dynamic app for scanning clothing items using image recognition. Movies/Series Collection Website - Led a team of 4 developers, focusing on backend tasks and designing responsive UI/UX.",
    "selfProjects": "Finance Management App: Full-stack application with AI/ML components, integrating Google Custom Search API and HuggingFace models. Shop the Look App: Dynamic app for scanning clothing items using image recognition and Flutter development. Movies/Series Collection Website: Netflix-style web application with user authentication, database operations, and responsive UI/UX design.",
    "technicalSkills": "Programming Languages: Java, C++, Python, TypeScript. Web and Mobile Development: NodeJS, PHP, Flutter. Databases: MySQL, PostgreSQL, NoSQL, Supabase. Tools and Platforms: Git, Docker, HuggingFace models and Transformers. Machine Learning: Introductory Machine Learning Development (PyTorch), NumPY, OpenCV. Methodologies: Agile Development, Project Management."
  },
  "bonusPointsJson": {
    "total": 0,
    "breakdown": ""
  },
  "deductionsJson": {
    "promptInjectionDetected": false,
    "promptInjectionEvidence": ""
  },
  "keyStrengthsJson": [
    "Full-stack development",
    "Machine learning",
    "AI/ML integration",
    "Team leadership",
    "Problem-solving"
  ],
  "areasForImprovementJson": [
    "Communication (written documentation)",
    "Project scope management",
    "Database design"
  ],
  "gitHubProfileDataJson": null,
  "projectClassificationsJson": null,
  "aiSummary": null,
  "processedAt": "2026-07-17T12:41:58.960633+00:00"
}
```
 
> Minor code hygiene note, not a contract issue: the repository method backing this route is named `GetHardGateEvaluationByApplicationIdAsync`, which reads like it was copy-pasted from the screening method. Doesn't affect the API surface, but worth a rename if anyone's cleaning up the repo interface.
 
---
 
## 2.6 Documents — CV & Transcript *(replaces v4's `/documents`)*
 
**⚠️ v4's `GET /{id}/documents`** (returning a JSON object with `cvDocument`/`transcriptDocument` metadata, blob URLs, filenames, sizes) **was not found in the current routes.** What exists instead:
 
### GET `/api/applications/{id}/cv`
 
Streams the CV PDF directly (`Content-Type: application/pdf`), not JSON.
 
**Resolution order:**
1. If `ApplicationRecords.CvAttachmentId` is set, fetch content via `IAttachmentRetriever`.
2. On any failure (null ID, retrieval exception), silently falls back to a local seed file at `SeedDocuments/{id}_cv.pdf`.
3. If neither resolves, `404 Not Found`.
### GET `/api/applications/{id}/transcript`
 
Identical pattern, using `TranscriptAttachmentId` and `SeedDocuments/{id}_transcript.pdf`.
 
### Also present, currently disabled
 
A commented-out route (`GET /{id}/{attachmentId}`) for pulling an attachment directly from Microsoft Graph using the stored `EmailMessageId` is in the source but not active — gated behind a `Graph:PollingInbox` config value that isn't wired up for the POC. Not part of the live contract; noting it so it isn't rediscovered as a surprise later.
 
### Possible Status Codes
 
* 200 OK (file stream)
* 404 Not Found

 
---
 
## 2.7 Ownership (Claim, Shortlist, Accept, Reject, Rate & Notes)
 
### GET `/api/applications/{id}/ownership` 
```json
{
  "claimedByRecruiterId": "naledi.dlamini@dvt.co.za",
  "claimedAt": "2026-07-17T12:38:34.871507+00:00",
  "shortlistedByRecruiterId": null,
  "shortlistedAt": null,
  "recruiterRating": 4,
  "recruiterRatingNote": "lgttm",
  "ratedByRecruiterId": "phindi@dvtsoftware.com",
  "ratedAt": "2026-07-17T13:23:00.509433+00:00"
}
```
 
---
 
### POST `/api/applications/{id}/ownership/claim` — *unchanged from v4*
 
Content type: `application/json`, schema `ClaimOwnershipRequest`:
 
| Field | Type | Nullable |
|---|---|---|
| `recruiterIdentity` | string | No |
 
Response: **📋 TODO**, but claim fields (`ClaimedByRecruiterId`, `ClaimedAt`) are a safe bet based on v4 + the DB schema.
 
---
 
### POST `/api/applications/{id}/ownership/shortlist` — *unchanged from v4*
 
Content type: `application/json`, schema `ShortlistOwnershipRequest`:
 
| Field | Type | Nullable |
|---|---|---|
| `recruiterIdentity` | string | No |
| `reason` | string | Yes |
 
 
---
 
### POST `/api/applications/{id}/ownership/accept` 
 
**Purpose (inferred, needs confirmation):** No inline comment in source. Based on the naming and the `ARCHITECTURE.md` lifecycle language ("Recruiter accepts → VALID"), this is likely the decision endpoint for resolving a `MANUAL_REVIEW` candidate toward `VALID` — but that's an inference from naming, not a confirmed behavior. Please confirm what `AcceptAsync` actually does to `Status` before this goes in as fact.
 
### Data Received — `AcceptApplicationRequest`
 
| Field | Type | Nullable |
|---|---|---|
| `recruiterIdentity` | string | No |
| `reason` | string | Yes |
 
 
### Possible Status Codes
 
* 200 OK
* 400 Bad Request
* 404 Not Found
---
 
### POST `/api/applications/{id}/ownership/reject` 
 
Same shape as `accept` — `RejectApplicationRequest`: `recruiterIdentity` (string, required), `reason` (string, nullable). Likely counterpart moving toward `INVALID` — same confirmation caveat applies.
 
 
---
 
### POST `/api/applications/{id}/ownership/rate`
 
**⚠️ Field name correction from v4:** v4 documents the optional note field as `note`. The confirmed `RateApplicationRequest` schema has it as **`notes`** (plural).
 
### Data Received — `RateApplicationRequest`
 
| Field | Type | Nullable | What it is |
|---|---|---|---|
| `recruiterIdentity` | string | No | |
| `rating` | integer or numeric string (int16) | No | Schema type is `["integer", "string"]` with a numeric pattern — the endpoint appears to accept the rating as either a JSON number or a numeric string. Worth confirming this is intentional (e.g. lenient form-post binding) rather than an accidental type union. |
| `notes` | string | Yes | *(was documented as `note` in v4 — fixed here)* |

---

##  Rate Technical Application

**Endpoint:** `POST /{id}/technical-rating`

**Alternative endpoint:** `POST /{id}/ownership/technical-rate`

Allows a recruiter to submit a dedicated technical rating for an application. The rating is stored separately from the general recruiter rating and is constrained to a 1-5 value.

**Request Body:**

```json
{
  "recruiterIdentity": "recruiter-123",
  "rating": 4
}
```

**Response:**

```json
{
  "applicationId": "a1000000-0000-0000-0000-000000000001",
  "technicalRating": 4,
  "recruiterRating": null,
  "recruiterRatingNote": null,
  "ratedByRecruiterId": "recruiter-123",
  "ratedAt": "2026-07-10T10:00:00Z"
}
```

> Note: `recruiterIdentity` can be supplied in the request body or resolved from the authenticated user or `X-Recruiter-Identity` header.

---
 

 

 
### POST `/api/applications/{id}/ownership/notes`
 
**Purpose**
 
Adds a freeform note to an application, independent of rating.
 
### Data Received — `AddNotesRequest`
 
| Field | Type | Nullable |
|---|---|---|
| `recruiterIdentity` | string | No |
| `notes` | string | No (400 if blank) |
 

 
**⚠️ Schema gap:** the `RecruiterActions.ActionType` enum documented on the DB wiki page is `CLAIM \| SHORTLIST \| RATING \| STATUS_OVERRIDE \| FORWARD`. There's no `NOTE` (or `ACCEPT`/`REJECT`) value in that list. Either this endpoint writes to a column/table not yet reflected on the DB wiki page, or the `ActionType` enum needs a migration to include these. Worth resolving before both pages claim to be current at the same time.
 
---
 
## 2.8 Status Override — *not found in current routes*
 
v4 documents `POST /{id}/status` (generic status transition, logged as `STATUS_OVERRIDE`). This wasn't present in the endpoint code reviewed for this update. Two possibilities:
- It still exists in a part of the codebase not shown here, or
- `accept`/`reject` have effectively superseded it for the common cases, and generic override is gone or pending.
Flagging rather than assuming — confirm before deciding whether to keep, cut, or merge this section with 2.7's accept/reject docs.
 
---
 
## 2.9 Logs
 
### GET `/api/applications/{id}/logs`
 
Per-application recruiter action history.
 
### GET `/api/applications/logs`
 
Global recruiter action log across all applications.
 
### Response (both)
 
```json
[
  {
    "id": "9fe4281f-1035-4306-9960-8a7db32cc2be",
    "applicationRecordId": "c0a24dc2-cfca-406b-bed9-95d2508c22e7",
    "recruiterIdentity": "phindi@dvtsoftware.com",
    "actionType": "RATING",
    "previousStatus": null,
    "newStatus": null,
    "reason": "lgttm",
    "ratingValue": 4,
    "actionedAt": "2026-07-17T13:23:00.509433+00:00"
  },
  {
    "id": "5cbda8e2-f2c5-418f-85c5-513baa2336ad",
    "applicationRecordId": "c0a24dc2-cfca-406b-bed9-95d2508c22e7",
    "recruiterIdentity": "phindi@dvtsoftware.com",
    "actionType": "STATUS_OVERRIDE",
    "previousStatus": "VALID",
    "newStatus": "ACCEPTED",
    "reason": null,
    "ratingValue": null,
    "actionedAt": "2026-07-17T13:23:00.286735+00:00"
  },
  {
    "id": "04b4bed0-0ec7-494e-9ae9-bd6af2ab473e",
    "applicationRecordId": "c0a24dc2-cfca-406b-bed9-95d2508c22e7",
    "recruiterIdentity": "naledi.dlamini@dvt.co.za",
    "actionType": "CLAIM",
    "previousStatus": null,
    "newStatus": null,
    "reason": null,
    "ratingValue": null,
    "actionedAt": "2026-07-17T12:38:34.871507+00:00"
  }
]
```
 
**⚠️ Scope note:** the backing repository methods are named `GetRecruiterLogsAsync` / `GetAllRecruiterLogsAsync`, which strongly suggests these read from **`RecruiterActions`**, not `AuditLogs`. v4's changelog planned `/audit` as the endpoint mapped to the `AuditLogs` table (system/service-level entries — `SourceService`, `LogLevel`, `ExceptionDetails`, used for DLQ/error visibility per `ARCHITECTURE.md`). As it stands, **`AuditLogs` doesn't appear to have any API exposure yet.** If the dashboard needs to surface processing errors or DLQ items, that's still an open gap, not just a naming mismatch.
 
---
 
## 2.10 Re-evaluate
 
### POST `/api/applications/{id}/re-evaluate`
 
**Purpose**
 
Resets the stored evaluation and re-triggers the hiring agent for this application.
 
### Data Received
 
None — `id` is the only input, via the route.
 
### Response
```json
{
  "success": true
}
```
 
### Possible Status Codes
 
* 200 OK
* 404 Not Found
**⚠️ Reliability note:** the source has inline comments from the author flagging uncertainty about whether the `NotifyHiringAgent` call in this handler currently compiles/works cleanly (visibility concerns after a rebase, left as-is pending a fix). Worth a manual smoke test before this endpoint is presented as stable in the wiki.
 
---

## 2.11 Recruiters

### GET `/api/applications/recruiter`

Returns all recruiters currently registered in the system.

### Response

```json
[
  {
    "id": "2d91ef2e-8d5f-49af-8d1b-3b0f6c8dcb9f",
    "identityId": "john.smith@dvtsoftware.com",
    "firstName": "John",
    "lastName": "Smith",
    "fullName": "John Smith",
    "email": "john.smith@dvtsoftware.com",
    "isActive": true,
    "createdAt": "2026-07-18T10:30:15Z",
    "updatedAt": "2026-07-18T10:30:15Z"
  },
  {
    "id": "8fcd9d54-74ef-4c7d-bc3d-2b7c51d3fd0e",
    "identityId": "jane.doe@dvtsoftware.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "fullName": "Jane Doe",
    "email": "jane.doe@dvtsoftware.com",
    "isActive": true,
    "createdAt": "2026-07-18T11:15:42Z",
    "updatedAt": "2026-07-18T11:15:42Z"
  }
]
```

### Possible Status Codes

- `200 OK` – Recruiters returned successfully.
- `404 Not Found` – No recruiters exist.

---

### POST `/api/applications/recruiter`

Creates a new recruiter.

### Data Received

| Field | Type | Nullable | Description |
|------|------|----------|-------------|
| `firstName` | string | No | Recruiter's first name. |
| `lastName` | string | No | Recruiter's last name. |
| `email` | string | No | Recruiter's email address. |

### Request

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@dvtsoftware.com"
}
```

### Response

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@dvtsoftware.com"
}
```

### Possible Status Codes

- `201 Created` – Recruiter created successfully.
- `400 Bad Request` – One or more required fields were missing or empty.

### Validation

The following fields are required:

- `firstName`
- `lastName`
- `email`

If any required field is omitted or empty, the API returns:

```text
Recruiter First Name, Last Name, and Email are required.
```

### Notes

- `identityId` is assigned by the identity provider (for example, Microsoft Entra ID / Azure AD) and uniquely identifies the recruiter.
- `fullName` is a computed property generated from `firstName` and `lastName`.
- Only recruiters where `isActive` is `true` participate in the round-robin assignment process.
- `createdAt` and `updatedAt` are managed by the system.
- The `Location` header in the `201 Created` response is set to:

```
/api/applications/recruiter/{email}
```

---
 
# 3. Dashboard API
 
### GET `/api/dashboard/applications`
 
**Query parameters — confirmed names (v4 only described these informally):**
 
| Query param | Type | What it is |
|---|---|---|
| `status` | string | Filter by status |
| `tier` | string | Filter by tier |
| `hardGatePassed` | bool | Filter by hard gate outcome |
| `isClaimed` | bool | Filter by claimed/unclaimed |
| `isShortlisted` | bool | Filter by shortlisted state |
| `fromDate` | datetime | Range start |
| `toDate` | datetime | Range end |
 
### Response
 
Wrapped: `{ "applications": [...] }`. **📋 TODO — paste exact card shape from Scalar** (v4's per-card field list — `applicationId`, `candidateName`, `currentStatus`, `tier`, `hardGatePassed`, `hiringAgentTotalScore`, `cvSummary`, `flags`, `candidateGitHubUrl`, `claimedByRecruiterId`, `shortlistedByRecruiterId`, `recruiterRating`, `createdAt` — is plausible but unconfirmed against this pass).
 
---
 
### GET `/api/dashboard/metrics`
 
No query params. Returns the metrics object directly (not wrapped). **📋 TODO — confirm field list still matches v4's example.**
 
---
 
# 4. Internal API *(new — not part of the recruiter-facing surface)*
 
This endpoint is called by the Python hiring-agent service, not by the frontend or a recruiter. It belongs in the wiki as a distinct "internal" section rather than under the public contract, since it likely has different auth/network assumptions.
 
### POST `/internal/evaluation`
 
**Purpose**
 
The callback the hiring agent uses to push evaluation results back into the backend once scoring completes. This is the same integration point referenced in the pipeline notes re: the `UUID`→JSON serialization fix in `send_eval` (`resume.id` needing `str()` before being sent) — this route is the receiving end of that call.
 
### Data Received — `IngestEvaluationCommand` (full schema, confirmed)
 
Content type: `application/json`.
 
| Field | Type | Notes |
|---|---|---|
| `application_id` | string | 400 if blank. **snake_case** — see naming note below. |
| `scores` | `EvaluationScoresDto` | See breakdown below. |
| `bonus_points` | `BonusPointsDto` | `{ total: number\|string, breakdown: string }` — note `breakdown` is a **plain string**, not a keyed object as the DB wiki page's example JSON implied. |
| `prompt_injection_detected` | boolean | Maps to the `deductionsJson` shape seen in the `/evaluation` GET example. |
| `prompt_injection_evidence` | string | |
| `key_strengths` | string[] | |
| `areas_for_improvement` | string[] | |
| `institution` | `InstitutionDto` \| null | See dual-casing note below. |
 
**`EvaluationScoresDto`:**
 
| Field | Type |
|---|---|
| `education` | `EducationScoreDto`: `{ track, academic_requirement_met, experience_requirement_met, score, max, evidence }` |
| `open_source` | `ScoreCategoryDto`: `{ score, max, evidence }` |
| `self_projects` | `ScoreCategoryDto` |
| `production` | `ScoreCategoryDto` |
| `technical_skills` | `ScoreCategoryDto` |
 
**⚠️ Naming convention boundary:** every field on `IngestEvaluationCommand` and its nested DTOs is **snake_case** (`application_id`, `key_strengths`, `bonus_points`, `academic_requirement_met`...), while the rest of the API surface is consistently camelCase (`recruiterIdentity`, `hardGatePassed`, etc.). This is the seam where the Python hiring-agent's output gets deserialized directly — worth documenting explicitly as an intentional exception rather than letting it look like an inconsistency bug the next person "fixes" and breaks the integration.
 
**⚠️ `InstitutionDto` has duplicate-cased fields:** both `degreeName` **and** `degree_name`, both `academicAverage` **and** `academic_average` are present on the same schema. This looks like it's tolerating inconsistent output from the LLM/Python side rather than a deliberate design — worth cleaning up to a single casing once the upstream output is stable, otherwise it's unclear which field actually gets populated in practice.
 
**⚠️ Coverage gap vs. `HiringAgentEvaluations` table:** several columns documented on the DB wiki page have **no corresponding field** in this schema — notably `AiSummary`, `GitHubProfileDataJson`, `ProjectClassificationsJson`, and (on `ApplicationRecords`) `HiringAgentExplanation`, `CvSummary`, and the overall `HiringAgentTotalScore`. Either:
- these are computed/populated from a different call this document hasn't seen yet, or
- they're currently dead columns not being written by the live pipeline.
Worth checking directly — the DB page currently reads as if `HiringAgentEvaluations` is fully populated per application, and this schema suggests otherwise for a non-trivial chunk of it.
 
### Response
 
`202 Accepted`, `Location: /internal/evaluation`.
 
.
### Possible Status Codes
 
* 202 Accepted
* 400 Bad Request
---

---
 
# 6. General Response Codes 
 
| Code | Meaning |
|---|---|
| 200 | Request completed successfully. |
| 201 | Resource created successfully. |
| 202 | Request accepted for asynchronous processing. |
| 400 | Invalid request. |
| 404 | Resource not found. |
| 409 | Duplicate application detected. |
| 500 | Internal server error. |
 
---
 
# 7. Deviations & Open Items — Needs Review
 
| # | v4 said / assumed | What's actually there | Action needed |
|---|---|---|---|
| 1 | Ingest is JSON with `EmailMessageId` as the idempotency key | Ingest is multipart/form-urlencoded at `/api/applications/ingest`; idempotency comes from an undocumented `Idempotency-Key` header | Confirm how the header value maps to `ApplicationRecords.EmailMessageId` and `UQ_EmailMessageId`; add the header as a declared OpenAPI parameter so it isn't invisible to integrators. |
| 2 | `GET /{id}` returns a lightweight pointer | Handler comment says "full application details" | Re-verify actual response size/shape before restating v4's "lightweight resource" framing as fact. |
| 3 | `/documents` returns JSON metadata (URL, filename, size, upload date) | No such route found; `/cv` and `/transcript` stream raw PDFs instead | Update contract to drop the JSON shape; document the silent seed-file fallback behavior. |
| 4 | `RecruiterActions.ActionType` = `CLAIM \| SHORTLIST \| RATING \| STATUS_OVERRIDE \| FORWARD` (per DB wiki) | API now has `accept`, `reject`, and `notes` actions with no obvious matching `ActionType` value | Reconcile the DB wiki's enum with the API surface — likely needs a migration, or these are being logged under an existing type in a way that should be documented either way. |
| 5 | Planned `/audit` maps to the `AuditLogs` table | Implemented `/logs` routes appear to read `RecruiterActions` instead | `AuditLogs` (system/service errors, DLQ visibility) has no confirmed API exposure — flag as a gap if the dashboard needs to surface processing failures. |
| 6 | — | Ingest auto-assigns a recruiter (`AssignRecruiterAsync`) at creation time, ahead of any manual claim | Confirm intended relationship between auto-assignment and the manual claim workflow — right now they read as two competing ownership mechanisms. |
| 7 | — | `POST /{id}/status` (Status Override) not found in current routes or OpenAPI paths | Confirm whether it still exists elsewhere, was replaced by `accept`/`reject`, or was dropped. |
| 8 | — | `POST /internal/evaluation` has no visible auth | Decide on a service-to-service auth mechanism before this leaves Docker-only deployment. |
| 9 | Prior pass documented a single dual-purpose `CvFile`/`TranscriptFile` field (file or URL) | OpenAPI schema shows four separate fields: `cvFile`/`cvUrl`, `transcriptFile`/`transcriptUrl` | Confirm which is actually deployed — a mismatch here means URL-based submissions could silently fail. |
| 10 | — | `/internal/evaluation`'s request schema is entirely snake_case, breaking from the camelCase used everywhere else | Document as an intentional boundary (Python hiring-agent output), not a bug to "fix" later. |
| 11 | — | `InstitutionDto` carries both `degreeName`/`degree_name` and `academicAverage`/`academic_average` | Confirm which casing is actually populated; consolidate to one. |
| 12 | DB wiki assumes `HiringAgentEvaluations` is fully populated from the evaluation pipeline | `IngestEvaluationCommand` has no field for `AiSummary`, `GitHubProfileDataJson`, `ProjectClassificationsJson`, `HiringAgentExplanation`, `CvSummary`, or the overall total score | Find out whether these come from elsewhere or are currently dead columns — affects how much to trust the DB page's "fully populated" framing. |

---
 
# 8. Version
 
**API Version:** v5 (Pass 2 — OpenAPI-reconciled)
 
Routes and request schemas above are now confirmed against the generated OpenAPI document, which is the more authoritative source than hand-read code for exact field names and paths.