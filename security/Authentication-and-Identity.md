# Authentication and Identity

Use this page as the shared definition for identity, tokens, and auth behavior across the Angular client and both serverless backends.

## Documentation metadata

- Audience: external contributors
- Last reviewed: 2026-03-16
- Scope: shared auth contract across runtimes

## Canonical contract

- All authenticated API requests use the HTTP `Authorization` header with a Bearer token.
- Route behavior across services follows the same logical tiers:
  - Public routes: no user identity required.
  - Authenticated routes: requires resolved user identity.
  - Admin routes: authenticated + admin allowlist check.
- The bearer value may be:
  - A Google token obtained by the client identity flow.
  - A session/access token issued by `/api/auth/mobile-token` in implementations that support it.
- Session endpoints are for token/session lifecycle and are part of the same auth surface:
  - `/api/auth/mobile-token`
  - `/api/auth/refresh`
  - `/api/auth/revoke`

## Runtime contract boundary

- This is the canonical contract page only.
- Implementation details are intentionally separate in:
  - [`PluckIt-Client.md`](../frontend/PluckIt-Client.md)
  - [`Python-Serverless-Functions.md`](../backend/python/Python-Serverless-Functions.md)
  - [`Dotnet-Serverless-Functions.md`](../backend/dotnet/Dotnet-Serverless-Functions.md)

## Local development behavior

- `.NET` can authorize local requests through `Local:DevUserId` when standard validation paths are unavailable.
- Other stacks should be documented separately and must still conform to the contract above.

## Stack-specific behavior references

- Angular client details and URL matching assumptions are documented in [`PluckIt-Client.md`](../frontend/PluckIt-Client.md).
- Python service route-level behavior is documented in [`Python-Serverless-Functions.md`](../backend/python/Python-Serverless-Functions.md).
- .NET service auth internals are documented in [`Dotnet-Serverless-Functions.md`](../backend/dotnet/Dotnet-Serverless-Functions.md).

## Practical alignment notes

- Use this page to resolve terminology conflicts (token format, validation path, and local fallback).
- Prefer pointing implementation-specific changes back to this page before updating per-service docs so assumptions remain aligned.
