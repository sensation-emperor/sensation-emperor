# Spec — Getting Started (Profile)

How the profile repo is maintained.

## 1. Layout
- `README.md` — the profile itself (what visitors see on github.com/sensation-emperor).
- 22 docs — curation governance for the profile.

## 2. Update the showcase
1. Edit README (add/remove projects, refresh blurbs).
2. **Verify the repo is public** before adding a link (API: `gh api repos/owner/name --jq .visibility`).
3. Keep blurbs faithful to the repo's [README.md]/[plan.md] (verified claims only).
4. Note changes in [changelog](changelog.md).

## 3. Verify the profile
- Open the profile page; check every link resolves; confirm featured set matches this index.
- Quarterly: re-run the visibility check for all featured repos (P2.3).

## 4. Troubleshooting
| Symptom | Fix |
|---|---|
| 404 on a featured link | repo made private → remove from README + record in changelog |
| Outdated blurb | re-sync with the repo's own docs |

— Docs: [README](README.md) for full 22-file index.