# Recruiter dashboard authentication - Microsoft Entra ID via Auth.js

Recruiters log in using their existing DVT M365 account. No new accounts, no separate password - we just ask Microsoft to confirm who they are.

## How it works

1. Recruiter clicks **Sign in** on the dashboard
2. Auth.js redirects them to Microsoft's login page
3. They sign in with their normal DVT work credentials
4. Microsoft sends back proof of identity (an authorization code)
5. Auth.js exchanges that for tokens and creates a session
6. The dashboard checks for a valid session before allowing access to `/dashboard/*`
7. The session's access token is attached to calls made to the .NET API

## Steps - Entra ID App Registration

1. Azure Portal → Microsoft Entra ID → App registrations → New registration
1. Name: e.g. DVT-GradTool-Dashboard-Dev
1. Supported account types: single tenant (DVT org only) - required for POPIA + the zero-new-account success criterion
1. Redirect URI (Web): http://localhost:3000/api/auth/callback/microsoft-entra-id for dev
1. Certificates & secrets → new client secret → copy the value immediately (hidden after leaving the page)
1. Note: Application (client) ID, Directory (tenant) ID
1. API permissions → Microsoft Graph → Delegated → openid, profile, email, User.Read → Grant admin consent (admin)

## Idea for how it might flow:
<img width="581" height="604" alt="image" src="https://github.com/user-attachments/assets/759d58ab-5daa-4031-a8ec-af0a3ddcbc52" />

## Why single-tenant

The app registration is locked to **DVT's directory only**. Anyone outside DVT, even with a valid Microsoft account, is rejected at the Microsoft login step - they never reach our app. This matches the BRD requirement that only existing DVT M365 accounts can access the dashboard, and keeps the authentication boundary as narrow as possible for POPIA compliance.

## Key files

| File | Purpose |
|---|---|
| `auth.config.ts` | Shared config - login page, route authorization logic |
| `auth.ts` | Provider setup, session/token callbacks |
| `app/api/auth/[...nextauth]/route.ts` | Auth.js route handler |
| `proxy.ts` (Next 16+) / `middleware.ts` | Protects `/dashboard/*` routes |

## Environment variables

```
AUTH_MICROSOFT_ENTRA_ID_ID=<application client id>
AUTH_MICROSOFT_ENTRA_ID_SECRET=<client secret value>
AUTH_MICROSOFT_ENTRA_ID_ISSUER=https://login.microsoftonline.com/<tenant id>/v2.0
AUTH_SECRET=<generate via npx auth secret>
```

These values come from the Entra ID App Registration (Azure Portal). Never commit `.env.local` - request the dev values from whoever owns the App Registration (mentor/BE lead).

## Open items

- **Token flow to the .NET API** - not yet decided whether the .NET API validates the Entra ID access token directly, or needs a separate backend-for-frontend exchange. To be confirmed in architecture review.
- **Issuer string must match exactly** - a mistyped issuer throws a hard-to-diagnose "invalid issuer" error on callback. First thing to check if login breaks.

## Resources

- [Auth.js - Microsoft Entra ID provider docs](https://authjs.dev/getting-started/providers/microsoft-entra-id)
- [HackerNoon — How to Configure Microsoft Entra ID as a Login Provider in Next.js](https://hackernoon.com/how-to-configure-microsoft-entra-id-as-a-login-provider-in-your-nextjs-app)