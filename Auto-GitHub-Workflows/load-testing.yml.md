<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/load-testing.yml -->
<!-- source_commit: e4a9345 -->
<!-- synced_at_utc: 2026-05-02T19:47:40Z -->

name: Load Testing (k6)
on:
  schedule:
    - cron: '0 3 * * *'
  workflow_dispatch:
jobs:
  k6-verdict:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: grafana/setup-k6-action@v1
      - name: Run k6 load test
        run: k6 run tests/load/k6-verdict.js
        env:
          BASE_URL: ${{ vars.LOAD_TEST_BASE_URL || 'http://localhost:8080' }}

