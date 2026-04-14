# Build, Run, and Test Commands

> Read the [Wiki Home](Home.md) for more details.

Related pages: [First Day Checklist](First-Day-Checklist.md), [CI and Compose Notes](CI-Compose-Notes.md)

This page contains the command snippets used for local development and CI parity.

## Build Native (Windows)

```bat
scripts\build-native.bat
```

Expected native output:

- build/native/bin/Release/banana_native.dll

## Build Everything (bash)

```bash
./scripts/build-all.sh
```

## Docker Compose Orchestration

Run API stack:

```bash
docker compose --profile runtime up --build api
```

Run test flows:

```bash
docker compose --profile tests up --build --abort-on-container-exit --exit-code-from test-all test-all
```

Run optional Electron flow:

```bash
docker compose --profile electron up --build --abort-on-container-exit --exit-code-from electron-example electron-example
```

Convenience wrappers:

```bash
./scripts/compose-runtime.sh
./scripts/compose-tests.sh
./scripts/compose-electron.sh
```

## Run API Locally

```bash
export BANANA_NATIVE_PATH="$(pwd)/build/native/bin/Release"
./scripts/run-api.sh
```

Swagger URLs:

- http://localhost:5000/swagger
- https://localhost:5001/swagger

Example endpoint:

- GET /banana?purchases=10&multiplier=2

## Optional Node/Electron Bridge

For ffi-napi compatibility, use Node 14/16 for local non-container runs.

```bash
cd src/typescript/electron
npm install
BANANA_ENV_NATIVE_PATH="$(pwd)/../../build/native/bin/Release" npm run example
```

## Test Commands

```bash
dotnet test tests/unit/Banana.UnitTests.csproj
dotnet test tests/integration/Banana.IntegrationTests.csproj
```

## Coverage Commands

```bash
dotnet test tests/unit/Banana.UnitTests.csproj -c Release --collect:"XPlat Code Coverage" --results-directory .artifacts/test-results/unit
dotnet test tests/integration/Banana.IntegrationTests.csproj -c Release --collect:"XPlat Code Coverage" --results-directory .artifacts/test-results/integration
```
