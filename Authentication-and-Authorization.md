# Authentication and Authorization

## Identity providers

Amazon Cognito provides local registration, verification, sign-in, token issuance, password recovery, and Hosted UI federation.

Production supports:

- local Cognito username/password accounts;
- Google federation through Cognito's native Google provider; and
- Discord federation through the repository's self-hosted OpenID Connect bridge.

The first successful social authorization creates the federated Cognito identity. Later authorizations sign in to the same provider subject. Login and signup use the same authorization-code flow; the page wording describes the user's intent.

## Browser session and PKCE

Google and Discord buttons start Cognito Hosted UI authorization with PKCE and a cryptographically random browser state. The browser stores the verifier and state only for the pending flow. Cognito returns to `/auth/callback`, where the application verifies state, exchanges the code, stores Cognito tokens in session storage, and returns to the requested protected route.

API requests attach the Cognito ID token as a bearer token. The client coordinates one refresh attempt for queued unauthorized requests. If refresh fails, local tokens are cleared and the browser returns to sign-in.

## Discord OIDC bridge

Discord provides OAuth 2.0 but not the OpenID Connect discovery, JWKS, ID-token, and userinfo endpoints required by Cognito. `backend/src/handlers/discordOidc.js` supplies that narrow protocol bridge.

```text
Browser
  -> Cognito /oauth2/authorize (PKCE)
  -> bridge /authorize
  -> Discord OAuth consent
  -> /account/settings?state=oidc.*
  -> bridge /callback
  -> Cognito /oauth2/idpresponse
  -> /auth/callback
```

The `/account/settings` route distinguishes signed-out OIDC handoffs (`oidc.*`) from authenticated account-connection callbacks (`discord.*`). Only OIDC-prefixed handoffs are sent to the public bridge callback; ordinary settings access still requires authentication.

The bridge exposes discovery, JWKS, authorization, callback, token, and userinfo endpoints under `/oidc/discord`. It validates the private Cognito bridge client, exact redirect URI, response type, scopes, state, and nonce. It requires a verified Discord email and signs ID tokens with RS256.

State, authorization codes, and bridge access tokens are random 32-byte values. Only SHA-256 hashes are stored in a dedicated DynamoDB table with TTL. State and codes are consumed once. Discord provider access and refresh tokens are never persisted.

## Account Settings and connections

Authenticated users can manage display name, full name, a validated small profile image, local appearance preferences, password, and provider connections.

- Local Cognito users can change their password.
- Federated-only Google and Discord users do not receive local password controls.
- Local users can connect Google or Discord for future provider sign-in.
- Primary provider identities cannot disconnect their only sign-in method.
- Provider client secrets and tokens are never sent to the frontend.

## Separate Google Calendar consent

Calendar auto-sync is not a Cognito sign-in scope. A Google-linked user explicitly starts a separate `calendar.*` flow that requires recent Cognito authentication, offline `calendar.events` consent, the same verified email and Google subject, and a one-time purpose-bound state. The resulting refresh credential is AES-256-GCM encrypted in an isolated table; only safe status reaches Account Settings.

Google identity disconnect is blocked until Calendar synchronization is disabled and managed-event cleanup succeeds. See [Google Calendar Synchronization](Google-Calendar-Synchronization).

## Route protection

Public routes cover registration, verification, sign-in, password recovery, Cognito callback handling, and the narrowly-scoped Discord OIDC handoff. Application routes render through `ProtectedRoute`. Administrator pages require an additional administrator predicate.

## API authorization

API Gateway uses a Cognito authorizer for application routes. Backend handlers derive user identity from verified authorizer claims. Client-provided ownership values are never used as the source of truth.

Only the OIDC protocol endpoints are explicitly configured with no Cognito authorizer because Cognito and signed-out browsers must call them. Their security boundary is the OIDC client secret, exact redirect validation, one-time state/code records, and token signatures.

## Sole administrator invariant

Administration requires both conditions:

1. Cognito username is exactly `admin`.
2. The token includes `Admins` group membership.

Group membership alone cannot grant administration, and no API or UI path can promote another user. The immutable sole administrator cannot be disabled through the administrator panel.

## Security boundaries

- OAuth, OIDC signing, and AWS secrets are not stored in source or wiki content.
- Provider secrets remain in protected runtime configuration.
- The service worker does not cache API or authentication traffic.
- Profile images are validated and size-limited before DynamoDB persistence.
- Custom background images remain local to the browser.
- The final production source on `main` excludes experimental planning endpoints.

## Sign-out

Sign-out globally invalidates the Cognito session where possible, clears browser token state, and returns to an unauthenticated route. Backend authorization always remains independent of frontend route visibility.
