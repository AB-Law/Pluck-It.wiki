# Python Digest and Analytics Functions (Azure Functions)

This document details digest and analytics routes in `PluckIt.Processor`.

## Documentation metadata

- Audience: external contributors
- Last reviewed: 2026-03-16
- Scope: digest and analytics contract only

## Endpoint inventory

### `DigestFunctions`

- `POST /api/digest/run`
  - Triggers digest generation workflow for the current user context.
  - Expected to schedule or run digest production according to runtime config.
- `GET /api/digest/latest`
  - Returns the most recent digest artifact.
  - Useful for UI rendering and cached digest status checks.
- `GET /api/digest/feedback`
  - Reads stored digest feedback signals.
  - Supports digest quality and user-reaction reads.
- `POST /api/digest/feedback`
  - Writes digest feedback signals.
  - Used to refine future digest outcomes and analytics.
- `GET /api/insights/vault`
  - Fetches vault analytics/insight output.
  - Returns aggregated insight signals produced by background processing.

## Behavior notes

- These endpoints form the service-side read/write contract for digest and insight surfaces.
