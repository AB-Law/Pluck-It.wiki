# Pluck-It Documentation Hub

Welcome to the documentation home for contributors and maintainers. This hub is intentionally external-facing, focused on architecture and API behavior without sensitive deployment values.

## Documentation metadata
- Audience: external contributors
- Last reviewed: 2026-03-16
- Scope: architecture, integration boundaries, and runtime contracts
- API contracts are documented separately for each service runtime.

## Start Here (New Contributors)

If you are new to the project, use this sequence:

1. Read the overall architecture intent in the client and API docs:  
   - [`PluckIt Client (`PluckIt.Client`)](frontend/PluckIt-Client.md)  
   - [`Dotnet Serverless Functions (Azure Functions)`](backend/dotnet/Dotnet-Serverless-Functions.md)  
   - [`Python Serverless Functions (Azure Functions)`](backend/python/Python-Serverless-Functions.md)
2. Understand identity and access model:  
   - [`Authentication and Identity`](security/Authentication-and-Identity.md)
3. Review deployment and cloud dependencies before touching infra:  
   - [`Terraform`](platform/Terraform.md)
4. Use the architecture map below to place each repo/path you are editing.

## What this docs set intentionally excludes

- Environment-specific secrets, credentials, and private keys
- Exact tenant credentials and live internal service endpoints
- Incident-sensitive runbooks for privileged platform credentials

If you need private operational details, contact the Pluck-It platform team for the internal runbook.

## Architecture Map

```mermaid
flowchart TD
  U["Users / Mobile / Browser clients"]
  FE["PluckIt Client"]
  API["Dotnet Serverless Functions"]
  AUTH["Authentication and Identity"]
  PY["Python Serverless Functions"]
  QUEUE["Queue Storage (jobs)"]
  COSMOS["Cosmos DB"]
  BLOB["Blob Storage"]
  SWA["Static Web App"]
  TF["Terraform (Azure resources)"]

  U --> FE
  FE --> API
  FE --> SWA
  API --> AUTH
  API --> COSMOS
  API --> BLOB
  API --> QUEUE
  QUEUE --> PY
  PY --> COSMOS
  PY --> BLOB
  TF --> SWA
  TF --> API
  TF --> FE
```

## Browse by Workstream

- **Frontend**
  - [`PluckIt Client (`PluckIt.Client`)`](frontend/PluckIt-Client.md)
- **Backend APIs**
  - [`Dotnet Serverless Functions (Azure Functions)`](backend/dotnet/Dotnet-Serverless-Functions.md)
- **AI / Background Processing**
  - [`Python Serverless Functions (Azure Functions)`](backend/python/Python-Serverless-Functions.md)
- **Security**
  - [`Authentication and Identity`](security/Authentication-and-Identity.md)
- **Infrastructure / Operations**
  - [`Terraform`](platform/Terraform.md)

## Contribution quality checks

- Confirm the request you are changing has the correct runtime contract owner.
- Re-check service-specific auth expectations against [`Authentication and Identity`](security/Authentication-and-Identity.md).
- Ensure external docs do not include raw credentials, secrets, or private identifiers.

## First Task Checklist

- Confirm which part of the system you are changing (client, function, identity, or infra).
- Read the corresponding doc and any linked files before editing.
- If your change touches Azure resources, follow deployment notes in [`Terraform`](platform/Terraform.md) first.
- For cross-cutting changes, use the architecture map and verify request flow across components.
