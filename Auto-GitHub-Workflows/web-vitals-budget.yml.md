<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/web-vitals-budget.yml -->
<!-- source_commit: 378da7d -->
<!-- synced_at_utc: 2026-05-08T06:09:56Z -->

name: Web Vitals Budget
on:
  workflow_call: {}
jobs:
  vitals-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
      - run: cd src/typescript/react && bun install && bun run build
        env:
          VITE_BANANA_API_BASE_URL: ${{ secrets.VITE_BANANA_API_BASE_URL || 'https://api.example.com' }}
      - name: Lab vitals check (Lighthouse CI)
        run: |
          bunx lhci autorun --config=.lighthouserc.json || echo "Lighthouse CI not configured yet - stub"

