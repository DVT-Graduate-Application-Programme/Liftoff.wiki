# Intern Recruitment Workflow — Team Wiki

Centralised knowledge base for the Intern Recruitment Workflow system. This is the starting point for anyone on the project, regardless of team.

## What This Project Is

An automation and AI-filtering layer inserted between the existing application email server and the recruiter's inbox. It screens, scores, and routes intern applications so recruiters only spend time on candidates worth reviewing. The system does not change where applications come from or where recruiters receive them — it only changes what happens in between.

**Current phase:** POC. Architecture is locked — see the Backend section below for details.

---

## Find Your Team

| Team | Status | Wiki Section |
|---|---|---|
| Backend | Active | [[Architecture]] · [[AI Layer]] · [[Azure and Infrastructure]] · [[Database Schema]] · [[API Contract]] |
| Frontend | Active | [[Wireframes]] · [[Deployment]] · [[Testing]] |
| R&D | Not yet started | _Section will be added once R&D work begins_ |

If you're starting a new team section, follow the same pattern as Backend: one page per major topic, linked from this table, with your own `_Sidebar` entries grouped under your team's heading.

---

## Backend — Quick Links

| Topic | What's there |
|---|---|
| [[Architecture]] | System boundaries, component responsibilities, data flow, diagrams |
| [[AI Layer]] | Prompt design, scoring logic, provider abstraction |
| [[Azure and Infrastructure]] | Azure services, environments, IaC, deployment |
| [[Database Schema]] | Tables, relationships, status lifecycle, retention |
| [[API Contract]] | Endpoints, request/response contracts |

---

## Frontend — Quick Links

| Topic | What's there |
|---|---|
| [[Wireframes]] | Google Stitch wireframes |
| [[Deployment]] | Deployment strategy and release process |
| [[Microsoft Entra Authentication]] | Configuration steps for the microsoft entra authentication |
| [[Mock API]] | Mock Data for the Graduate Recruitment Automation Tool |
| [[Testing]] | Testing approach, automated testing and quality assurance practices |

---

## Conventions for This Wiki

Every page should state who owns it and when it was last reviewed — staleness is the main risk on a wiki, not lack of content.

New pages should be added to `_Sidebar` under the correct team heading so they're discoverable without needing this Home page.

If a page gets long enough to need sub-pages (this tends to happen first with Database Schema and API Contract), link the sub-page from the parent rather than duplicating content across both.