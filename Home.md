# Start Here

This wiki is aligned with the current Banana workspace contracts, including WSL2 desktop and mobile runtime channels.

Use this reading order:

1. [First-Day-Checklist.md](First-Day-Checklist.md)
2. [How-A-Request-Works.md](How-A-Request-Works.md)
3. [How-The-Database-Step-Works.md](How-The-Database-Step-Works.md)
4. [Architecture-Diagrams.md](Architecture-Diagrams.md)
5. [Repository-Layout.md](Repository-Layout.md)
6. [Build-Run-Test-Commands.md](Build-Run-Test-Commands.md)
7. [WSL2-Mobile-Runtime-Channels.md](WSL2-Mobile-Runtime-Channels.md)
8. [CI-Compose-Notes.md](CI-Compose-Notes.md)
9. [Why-We-Use-A-Wrapper.md](Why-We-Use-A-Wrapper.md)
10. [AI-Customization-Map.md](AI-Customization-Map.md)

## What This Project Does

- It exposes five API routes: `GET /health`, `GET /banana`, `POST /batches/create`, `GET /batches/{id}/status`, and `POST /ripeness/predict`.
- It preserves the `controller -> service -> pipeline -> native interop` flow for `GET /banana`.
- It uses native C through a stable wrapper ABI and calls that ABI from both ASP.NET and Electron smoke flows.
- It supports two database paths for the banana profile projection contract: `NativeDal` and `ManagedNpgsql`.
- It organizes native code by domain under `src/native/core/domain`, `src/native/core/dal/domain`, and wrapper adapters in `src/native/wrapper`.
- It provides one-click WSL2 launchers for desktop and mobile channels, with Android emulator support on Ubuntu WSLg and iOS web-preview fallback.

## If You Only Have 10 Minutes

1. Open [First-Day-Checklist.md](First-Day-Checklist.md).
2. Build native and run the API once.
3. Hit `GET /health` and `GET /banana` in Swagger.
4. Skim [How-A-Request-Works.md](How-A-Request-Works.md) for the execution path.

## Quick Word Guide

- core domain: native behavior grouped by cultivation, processing, supply chain, logistics, retail, and related contexts.
- core DAL: native persistence and projection code under `src/native/core/dal`.
- wrapper: the ABI boundary in `src/native/wrapper` that managed callers use.
- pipeline: ordered ASP.NET request steps used by the banana calculation route.
- contracts: runtime env vars `BANANA_NATIVE_PATH`, `BANANA_PG_CONNECTION`, and `VITE_BANANA_API_BASE_URL`.
