# Academic Tasks Wiki

Academic Tasks is a browser-based academic workload manager backed by serverless AWS services. This wiki documents the public source architecture and feature behavior without publishing private installation, deployment, credential, or hosting procedures.

## Contents

- [Architecture](Architecture)
- [Frontend, PWA, and Theming](Frontend-PWA-and-Theming)
- [Calendar Integration](Calendar-Integration)
- [Backend and Data Model](Backend-and-Data-Model)
- [Authentication and Authorization](Authentication-and-Authorization)
- [Discord Social Authentication](Discord-Social-Authentication)
- [Branch and Release Policy](Branch-and-Release-Policy)

## Product scope

The application supports task and module organization, deadline and progress tracking, dashboard summaries, reminders, calendar interoperability, mobile-first navigation, Account Settings, Google/Discord sign-in, and immutable sole-administrator controls.

`dev` also carries experimental planning endpoints. Those endpoints are intentionally absent from the final production source on `main`.

## Documentation boundary

This wiki explains source behavior, data flow, security boundaries, and branch differences. Operational runbooks, account identifiers, secrets, infrastructure credentials, and private hosting details are intentionally excluded.
