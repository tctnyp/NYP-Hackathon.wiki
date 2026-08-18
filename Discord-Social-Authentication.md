# Discord Social Authentication

## Supported experiences

Discord appears on both sign-in and signup pages. Both buttons initiate the same Cognito Hosted UI authorization-code flow with PKCE:

- a Discord subject not yet known to Cognito creates a federated user;
- a known Discord subject signs in to its existing Cognito user;
- the original protected destination is restored after Cognito callback completion.

Account Settings separately supports connecting and disconnecting Discord metadata. A local Cognito user connected through Account Settings is linked to the Discord OIDC subject for future sign-in. A primary Discord identity cannot disconnect its only login method.

## Why a bridge exists

Discord OAuth 2.0 does not expose the OpenID Connect discovery, JWKS, ID-token, and userinfo contract required by Amazon Cognito. The backend therefore operates a minimal OIDC bridge under:

```text
<ApiUrl>/oidc/discord
```

It is an identity protocol adapter only; it does not replace Cognito sessions or API authorization. The SAM template derives this issuer URL from the API Gateway resource, region, and stage, so a fresh stack does not require an API ID as an input parameter.

## End-to-end redirect flow

```text
/login or /register
  -> Cognito Hosted UI
  -> OIDC bridge /authorize
  -> Discord OAuth consent
  -> /account/settings (oidc.* handoff)
  -> OIDC bridge /callback
  -> Cognito /oauth2/idpresponse
  -> /auth/callback
  -> requested protected route
```

The Discord application redirect is the frontend Account Settings URL. The frontend forwards only random state values prefixed with `oidc.` to the public bridge callback. Authenticated provider-connection callbacks use `discord.` and continue through the Account Settings API instead.

## Public protocol endpoints

- `GET /.well-known/openid-configuration`
- `GET /jwks.json`
- `GET /authorize`
- `POST /callback`
- `POST /token`
- `GET /userinfo`

These endpoints cannot use the Cognito authorizer because they are called during sign-in by Cognito and a signed-out browser. Every application data endpoint remains Cognito-protected.

## Security controls

- Hosted UI authorization uses PKCE and browser state validation.
- Bridge state, authorization codes, and access tokens have 256 bits of randomness.
- DynamoDB stores only SHA-256 hashes with short TTL values.
- State and authorization codes are one-time records.
- The Cognito bridge client ID/secret and exact redirect are validated.
- Provider link and disconnect actions require a recent trusted Cognito `auth_time`.
- Discord must return a verified email.
- Discord access and refresh tokens are never stored.
- ID tokens are RS256 signed and keys are published through JWKS.
- OIDC nonce is preserved from Cognito into the signed ID token.
- Provider, bridge, and signing secrets remain outside Git and the wiki.

## Operations

The frontend Discord flag must be enabled only after all of these are true:

1. Discovery and JWKS endpoints return successfully.
2. The Discord application has the exact Account Settings redirect.
3. Cognito contains the `Discord` OIDC identity provider after `EnableDiscordCognito=true` is applied.
4. The app client lists `Discord` in supported identity providers.
5. The bridge Lambda has its Discord, OIDC client-secret, issuer, redirect, table, and signing-key runtime values.

Rotate the Discord client secret, bridge client secret, and RSA signing key independently. A signing-key rotation requires a new key ID and a period where verifiers can obtain the corresponding public JWKS key. Never place any of these secret values in frontend environment variables, commits, build logs, or wiki pages.

## Failure behavior

Cancelled consent and provider failures are returned through Cognito to the normal authentication callback. Invalid/replayed state or codes are rejected. If Discord federation is disabled at build time, the Discord button is omitted rather than shown as a non-functional “configuration pending” control.
