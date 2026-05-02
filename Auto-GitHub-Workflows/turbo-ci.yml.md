<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/turbo-ci.yml -->
<!-- source_commit: 237e7ea -->
<!-- synced_at_utc: 2026-05-02T05:52:03Z -->

name: Turbo CI
on: [push, pull_request]
jobs:
  turbo:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
      - run: bun install
      - run: bunx turbo typecheck lint --filter='./src/typescript/...'
      - uses: actions/cache@v4
        with:
          path: .turbo
          key: ${{ runner.os }}-turbo-${{ github.sha }}
          restore-keys: ${{ runner.os }}-turbo-

