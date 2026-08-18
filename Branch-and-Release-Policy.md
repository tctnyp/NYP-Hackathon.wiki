# Branch and Release Policy

## `development`

The development branch is the active feature and integration workspace. It currently contains:

- PWA and mobile application-shell work
- Android-style bottom navigation
- Theme and custom background support
- Calendar provider exports
- Experimental planning routes and frontend surface

Experimental behavior can change or be removed before promotion.

## `main`

Main is the shared integration baseline. Dependency and workflow updates are integrated here before branch-specific promotion.

## `production`

Production contains the approved reduced runtime surface. Experimental planning routes, handlers, frontend clients, cache schemas, and related documentation are excluded.

## Change isolation

Branch-specific work is prepared in separate Git worktrees so production reductions cannot accidentally remove development features and development UI work cannot leak into production.

## Validation expectations

Relevant changes are checked with:

- TypeScript compilation
- Frontend lint and production bundling
- Backend unit tests
- SAM template linting and build
- PWA manifest, service-worker, and icon checks where applicable
- Runtime/source searches for branch-isolation requirements

## Documentation policy

The repository keeps one concise `README.md` per branch. In-depth public architecture and feature behavior live in this wiki. Installation, deployment, credentials, account identifiers, and private hosting procedures are not published.
