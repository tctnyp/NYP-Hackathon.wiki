# Backend and Data Model

## Handler groups

The serverless backend is organized by capability:

- Task create, read, update, and delete handlers
- Protected task-document extraction and deterministic field suggestions
- Module management
- Dashboard aggregation
- Account profile, profile-picture, password-capability, and provider-connection operations
- Discord OpenID Connect bridge protocol endpoints
- Google Calendar consent/status endpoints and stream/scheduled synchronization worker
- Institution, school, class, and enrollment catalogs
- Administrator user management
- Post-confirmation account initialization
- Scheduled deadline/reminder checks with direct SES email delivery

`dev` additionally retains experimental planning handlers; the final production source on `main` excludes those recommendation handlers while retaining the bounded Textract extraction endpoint.

## Shared utilities

`backend/src/utils/database.js` centralizes DynamoDB document operations, IDs, timestamps, queries, scans, updates, batches, and deletes.

`backend/src/utils/response.js` centralizes response formatting, request parsing, Cognito claims, user identity, and administrator-group checks.

## Task records

Task records include identity, ownership, title, optional description/module, task type, deadline, estimated effort, grade weight, difficulty, group-work flag, status, progress, priority score, and timestamps.

User/task key structure follows this shape:

```text
PK = USER#<user-id>
SK = TASK#<task-id>
```

Secondary index attributes support deadline, module, and status access patterns.

## Module records

Modules are user-scoped and include code, name, color, timestamps, and derived task counts.

```text
PK = USER#<user-id>
SK = MODULE#<module-id>
```

## Subtasks and reminders

Subtasks are stored under their parent task key prefix. Reminder records associate a task with a reminder time, delivery mode, message, sent state, and timestamps.

EventBridge runs the deadline/reminder checker every 15 minutes. Separate system-only DynamoDB cursor records rotate fairly through bounded due-reminder and overdue-task scan pages, then wrap at the end of the table. The handler resolves the owning profile's email server-side, sends one recipient directly with SES, and marks the reminder sent only after SES accepts it. Missing/completed tasks and missing/invalid recipients receive bounded terminal skip states; an SES failure stays unsent for a later cursor cycle without starving later pages. Broad SNS fanout is not used for private task notifications; the topic resource is retained only for compatibility where present.

## Document extraction

`POST /task-extractions` is protected by the API Gateway Cognito authorizer. It accepts a single-page JPEG, PNG, PDF, or TIFF with a 4 MiB decoded-size ceiling and calls Textract synchronously using `AnalyzeDocument` with `FORMS`.

The handler uses fixed rules to turn lines and form key/value relationships into task-field suggestions. It does not store document bytes or Textract output in S3 or DynamoDB, and it does not create a task. The response returns to the authenticated browser for review; applying suggestions updates only the local draft until the user separately submits task creation.

Unsupported, malformed, oversized, or multi-page input fails without a task write. Textract service or permission failures leave manual task entry available. See [AWS Service Integrations](AWS-Service-Integrations) for service flow, SES prerequisites, execution-role permissions, and privacy/cost boundaries.

## Priority scoring

Task writes compute a deterministic priority score from deadline urgency, difficulty, grade weight, estimated effort, and progress. Dashboard handlers use task state and deadlines to derive summaries.

## Google Calendar connection records

Calendar authorization is stored separately from account identity links. The dedicated table uses Cognito `user_id` as its key and stores consent state, safe sync status, provider subject/email, timestamps, and an AES-256-GCM encrypted refresh credential. OAuth state is purpose-bound, hashed, short-lived, and consumed once. Frontend APIs never serialize encrypted credentials.

Task records carry no Google tokens or event IDs. Google event IDs are deterministic hashes and events carry private app/owner/task markers. Task table stream images drive immediate synchronization; scheduled reconciliation runs every minute and paginates tasks and managed events to repair drift and pending cleanup.

## Discord OIDC transaction records

The Discord bridge uses a dedicated pay-per-request DynamoDB table keyed by a SHA-256 token hash. Records are typed as authorization state, authorization code, or short-lived access token and carry an `expires_at` TTL. Raw state/code/access values and Discord provider tokens are not persisted. State and authorization-code records are deleted when consumed.

## Main production reduction

The final production source on `main` contains no experimental planning routes, handler bundles, frontend clients, or recommendation-cache schema. The approved Textract route is limited to transient, deterministic suggestions and has no autonomous task-write capability. This keeps the deployed surface aligned with approved behavior.
