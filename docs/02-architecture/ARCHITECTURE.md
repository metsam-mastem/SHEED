# SHEED Architecture Description

**Document ID:** SHEED-DOC-ARCH-0001  
**Version:** 0.1.0  
**Status:** TARGET ARCHITECTURE — NOT IMPLEMENTED

## Logical layers

| Layer | Responsibility | Primary artefacts |
|---|---|---|
| L0 Source boundary | Authorised external data and contracts | source manifests, API/export contracts |
| L1 Intake | Fetch/import, integrity and access checks | ingestion receipt |
| L2 Normalisation | Schema validation and presentation-neutral mapping | view model |
| L3 Semantic projection | Taxonomy, graph, timeline and hierarchy projection | projection model |
| L4 Visualisation specification | View type, layout, filters and accessibility | view specification |
| L5 Rendering | Interactive/static rendering and export | rendered view |
| L6 Provenance and assurance | Traceability, freshness, reproducibility and audit | render receipt, validation report |

## Component responsibilities

- Source Adapter: read-only connector to one authorised upstream contract.
- Contract Validator: validates payload and version compatibility.
- Snapshot Registry: records source, time, hash and access scope.
- Projection Engine: transforms canonical records into a view model.
- View Registry: stores versioned visualisation specifications.
- Renderer: creates accessible interactive and static outputs.
- Provenance Inspector: exposes the lineage from visual element to source evidence.
- Export Service: creates reproducible outputs and manifests.

## Data flow

Source → Adapter → Validation → Snapshot → Projection → View Specification → Renderer → View/Export → Provenance Receipt.

## Non-functional requirements

- Deterministic transformations for a fixed input and renderer version.
- Responsive layout and mobile-first navigation.
- Accessible text alternatives and keyboard support.
- Privacy-aware filtering and redaction.
- Portable formats and provider-neutral adapters.
- Bounded resource consumption for large graphs and datasets.

## Integration boundary

SAEQE is the integration authority. SHEED consumes only approved contracts. EKTA, KAAVAAK, GTC, HAA-D-3 and other systems retain their own source-of-truth data. No shared writable database is assumed.
