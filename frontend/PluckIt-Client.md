# PluckIt Client (`PluckIt.Client`)

This document tracks the Angular frontend app and its runtime/API behavior.

## Documentation metadata

- Audience: external contributors
- Last reviewed: 2026-03-16
- Focus: client architecture and API touchpoints

## Setup checklist

### Local onboarding

- [ ] Install Node 20+ and Angular CLI (`npm i -g @angular/cli`).
- [ ] Run from repo root:
  - `cd PluckIt.Client`
  - `npm install`
- [ ] Ensure backend and emulator stack is running (`PluckIt.Functions`, `PluckIt.Processor`, Azurite, Cosmos) before starting the UI.
- [ ] Run `npm start` and open `http://localhost:4200`.
- [ ] Run local health checks before feature work:
  - `npm run build`
  - `curl http://localhost:4200`

### External-visibility expectations

- This page documents behavior, not credentials.
- Do not add API keys, tokens, internal account IDs, tenant IDs, or live endpoint secrets.

### CI checks

- [ ] `npm test -- --no-progress --watch=false`
- [ ] `npm run build`
- [ ] Verify `.github/workflows/frontend-ci.yml` passes (triggered on `PluckIt.Client/**` changes).

## Architecture

- Tech stack: Angular standalone app (signals + DI), TypeScript, Tailwind.
- Bootstrap:
  - `PluckIt.Client/src/main.ts` → `bootstrapApplication(App, appConfig)`.
  - Root component: `PluckIt.Client/src/app/app.ts` (renders `app-offline-banner` + `app-mobile-shell`).
- App providers (`PluckIt.Client/src/app/app.config.ts`):
  - `provideRouter(routes)`
  - `provideHttpClient(withInterceptorsFromDi())`
  - `AuthInterceptor` registered for HTTP pipeline
  - app initializers: `AuthService.initialize()` and `OfflineQueueService.initialize()`
- Route map (`PluckIt.Client/src/app/app.routes.ts`):
  - Public: `/login`, `/tos`, `/privacy`
  - Protected (`authGuard`): `/`, `/vault`, `/collections`, `/discover`
  - Fallback route: unknown paths redirect to `/`

## Shell and mobile navigation

- `PluckIt.Client/src/app/shared/layout/mobile-shell.component.ts`
  - Controls route-level shell visibility and mobile overlay scroll lock.
- `PluckIt.Client/src/app/shared/layout/mobile-nav.state.ts`
  - Central state for shell overlays: `none`, `profile`, `digest`.
- `PluckIt.Client/src/app/shared/layout/mobile-bottom-nav.component.ts`
  - Routes users to `Wardrobe`, `Vault`, `Collections`, `Discover`, and opens Stylist/Profile actions.
  - Stylist on mobile is opened through `mobilePanel=stylist` query parameter on `/`.
- Shared mobile/feature-level overlays:
  - `ProfilePanelComponent`, `DigestPanelComponent`, and `StylistPanelComponent`.

## Auth and request signing

- Canonical auth contract: [`Authentication and Identity`](../security/Authentication-and-Identity.md).
- `AuthService` (`PluckIt.Client/src/app/core/services/auth.service.ts`)
  - Lazy-loads Google Identity script.
  - Stores session in `localStorage` key `pluckit_auth` (non-production behavior can be local dev shortcut).
- `AuthInterceptor` (`PluckIt.Client/src/app/core/interceptors/auth.interceptor.ts`)
  - In production, injects `Authorization: Bearer <token>` for requests whose URL begins with:
    - `environment.apiUrl`
    - `environment.chatApiUrl`

## Runtime configuration

- `PluckIt.Client/src/environments/environment.ts`
  - Local dev values (empty API base URLs for proxy-based local dev).
- `PluckIt.Client/src/environments/environment.prod.ts`
  - Production endpoint URLs.
- `PluckIt.Client/proxy.conf.json`
  - Maps local dev API prefixes to function hosts (`/api` and `/api/chat`, `/api/digest`, etc.).

## API client services and endpoints

- `WardrobeService` (`PluckIt.Client/src/app/core/services/wardrobe.service.ts`)
  - `GET /api/wardrobe`, `GET /api/wardrobe/{id}`, `POST /api/wardrobe/upload`, `GET /api/wardrobe/drafts`, wear/history/styling routes, wardrobe suggestions routes.
- `CollectionService` (`PluckIt.Client/src/app/core/services/collection.service.ts`)
  - `GET/POST/PUT/DELETE /api/collections*`
- `UserProfileService` (`PluckIt.Client/src/app/core/services/user-profile.service.ts`)
  - `GET /api/profile`, `PUT /api/profile`
- `StylistService` (`PluckIt.Client/src/app/core/services/stylist.service.ts`)
  - `POST /api/stylist/recommendations`
- `DiscoverService` (`PluckIt.Client/src/app/core/services/discover.service.ts`)
  - `GET /api/scraper/items`, `/api/scraper/sources`, `/api/scraper/subscribe/*`, feedback and ingest routes
- `ChatService` (`PluckIt.Client/src/app/core/services/chat.service.ts`)
  - `POST /api/chat`, `GET/PUT /api/chat/memory`, `GET /api/digest/latest`
- `VaultInsightsService` (`PluckIt.Client/src/app/core/services/vault-insights.service.ts`)
  - `GET /api/insights/vault`

## Offline and resilience behavior

- `NetworkService` (`PluckIt.Client/src/app/core/services/network.service.ts`) tracks browser reachability.
- `OfflineQueueService` (`PluckIt.Client/src/app/core/services/offline-queue.service.ts`)
  - Persists queued actions in IndexedDB when available, with fallback to localStorage.
  - Dashboard upload attempt while offline queues `dashboard/upload`.

### Operational notes: queue jobs and async recovery

- Failure mode → expected outcome → retry/alert:
  - Queue persistence failure (IndexedDB unavailable / quota exceeded):
    - Expected outcome: fallback to localStorage, continue accepting queue entries when possible, and avoid dropping user action.
    - Retry/alert: retry local persistence when the app resumes; if both stores fail, surface a blocking offline/error state to the user and log a client-side error marker.
  - Queue flush blocked by connectivity/API failure (`/api/wardrobe/upload` or related calls):
    - Expected outcome: queued entries remain pending and are not discarded, preserving user intent.
    - Retry/alert: flush is retried when network status returns to online and on app initialization; if stuck repeatedly, surface queue-health UI and guide manual retry.
  - Repeated queue write/read failures during long offline periods:
    - Expected outcome: job growth can occur in queue storage and should remain bounded by browser storage limits.
    - Retry/alert: alert team on rising queue age/backlog in telemetry dashboards and advise cleanup/rotation strategy.
  - App process killed before flush (tab close/crash):
    - Expected outcome: persisted queue entries are retained for next session.
    - Retry/alert: restart queue replay on next launch and monitor for elevated “startup queue replay count.”

## Client contract notes

- Route-level API assumptions are external-facing only:
  - The client uses `environment.apiUrl` and `environment.chatApiUrl` for API boundaries.
  - The UI does not assume internal hostnames, only route prefixes.
- For auth model changes, update only [`Authentication and Identity`](../security/Authentication-and-Identity.md) first, then mirror any client-specific implications here.
