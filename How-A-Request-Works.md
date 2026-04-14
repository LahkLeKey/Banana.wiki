# How A Request Works

> Read the [Wiki Home](Home.md) for more details.

Related pages: [Why We Use A Wrapper](Why-We-Use-A-Wrapper.md), [How The Database Step Works](How-The-Database-Step-Works.md), [Architecture Diagrams](Architecture-Diagrams.md)

This page answers one question:

What happens after someone calls /banana?

## Short Answer

The API receives input, runs a fixed list of steps, calls native code through one wrapper, and returns a response.

## Full Walkthrough

1. The request reaches BananaController.
2. BananaController calls BananaService.
3. BananaService sends data into the pipeline.
4. The pipeline runs steps in order:
  - validation
  - database step
  - native calculation
  - post processing
  - audit logging
5. Native calls go through wrapper exports only.
6. Wrapper code uses core and dal internally.
7. The API returns the final banana response.

```mermaid
flowchart TD
  A[HTTP GET /banana] --> B[BananaController]
  B --> C[BananaService]
  C --> D[PipelineExecutor<PipelineContext>]
  D --> E[ValidationStep]
  E --> F[DatabaseAccessStep]
  F --> G[NativeCalculationStep]
  G --> H[PostProcessingStep]
  H --> I[AuditStep]

  F --> J[IDataAccessPipelineClient]
  J --> K[NativeDalDbDataAccessClient]
  J --> L[ManagedNpgsqlDataAccessClient]

  G --> M[INativeBananaClient]
  M --> N[NativeBananaClient]
  N --> O[NativeMethods / wrapper DLL]
  O --> P[src/native/core]
  O --> Q[src/native/dal]
```

## Database Modes

- NativeDal: uses native dal implementation.
- ManagedNpgsql: uses managed C# implementation.

Both modes use the same interface, so the rest of the pipeline does not need to change.

## Important Rules

- Managed code does not call native internals directly.
- Wrapper owns native memory allocation and free behavior.
- Core and dal are internal native modules.
- This keeps refactors safer.

## Where To Debug

- Wrong HTTP response: start in controller/service/pipeline.
- Native loading issue: check NativeLibraryResolver and BANANA_NATIVE_PATH.
- DB issue: confirm mode and connection settings.
- Native behavior mismatch: inspect wrapper, then core/dal.

## Read Next

1. [Why-We-Use-A-Wrapper.md](Why-We-Use-A-Wrapper.md)
2. [How-The-Database-Step-Works.md](How-The-Database-Step-Works.md)
3. [First-Day-Checklist.md](First-Day-Checklist.md)
