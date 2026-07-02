# Mock API - Quick Reference

Mock backend for the Graduate Recruitment Automation Tool, built as Next.js route handlers. Lets frontend/Postman work happen before the real backend exists.

## Running it

cd Liftoff/frontend
npm run dev


API is served at `http://localhost:3000/api`. Data lives in memory (`_lib/mockData.ts`) and resets whenever the dev server restarts.

## Postman

Import `GraduationApplicationAuto.postman_collection.json`. Collection variable `baseUrl` must be `http://localhost:3000/api` — if you have a Postman **Environment** active, check it doesn't override `baseUrl` without the `/api` suffix (requests will 404 if it does).

## Endpoints

### Applications
| Method | Endpoint | What it does |
|---|---|---|
| POST | `/applications` | Creates a new application from an email. Body: `{ emailMessageId }`. Returns 202 + new `applicationId`. Duplicate `emailMessageId` → 409. Missing field → 400. |
| GET | `/applications/{id}` | Returns the full application summary (status, tier, timestamps). |
| GET | `/applications/{id}/applicant` | Returns the candidate's name, email, GitHub URL. |
| GET | `/applications/{id}/documents` | Returns CV and transcript document metadata. |
| GET | `/applications/{id}/evaluation` | Returns the Hiring Agent's scoring breakdown. 404 if not evaluated yet. |
| GET | `/applications/{id}/screening` | Returns hard-gate screening result and reason. |
| POST | `/applications/{id}/status` | Manually overrides the application's status. Body: `{ newStatus, reason, recruiterIdentity }`. |

### Ownership
| Method | Endpoint | What it does |
|---|---|---|
| GET | `/applications/{id}/ownership` | Returns who claimed/shortlisted the application, and when. |
| POST | `/applications/{id}/ownership/claim` | Assigns a recruiter as the owner. Body: `{ recruiterIdentity }`. |
| POST | `/applications/{id}/ownership/shortlist` | Shortlists the application and sets status to `SHORTLISTED`. Body: `{ recruiterIdentity }`. |

### Dashboard
| Method | Endpoint | What it does |
|---|---|---|
| GET | `/dashboard/metrics` | Returns aggregate stats for the dashboard. |
| GET | `/dashboard/applications` | Returns the full list of applications (for the dashboard table). |

## Test IDs

| ID | Scenario |
|---|---|
| `b7f1d2c4-8f3a-4d2b-9f1a-2c3d4e5f6789` | STRONG, PROCESSING, fully populated — default happy path |
| `3a2b1c9d-6e5f-4a3b-8c2d-1e2f3a4b5c6d` | BORDERLINE, valid |
| `5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b` | WEAK, valid |
| `9c8d7e6f-5a4b-4c3d-9e2f-1a2b3c4d5e6f` | INVALID, hard gate failed, no evaluation |
| `2b3c4d5e-6f7a-4b8c-9d0e-1f2a3b4c5d6e` | VALID but sparse (no transcript/GitHub) |
| `7f8e9d0c-1b2a-4c3d-8e9f-0a1b2c3d4e5f` | SHORTLISTED, fully populated |
| `c1a1c1a1-0000-0000-0000-000000000000` | PENDING, nothing processed yet |
| `00000000-0000-0000-0000-000000000000` | Always 404 |
| `11111111-1111-1111-1111-111111111111` | Always 500 |

## Gotchas

- dynamic route handlers must `await params` before reading `applicationId`, e.g. `const { applicationId } = await params;`. Skipping this fails silently and returns Next's HTML 404 page instead of our JSON.
- If an endpoint returns HTML instead of JSON, it's either this, or a wrong path/missing `/api` prefix.

## Importing the Collection

1. Open Postman and click **Import** (top-left).
2. Select `GraduationApplicationAuto.postman_collection.json` from `Liftoff/frontend/src/app/api/`.
3. Once imported, confirm the collection variable `baseUrl` is set to `http://localhost:3000/api` (Collection → Variables tab) — and make sure no active Environment overrides it.
4. Run `npm run dev` in `Liftoff/frontend` so the mock server is up, then send any request in the collection to confirm it's working.

## Postman Collection to download
[GraduationApplicationAuto - Mock API.postman_collection.json](https://github.com/user-attachments/files/29584724/GraduationApplicationAuto.-.Mock.API.postman_collection.json)

