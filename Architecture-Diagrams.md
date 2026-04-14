# Architecture Diagrams

> Read the [Wiki Home](Home.md) for more details.

Related pages: [How A Request Works](How-A-Request-Works.md), [Repository Layout](Repository-Layout.md)

This page centralizes the system and request-flow diagrams.

## System Architecture

```mermaid
flowchart LR
  Legacy[Legacy C logic] --> Wrapper[C wrapper ABI boundary]
  Wrapper --> Api[C# .NET 8 Web API via P/Invoke]
  Wrapper --> Node[Optional Node/Electron ffi-napi bridge]
  Api --> Client[REST clients]
  Api --> ManagedDb[Managed PostgreSQL via Npgsql]
  Wrapper --> NativeDb[Legacy native PostgreSQL path]
  HookDefault[Native test hooks default no-op] -.linked in runtime build.-> Wrapper
  HookEnv[Native test hooks env forced-paths] -.linked in native test build.-> Wrapper
```

## Pipeline Request Flow

```mermaid
flowchart TD
  A[BananaController] --> B[BananaService]
  B --> C[PipelineExecutor PipelineContext]
  C --> D[ValidationStep]
  D --> E[DatabaseAccessStep]
  E --> F[NativeCalculationStep]
  F --> G[PostProcessingStep]
  G --> H[AuditStep]

  E --> I[IDataAccessPipelineClient]
  I --> J[NativeDalDbDataAccessClient]
  I --> K[ManagedNpgsqlDataAccessClient]
  J --> L[Native wrapper DB export]
  K --> M[Npgsql]
```
