# Dotnet Serverless Functions (Azure Functions)

This document describes the .NET isolated Azure Functions backend in `PluckIt.Functions`.

It intentionally keeps shared runtime/setup behavior here and links to feature-level pages for endpoint contracts.

## Documentation metadata

- Audience: external contributors
- Last reviewed: 2026-03-16
- Scope: .NET service contracts and behavior only

## Overview

### Host and runtime

- Entry assembly: `PluckIt.Functions`
- Runtime model: .NET isolated Azure Functions worker
- All public HTTP routes use the `/api` prefix
- Trigger types:
  - HTTP (`[HttpTrigger]`)
  - Storage queue (`ProcessImageJob`)
  - Timer (`CleanupAbandonedDrafts`)

## Setup checklist

### Local onboarding

- [ ] Install .NET SDK 10.x, Azure Functions Core Tools 4.x, Azurite, and local Cosmos emulator.
- [ ] Copy local settings and fill required values:
  - `cp PluckIt.Functions/local.settings.json.example PluckIt.Functions/local.settings.json`
  - Keep emulator keys if using local emulators, or set environment overrides for external services.
- [ ] Restore and run:
  - `cd PluckIt.Functions`
  - `dotnet restore ../PluckIt.sln`
  - `func start --port 7072`
- [ ] Confirm local health endpoint:
  - `curl http://localhost:7072/api/health`

### CI checks

- [ ] `dotnet restore PluckIt.sln`
- [ ] `dotnet build PluckIt.sln --no-restore --configuration Release`
- [ ] `dotnet test PluckIt.sln --no-build --configuration Release --filter "Category!=Integration"`
- [ ] Verify `.github/workflows/backend-ci.yml` publish stage can run for `main` push.

### Host configuration entrypoint

- The DI and infrastructure setup is in `PluckIt.Functions/Program.cs`
- The host is built through `HostBuilder().ConfigureFunctionsWebApplication()`

## Configuration

### Required settings

- `Cosmos:Endpoint`
- `Cosmos:Key`
- `AI:Endpoint`
- `AI:ApiKey`

### Storage and queue settings

- `BlobStorage:AccountName`
- `BlobStorage:AccountKey`
- `BlobStorage:ArchiveContainer` (default: `archive`)
- `BlobStorage:UploadsContainer` (default: `uploads`)
- `StorageQueue` (fallback for queue connection string)
- `StorageQueue:QueueName` (default: `image-processing-jobs`)

### Processing / metadata service settings

- `Processor:BaseUrl` (default: `http://localhost:7071`)
- `Metadata:EndpointUrl` (default: `${Processor:BaseUrl}/api/extract-clothing-metadata`)
- `Metadata:AuthMode` (`api-key` or `azuread`, default: `api-key`)
- `Metadata:ApiKey`
- `Metadata:AzureAdScope`
- `Metadata:AzureAdAudience`

### Optional settings

- `Local:DevUserId`
- `SasCache:Enabled`
- `SasCache:RedisConnectionString` (or `SasCache__RedisConnectionString`)
- OpenTelemetry:
  - `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER`
  - `OTEL_EXPORTER_OTLP_ENDPOINT`
  - `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`
  - `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT`
  - `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`
  - `OTEL_SERVICE_NAME`
  - `OTEL_EXPORTER_OTLP_HEADERS`
  - `OTEL_EXPORTER_OTLP_PROTOCOL`

## Authentication flow

- Canonical auth behavior is documented in [`Authentication and Identity`](../security/Authentication-and-Identity.md).
- This page is the .NET service contract only; the Python processor contract is documented in [`Python-Serverless-Functions.md`](../python/Python-Serverless-Functions.md).
- Bearer token extraction uses the `Authorization` header.
- Primary paths:
  - `GoogleTokenValidator` validates Google ID/access tokens when token looks like JWT.
  - `RefreshSessionStore` resolves custom app session access token to user id.
- Local fallback:
  - If token validation is unavailable, `Local:DevUserId` can authorize local requests.

## Service domain contracts

- [`AuthFunctions`](./Dotnet-Auth-Functions.md) (`/api/auth/*`)
- [`WardrobeFunctions`](./Dotnet-Wardrobe-Functions.md) (`/api/wardrobe/*`)
- [`CollectionFunctions`](./Dotnet-Collection-Functions.md) (`/api/collections/*`)
- [`UserProfileFunctions`](./Dotnet-Profile-Functions.md) (`/api/profile/*`)
- [`StylistFunctions`](./Dotnet-Stylist-Functions.md) (`/api/stylist/*`)
- [`HealthFunctions`](./Dotnet-Health-Functions.md) (`/api/health`)
- [`Background processing`](./Dotnet-Background-Processing.md) (queue + timer workers)

## External documentation policy

- Keep variable names, but do not document concrete secret values or tenant-specific hostnames.
- If auth behavior changes, update [`Authentication and Identity`](../security/Authentication-and-Identity.md) first, then synchronize this page.
