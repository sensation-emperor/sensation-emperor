# Research Log — UnnatSystems Labs Profile

**Maintained:** 2026-12-22.

## R1 — Visibility audit (featured-set safety)
- **Method:** GitHub API `user/repos` listing; verified visibility per featured repo.
- **Result:** all 8 pre-existing featured repos **public** (AutoMatedMachineBuilder, ChaosToCode, MINIcodingAgent, grok-build-ProMax, WAIFU, PCG_InfiniteRunner, PCG_SAO_SEED, GPU-Civilization-Simulation-Engine-); `dsh-plugin-market` also public and added as the Platform entry. All others in the account are private and correctly excluded.

## R2 — Blurb verification
- Each one-liner cross-checked against the repo's own docs (22-file systems audited earlier in this restoration cycle: e.g., MINIcodingAgent = C++23/Qt6 harness; ChaosToCode = LLM slicer; grok-build-ProMax = fork of xai-org/grok-build; WAIFU = voice/vision companion; PCG_InfiniteRunner = Three.js runner).

## R3 — (deferred) Pins API
- Pin editing not available via REST in this pass; shortlist documented in [spec-engine](spec-engine.md) §3 for manual pinning.

## Adopted conclusions
1. Featured set is public-only and verified (R1).
2. Blurbs are doc-grounded (R2).
3. Pins remain a manual step (R3).

— Docs: [README](README.md) for full 22-file index.