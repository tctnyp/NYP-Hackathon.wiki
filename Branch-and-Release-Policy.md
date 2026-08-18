# Branch and Release Policy

## `dev`

The `dev` branch is the active feature and integration workspace. It currently contains:

- PWA and mobile application-shell work
- Android-style bottom navigation
- Theme and custom background support
- Calendar provider exports
- Experimental planning routes and frontend surface

Experimental behavior can change or be removed before promotion.

## `main`

The `main` branch is the approved final production source. Experimental planning routes, handlers, frontend clients, cache schemas, and related documentation are excluded.

## Change isolation

Development and final production work are prepared in separate Git worktrees so production reductions cannot accidentally remove `dev` features and experimental UI work cannot leak into `main`.

## Validation expectations

Relevant changes are checked with:

- TypeScript compilation
- Frontend lint and production bundling
- Backend unit tests
- SAM template linting and build
- PWA manifest, service-worker, and icon checks where applicable
- Runtime/source searches for branch-isolation requirements

## Documentation policy

The repository keeps one concise `README.md` on each branch. In-depth public architecture and feature behavior live in this wiki. Installation, deployment, credentials, account identifiers, and private hosting procedures are not published.
