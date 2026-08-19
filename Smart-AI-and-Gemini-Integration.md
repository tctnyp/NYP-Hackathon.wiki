# Smart AI and Gemini Integration

Smart AI is an authenticated, suggestion-only academic planning assistant. It uses Gemini 3.1 Pro Preview to help a student prioritize incomplete tasks, identify deadline risks, break work into smaller steps, and prepare a focused study plan. It cannot create, edit, submit, complete, or delete application records.

## Request flow

```text
Authenticated browser
  | POST /smart-assistant
  | Cognito ID token + prompt + include_context boolean
  v
Regional API Gateway REST API
  | Cognito authorizer
  v
SmartAssistantFunction (Lambda)
  | optional owner-scoped DynamoDB reads
  | bounded prompt construction
  v
Gemini generateContent API
  | gemini-3.1-pro-preview
  v
Suggestion returned to the browser
```

The frontend never calls Gemini directly. `frontend/src/services/api.ts` sends a protected request to the application API, and API Gateway validates the Cognito ID token before invoking `backend/src/handlers/smartAssistant.js`. The handler derives the user ID from verified claims rather than accepting an owner ID from the request.

## Key order and rate-limit failover

Three independent API keys are supplied to the dev stack as the `NoEcho` SAM parameters `GeminiApiKey1`, `GeminiApiKey2`, and `GeminiApiKey3`. Lambda receives them as server-side environment variables. They must never be placed in a `VITE_` variable, frontend file, committed SAM configuration, wiki page, CI log, or deployment artifact.

For each request, `backend/src/utils/gemini.js` behaves deterministically:

1. Call Gemini with key 1.
2. If Gemini returns HTTP `429` or error status `RESOURCE_EXHAUSTED`, retry once with key 2.
3. On the same rate-limit response, retry once with key 3.
4. If all configured keys are exhausted, return a bounded `429` response asking the user to retry later.

Keys are **not** rotated for permission failures, invalid credentials, malformed requests, network failures, timeouts, or other upstream errors. This avoids multiplying bad requests and makes configuration problems visible. Logs contain bounded status categories and never key values or Gemini response bodies.

## Model and response boundary

The default model is `gemini-3.1-pro-preview`, configured through the non-secret `GeminiModel` SAM parameter. The backend supplies a fixed system instruction, a maximum prompt length of 2,000 characters, low response temperature, and a bounded output-token limit. Responses are plain planning suggestions rendered by the authenticated Smart AI page.

The assistant is instructed not to invent requirements or claim that application data changed. Users remain responsible for verifying deadlines, course requirements, and generated plans.

## Optional task context and privacy

The Smart AI page provides an explicit checkbox for task context. When disabled, only the student's typed request is sent to Gemini. When enabled, Lambda reads the authenticated owner's records and sends at most 40 incomplete-task summaries containing:

- title;
- module name/code;
- deadline;
- status and priority;
- estimated hours; and
- progress percentage.

Descriptions, account attributes, email addresses, internal IDs, completed tasks, authentication tokens, and provider credentials are excluded. The interface discloses this transfer before submission. Task context is used only for the current request and is not persisted by the application as an AI conversation.

## Failure behavior

- Missing authentication is rejected by API Gateway or the handler.
- Empty or oversized prompts return `400` without calling Gemini.
- Missing server-side keys return `503`.
- Exhausted keys return `429` after the ordered attempts.
- Network, timeout, permission, empty-response, and other provider errors return bounded service failures without exposing provider payloads.
- A failed AI request does not create a partial record or require rollback because Smart AI has no write path.

## Development deployment

The development Lambda/API stack is `academic-task-manager-dev` in `us-east-1`. Build and validate before deployment:

```powershell
cd backend
npm test -- --runInBand
sam validate --lint --template template.yaml
sam build --template template.yaml
```

Deploy with short-lived AWS credentials and protected parameter values supplied by the operator or CI secret store. Use placeholders in documentation and command templates; never paste real keys into Git:

```text
Environment=dev
GeminiApiKey1=<primary secret>
GeminiApiKey2=<second secret>
GeminiApiKey3=<third secret>
GeminiModel=gemini-3.1-pro-preview
```

After deployment, verify CloudFormation completion, confirm the protected route rejects unauthenticated requests, and perform an authenticated Smart AI smoke test. A `401`/`403` from an unsigned request confirms the Cognito boundary but does not validate the Gemini credentials; a signed request is required for an end-to-end generation test.

## Source map

- `backend/src/utils/gemini.js` — REST request, model selection, response parsing, timeout, and ordered rate-limit failover.
- `backend/src/handlers/smartAssistant.js` — authentication check, prompt validation, optional owner-scoped task summaries, and bounded errors.
- `backend/template.yaml` — `NoEcho` key parameters, model parameter, Lambda configuration, and protected `POST /smart-assistant` route.
- `backend/tests/gemini.test.js` — key ordering, fallback, exhaustion, non-rate-limit, and missing-configuration tests.
- `frontend/src/components/SmartAssistant.tsx` — prompt interface, context disclosure/consent, suggestions, and response state.
- `frontend/src/services/api.ts` — authenticated Smart AI client.
- `frontend/src/App.tsx` and `frontend/src/components/Layout.tsx` — route and desktop/mobile navigation.

See [Architecture](Architecture), [AWS Service Integrations](AWS-Service-Integrations), and [Authentication and Authorization](Authentication-and-Authorization) for the surrounding system boundaries.
