# SHEED Concept of Operations

**Document ID:** SHEED-DOC-CONOPS-0001  
**Version:** 0.1.0  
**Status:** FOUNDATION BASELINE

## Operational concept

1. An authorised source system exposes a versioned read contract or supplies an approved export.
2. SHEED records the source identity, schema version, snapshot time, access scope and provenance.
3. An ingestion adapter validates the payload and maps it into a presentation-neutral view model.
4. A visualisation specification selects a view type, layout, filters, accessibility metadata and evidence links.
5. The renderer produces an interactive view or reproducible static export.
6. Users inspect an element and navigate back to its source record, decision or evidence.
7. Corrections are made in the owning source system; SHEED refreshes its projection from a new authorised snapshot.

## User roles

- Viewer: inspect permitted views.
- Analyst: filter, compare and annotate local analysis.
- Curator: configure visualisation specifications and approved mappings.
- Administrator: configure adapters and access policies.
- Auditor: inspect provenance, versions, transformations and export records.

Role assignment and authentication are not implemented in this documentation baseline.

## Operational states

UNAVAILABLE, STALE, CURRENT, PARTIAL, INVALID and RESTRICTED. The state must be visible in text and accompanied by snapshot time and reason where available.

## Failure behaviour

- Invalid input: reject the affected projection and preserve diagnostic evidence.
- Missing source: display unavailable, never substitute invented values.
- Stale snapshot: label stale and show last successful refresh time.
- Permission denied: show restricted without leaking hidden metadata.
- Renderer failure: retain source payload and error record; do not emit a misleading success export.
