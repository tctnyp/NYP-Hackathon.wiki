# AWS Service Integrations

Academic Tasks uses a small set of managed AWS services behind authenticated application flows. This page describes the public behavior and security boundary without publishing account identifiers, credentials, deployment values, or private hosting procedures.

## Service map

```text
Browser / installed PWA
  | Cognito ID token in Authorization: Bearer <token>
  v
Regional API Gateway REST API + Cognito authorizer
  |                         |
  | protected JSON routes   | POST /task-extractions
  v                         v
Lambda handlers          extraction Lambda
  |                         |
  v                         v
DynamoDB                 Textract AnalyzeDocument (FORMS)

EventBridge -- every 15 minutes --> reminder Lambda --> SES --> one user's email
EventBridge -- every 1 minute  --> Calendar worker --> Google Calendar reconciliation
```

## EventBridge schedules

EventBridge invokes the reminder checker on `rate(15 minutes)`. The task table contains reminders, tasks, and other entities, so the handler does not assume that every due item fits in one DynamoDB scan. It maintains separate system-only cursors for due reminders and overdue-task checks. Each invocation evaluates one bounded page per phase, persists the next key, and wraps to the first page at the end. This prevents one invalid or repeatedly failing reminder from starving records in later table segments.

Eligible reminders resolve their task and recipient from server-side records, send one email, and are marked sent only after SES accepts the request. Permanently ineligible records—missing/completed tasks or missing/invalid recipients—are marked with a bounded terminal skip reason so they do not block future cycles. A per-reminder SES error remains unsent for retry after the fair cursor returns to that segment; other reminders and later pages continue independently.

The schedule is a recurring check rather than an exact-delivery guarantee: a reminder may arrive after its nominal time because of the 15-minute window, cursor rotation, Lambda/service delay, throttling, or a prior failure. Top-level configuration, scan, and DynamoDB failures reject the Lambda invocation so asynchronous Lambda retry behavior can apply; cursor-persistence failure also rejects rather than silently losing progress. Logs and invocation results retain only bounded error categories, not recipient addresses or raw provider diagnostics.

A separate existing `rate(1 minute)` EventBridge rule invokes Google Calendar reconciliation. That worker repairs app-managed Calendar events and pending cleanup in bounded increments; it is not part of reminder delivery. DynamoDB Streams still provide immediate Calendar task-change signals, while the one-minute run repairs drift and retries durable work.

## SES reminder delivery

Reminder email is sent with Amazon SES directly to the email address on the owning user's server-side profile. Direct `SendEmail` calls preserve the one-user/one-message privacy boundary and make success or failure attributable to that reminder.

Broad SNS topic fanout is not used for private user notifications. A shared topic could deliver one user's task title, deadline, or message to unrelated subscribers and does not make the intended recipient the delivery boundary. The existing reminder SNS topic may remain in the infrastructure for compatibility with older deployments and outputs, but it is not the private reminder transport.

SES delivery requires a verified source email or domain identity in the deployment Region. While the SES account is in sandbox mode, destination addresses must also satisfy SES sandbox verification rules; production access is required before sending to arbitrary registered users. The externally supplied Lambda execution role must allow `ses:SendEmail`, scoped to the approved SES identity where the environment permits resource scoping.

Delivery failures do not expose provider diagnostics to other users. Email content is generated from the user's own task/profile records, and addresses are resolved server-side rather than accepted from an EventBridge payload or another client.

## Regional API Gateway and Cognito

The application API is a regional API Gateway REST API. Cognito is the default authorizer for application routes, including task, module, dashboard, account, enrollment/catalog, Calendar, administration, and `POST /task-extractions` routes. The narrowly scoped `/oidc/discord/*` protocol endpoints are the explicit public exceptions because Cognito and signed-out browsers must call them during federation.

The browser obtains Cognito tokens through local authentication or the Hosted UI authorization-code flow with PKCE. It keeps the session in browser session storage and sends the Cognito **ID token** as `Authorization: Bearer <token>`. API Gateway validates the token before invoking protected Lambdas; handlers then derive the user ID from verified authorizer claims, never from a client-supplied owner field. On a `401`, the frontend coordinates one refresh attempt, retries with the new ID token, and clears the session if refresh fails.

API CORS permits the documented methods plus `OPTIONS`, the `Content-Type` and `Authorization` headers, and currently returns `Access-Control-Allow-Origin: *`. Preflight is not assigned the Cognito authorizer so a browser can perform CORS negotiation. The wildcard lets browser origins read a response only when the request otherwise succeeds; it does not bypass authentication, and every protected request still requires a valid Cognito token. Raw document bytes are carried inside the authenticated extraction request and are not exposed through a public upload URL.

## Textract task suggestions

`POST /task-extractions` is a protected suggestion endpoint. It accepts one decoded, single-page document of at most **4 MiB** in one of these application-supported formats:

- JPEG (`image/jpeg`);
- PNG (`image/png`);
- PDF (`application/pdf`); or
- TIFF (`image/tiff`).

The endpoint validates the declared type, encoded input, decoded size, and supported document shape. It calls Textract synchronously with `AnalyzeDocument` and the `FORMS` feature, then converts returned lines and form key/value relationships into deterministic task-form suggestions. The mapping uses fixed normalization and selection rules; it is not a generative recommendation step.

The uploaded document is held only for the request. The application does not put it in S3, create an upload bucket/object, persist document bytes in DynamoDB, or retain a document library. Textract receives the in-memory bytes for that synchronous call. Normal service logging must avoid raw bytes and extracted document text.

Textract returns suggestions only. The user reviews them in the task form and explicitly chooses whether to apply them to the draft. Applying suggestions changes the browser draft; the user must still submit the normal task-creation request. Extraction never creates, updates, or schedules a task automatically.

Malformed base64, unsupported media, an oversized file, or a document that is not single-page is rejected without calling task creation. Authentication failures are rejected at API Gateway. Textract throttling, access denial, or service errors return an extraction failure and leave the task form available for manual entry; there is no partial task record to roll back. The externally supplied Lambda execution role must allow `textract:AnalyzeDocument`; this action generally uses `Resource: *` because synchronous byte analysis does not target an application-owned Textract resource.

## Gemini Smart AI boundary

`POST /smart-assistant` is a Cognito-protected Lambda route. Gemini credentials are supplied through three `NoEcho` deployment parameters and remain server-side; the browser receives only the application's bounded JSON response. The backend uses `gemini-3.1-pro-preview` and advances through the configured keys in order only for HTTP `429` or `RESOURCE_EXHAUSTED`. Other failures stop immediately and return a sanitized service error.

Task context is optional and disclosed in the UI. If selected, Lambda reads only the authenticated owner's records and sends a bounded set of incomplete-task summaries. Smart AI has no DynamoDB write operation, so generation failures and model output cannot mutate tasks. See [Smart AI and Gemini Integration](Smart-AI-and-Gemini-Integration) for request limits, privacy fields, failure behavior, deployment, and source references.

## Privacy and cost boundaries

- **EventBridge:** two rules have different cadences and purposes. The 15-minute reminder cadence bounds routine invocation frequency; the one-minute Calendar cadence trades more invocations for bounded repair latency.
- **SES:** cost and provider usage scale with individual reminder emails. Direct addressing avoids duplicate broad-topic delivery and cross-user message fanout.
- **API Gateway/Lambda:** only authenticated extraction traffic reaches the handler. The regional endpoint avoids an unnecessary edge API layer, while request size and Lambda duration remain bounded by the document limit and synchronous flow.
- **Textract:** usage is one synchronous, single-page analysis per accepted request. The 4 MiB and single-page limits bound processing; no S3 request or storage cost is introduced by this feature.
- **Data minimization:** extraction bytes are transient, suggestions stay user-controlled, reminder addresses come from authenticated server-side records, and no source documentation contains private role ARNs, account IDs, identity ARNs, or credentials.

## Source map

- `backend/template.yaml` — regional REST API, Cognito authorizer/CORS, protected routes, EventBridge schedules, SES/Textract configuration, and shared external `LabRoleArn` attachment.
- `backend/src/handlers/reminderCheckerLab.js` — due-reminder checks, direct per-user SES delivery, sent-state handling, and overdue updates.
- `backend/src/handlers/taskExtraction.js` — input validation, synchronous Textract `AnalyzeDocument` call, and deterministic suggestion mapping.
- `backend/src/handlers/googleCalendarWorker.js` and `backend/src/utils/googleCalendarSync.js` — one-minute reconciliation and bounded Calendar repair behavior.
- `backend/scripts/validate-calendar-role.ps1` — permission-contract checks for the externally supplied role, including `ses:SendEmail` and `textract:AnalyzeDocument`.
- `frontend/src/services/api.ts` and `frontend/src/services/cognitoAuth.ts` — ID-token attachment, refresh behavior, and the protected extraction client.
- `frontend/src/components/TaskForm.tsx` — document selection, suggestion review/apply, and the separate explicit task submission.

See [Authentication and Authorization](Authentication-and-Authorization), [Backend and Data Model](Backend-and-Data-Model), and [Google Calendar Synchronization](Google-Calendar-Synchronization) for the surrounding identity, persistence, and Calendar boundaries.
