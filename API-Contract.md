# Graduate Recruitment Automation Tool
 
## API Contract v4
 
## Overview
 
The API provides endpoints for ingesting candidate applications, tracking processing status, retrieving Hiring Agent evaluation results, and supporting recruiter interactions. It acts as the communication layer between the frontend dashboard, background processing services, and external integrations.
 
> **Changelog from v3 (normalisation pass):** The application resource has been split into focused child resources, each mapping to a single concern/table in the `GradRecruitmentDb` schema, rather than one large flat object. `GET /api/applications/{applicationId}` is now a lightweight summary/pointer resource. Detail lives in:
> - `/applicant` — `ApplicationRecords` candidate identity fields
> - `/screening` — `ApplicationRecords` hard gate fields
> - `/evaluation` — `HiringAgentEvaluations`
> - `/ownership` — `RecruiterActions` (claim/shortlist) + the corresponding `ApplicationRecords` columns
> - `/documents` — document metadata
> - `/actions/forward` — `RecruiterActions` (email forward)
> - `/audit` — `AuditLogs`
>
> This keeps each endpoint's response shape tied 1:1 to a table (or a clear join of two closely-related ones), so adding fields to one concern doesn't ripple through unrelated ones, and the frontend can fetch only what a given UI section needs.
 
---
 
# 1. Ingest API
 
### POST `/api/applications`
 
**Purpose**
 
Creates a new application record when a candidate's CV and supporting documents are received.
 
### Data Received
 
| Field             | Type   | Required | What it is                                                    |
| ----------------- | ------ | -------- | ------------------------------------------------------------- |
| EmailMessageId    | string | Yes      | A unique email identifier used to stop duplicate submissions. |
| CandidateName     | string | No       | The candidate's full name, if available.                      |
| CandidateEmail    | string | No       | The candidate's email address, if available.                  |
| CvBlobUrl         | string | No       | The storage link to the uploaded CV file.                     |
| TranscriptBlobUrl | string | No       | The storage link to the transcript file, if available.        |
 
### Example JSON
 
```json
{
  "emailMessageId": "msg-12345",
  "candidateName": "Thabo Mokoena",
  "candidateEmail": "thabo.mokoena@email.com",
  "cvBlobUrl": "https://storageaccount.blob.core.windows.net/cvs/thabo-mokoena-cv.pdf",
  "transcriptBlobUrl": "https://storageaccount.blob.core.windows.net/transcripts/thabo-mokoena-transcript.pdf"
}
```
 
### Success Response
 
| Field         | Type   | What it is                                                                   |
| ------------- | ------ | ---------------------------------------------------------------------------- |
| ApplicationId | string | The unique ID created for the application.                                   |
| Status        | string | The current state of the application, usually `PENDING` when first received. |
| CreatedAt     | string | The date and time the application was created.                               |
 
### Example JSON
 
```json
{
  "applicationId": "b7f1d2c4-8f3a-4d2b-9f1a-2c3d4e5f6789",
  "status": "PENDING",
  "createdAt": "2025-01-15T10:30:00Z"
}
```
 
### Possible Status Codes
 
* 202 Accepted
* 400 Bad Request
* 409 Conflict (Duplicate EmailMessageId)
* 500 Internal Server Error
---
 
# 2. Application Resource
 
## 2.1 Application Summary
 
### GET `/api/applications/{applicationId}`
 
**Purpose**
 
Returns a lightweight pointer/summary for an application — just enough to identify it and route to the right child resource. Detail lives in the children below.
 
### Data Returned
 
| Field         | Type   | What it is                                                                           |
| ------------- | ------ | ------------------------------------------------------------------------------------- |
| ApplicationId | string | The unique ID of the application.                                                     |
| CurrentStatus | string | `PENDING`, `PROCESSING`, `VALID`, `INVALID`, `MANUAL_REVIEW`, `SHORTLISTED`, `ERROR`. |
| Tier          | string | Derived display tier: `STRONG`, `BORDERLINE`, `WEAK`, or `INVALID`.                   |
| CreatedAt     | string | When the application was first created.                                               |
| UpdatedAt     | string | When the application was last updated.                                                |
 
### Example JSON
 
```json
{
  "applicationId": "b7f1d2c4-8f3a-4d2b-9f1a-2c3d4e5f6789",
  "currentStatus": "PROCESSING",
  "tier": "STRONG",
  "createdAt": "2025-01-15T10:30:00Z",
  "updatedAt": "2025-01-15T10:45:00Z"
}
```
 
### Possible Status Codes
 
* 200 OK
* 404 Not Found
---
 
## 2.2 Applicant
 
### GET `/api/applications/{applicationId}/applicant`
 
**Purpose**
 
Returns the candidate's identity information — the basics for the top of the dashboard card.
 
### Data Returned
 
| Field              | Type   | What it is                                                          |
| ------------------ | ------ | --------------------------------------------------------------------- |
| CandidateName      | string | The candidate's full name.                                            |
| CandidateEmail     | string | The candidate's email address.                                        |
| CandidateGitHubUrl | string | The candidate's GitHub profile link, extracted or cross-referenced.   |
 
### Example JSON
 
```json
{
  "candidateName": "Thabo Mokoena",
  "candidateEmail": "thabo.mokoena@email.com",
  "candidateGitHubUrl": "https://github.com/thabo-mokoena"
}
```
 
### Possible Status Codes
 
* 200 OK
* 404 Not Found
---
 
## 2.3 Screening (Hard Gate)
 
### GET `/api/applications/{applicationId}/screening`
 
**Purpose**
 
Returns the deterministic hard gate screening result for an application.
 
### Data Returned
 
| Field          | Type    | What it is                                                         |
| -------------- | ------- | ------------------------------------------------------------------- |
| HardGatePassed | boolean | Whether the application passed the basic, deterministic screening. |
| HardGateReason | string  | The reason given for the hard gate outcome, if any.                |
 
### Example JSON
 
```json
{
  "hardGatePassed": true,
  "hardGateReason": null
}
```
 
### Possible Status Codes
 
* 200 OK
* 404 Not Found
---
 
## 2.4 Evaluation (Hiring Agent)
 
### GET `/api/applications/{applicationId}/evaluation`
 
**Purpose**
 
Returns the detailed Hiring Agent evaluation breakdown for an application, including scoring per category with supporting evidence, bonus points, deductions, and key takeaways.
 
### Data Returned
 
| Field                          | Type   | What it is                                                                                                                         |
| ------------------------------ | ------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| Institution                    | object | `{ name, degreeName }` — the institution name and degree the candidate is studying or has completed.                                |
| Scores                         | object | Per-category score objects, each containing `score`, `max`, and `evidence`. Categories: `open_source`, `self_projects`, `production`, `technical_skills`. |
| BonusPoints                    | object | `{ total, breakdown }` — total bonus points awarded and a keyed breakdown of individual bonus reasons (e.g. `linkedin_profile`, `technical_communication`). |
| Deductions                     | object | `{ total, reasons }` — total deduction points and an array of reason strings for any penalties applied.                            |
| KeyStrengths                   | array  | Human-readable strings summarising the candidate's standout positives, for display on the evaluation card.                         |
| AreasForImprovement            | array  | Human-readable strings identifying gaps or recommendations for the candidate.                                                       |
 
### Example JSON
 
```json
{
  "institution": {
    "name": "University of South Africa",
    "degreeName": "BSc Information Technology"
  },
  "scores": {
    "open_source": {
      "score": 10,
      "max": 35,
      "evidence": "The GitHub data shows only personal repositories (7 total) with no evidence of contributions to other people's projects or community involvement. This limits the score significantly."
    },
    "self_projects": {
      "score": 24,
      "max": 30,
      "evidence": "Three distinct and highly complex self-initiated projects:\n\n1. ElevatorSim (SOLID principles, TDD, Clean Architecture)\n2. Reactive Music Discovery Feature Set (Angular Signals, API integration, peer review workflow simulation)\n3. Parallel Algorithm Replication & Forensic Sentiment Analysis (advanced algorithms, system forensics, data mining)\n\nThe complexity and real-world architectural focus are exceptional."
    },
    "production": {
      "score": 18,
      "max": 25,
      "evidence": "Software Developer Intern at DVT. Experience in an agile team delivering enterprise software using .NET Core. Key achievements include participating in technical code reviews, gaining exposure to CI/CD pipelines, and working with scaled delivery practices."
    },
    "technical_skills": {
      "score": 9,
      "max": 10,
      "evidence": "Demonstrated breadth across multiple modern stacks:\n\n- Backend: .NET Core, C#, Web API\n- Frontend: Angular 21, React, TypeScript\n- Testing: xUnit, Moq, TDD\n- Algorithms & Forensics: Python, Autopsy\n\nStrong emphasis on SOLID principles and software architecture."
    }
  },
  "bonus_points": {
    "total": 3,
    "breakdown": {
      "linkedin_profile": 1,
      "technical_communication": 2
    }
  },
  "deductions": {
    "total": 0,
    "reasons": [] //flags
  },
  "key_strengths": [
    "Deep understanding of software architecture principles (SOLID, Clean Architecture)",
    "Proven ability to build complex full-stack applications demonstrating high technical proficiency",
    "Experience in enterprise development environments and agile methodologies",
    "Strong commitment to quality assurance through Test-Driven Development (TDD) and code reviews"
  ],
  "areas_for_improvement": [
    "Contribute to established open-source projects to demonstrate community involvement.",
    "Provide live demos or deployed versions of self-projects where possible.",
    "Expand professional experience beyond internships to demonstrate sustained industry impact."
  ]
}
```
 
### Possible Status Codes
 
* 200 OK
* 404 Not Found
---
 
## 2.5 Documents
 
### GET `/api/applications/{applicationId}/documents`
 
**Purpose**
 
Returns document metadata for populating the Document Viewer, alongside the blob URLs captured at ingest.
 
### Data Returned
 
| Field              | Type   | What it is                                                              |
| ------------------ | ------ | ----------------------------------------------------------------------- |
| CvDocument         | object | `{ url, filename, uploadedDate, sizeKb }` for the CV file.              |
| TranscriptDocument | object | `{ url, filename, uploadedDate, sizeKb }` for the transcript, if available. |
 
### Example JSON
 
```json
{
  "cvDocument": {
    "url": "https://storageaccount.blob.core.windows.net/cvs/thabo-mokoena-cv.pdf",
    "filename": "thabo-mokoena-cv.pdf",
    "uploadedDate": "2025-01-15T10:30:00Z",
    "sizeKb": 1200
  },
  "transcriptDocument": {
    "url": "https://storageaccount.blob.core.windows.net/transcripts/thabo-mokoena-transcript.pdf",
    "filename": "thabo-mokoena-transcript.pdf",
    "uploadedDate": "2025-01-15T10:30:00Z",
    "sizeKb": 800
  }
}
```
 
> **Open question for backend:** the current `ApplicationRecords` schema stores only the blob URL, not filename/upload date/size. These need to either be parsed at request time or captured as new columns at ingest.
 
### Possible Status Codes
 
* 200 OK
* 404 Not Found
---
 
## 2.6 Ownership (Claim, Shortlist & Rate)

### GET `/api/applications/{applicationId}/ownership`

**Purpose**

Returns who currently claims, has shortlisted, and/or has rated the application — the three distinct recruiter-relationship concepts, all sourced from `RecruiterActions` joined onto `ApplicationRecords`.

### Data Returned

| Field | Type | What it is |
|---|---|---|
| ClaimedByRecruiterId | string | The recruiter who claimed the application, if any. |
| ClaimedAt | string | The time the application was claimed, if claimed. |
| ShortlistedByRecruiterId | string | The recruiter who shortlisted the application, if any. |
| ShortlistedAt | string | The time the application was shortlisted, if applicable. |
| RecruiterRating | integer (1–5) or null | The star rating a recruiter gave this application, if any. |
| RecruiterRatingNote | string or null | Optional free-text note attached to the rating, if provided. |
| RatedByRecruiterId | string or null | The recruiter who submitted the rating, if any. |
| RatedAt | string or null | The time the rating was submitted, if any. |

### Example JSON

```json
{
  "claimedByRecruiterId": "recruiter1@company.com",
  "claimedAt": "2025-01-15T11:00:00Z",
  "shortlistedByRecruiterId": null,
  "shortlistedAt": null,
  "recruiterRating": 4,
  "recruiterRatingNote": "Solid candidate, worth a second look.",
  "ratedByRecruiterId": "recruiter1@company.com",
  "ratedAt": "2025-01-15T11:20:00Z"
}
```

### Possible Status Codes

- 200 OK
- 404 Not Found

---
 
### POST `/api/applications/{applicationId}/ownership/claim`

**Purpose**

Allows a recruiter to claim ownership of an application — i.e. "I'm reviewing this." Distinct from shortlisting. Logged as `RecruiterActions.ActionType = CLAIM`.

### Data Received

| Field | Type | Required | What it is |
|---|---|---|---|
| RecruiterIdentity | string | Yes | The recruiter's identity, resolved via Microsoft Entra ID. |

### Example JSON

```json
{
  "recruiterIdentity": "recruiter1@company.com"
}
```

### Response Data

| Field | Type | What it is |
|---|---|---|
| ClaimedByRecruiterId | string | The recruiter who claimed the application. |
| ClaimedAt | string | The time the application was claimed. |

### Example JSON

```json
{
  "claimedByRecruiterId": "recruiter1@company.com",
  "claimedAt": "2025-01-15T11:00:00Z"
}
```

### Possible Status Codes

- 200 OK
- 400 Bad Request
- 404 Not Found

---

### POST `/api/applications/{applicationId}/ownership/shortlist`

**Purpose**

Allows a recruiter to shortlist an application — i.e. "approved to progress." Distinct from claiming: a recruiter can claim a card to review it without shortlisting it. Logged as `RecruiterActions.ActionType = SHORTLIST`, and sets `CurrentStatus` to `SHORTLISTED`.

### Data Received

| Field | Type | Required | What it is |
|---|---|---|---|
| RecruiterIdentity | string | Yes | The recruiter shortlisting the application. |
| Reason | string | No | Optional note on why the candidate was shortlisted. |

### Example JSON

```json
{
  "recruiterIdentity": "recruiter1@company.com",
  "reason": "Strong programming marks, active GitHub, good culture fit."
}
```

### Response Data

| Field | Type | What it is |
|---|---|---|
| ShortlistedByRecruiterId | string | The recruiter who shortlisted the application. |
| ShortlistedAt | string | The time the application was shortlisted. |
| UpdatedStatus | string | Will be `SHORTLISTED`. |

### Example JSON

```json
{
  "shortlistedByRecruiterId": "recruiter1@company.com",
  "shortlistedAt": "2025-01-15T11:15:00Z",
  "updatedStatus": "SHORTLISTED"
}
```

> **Open question for product:** confirm claim and shortlist should remain two separate actions, as modelled here, rather than "claim" doubling as the shortlist mechanism.

### Possible Status Codes

- 200 OK
- 400 Bad Request
- 404 Not Found

---

### POST `/api/applications/{applicationId}/ownership/rate`

**Purpose**

Allows a recruiter to submit or update a 1–5 star rating on an application. Submitting a second rating overwrites the previous one — the `RecruiterActions` row for `RATING` on this application is upserted, not appended. Logged as `RecruiterActions.ActionType = RATING`.

### Data Received

| Field | Type | Required | What it is |
|---|---|---|---|
| RecruiterIdentity | string | Yes | The recruiter submitting the rating, resolved via Microsoft Entra ID. |
| Rating | integer (1–5) | Yes | The star rating. Must be between 1 and 5 inclusive. |
| Note | string | No | Optional free-text note to accompany the rating. |

### Example JSON

```json
{
  "recruiterIdentity": "recruiter1@company.com",
  "rating": 4,
  "note": "Solid candidate, worth a second look."
}
```

### Response Data

| Field | Type | What it is |
|---|---|---|
| RecruiterRating | integer | The rating that was saved. |
| RecruiterRatingNote | string or null | The note that was saved, if provided. |
| RatedByRecruiterId | string | The recruiter who submitted the rating. |
| RatedAt | string | When the rating was submitted. |

### Example JSON

```json
{
  "recruiterRating": 4,
  "recruiterRatingNote": "Solid candidate, worth a second look.",
  "ratedByRecruiterId": "recruiter1@company.com",
  "ratedAt": "2025-01-15T11:20:00Z"
}
```

> **Open question for backend:** confirm whether the previous rating value should be preserved in `AuditLogs` before being overwritten on re-rate, to maintain a full history of rating changes.

### Possible Status Codes

- 200 OK (re-rating an existing rating)
- 201 Created (first rating submitted)
- 400 Bad Request (rating outside 1–5 range)
- 404 Not Found

---

## 2.7 Status Override

### POST `/api/applications/{applicationId}/status`

**Purpose**

Updates the application's status for any transition not covered by Claim or Shortlist (e.g. moving to `MANUAL_REVIEW` or `INVALID`). Logged as `RecruiterActions.ActionType = STATUS_OVERRIDE`, capturing the previous and new status. (Status itself lives on `ApplicationRecords` and is reflected in the Application Summary at `GET /api/applications/{applicationId}`.)

### Data Received

| Field | Type | Required | What it is |
|---|---|---|---|
| NewStatus | string | Yes | The new status to set on the application. |
| Reason | string | Yes | The justification for the change. Mandatory for overrides. |
| RecruiterIdentity | string | Yes | The recruiter making the change. |

### Example JSON

```json
{
  "newStatus": "MANUAL_REVIEW",
  "reason": "Candidate has strong potential but needs human review.",
  "recruiterIdentity": "recruiter1@company.com"
}
```

### Response Data

| Field | Type | What it is |
|---|---|---|
| PreviousStatus | string | The application status before the update. |
| UpdatedStatus | string | The new application status after the update. |
| UpdatedAt | string | The time the status was changed. |

### Example JSON

```json
{
  "previousStatus": "PROCESSING",
  "updatedStatus": "MANUAL_REVIEW",
  "updatedAt": "2025-01-15T11:05:00Z"
}
```

### Possible Status Codes

- 200 OK
- 400 Bad Request
- 404 Not Found

---

# 3. Dashboard API

These remain aggregate, cross-application views — they don't belong under a single `{applicationId}`, since they summarise across many records.

### GET `/api/dashboard/applications`

**Purpose**

Returns a denormalised card-level view of applications for the dashboard list, combining the fields a recruiter needs to see at a glance (so the frontend isn't forced to call every child endpoint per card in a list view).

### Optional Filters

| Filter | What it is |
|---|---|
| Status | Show only applications with a specific status. |
| Tier | Show only applications with a specific tier. |
| Hard Gate Passed | Show only applications that passed or failed the basic screening. |
| Claimed / Unclaimed | Show only applications that have or have not been claimed. |
| Shortlisted | Show only applications that have or have not been shortlisted. |
| Date Range | Show applications created within a specific time period. |

### Data Returned

| Field | Type | What it is |
|---|---|---|
| ApplicationId | string | The unique ID of the application. |
| CandidateName | string | The candidate's full name. |
| CurrentStatus | string | The current application status. |
| Tier | string | Derived display tier. |
| HardGatePassed | boolean | Whether the application passed the basic screening. |
| HiringAgentTotalScore | number | The overall score computed by the Hiring Agent. |
| CvSummary | string | Short card-display summary. |
| Flags | array | Human-readable flag strings for display as pills. |
| CandidateGitHubUrl | string | The candidate's GitHub profile link, if found. |
| ClaimedByRecruiterId | string | The recruiter who claimed the application, if any. |
| ShortlistedByRecruiterId | string | The recruiter who shortlisted the application, if any. |
| RecruiterRating | integer (1–5) or null | The recruiter's star rating for this application, if one has been given. |
| CreatedAt | string | When the application was created. |

### Example JSON

```json
{
  "applications": [
    {
      "applicationId": "b7f1d2c4-8f3a-4d2b-9f1a-2c3d4e5f6789",
      "candidateName": "Thabo Mokoena",
      "currentStatus": "PROCESSING",
      "tier": "STRONG",
      "hardGatePassed": true,
      "hiringAgentTotalScore": 4.2,
      "cvSummary": "Strong technical candidate with consistent academic performance and an active GitHub history.",
      "flags": ["No GitHub found"],
      "candidateGitHubUrl": "https://github.com/thabo-mokoena",
      "claimedByRecruiterId": "recruiter1@company.com",
      "shortlistedByRecruiterId": null,
      "recruiterRating": 4,
      "createdAt": "2025-01-15T10:30:00Z"
    }
  ]
}
```

---

### GET `/api/dashboard/metrics`

**Purpose**

Returns summary metrics for dashboard visualisations.

### Data Returned

| Field | Type | What it is |
|---|---|---|
| TotalApplications | number | The total number of applications received. |
| PendingApplications | number | Applications waiting to be processed. |
| ProcessingApplications | number | Applications currently being processed. |
| ValidApplications | number | Applications that passed screening. |
| InvalidApplications | number | Applications that failed screening. |
| ManualReviewApplications | number | Applications needing human review. |
| ShortlistedApplications | number | Applications that have been shortlisted. |
| ErrorApplications | number | Applications that failed because of an error. |

### Example JSON

```json
{
  "totalApplications": 120,
  "pendingApplications": 15,
  "processingApplications": 20,
  "validApplications": 60,
  "invalidApplications": 10,
  "manualReviewApplications": 12,
  "shortlistedApplications": 8,
  "errorApplications": 3
}
```

---

# General Response Codes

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

# Version

**API Version:** v4

This version normalises the single-application resource into focused child resources (`applicant`, `screening`, `evaluation`, `documents`, `ownership`, `status`, `actions/forward`, `audit`), each mapping cleanly to a table or a tight join in `GradRecruitmentDb`, replacing the single flat status object from v3. Dashboard endpoints remain intentionally denormalised aggregate views, since list screens need many fields per row without N child-resource calls. Settings/email-template/threshold endpoints remain proposed shapes only, pending confirmation of ownership. Future versions may introduce additional endpoints and response fields while maintaining backward compatibility where possible.