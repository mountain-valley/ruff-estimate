# Roof Estimator Component Library v0.3

This is a revised starter structure for building a **commercial, fully automated roof-measurement estimator** from an address.

The design goals are:

1. Treat each API, dataset, model, and processing step as a separate component.
2. Keep components approach-agnostic: source, transformation, estimator, quality-assessor, selector, fusion, product-decision, and development-only components can all coexist.
3. Use a common runtime envelope for every component, while allowing type-specific payload schemas.
4. Make commercial/product-readiness, licensing, terms-of-use, provenance, and automated failure handling first-class.
5. Exclude manual review from production pipelines. Manual labeling/QA tools are allowed only as development-only components.

## Core distinction

```text
Artifact schemas = data objects passed between components
Component schemas = reusable capabilities that produce/transform artifacts
Runtime result envelope = standardized wrapper for any component result
Payload schemas = type-specific data returned inside the envelope
Pipeline schemas = graphs/decision procedures over components
Policies = commercial, automation, licensing, fallback, and return/no-return rules
```

## Recommended source-of-truth strategy

- `components/**/*.yaml` are the canonical human-editable component definitions.
- `views/components.agent.json` is a compact agent-facing registry generated from canonical definitions.
- `views/component_registry.csv` is a spreadsheet-friendly triage/status view.
- `schema/` contains JSON Schemas for validation.
- `pipelines/` contains example fully automated production blueprints.
- `components/development_only/` can contain manual annotation tools, but they must not appear in production pipelines.

## What changed from v0.2-style drafts

- Runtime output is now a common **envelope** plus type-specific **payload**.
- Not every component returns an area estimate.
- Two APIs that provide similar data are two separate source components.
- Manual review has been removed from production paths.
- Commercial licensing and terms review are first-class fields.
- Product-decision components return one of:
  - `return_estimate`
  - `return_estimate_with_low_confidence`
  - `use_fallback_source`
  - `cannot_estimate`

## Minimal production flow

```text
address
  -> address normalization
  -> geocode
  -> parcel / building candidate discovery
  -> selected building
  -> source selection
  -> LiDAR / imagery / footprint retrieval
  -> geometry normalization
  -> roof area estimators
  -> quality assessment
  -> fusion
  -> product decision
  -> final automated report or cannot-estimate response
```

## Important commercial constraint

A component being technically useful does not imply it is safe for a commercial product. Each component includes commercialization and production fields to help prevent accidental use of legally incompatible code, data, APIs, or derived outputs.


## v0.4 uploaded-draft import

The uploaded draft registry has been imported into this structure. Its original files are preserved under `references/uploaded-draft/`, and each imported component has a canonical YAML file with:

- normalized component kind,
- canonical artifact inputs/outputs,
- common runtime-envelope metadata,
- draft provenance in `draft_import`,
- commercial/product-readiness fields,
- production manual-review disabled.

See `docs/draft-import-report.md` and `references/uploaded-draft/import-manifest.yaml`.
