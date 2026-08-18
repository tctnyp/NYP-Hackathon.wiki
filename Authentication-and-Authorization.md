# Authentication and Authorization

## Identity provider

Amazon Cognito provides user registration, verification, sign-in, token issuance, password recovery, and optional hosted-UI identity flows.

## Browser session

The frontend stores Cognito tokens through the authentication service. API requests attach the ID token as a bearer token. When an API request returns an eligible unauthorized response, the client coordinates a single refresh attempt and retries queued requests after refresh succeeds.

If refresh fails, local tokens are cleared and the browser returns to the sign-in route.

## Route protection

Public routes cover registration, verification, sign-in, password recovery, and hosted callback handling. Application routes render through `ProtectedRoute`. Administrator pages require an additional administrator check.

## API authorization

API Gateway uses a Cognito authorizer for protected routes. Backend handlers derive user identity from verified authorizer claims. Client-provided ownership values are not used as the source of truth.

Administrator handlers require membership in the configured Cognito administrator group.

## Security boundaries

- Secrets and AWS credentials are not stored in source documentation.
- Calendar provider credentials are never requested.
- Custom background images remain local to the browser.
- The service worker does not cache API responses or authentication traffic.
- The final production source on `main` excludes experimental planning endpoints and related schema.
- Environment-specific identifiers belong in private runtime configuration, not committed source.

## Sign-out

Sign-out clears local session state and returns the application to an unauthenticated route. Backend authorization does not rely solely on frontend route protection; verified claims are required independently.
