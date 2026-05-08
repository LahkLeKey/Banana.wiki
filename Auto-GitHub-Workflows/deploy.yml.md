<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/deploy.yml -->
<!-- source_commit: 938a85e -->
<!-- synced_at_utc: 2026-05-08T11:56:56Z -->

name: Deploy

# Single orchestrator for all post-merge deploy / publish workflows.

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  packages: write
  id-token: write

concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: false

jobs:
  vercel:
    name: Deploy / Vercel (React)
    uses: ./.github/workflows/vercel-deploy.yml
    secrets: inherit

  api:
    name: Deploy / API (Fastify + Prisma)
    uses: ./.github/workflows/api-deploy.yml
    secrets: inherit

  storybook:
    name: Deploy / Storybook
    uses: ./.github/workflows/storybook-deploy.yml
    secrets: inherit

  containers:
    name: Deploy / Multi-arch containers
    uses: ./.github/workflows/container-multi-arch.yml
    secrets: inherit

  sbom:
    name: Deploy / SBOM + image signing
    needs: containers
    uses: ./.github/workflows/sbom-and-signing.yml
    secrets: inherit

  sentry:
    name: Deploy / Sentry source maps
    needs: vercel
    uses: ./.github/workflows/sentry-source-maps.yml
    secrets: inherit

