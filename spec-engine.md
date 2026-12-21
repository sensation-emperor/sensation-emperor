# Spec — Engine (Profile)

The "engine" = the curation process for the featured set.

## 1. Selection model
- Candidates = public repos with meaningful docs (22-file system or equivalent) and honest status.
- Score (0-5 each): purpose clarity, README quality, evidence, docs, uniqueness, active status.
- Keep ≤ 8 features groups intact; add only verified new public work.

## 2. Verification loop (per change)
1. `gh api repos/<owner>/<repo> --jq '{visibility, description}'`
2. Read the repo README to verify the one-line blurb claim.
3. Confirm no private/venomunicorn content referenced.

## 3. Pins shortlist (candidates for v1.1)
Based on the 2026-12-22 audit: AutoMatedMachineBuilder, MINIcodingAgent, ChaosToCode, grok-build-ProMax, PCG_InfiniteRunner, dsh-plugin-market (top 6 by docs depth + uniqueness). Pin selection is a manual GitHub action — this list is the recommendation.

## 4. Determinism
- Profile content stable between curation cycles; changes logged in [changelog](changelog.md).

— Docs: [README](README.md) for full 22-file index.