# AI Customization Map

> Read the [Wiki Home](Home.md) for more details.

Related pages: [Repository Layout](Repository-Layout.md), [Build, Run, and Test Commands](Build-Run-Test-Commands.md)

This page summarizes the current AI customization surface in the repository.

## Where The Customization Lives

- `.github/copilot-instructions.md`: always-on repository guidance.
- `.github/instructions/`: file-scope standards for API, frontend, native, infra, mobile runtime, and testing.
- `.github/agents/`: helper and coordinating agents for narrow ownership.
- `.github/skills/`: reusable procedural guidance loaded by scope.
- `.github/prompts/`: slash prompts for plan, implement, validate, debug, and review flows.

## Agent Model

Use the narrowest helper first, then widen only when cross-surface coordination is needed.

Primary helpers:

- API: `api-pipeline-agent`, `api-interop-agent`
- Native: `native-core-agent`, `native-dal-agent`, `native-wrapper-agent`
- Frontend: `react-ui-agent`, `electron-agent`
- Delivery: `compose-runtime-agent`, `mobile-runtime-agent`, `workflow-agent`
- Validation: `test-triage-agent`, `integration-agent`

Coordinating agents:

- `csharp-api-agent`, `native-c-agent`, `react-agent`, `infrastructure-agent`
- `banana-sdlc` for multi-domain orchestration
- `banana-planner` for read-only planning
- `banana-reviewer` for review-mode findings and release risk

## Skill Set

Core skills currently used in this repo:

- `banana-agent-decomposition`
- `banana-discovery`
- `banana-build-and-run`
- `banana-test-and-coverage`
- `banana-ci-debugging`
- `banana-mobile-runtime`
- `banana-release-readiness`

## Prompt Catalog

Common prompts:

- `/plan-banana-change`
- `/implement-banana-change`
- `/validate-banana-change`
- `/review-banana-change`
- `/debug-banana-ci`
- `/debug-banana-test-failure`
- `/debug-banana-mobile-runtime`

Domain-focused implementation prompts:

- `/implement-banana-api-pipeline-change`
- `/implement-banana-api-interop-change`
- `/implement-banana-native-core-change`
- `/implement-banana-native-wrapper-change`
- `/implement-banana-react-ui-change`
- `/implement-banana-compose-change`
- `/implement-banana-mobile-runtime-change`
- `/implement-banana-workflow-change`

## Contracts The AI Guidance Enforces

- Keep `controller -> service -> pipeline -> native interop` flow for calculation behavior.
- Keep `BANANA_NATIVE_PATH` explicit for local API and integration runtime.
- Keep `BANANA_PG_CONNECTION` explicit for PostgreSQL-backed native and integration paths.
- Keep React on Bun workflows and preserve `VITE_BANANA_API_BASE_URL`.
- Keep WSL2 runtime contracts explicit for desktop and mobile launchers, including iOS-on-Ubuntu fallback behavior.

## When To Update This Page

Update this page whenever any of these change:

- `.github/agents/*`
- `.github/skills/*`
- `.github/prompts/*`
- `.github/copilot-instructions.md`
- `.github/instructions/*`
- `.github/ubuntu-wsl2-runtime-contract.md`
