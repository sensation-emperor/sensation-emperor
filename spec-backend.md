# Spec — Backend (Profile)

- **No backend:** the profile repo is pure markdown rendered by GitHub.
- **Data sources:** GitHub API (visibility checks), each featured repo's own docs (blurb ground truth).
- **Update workflow:** edit README → verify links via API → commit with `docs:` prefix → changelog entry.

— Docs: [README](README.md) for full 22-file index.