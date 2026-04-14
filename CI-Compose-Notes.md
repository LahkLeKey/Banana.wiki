# CI and Compose Notes

> Read the [Wiki Home](Home.md) for more details.

Related pages: [Build, Run, and Test Commands](Build-Run-Test-Commands.md)

On every push, CI runs the same compose profiles used locally:

- tests profile via test-all
- runtime profile with /banana endpoint smoke test
- electron profile optional bridge smoke test

Workflow file:

- .github/workflows/compose-ci.yml

CI notes:

- Native C coverage job provisions PostgreSQL and runs native tests with BANANA_PG_CONNECTION configured.
- .NET coverage job also provisions PostgreSQL and runs with explicit native DB connection settings.
- CI prints only DB target host and port (no credentials) before test execution for visibility.
