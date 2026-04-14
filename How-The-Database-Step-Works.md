# How The Database Step Works

> Read the [Wiki Home](Home.md) for more details.

Related pages: [How A Request Works](How-A-Request-Works.md), [Build, Run, and Test Commands](Build-Run-Test-Commands.md)

This page explains the DB part of the pipeline without deep jargon.

## Why There Is A Separate DB Step

Database work is kept separate so it is easier to test, debug, and replace.

The DB step does one job:

- take input,
- run a query path,
- return raw DB output into the pipeline context.

## Two Database Modes

- NativeDal mode:
   Uses native C dal behavior.
- ManagedNpgsql mode:
   Uses managed C# Npgsql behavior.

Both modes use the same interface, so the rest of the request flow stays the same.

## How To Choose A Mode

Mode is selected by configuration.

Use NativeDal when you want native DB behavior.
Use ManagedNpgsql when you want managed DB behavior.

## Safe Change Workflow

If you are changing DB behavior:

1. Decide which mode you are changing.
2. Keep changes inside that mode's data-access client.
3. Avoid mixing DB logic into other pipeline steps.
4. Add unit tests.
5. Add integration tests for request-level behavior.

## Common Failure Checks

- Mode looks wrong: verify DB mode configuration.
- Native DB errors: verify BANANA_PG_CONNECTION.
- Managed DB errors: verify connection string and query config.
