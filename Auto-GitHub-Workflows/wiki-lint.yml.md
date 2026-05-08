<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/wiki-lint.yml -->
<!-- source_commit: 938a85e -->
<!-- synced_at_utc: 2026-05-08T11:56:56Z -->

name: Wiki Lint

on:
  workflow_call: {}
jobs:
  wiki-lint:
    name: Validate wiki allowlist and human-reference mirror
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Validate AI contracts (wiki allowlist + mirror)
        run: python scripts/validate-ai-contracts.py

      - name: Validate wiki-scaffold consistency
        run: bash scripts/wiki-scaffold.sh --dry-run --validate

