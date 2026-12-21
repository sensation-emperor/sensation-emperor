# Spec — CI (Profile)

## 1. Current state
- **No CI** — a 1-file profile repo; no tests apply.

## 2. Optional link-checker (P2.3 companion)
```yaml
# Optional shape (not committed): scheduled link check on featured URLs
name: links
on: {schedule: [{cron: "0 3 * * 1"}], workflow_dispatch: {}}
permissions: {contents: read}
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<pinned>
      - run: |
          for u in $(grep -oE 'https://github.com/sensation-emperor/[A-Za-z0-9_-]+' README.md | sort -u); do
            code=$(curl -s -o /dev/null -w "%{http_code}" "https://api.github.com/repos/${u#https://github.com/}")
            echo "$u -> $code"
            test "$code" = "200"
          done
```

## 3. Badges
None.

**Status:** optional; manual quarterly check is the baseline.

— Docs: [README](README.md) for full 22-file index.