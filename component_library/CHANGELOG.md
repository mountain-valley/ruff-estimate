# Changelog

## v0.4.0-draft-import

- Imported all 34 components from the uploaded draft registry.
- Created or merged canonical component YAML documents under the v0.3 schema structure.
- Added draft provenance fields to imported components.
- Added `references/uploaded-draft/` archive of the uploaded files.
- Added import manifest and draft import report.
- Added multi-source automated pipeline blueprint.
- Added new artifact IDs for source catalogs, property records, permits, research datasets, LoD2 models, obstruction detections, and development labels.


## v0.3.0

- Added component kinds: source, transformation, estimator, quality_assessor, selector, fusion, product_decision, development_only.
- Added common runtime result envelope.
- Added type-specific payload schemas.
- Added commercial/product-readiness fields.
- Removed manual review from production policy.
- Added development-only manual labeling component that is forbidden in production.
- Added separate LiDAR source components for USGS 3DEP EPT and OpenTopography API.
- Added LiDAR source selector as a separate component.