# Visualisation Integrity and Evidence Policy

**Document ID:** SHEED-DOC-ASSUR-0001  
**Version:** 0.1.0  
**Status:** FOUNDATION BASELINE

## Core invariant

A rendered view must not imply more certainty, recency, completeness, causality or authority than its source records support.

## Required metadata

Every view/export records:
- View ID and version.
- Source system and repository.
- Source contract/schema version.
- Snapshot timestamp and content hash where available.
- Transformation and renderer version.
- Filters and scope.
- Data-quality warnings and omissions.
- Access classification and redaction policy.
- Provenance links.

## Visual encoding rules

- Do not rely on colour alone for status.
- Distinguish missing, zero, not applicable and unknown.
- Show uncertainty and confidence only when source-defined and justified.
- Do not use area/size/position to imply quantitative meaning unless the encoding is documented.
- Label illustrative/synthetic data.
- Display units, time zones, aggregation rules and denominators.
- Avoid truncated axes and misleading comparisons.
- Preserve contradictory evidence; do not hide it to simplify a narrative.

## Acceptance checks

1. Every factual visual element has a provenance path.
2. Stale and partial data are clearly labelled.
3. Accessibility checks cover text alternatives, keyboard flow and contrast.
4. Rendering is reproducible from the recorded snapshot/specification.
5. Restricted data is not exposed through tooltips, exports or hidden metadata.
6. Charts and graph layouts are checked for misleading transformations.
