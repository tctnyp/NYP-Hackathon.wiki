# Frontend, PWA, and Theming

## Application shell

The React route tree is wrapped by four providers:

1. `ThemeProvider` manages appearance preferences.
2. `PwaProvider` manages installability, installed state, connectivity, and service-worker registration.
3. `AuthProvider` manages Cognito identity, PKCE, and session state.
4. `AccountProvider` loads profile, identity connections, password capability, and safe Google Calendar synchronization status; it routes `calendar.*` callbacks to the isolated Calendar API.

Protected application routes render inside a responsive `Layout` component. `/account/settings` also has a narrowly-scoped public wrapper for Discord OIDC callbacks whose state starts with `oidc.*`; ordinary settings access remains protected.

## Android-style mobile navigation

On phone-sized screens, the primary destinations are shown in a fixed five-item bottom bar:

- Home
- Tasks
- Calendar
- Modules
- More

The active destination uses a Material-style pill indicator. The More sheet contains Account, conditional Admin, install controls when available, and sign-out. The account row is clickable and displays the current profile name/picture. Safe-area environment variables prevent controls from colliding with display cutouts or gesture areas.

Desktop screens retain a persistent left sidebar.

## Theme behavior

Theme and background controls are presented in Account Settings rather than the global layout. The theme preference can be `light`, `dark`, or `system`. The value is persisted in local storage. System mode listens for operating-system color-scheme changes and updates without a reload.

The resolved theme updates:

- Root `data-theme`
- Browser `color-scheme`
- PWA/browser theme color
- Shared surface, border, text, and muted-color variables

## Background behavior

Background preferences are independently persisted and support:

- Default theme background
- Solid-color presets
- Custom solid color
- Gradient presets
- Custom two-color gradient
- Local PNG, JPEG, WebP, or GIF image

Values are validated before they are applied. Local images are limited to 1.5 MB and stored as a local data URL; they are not uploaded to the backend. Image backgrounds receive a theme-aware overlay so application surfaces remain readable.

## PWA behavior

The manifest defines standalone display, app identity, icons, and task/calendar shortcuts. The service worker caches the shell and same-origin static assets. Navigation falls back to the cached application shell when the network is unavailable.

The service worker deliberately excludes API and authentication requests from caching.

## Install behavior

Where supported, the browser install event is captured and exposed through the desktop sidebar and mobile More sheet. Installed and online states are observed by the PWA context. iOS metadata and touch icons support Add to Home Screen behavior where the standard install event is unavailable.
