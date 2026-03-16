# Issue #66 completion note

- Issue: https://github.com/AB-Law/Pluck-It/issues/66
- Title: `WearHistoryRepository.cs`: `maxResults` parameter has no server-side cap — client can trigger RU spike
- Branch: `bugfix/66-wearhistoryrepository-cs-maxresults-parameter-has-no-server-side-cap-client-can-trigger-ru-spike`
- PR: https://github.com/AB-Law/Pluck-It/pull/93
- Summary: Added repository-level capping for `WearHistoryRepository.GetByItemAsync()` so `maxResults` is clamped to 1..1000 and used consistently for query request options, fetch loop bounds, and final result slicing; added unit coverage for clamping and oversized request stop behavior.
- Validation:
  - `dotnet build PluckIt.sln` ✅ pass
  - `dotnet test PluckIt.Tests/PluckIt.Tests.csproj --filter "FullyQualifiedName~WearHistoryRepositoryTests"` ✅ pass
  - `dotnet test PluckIt.Tests/PluckIt.Tests.csproj --filter "FullyQualifiedName~PluckIt.Tests.Unit.Infrastructure"` ✅ pass
