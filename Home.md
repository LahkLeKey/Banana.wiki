# Start Here

This wiki is written for people who are opening this project for the first time.

Use this reading order:

1. [First-Day-Checklist.md](First-Day-Checklist.md)
2. [How-A-Request-Works.md](How-A-Request-Works.md)
3. [Why-We-Use-A-Wrapper.md](Why-We-Use-A-Wrapper.md)
4. [How-The-Database-Step-Works.md](How-The-Database-Step-Works.md)
5. [Architecture-Diagrams.md](Architecture-Diagrams.md)
6. [Repository-Layout.md](Repository-Layout.md)
7. [Build-Run-Test-Commands.md](Build-Run-Test-Commands.md)
8. [CI-Compose-Notes.md](CI-Compose-Notes.md)

## What This Project Does

- It exposes one API endpoint: /banana.
- It runs work in small ordered steps.
- It uses native C code through one wrapper layer.
- It supports two database paths: native and managed.

## If You Only Have 10 Minutes

1. Open [First-Day-Checklist.md](First-Day-Checklist.md).
2. Follow the run steps.
3. Call /banana from Swagger.
4. Return here and continue with the request walkthrough page.

## Quick Word Guide

- core: native calculation logic.
- dal: native database logic.
- wrapper: the only native API that the managed app calls.
- pipeline: ordered application steps that run one request.
