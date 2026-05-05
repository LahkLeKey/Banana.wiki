<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/ai-contract-guard.yml -->
<!-- source_commit: eeef73e -->
<!-- synced_at_utc: 2026-05-05T05:02:18Z -->

name: AI Contract Guard

on:
  pull_request:
  push:
  workflow_dispatch:

jobs:
  validate-ai-contracts:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Validate AI contracts and terminology guard
        run: |
          python .specify/scripts/validate-ai-contracts.py

      - name: Validate workflow orchestrator dependencies
        run: |
          bash scripts/validate-workflow-dependencies.sh

      - name: Smoke test spec-driven agent attribution
        run: |
          bash scripts/smoke-test-spec-driven-agents.sh

