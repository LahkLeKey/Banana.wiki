# Build, Run, and Test Commands

> Read the [Wiki Home](Home.md) for more details.

Related pages: [First Day Checklist](First-Day-Checklist.md), [CI and Compose Notes](CI-Compose-Notes.md)

This page contains the command snippets used for local development and CI parity.

## VS Code Tasks

- `Build Native Library`
- `Build Banana API`
- `Start Compose Apps`
- `Stop Compose Apps`

## Build Native (Windows)

```bat
scripts\build-native.bat
```

Expected native output:

- `build/native/bin/Release/banana_native.dll`

## Build Native And API (bash)

```bash
./scripts/build-all.sh
```

## Run API Locally

Option A (recommended wrapper script):

```bash
./scripts/run-api.sh
```

Option B (manual):

```bash
export BANANA_NATIVE_PATH="$(pwd)/build/native/bin/Release"
dotnet run --project src/c-sharp/asp.net/Banana.Api.csproj
```

PowerShell equivalent:

```powershell
$env:BANANA_NATIVE_PATH = "$PWD/build/native/bin/Release"
dotnet run --project src/c-sharp/asp.net/Banana.Api.csproj
```

Swagger URLs:

- `http://localhost:5000/swagger`
- `https://localhost:5001/swagger`

## Docker Compose Orchestration

Run full apps stack (API + React + Electron smoke deps):

```bash
bash scripts/compose-apps.sh
```

Detached mode:

```bash
DETACH=1 bash scripts/compose-apps.sh
```

Stop apps:

```bash
bash scripts/compose-apps-down.sh
```

Run tests profile:

```bash
bash scripts/compose-tests.sh
```

Run runtime API-only profile:

```bash
bash scripts/compose-runtime.sh
```

## Frontend And Electron

React app (`src/typescript/react`, Bun package manager):

```bash
cd src/typescript/react
bun install
bun run dev
bun run check
bun run build
```

Electron smoke (`src/typescript/electron`):

```bash
cd src/typescript/electron
npm install
npm run smoke
```

Optional local native path for Electron smoke:

```bash
export BANANA_ENV_NATIVE_PATH="$(pwd)/build/native/bin/Release"
```

## Test Commands

```bash
dotnet test tests/unit/Banana.UnitTests.csproj -c Release
dotnet test tests/integration/Banana.IntegrationTests.csproj -c Release
ctest --test-dir build/native -C Release --output-on-failure
```

## Coverage Commands

Aggregated managed and native-friendly coverage flow:

```bash
export BANANA_PG_CONNECTION="host=127.0.0.1 port=5432 user=cinterop password=cinterop dbname=cinterop"
./scripts/run-tests-with-coverage.sh
```

Native-only coverage gate (80 percent line minimum):

```bash
export BANANA_PG_CONNECTION="host=127.0.0.1 port=5432 user=cinterop password=cinterop dbname=cinterop"
./scripts/run-native-c-tests-with-coverage.sh
```

## Runtime Contracts To Keep Explicit

- `BANANA_NATIVE_PATH`: API and integration native loading.
- `BANANA_PG_CONNECTION`: PostgreSQL-backed native and integration paths.
- `VITE_BANANA_API_BASE_URL`: React runtime API base URL.

