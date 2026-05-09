# Uploaded Draft Import Report

Imported the uploaded draft registry into the v0.3 commercial/fully automated schema structure.

## Summary

- Draft components processed: 34
- New canonical component files created: 24
- Existing v0.3 component files enriched/merged: 10
- Research/reference components added: 11
- Original draft files copied to: `references/uploaded-draft/`

## Key mapping decisions

1. Each distinct API/source remains a separate source component. For example, USGS 3DEP EPT and OpenTopography LiDAR are separate components.
2. Uploaded manual-review material was preserved only as a development-only component and as automated escalation logic. It is not allowed in production pipelines.
3. Research repositories and papers were imported as `research.*` components with `planning_priority: research_reference` and production/commercial status set to `unknown` unless the draft provided enough license information for a safer provisional classification.
4. Draft free-text inputs/outputs were canonicalized into artifact IDs while preserving the original strings under each component's `draft_import` field.
5. The imported components use the common runtime envelope. When no specific payload schema exists yet, they use `component_specific_payload_v1` as a placeholder.

## Next cleanup steps

- Replace placeholder `component_specific_payload_v1` payloads with precise payload schemas for high-priority imported components.
- Complete commercial terms review for each source/API/data component.
- Decide which research components should remain as references versus reimplemented production components.
- Add validation fixtures and expected outputs for the production-priority components.
