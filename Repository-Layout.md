# Repository Layout

> Read the [Wiki Home](Home.md) for more details.

Related pages: [First Day Checklist](First-Day-Checklist.md), [Architecture Diagrams](Architecture-Diagrams.md)

This page shows the high-level project layout after the domain and AI customization merge.

```text
.github/
  agents/
  instructions/
  prompts/
  skills/

docs/
  developer-onboarding.md
  ai-customization.md
  banana-ddd.md
  native-domain-migration-plan.md

src/
  native/
    core/
      domain/
      dal/
        domain/
        internal/
    wrapper/
      domain/
      dal/
    testing/
  c-sharp/
    asp.net/
      Controllers/
      DataAccess/
      Middleware/
      Models/
      NativeInterop/
      Pipeline/
        Steps/
      Services/
  typescript/
    react/
      src/
    electron/

tests/
  native/
  unit/
  integration/

scripts/
docker/

.wiki/
  Home.md
  First-Day-Checklist.md
  How-A-Request-Works.md
  How-The-Database-Step-Works.md
  Architecture-Diagrams.md
  Build-Run-Test-Commands.md
  CI-Compose-Notes.md
  Why-We-Use-A-Wrapper.md
  AI-Customization-Map.md
```

## Notes

- `.wiki` is a separate git repository that tracks project wiki pages.
- Native code no longer uses a top-level `src/native/dal` folder. DAL now lives under `src/native/core/dal`.
- The AI customization layer in `.github` is first-class project infrastructure, not optional side docs.
