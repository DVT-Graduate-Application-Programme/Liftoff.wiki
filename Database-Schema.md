# Database Schema — Wiki
 
**Status:** Updated for MVP Sprint (end-to-end pipeline working)
**Supersedes:** v1 draft (Azure SQL Server design)
**Source of truth:** `init.sql` + `AppDbContext.OnModelCreating`
 
---
 
## 1. Engine & Environment
 
| | v1 Draft | **Current (MVP)** |
|---|---|---|
| Engine | Azure SQL Database | **PostgreSQL** |
| Hosting | Azure App Service | **Docker container (`db` service)**, local dev via `docker-compose` |
| ID generation | `NEWID()` | `gen_random_uuid()` |
| Timestamps | `DATETIMEOFFSET` / `SYSDATETIMEOFFSET()` | `TIMESTAMPTZ` / `CURRENT_TIMESTAMP` |
| Structured data | `NVARCHAR(MAX)` holding JSON text | **native `JSONB`** (indexable, queryable, EF-mapped) |
 
 
---
 
## 2. Complete Schema DDL (PostgreSQL)
 
```sql
-- Drop tables in reverse order of foreign keys if they exist.
DROP TABLE IF EXISTS public."AuditLogs" CASCADE;
DROP TABLE IF EXISTS public."RecruiterActions" CASCADE;
DROP TABLE IF EXISTS public."HiringAgentEvaluations" CASCADE;
DROP TABLE IF EXISTS public."ApplicationRecords" CASCADE;
 
-- ==========================================
-- 1. APPLICATION RECORDS TABLE
-- ==========================================
 
CREATE TABLE public."ApplicationRecords" (
    "Id"                        UUID            NOT NULL DEFAULT gen_random_uuid(),
 
    -- Ingest fields
    "EmailMessageId"            VARCHAR(255)    NOT NULL,
    "CandidateName"             VARCHAR(255)    NULL,
    "CandidateEmail"            VARCHAR(255)    NULL,
    "CandidateGitHubUrl"        VARCHAR(2048)   NULL,
    "CvAttachmentId"            VARCHAR(2048)   NULL,
    "TranscriptAttachmentId"    VARCHAR(2048)   NULL,
 
    -- Status and tier
    -- Status: PENDING | PROCESSING | VALID | INVALID | MANUAL_REVIEW | SHORTLISTED | ERROR
    "Status"                    VARCHAR(50)     NOT NULL,
    -- Tier: STRONG | BORDERLINE | WEAK | INVALID
    "Tier"                      VARCHAR(20)     NULL,
 
    -- Hard gate screening (deterministic pass/fail)
    "HardGatePassed"            BOOLEAN         NULL,
    "HardGateReason"            VARCHAR(504)    NULL,
 
    -- Hiring Agent evaluation summary (denormalised for dashboard card performance)
    "HiringAgentTotalScore"     NUMERIC(5,2)    NULL,
    "HiringAgentExplanation"    TEXT            NULL,
    "CvSummary"                 TEXT            NULL,
    "FlagsJson"                 JSONB           NULL,
 
    -- Claim ownership (recruiter reviewing the application)
    "ClaimedByRecruiterId"      VARCHAR(255)    NULL,
    "ClaimedAt"                 TIMESTAMPTZ     NULL,
 
    -- Shortlist ownership (recruiter approving to progress)
    "ShortlistedByRecruiterId"  VARCHAR(255)    NULL,
    "ShortlistedAt"             TIMESTAMPTZ     NULL,
 
    -- Recruiter rating (denormalised; full history lives in RecruiterActions)
    "RecruiterRating"           SMALLINT        NULL CHECK ("RecruiterRating" BETWEEN 1 AND 5),
    "RecruiterRatingNote"       TEXT            NULL,
    "RatedByRecruiterId"        VARCHAR(255)    NULL,
    "RatedAt"                   TIMESTAMPTZ     NULL,
 
    "CreatedAt"                 TIMESTAMPTZ     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "UpdatedAt"                 TIMESTAMPTZ     NOT NULL DEFAULT CURRENT_TIMESTAMP,
 
    CONSTRAINT "PK_ApplicationRecords"  PRIMARY KEY ("Id"),
    CONSTRAINT "UQ_EmailMessageId"      UNIQUE ("EmailMessageId")
);
 
-- ==========================================
-- 2. HIRING AGENT EVALUATIONS TABLE
-- ==========================================
 
CREATE TABLE public."HiringAgentEvaluations" (
    "Id"                            UUID        NOT NULL DEFAULT gen_random_uuid(),
    "ApplicationRecordId"           UUID        NOT NULL,
 
    "InstitutionJson"               JSONB       NULL,   -- { name, degreeName }
    "CategoryScoresJson"            JSONB       NULL,   -- { open_source, self_projects, production, technical_skills }
    "EvidenceJson"                  JSONB       NULL,
    "BonusPointsJson"               JSONB       NULL,   -- { total, breakdown: {...} }
    "DeductionsJson"                JSONB       NULL,   -- { total, reasons: [...] }
    "KeyStrengthsJson"              JSONB       NULL,
    "AreasForImprovementJson"       JSONB       NULL,
    "GitHubProfileDataJson"         JSONB       NULL,
    "ProjectClassificationsJson"    JSONB       NULL,
    "AiSummary"                     TEXT        NULL,
 
    "ProcessedAt"                   TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
 
    CONSTRAINT "PK_HiringAgentEvaluations" PRIMARY KEY ("Id"),
    CONSTRAINT "FK_HiringAgentEvaluations_ApplicationRecords" FOREIGN KEY ("ApplicationRecordId")
        REFERENCES public."ApplicationRecords" ("Id") ON DELETE CASCADE
);
 
-- ==========================================
-- 3. RECRUITER ACTIONS TABLE
-- ==========================================
 
CREATE TABLE public."RecruiterActions" (
    "Id"                    UUID            NOT NULL DEFAULT gen_random_uuid(),
    "ApplicationRecordId"   UUID            NOT NULL,
    "RecruiterIdentity"     VARCHAR(255)    NOT NULL,
 
    -- ActionType: CLAIM | SHORTLIST | RATING | STATUS_OVERRIDE | FORWARD
    "ActionType"            VARCHAR(50)     NOT NULL,
 
    "PreviousStatus"        VARCHAR(50)     NULL,
    "NewStatus"             VARCHAR(50)     NULL,
    "Reason"                TEXT            NULL,   -- mandatory for STATUS_OVERRIDE, optional otherwise
    "RatingValue"           SMALLINT        NULL CHECK ("RatingValue" BETWEEN 1 AND 5),
 
    "ActionedAt"            TIMESTAMPTZ     NOT NULL DEFAULT CURRENT_TIMESTAMP,
 
    CONSTRAINT "PK_RecruiterActions" PRIMARY KEY ("Id"),
    CONSTRAINT "FK_RecruiterActions_ApplicationRecords" FOREIGN KEY ("ApplicationRecordId")
        REFERENCES public."ApplicationRecords" ("Id") ON DELETE CASCADE
);
 
-- ==========================================
-- 4. AUDIT LOGS TABLE
-- ==========================================
 
CREATE TABLE public."AuditLogs" (
    "Id"                    UUID            NOT NULL DEFAULT gen_random_uuid(),
    "ApplicationRecordId"   UUID            NULL,
    "SourceService"         VARCHAR(100)    NOT NULL,
    "LogLevel"              VARCHAR(20)     NOT NULL,
    "Message"               TEXT            NOT NULL,
    "ExceptionDetails"      TEXT            NULL,
    "Timestamp"             TIMESTAMPTZ     NOT NULL DEFAULT CURRENT_TIMESTAMP,
 
    CONSTRAINT "PK_AuditLogs" PRIMARY KEY ("Id"),
    CONSTRAINT "FK_AuditLogs_ApplicationRecords" FOREIGN KEY ("ApplicationRecordId")
        REFERENCES public."ApplicationRecords" ("Id") ON DELETE SET NULL
);
```
 
*Database itself (`GradRecruitmentDb`) is created via `POSTGRES_DB` in `docker-compose`, not in this script — Postgres doesn't allow `CREATE DATABASE` inside a transactional migration alongside table DDL.*
 
---
 
## 3. EF Core Mapping Notes
 
The `AppDbContext.OnModelCreating` mirrors the DDL 1:1, with a few Postgres-specific details worth calling out for anyone extending the model:
 
- All `UUID` primary keys use `HasDefaultValueSql("gen_random_uuid()")` — server-generated, not client-generated.
- Every JSON column is explicitly typed with `.HasColumnType("jsonb")`. Without this, Npgsql will default to plain `text`, which loses indexing/query capability.
- `RecruiterRating` and `RatingValue` both carry `CHECK (... BETWEEN 1 AND 5)` at the DB level — this isn't just app-layer validation.
- `AuditLogs.ApplicationRecordId` cascades as `SetNull`, everything else cascades as `Cascade`.
- **Relationship correction:** `ApplicationRecord` → `HiringAgentEvaluations` is configured as `HasOne(...).WithMany(...)`, i.e. **one-to-many**, not one-to-one. This matters — see [§7](#7-deviations-from-locked-architecture--needs-review).
---
 
## 4. Entity Relationship Diagram
 
```
                  +--------------------------------+
                  |       ApplicationRecords       |
                  +--------------------------------+
                  | PK  Id (UUID)                  |<---------------+
                  |     EmailMessageId (UQ)        |                |
                  |     CandidateName / Email      |                |
                  |     Status / Tier              |                |
                  |     HardGatePassed/Reason      |                |
                  |     HiringAgentTotalScore      |                |
                  |     FlagsJson                  |                |
                  |     Claim / Shortlist / Rating |                |
                  +--------------------------------+                |
                    /              |               \                |
         1        / 1              | 1               \ 1            | 0..*
                 /                 |                  \             |
         1..* v             1..* v             1..* v              v
  +-------------------+  +----------------------+  +--------------------+
  |  RecruiterActions |  |HiringAgentEvaluations|  |     AuditLogs      |
  +-------------------+  +----------------------+  +--------------------+
  | PK  Id            |  | PK  Id               |  | PK  Id             |
  | FK  AppRecordId   |  | FK  ApplicationRecId |  | FK  AppRecordId(N) |
  |     RecruiterId   |  |     InstitutionJson  |  |     SourceService  |
  |     ActionType    |  |     CategoryScores   |  |     LogLevel       |
  |     RatingValue   |  |     KeyStrengths     |  |     Message        |
  |     Reason        |  |     AiSummary        |  |     ExceptionDet   |
  +-------------------+  +----------------------+  +--------------------+
```
 
**Change from v1:** `ApplicationRecords ↔ HiringAgentEvaluations` is now drawn `1..*`, not `1..1`. The DbContext already models it this way — one application can accumulate multiple evaluation rows over time (e.g. reprocessing against a revised prompt).
 
---
 
## 5. Type Mapping Reference (v1 SQL Server → current Postgres)
 
| v1 (SQL Server) | Current (Postgres) |
|---|---|
| `UNIQUEIDENTIFIER` | `UUID` |
| `NVARCHAR(n)` | `VARCHAR(n)` |
| `NVARCHAR(MAX)` | `TEXT` |
| `BIT` | `BOOLEAN` |
| `DECIMAL(p,s)` | `NUMERIC(p,s)` |
| `DATETIMEOFFSET` | `TIMESTAMPTZ` |
| `NEWID()` | `gen_random_uuid()` |
| `SYSDATETIMEOFFSET()` | `CURRENT_TIMESTAMP` |
| JSON-as-`NVARCHAR(MAX)` | native `JSONB` |
 
Kept for traceability if the team ever needs to migrate back toward Azure SQL for production.
 
---
 
## 6. Design Rationale (Updated)
 
- **`FlagsJson` on `ApplicationRecords`** — denormalised array of human-readable strings (e.g. `["No GitHub found", "Manual review required"]`) so dashboard cards can render without a join into `HiringAgentEvaluations`.
- **Hard gate fields (`HardGatePassed`, `HardGateReason`)** — a deterministic pre-check distinct from the LLM score, stored directly on the parent record. Mirrors the architecture's separation of rule-based routing from AI scoring (`ARCHITECTURE.md §7`, Validity Router), just implemented one layer earlier in the pipeline.
- **Shortlist fields** — a new intermediate recruiter action (`ShortlistedByRecruiterId/At`) between "claimed" and "forwarded," tracked the same soft-label way as claiming (no lock, informational only).
- **`RecruiterRating` denormalised + full history in `RecruiterActions`** — same pattern as claim/shortlist: fast read on the parent row, append-only audit trail in the child table via `RATING` action rows carrying `RatingValue`.
- **`HiringAgentEvaluations` is one-to-many** — supports re-scoring an application without destructive overwrite, which is a prerequisite for the prompt-versioning/reprocessing behaviour the architecture describes.
---
 
## 7. Deviations from Locked Architecture — Needs Review
 
`ARCHITECTURE.md` is marked **LOCKED**, so these aren't just doc-sync notes — they're real gaps between what was approved and what's running, and should go through an architecture review or be explicitly accepted as POC-phase exceptions before production planning.
 
| # | Locked architecture says | Implementation does | Risk / action |
|---|---|---|---|
| 1 | **Azure SQL Database** (§9, Azure Services — Locked table) | **PostgreSQL**, containerized | If this is only a local-dev convenience, fine — but it needs to be an explicit decision before Bicep/Terraform is written for the Azure environment, not an accidental default. |
| 2 | Cold Storage Archive: raw CV/transcript **bytes** written to Blob Storage before processing begins (§4, Layer 3 — data loss guarantee) | `CvAttachmentId`/`TranscriptAttachmentId` store **plain public URLs** (Google Drive share links for now), no byte-level archival | This breaks the "every step can fail and be retried because raw data is always recoverable" guarantee — if the Drive link is revoked or the file moved, there's no fallback. Acceptable for POC per the planned V2 attachment endpoint, but should be tracked as a pre-go-live blocker, not forgotten. |
| 3 | Application Lifecycle (§6): `VALID → CLAIMED → FORWARDED` as explicit status transitions | `Status` enum has no `CLAIMED`/`FORWARDED` values — claiming is tracked only via `ClaimedByRecruiterId/At`; there's a new `SHORTLISTED` status not in the original lifecycle diagram at all | Claim-as-soft-label matches the architecture's intent (§6 "Claim behaviour"). `SHORTLISTED` is a genuinely new pipeline stage — confirm whether this replaces or sits before "forward," and whether `FORWARDED` should still be tracked as a status vs. only as a `RecruiterActions` row. |
| 4 | Two threshold-driven statuses only route to `VALID`/`INVALID`/`MANUAL_REVIEW` (§7) | `Tier` field (`STRONG`/`BORDERLINE`/`WEAK`/`INVALID`) added alongside `Status` | Not a conflict — this looks like an additive refinement (tier = strength within `VALID`), but worth a one-line addition to §7 of the architecture doc so it's not lost. |
 
---
 
## 8. Recommended Follow-ups
 
1. Confirm production DB engine decision (Postgres vs. Azure SQL) and update `ARCHITECTURE.md §9` accordingly — this is now the single biggest doc/reality gap.
2. Add `PromptVersion` (or similar) to `HiringAgentEvaluations` while the table is still cheap to change.
3. Document the `SHORTLISTED` status and its relationship to `CLAIMED`/`FORWARDED` in the Application Lifecycle section.
4. Decide whether the V2 Blob-based attachment retrieval is a pre-go-live requirement or a POC-acceptable gap, and record that decision explicitly rather than leaving it implicit in the attachment ID naming.
---
 
*This page reflects `init.sql` + `AppDbContext` as of the current MVP sprint. Next wiki sections to update: Pipeline/Queue, AI Layer, Dashboard.*