# Dotnet Profile Functions (Azure Functions)

This document details user profile endpoints in `PluckIt.Functions`.

## Documentation metadata

- Audience: external contributors
- Last reviewed: 2026-03-16
- Scope: profile contract only

## Endpoints

### `UserProfileFunctions`

- `GET /api/profile`
  - Returns profile document or default shell profile
- `PUT /api/profile`
  - Upserts profile and forces `Id = authenticated user id`
