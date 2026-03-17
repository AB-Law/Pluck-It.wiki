# Dotnet Auth Functions (Azure Functions)

This document details authentication and session routes owned by `PluckIt.Functions`.

## Documentation metadata

- Audience: external contributors
- Last reviewed: 2026-03-17
- Scope: authentication and session contract only

## Endpoints

### `AuthFunctions`

- `POST /api/auth/mobile-token`
  - Accepts `id_token`/`idToken`-style request body
  - Validates token and issues session with access/refresh payload
- `POST /api/auth/refresh`
  - Rotates refresh token
- `POST /api/auth/revoke`
  - Revokes by refresh token or all sessions for a user id

## Notes

- Authentication behavior follows the shared token flow documented in the root .NET document and [`Authentication and Identity`](../security/Authentication-and-Identity.md).
- The Python processor also exposes matching auth routes for its own service contract.
- `AuthFunctions` now resolves bearer identity through the shared `ITokenResolver` service for revoke authorization checks and dev-user fallback behavior.
