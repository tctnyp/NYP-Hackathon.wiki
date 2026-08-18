# Backend and Data Model

## Handler groups

The serverless backend is organized by capability:

- Task create, read, update, and delete handlers
- Module management
- Dashboard aggregation
- Account profile operations
- Institution, school, class, and enrollment catalogs
- Administrator user management
- Post-confirmation account initialization
- Scheduled reminder checks

`dev` additionally retains experimental planning handlers; the final production source on `main` excludes them.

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

## Priority scoring

Task writes compute a deterministic priority score from deadline urgency, difficulty, grade weight, estimated effort, and progress. Dashboard handlers use task state and deadlines to derive summaries.

## Main production reduction

The final production source on `main` contains no experimental planning routes, handler bundles, frontend clients, or recommendation-cache schema. This keeps the deployed surface aligned with approved behavior.
