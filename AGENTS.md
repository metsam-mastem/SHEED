# SHEED Contributor and Agent Rules

## Identity
SHEED is the illumination, insight and visualisation system. Its scope is to render governed information clearly without becoming the source of truth for the information it displays.

## Source of truth
Read in order: README.md, docs/01-foundation/CHARTER.md, docs/02-architecture/CONOPS.md, docs/02-architecture/ARCHITECTURE.md, docs/03-assurance/VISUALISATION_INTEGRITY.md, then current decisions and contracts.

## Boundaries
- Do not absorb source ownership from SAEQE, EKTA, KAAVAAK, JARYAN or other constituent systems.
- Use explicit, versioned, least-privilege read contracts.
- Do not write to upstream repositories or systems unless a separate write contract and approval exist.
- A visual projection is not a canonical record.

## Evidence and status
Preserve source identifiers, timestamps, epistemic status, lifecycle status and provenance. Distinguish CONFIRMED, PROPOSED, ASSUMPTION, UNKNOWN, DISPUTED and SUPERSEDED. Never infer PASS from a green visual indicator without a linked test record.

## Accessibility and safety
Use semantic labels, text alternatives, keyboard navigation, adequate contrast and non-colour cues. Redact restricted information before rendering or export. Avoid misleading charts, hidden uncertainty and stale snapshots.

## Engineering discipline
Inspect before editing. Keep changes reversible. Add tests for transformations and renderers. Record exact validation outcomes; use NOT RUN when no test evidence exists. Never invent runtime, performance, deployment or standards-compliance claims.
