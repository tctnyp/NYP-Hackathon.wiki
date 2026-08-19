# Architecture

## System context

Academic Tasks uses a React single-page application as the user interface and an authenticated serverless API for persistence and scheduled processing.

```text
Browser / installed PWA
        |
        | Cognito Hosted UI + PKCE
        +------> Google
        |
        +------> Discord OIDC bridge ------> Discord OAuth 2.0
        |
        | Cognito ID token
        v
Regional API Gateway REST API + Cognito authorizer
        |
        v
AWS Lambda handlers
   |          |          |
   v          v          v
DynamoDB     SES       Textract
              ^          AnalyzeDocument (FORMS)
              |
EventBridge schedules (15-minute reminders; 1-minute Calendar reconciliation)
```

## Frontend responsibilities

- Render authenticated and public routes.
- Manage Cognito tokens, PKCE, social callback state, and refresh expired sessions.
- Present tasks, modules, dashboards, calendars, Account Settings, and administrator tools.
- Let a user submit one supported document for task-field suggestions, review the result, and explicitly apply suggestions before normal task submission.
- Store non-sensitive appearance preferences locally.
- Generate manual calendar exports entirely in the browser and present Google Calendar as the default action.
- Present server-provided Google Calendar consent/sync status without receiving provider credentials.
- Provide an installable PWA shell and mobile navigation.

## API responsibilities

- Enforce authenticated identity at the gateway and handler boundaries.
- Scope task and module records to the authenticated user.
- Validate request bodies and required fields.
- Compute task priority scores and dashboard aggregates.
- Maintain account profiles, provider links, catalog, enrollment, and administrator operations.
- Provide the narrowly-scoped Discord OIDC discovery, JWKS, authorization, token, and userinfo protocol endpoints.
- Handle separate Google Calendar consent, encrypted refresh credentials, task-stream updates, and scheduled reconciliation.
- Check due reminders every 15 minutes and send private per-user email directly through SES.
- Analyze a bounded single-page JPEG, PNG, PDF, or TIFF through the protected `POST /task-extractions` route and return deterministic suggestions without creating a task.
- Send authenticated, bounded planning requests through `POST /smart-assistant` to Gemini 3.1 Pro Preview, with ordered server-side key failover only for rate limits and no application write path.

## Data boundaries

User-scoped records use user-derived partition keys. Handlers obtain the user identifier from verified authorizer claims rather than trusting a client-supplied user ID. Administrative operations additionally check Cognito group membership.

Smart AI keys remain server-side Lambda configuration and are never part of the Vite bundle. Task context is opt-in per request and limited to incomplete-task summaries; descriptions, account details, internal IDs, completed tasks, tokens, and provider credentials are excluded. Gemini output is advisory and is not persisted or applied automatically.

Google Calendar refresh credentials are AES-256-GCM encrypted in a dedicated table and are not part of user-profile or task responses. Task DynamoDB Streams contain task images only; the Calendar worker retrieves credentials server-side and verifies event ownership markers before writes.

Document extraction bytes exist only for the synchronous request: they are not stored in S3 or DynamoDB, and Textract results become user-reviewable suggestions rather than automatic writes. Reminder destinations are resolved from the owning user's server-side profile. Direct SES delivery avoids publishing private task content to broad SNS subscribers; the legacy topic may remain only for compatibility.

## Managed-service boundaries

API Gateway is regional and uses the Cognito authorizer by default. Browser CORS preflight is unauthenticated, but CORS is not authorization; protected requests still require a valid Cognito ID token. The extraction Lambda can call only the service actions granted to the externally supplied role, including `textract:AnalyzeDocument`, while reminder delivery requires `ses:SendEmail` and a valid SES source identity.

The extraction limit is one supported page and 4 MiB of decoded bytes. That limit, synchronous processing, direct SES delivery, and separate EventBridge cadences bound storage, fanout, and routine service usage. See [AWS Service Integrations](AWS-Service-Integrations).

## Availability model

The PWA caches only the application shell and static assets. API responses and authentication traffic are not cached. When offline, the interface can reopen, but server-backed task data, email delivery, Calendar synchronization, and document extraction still require connectivity.

## Branch-specific architecture

The `dev` branch retains an experimental planning API surface. The final production source on `main` removes those recommendation routes, handlers, frontend calls, cache schemas, and documentation. The bounded Textract suggestion endpoint is part of the approved production surface and does not create tasks automatically. See [Branch and Release Policy](Branch-and-Release-Policy).
