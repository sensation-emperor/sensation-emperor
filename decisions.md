# Decisions — Architecture Decision Records (Profile)

**Format:** lightweight ADRs. Created 2026-12-22.

---

## ADR-001 — Public-only featured set
- **Accepted.** Only verified public repos appear on the profile; private work stays private (hard boundary, [security](security.md)).

## ADR-002 — Verified one-line blurbs
- **Accepted.** Every blurb must be supportable by the repo's own documentation; WIP/placeholder status is shown where the repo states it (e.g., GPU-Civ, PCG_SAO_SEED).

## ADR-003 — Two-identity separation
- **Accepted.** This profile = R&D lab (sensation-emperor); the Arvind826688 portfolio is a separate professional identity; no cross-claims of product identity (cross-account note proposed P3.1).

## ADR-004 — License — 🔒 *Open (owner decision)*
- Profile README text: © owner; formal license optional.

## ADR-005 — Pins = manual recommendation
- **Accepted.** GitHub pins are not editable via REST in this pass; a ranked shortlist lives in [spec-engine](spec-engine.md) §3.

## ♻️ Not in scope
Fabricated metrics, private showcases, stock imagery.

---

— Docs: [README](README.md) for full 22-file index.