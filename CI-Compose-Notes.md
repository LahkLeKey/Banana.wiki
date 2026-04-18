# CI and Compose Notes

> Read the [Wiki Home](Home.md) for more details.

Related pages: [Build, Run, and Test Commands](Build-Run-Test-Commands.md)

Primary workflow:

- `.github/workflows/compose-ci.yml`

## Workflow Jobs

1. `native-c-tests-coverage`
	- Starts PostgreSQL service.
	- Runs `scripts/run-native-c-tests-with-coverage.sh`.
	- Enforces native 80 percent line-coverage gate.
	- Uploads `.artifacts/native-c` artifacts.

2. `dotnet-tests-coverage`
	- Depends on native coverage job.
	- Builds native library.
	- Runs unit and integration tests with coverage.
	- Generates report in `.artifacts/coverage/report`.
	- Uploads `test-results` and `coverage-report` artifacts.

3. `compose-tests`
	- Runs Docker Compose tests profile using `test-all` container.

4. `compose-runtime`
	- Runs runtime profile and validates `http://localhost:8080/health`.

5. `compose-electron`
	- Runs electron profile smoke path.

## Compose Profiles In Use

- `tests`
- `runtime`
- `electron`
- `apps`
- `all`

## Required Contracts In CI

- `BANANA_PG_CONNECTION` must point to reachable PostgreSQL host and port.
- `BANANA_NATIVE_PATH` must point at built native artifacts for managed test runs.
- CI jobs print DB host and port only for debugging visibility.

## Local Mirrors For CI Stages

- `scripts/run-native-c-tests-with-coverage.sh`
- `scripts/run-tests-with-coverage.sh`
- `scripts/compose-tests.sh`
- `scripts/compose-runtime.sh`
- `scripts/compose-apps.sh`

## Fast Triage Map

- Native build or ABI failure: inspect `native-c-tests-coverage` first.
- Managed coverage failure: inspect `dotnet-tests-coverage` and `ErrorHandlingMiddleware` logs.
- Compose health failure: inspect `compose-runtime` and `/health` readiness.
- Electron smoke failure: inspect `compose-electron` and native bridge path resolution.
