# Architecture

## System context

Academic Tasks uses a React single-page application as the user interface and an authenticated serverless API for persistence and scheduled processing.

```text
Browser / installed PWA
        |
        | Cognito ID token
        v
API Gateway + Cognito authorizer
        |
        v
AWS Lambda handlers
   |            |
   v            v
DynamoDB       SNS / scheduled reminder processing
```

## Frontend responsibilities

- Render authenticated and public routes.
- Manage Cognito tokens and refresh expired sessions.
- Present tasks, modules, dashboards, calendars, and administrator tools.
- Store non-sensitive appearance preferences locally.
- Generate calendar exports entirely in the browser.
- Provide an installable PWA shell and mobile navigation.

## API responsibilities

- Enforce authenticated identity at the gateway and handler boundaries.
- Scope task and module records to the authenticated user.
- Validate request bodies and required fields.
- Compute task priority scores and dashboard aggregates.
- Maintain account, catalog, enrollment, and administrator operations.
- Process scheduled reminders.

## Data boundaries

User-scoped records use user-derived partition keys. Handlers obtain the user identifier from verified authorizer claims rather than trusting a client-supplied user ID. Administrative operations additionally check Cognito group membership.

## Availability model

The PWA caches only the application shell and static assets. API responses and authentication traffic are not cached. When offline, the interface can reopen, but server-backed task data still requires connectivity.

## Branch-specific architecture

The `dev` branch retains an experimental planning API surface. The final production source on `main` removes those routes, handlers, frontend calls, cache schemas, and documentation. See [Branch and Release Policy](Branch-and-Release-Policy).
