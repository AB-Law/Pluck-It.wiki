# Dotnet Stylist Functions (Azure Functions)

This document details stylist recommendation endpoints in `PluckIt.Functions`.

## Documentation metadata

- Audience: external contributors
- Last reviewed: 2026-03-16
- Scope: stylist recommendations contract only

## Endpoints

### `StylistFunctions`

- `POST /api/stylist/recommendations`
  - Pulls a wardrobe subset and returns recommendations from OpenAI-backed service

## Notes

- Stylist recommendation auth path is part of shared auth and token-traceability logging behavior.
