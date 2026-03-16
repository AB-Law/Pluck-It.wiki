# Dotnet Wardrobe Functions (Azure Functions)

This document details wardrobe and draft workflows in `PluckIt.Functions`.

## Documentation metadata

- Audience: external contributors
- Last reviewed: 2026-03-16
- Scope: wardrobe, wear events, and draft workflows

## Endpoint inventory

### `WardrobeFunctions`

- `GET /api/wardrobe`
  - Authenticated wardrobe listing
  - Supports filters/pagination:
    - `pageSize`
    - `category`
    - `brand`
    - `condition`
    - `tags`
    - `aestheticTags`
    - `priceMin`
    - `priceMax`
    - `minWears`
    - `maxWears`
    - `includeWishlisted`
    - `sortField`
    - `sortDir`
    - `continuationToken`
- `GET /api/wardrobe/{id}`
  - Fetch item by id
  - Adds SAS URL where applicable
- `PUT /api/wardrobe/{id}`
  - Update item (body `id` must match route `id`)
- `DELETE /api/wardrobe/{id}`
  - Deletes item and attempts image blob cleanup
- `POST /api/wardrobe`
  - Create or update item directly from JSON
- `PATCH /api/wardrobe/{id}/wear`
  - Appends a wear event and updates counts/metadata
  - Optional request fields include `occasion`, `weather`, `clientEventId`, and `source`
- `GET /api/wardrobe/{id}/wear-history`
  - Returns tracked wear events for the item
  - Supports `from` and `to` date filters
  - Computes both tracked and legacy counts
- `POST /api/wardrobe/styling-activity`
  - Creates a styling activity record
- `GET /api/wardrobe/suggestions/wear`
  - Returns pending wear suggestions
- `PATCH /api/wardrobe/suggestions/wear/{suggestionId}`
  - Updates wear suggestion status
- `POST /api/wardrobe/upload`
  - Multipart or raw image upload
  - Creates draft with `DraftStatus.Processing`
  - Uploads raw blob and enqueues image-processing message
  - Supports optional fields:
    - `skip_segmentation`
    - `is_wishlisted`
  - Returns `202 Accepted` draft document
- `GET /api/wardrobe/drafts`
  - Paginated draft list
- `PATCH /api/wardrobe/drafts/{id}/accept`
  - Finalizes `Ready` draft into wardrobe
- `POST /api/wardrobe/drafts/{id}/retry`
  - Retries a `Failed` draft

## Behavior notes

- Wear history and suggestion routes can update suggestion state from wear events.
- `PUT`/`POST`/`PATCH` mutations may refresh wardrobe fingerprint on profile where relevant.
- Wear-history reads for `/api/wardrobe/{id}/wear-history` now cap requested result windows at repository-level to `1..1000` (issue [#66](https://github.com/AB-Law/Pluck-It/issues/66)) to prevent expensive unbounded Cosmos requests.
