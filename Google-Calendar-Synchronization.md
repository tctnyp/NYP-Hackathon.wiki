# Google Calendar Synchronization

Google Calendar is the application's default calendar action. Users can still download ICS files or open Microsoft Outlook, but Google-linked users may separately authorize automatic Calendar updates.

## Separate permissions

Google identity federation and Calendar synchronization are intentionally separate:

- Cognito Google sign-in requests `openid profile email` only.
- Account linking verifies identity and does not retain provider tokens.
- Calendar auto-sync requests `https://www.googleapis.com/auth/calendar.events` only after the user selects **Enable auto-sync**.
- A linked Google identity, matching verified email/Google subject, and recent Cognito authentication are required.

The Calendar flow requests offline access with explicit consent. Its `calendar.*` state is random, stored only as a user/purpose-bound SHA-256 hash, expires after ten minutes, and is consumed atomically once.

## Credential protection

Refresh credentials never reach frontend code or API responses. Before storage they are encrypted with AES-256-GCM using:

- a fresh 96-bit IV;
- a protected 32-byte deployment key;
- authentication data bound to schema version, purpose, and Cognito user ID.

Encrypted credentials and sync state live in the dedicated `academic-google-calendar-<environment>` table, not in account profiles or task records. Access tokens are short-lived and exist only in Lambda memory.

The protected deployment values are false-by-default. Source control contains no OAuth secret or encryption key.

## Event ownership and idempotency

Each managed event uses a deterministic Google-compatible ID derived from environment, user ID, and task ID. Private extended properties identify the application, a one-way owner hash, and task ID.

On ID conflict, the worker fetches the existing event and verifies these markers before updating it. It never modifies or deletes unrelated Calendar events.

- Active tasks are created or updated.
- Completed tasks are removed.
- Deleted tasks remove their corresponding managed event.
- Invalid deadlines are rejected by synchronization rather than producing malformed events.

## Durable automatic updates

The task table publishes `NEW_AND_OLD_IMAGES` through DynamoDB Streams. A Calendar worker processes task inserts, modifications, and removals with per-item ordering, bounded provider retries, sequence-number partial-batch failure reporting, and an encrypted terminal-failure queue monitored by an alarm.

A scheduled reconciliation runs every minute. Each invocation scans a bounded raw connection page, selects at most one active user, and advances one persisted task/event item instead of loading an entire calendar:

1. rotate fairly through a bounded connection-table page;
2. process a bounded task page and persist its DynamoDB cursor;
3. process a bounded managed-event page and persist its Google page token;
4. repair missing/outdated events and remove stale/completed events;
5. retry a bounded page of pending disable cleanup.

This repair path covers transient Google API failures without unbounded Lambda execution. Per-user reconciliation failures are logged and isolated while the scheduler cursor advances, so one failing connection cannot starve later users. Cursor-persistence or other invocation-level failures still reject the invocation and can use Lambda asynchronous retry/failure handling. Consent callbacks, manual sync requests, and disable requests return `202 Accepted` after durable state changes, while provider reconciliation runs only in the worker. Stream-record failures retain sequence-number partial-batch retries and exhausted records remain in the monitored encrypted queue rather than being discarded.

## Disable and unlink behavior

Disabling auto-sync first enters `disable_pending` and removes only app-managed events in bounded pages. If cleanup is incomplete, the encrypted credential remains server-side for the next scheduled page.

If Google has already invalidated the grant, or neither the current nor retained previous encryption key can authenticate the cleanup credential, the credential is discarded but a `cleanup_reauthorization_required` tombstone remains. Google identity unlink stays blocked; the user may reauthorize Calendar only to finish event removal, after which the credential and tombstone are deleted. Encryption-key rotation is two-phase: deploy the new current key while retaining the old key in the protected previous-key parameter, then clear it only after credentials are reauthorized or migrated.

For non-primary Google links, unlink atomically marks the link `unlinking`, invalidates pending identity OAuth state, and proves the Calendar row is absent in one DynamoDB transaction. Calendar callback activation uses a conflicting transaction conditioned on the same active link, preventing consent activation from racing with unlink. Provider subjects are durably staged before Cognito linking so ambiguous Google or Discord link outcomes can be safely disconnected instead of being rolled back to a false active state.

Optional Google token revocation is enabled only when Calendar uses a dedicated Google Cloud project, because Google may revoke project-wide grants.

The Calendar connection table has point-in-time recovery plus CloudFormation deletion/replacement retention because it contains the only credential and cleanup tombstone state. AWS Academy deployments must run `backend/scripts/validate-calendar-role.ps1` against the supplied `LabRoleArn`; deployment stops unless required DynamoDB, stream, SQS, Cognito, and logging actions simulate as allowed.

## User controls

Account Settings shows safe server-provided status:

- Google linked/unlinked;
- Calendar available/unavailable;
- enabled, disabled, cleanup pending, or reauthorization required;
- Calendar email;
- last sync/attempt and generic error state.

Users can enable consent, synchronize immediately, or disable auto-sync. Normal Google login never silently requests Calendar access.
