<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/backup-dr.yml -->
<!-- source_commit: ff34b7d -->
<!-- synced_at_utc: 2026-05-02T20:04:55Z -->

name: Postgres Backup (DR)

on:
  schedule:
    - cron: '0 2 * * *'   # daily at 02:00 UTC
  workflow_dispatch:

jobs:
  backup:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install AWS CLI
        run: |
          pip install --quiet awscli

      - name: Install Postgres client tools
        run: |
          sudo apt-get update -q
          sudo apt-get install -y postgresql-client

      - name: Run backup
        env:
          BANANA_PG_CONNECTION: ${{ secrets.BANANA_PG_CONNECTION }}
          BACKUP_S3_BUCKET: ${{ secrets.BACKUP_S3_BUCKET }}
          BACKUP_S3_ENDPOINT: ${{ secrets.BACKUP_S3_ENDPOINT }}
          AWS_ACCESS_KEY_ID: ${{ secrets.BACKUP_AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.BACKUP_AWS_SECRET_ACCESS_KEY }}
          AWS_DEFAULT_REGION: ${{ secrets.BACKUP_AWS_REGION }}
        run: bash scripts/backup-postgres.sh

