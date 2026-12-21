# Spec — Errors (Profile)

| # | Failure | Handling |
|---|---|---|
| E1 | Featured repo goes private | 404 on profile → remove entry, record in [changelog](changelog.md) (quarterly check catches it — P2.3) |
| E2 | Repo deleted | same as E1 |
| E3 | Blurb drift | re-sync blurb with repo docs at next curation pass |
| E4 | GitHub profile caching | harmless; README updates appear on next page load |

**Verification duty:** every edit re-checks all links (see [spec-engine](spec-engine.md) §2).

— Docs: [README](README.md) for full 22-file index.