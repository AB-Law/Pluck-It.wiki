# Dotnet Collection Functions (Azure Functions)

This document details wardrobe collection endpoints in `PluckIt.Functions`.

## Documentation metadata

- Audience: external contributors
- Last reviewed: 2026-03-17
- Scope: collection contract only

## Endpoints

### `CollectionFunctions`

- `GET /api/collections`
- `POST /api/collections`
- `GET /api/collections/{id}`
- `PUT /api/collections/{id}`
- `DELETE /api/collections/{id}`
- `POST /api/collections/{id}/join`
- `DELETE /api/collections/{id}/leave`
- `POST /api/collections/{id}/items`
- `DELETE /api/collections/{id}/items/{itemId}`

## Notes

- `CollectionFunctions` now uses shared `ITokenResolver` via DI for request authentication.
- This removes function-local token parsing and session-store fallback duplication across collection handlers.
