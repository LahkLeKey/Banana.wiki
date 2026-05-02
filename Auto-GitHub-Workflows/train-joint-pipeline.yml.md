<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/train-joint-pipeline.yml -->
<!-- source_commit: ca6be86 -->
<!-- synced_at_utc: 2026-05-02T18:07:00Z -->

name: Joint Training Pipeline
on:
  workflow_dispatch:
    inputs:
      training_profile:
        description: "Training profile (ci or local)"
        default: ci
jobs:
  joint-train:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt || true
      - run: python scripts/train-joint-pipeline.py --training-profile ${{ inputs.training_profile }} --max-sessions 1

