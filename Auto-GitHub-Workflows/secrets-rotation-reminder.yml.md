<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/secrets-rotation-reminder.yml -->
<!-- source_commit: d3b91a0 -->
<!-- synced_at_utc: 2026-05-05T00:09:00Z -->

name: Secrets Rotation Reminder

on:
  schedule:
    # First Monday of each quarter: Jan, Apr, Jul, Oct
    - cron: "0 9 1-7 1,4,7,10 1"
  workflow_dispatch:

jobs:
  rotation-reminder:
    runs-on: ubuntu-latest
    steps:
      - name: Open rotation checklist issue
        uses: actions/github-script@v7
        with:
          script: |
            const today = new Date().toISOString().split("T")[0];
            await github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `Quarterly Secrets Rotation — ${today}`,
              body: [
                "## Quarterly Secrets Rotation Checklist",
                "",
                "Rotate all production secrets per the [Secrets Rotation Runbook](docs/secrets-rotation.md).",
                "",
                "- [ ] Rotate `BANANA_PG_CONNECTION`",
                "- [ ] Rotate `VERCEL_TOKEN`",
                "- [ ] Rotate `SENTRY_AUTH_TOKEN`",
                "- [ ] Verify `banana.engineer` health after rotation",
                "- [ ] Verify `api.banana.engineer/health` after rotation",
                "- [ ] Update this issue with completion date",
              ].join("\n"),
              labels: ["security"]
            });

