<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/helm-lint.yml -->
<!-- source_commit: c755be4 -->
<!-- synced_at_utc: 2026-05-07T12:09:19Z -->

name: Helm Lint

on:
  workflow_call: {}
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Helm
        uses: azure/setup-helm@v4
        with:
          version: 'v3.14.0'

      - name: Add Bitnami repo
        run: helm repo add bitnami https://charts.bitnami.com/bitnami && helm repo update

      - name: Build chart dependencies
        run: helm dependency build helm/banana

      - name: Lint chart
        run: helm lint helm/banana --strict

      - name: Template render check
        run: helm template banana helm/banana --debug > /dev/null

