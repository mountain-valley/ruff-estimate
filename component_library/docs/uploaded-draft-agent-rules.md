# Agent Component Schema

This schema is intended for LLM agents that will plan, call, and validate roof-measurement components.

## Component object

```json
{
  "id": "lidar_3dep_ept",
  "name": "USGS 3DEP LiDAR / EPT access",
  "category": "elevation_lidar",
  "role": "Fetch public point-cloud data around a building for roof-plane fitting.",
  "inputs": ["building footprint/bounds in correct CRS"],
  "outputs": ["cropped point cloud", "point_density"],
  "free_sources_tools": ["USGS 3DEP", "PDAL"],
  "paid_sources_tools": [],
  "links": [{"label": "PDAL readers.ept", "url": "https://pdal.io/en/2.9.0/stages/readers.ept.html"}],
  "limits_caveats": ["Coverage and dates vary"],
  "agent_notes": "Prefer EPT for small spatial queries."
}
```

## Runtime estimate object

Each estimator should return this structure:

```json
{
  "component_id": "roof_plane_fit_lidar",
  "valid": true,
  "area_ft2": 2430.0,
  "sigma_ft2": 175.0,
  "quality_score": 0.82,
  "method": "lidar_plane_fit",
  "diagnostics": {
    "points_per_m2": 8.1,
    "median_plane_residual_m": 0.07,
    "num_planes": 5,
    "selected_crs": "EPSG:32612"
  },
  "warnings": [
    "Tree cover near north roof plane",
    "LiDAR date may predate recent addition"
  ],
  "provenance": {
    "source_urls": [],
    "query_timestamp_utc": "",
    "data_dates": []
  }
}
```

## Agent planning rules

1. Always identify the geocode, parcel, and selected building before estimating area.
2. Always convert geometries to a projected CRS before computing area, length, distance, or buffer.
3. Run high-quality components first, but keep fallback estimators available.
4. Reject invalid expert estimates before combining.
5. Return area, uncertainty/range, confidence, source provenance, and warnings.
6. Trigger manual review when building matching is weak, LiDAR quality is poor, or independent estimates disagree strongly.

## Manual-review trigger examples

```json
{
  "manual_review_required": true,
  "reasons": [
    "Top two expert estimates differ by more than 20%",
    "Multiple candidate buildings on parcel",
    "LiDAR point density below threshold"
  ]
}
```

## Optional research-resource metadata

Paper-derived components should additionally track license and maturity explicitly. These fields can be included in `agent_notes` or added as first-class fields later:

```json
{
  "license_review": "mit | apache-2.0 | gpl-3.0 | lgpl-3.0 | cc-by | unknown | blocked",
  "research_maturity": "paper_only | dataset | prototype_repo | reusable_library | production_ready",
  "recommended_use": "direct_component | algorithm_reference | training_data | benchmark | optional_comparator",
  "paper_citation": "...",
  "code_license_url": "..."
}
```

Agent rules for paper-derived components:

1. Do not import code from repositories marked `unknown`, `GPL`, or `LGPL` into a permissive/proprietary project until license review is complete.
2. Prefer MIT/Apache/BSD components for direct implementation.
3. Treat paper-only methods as algorithm references and reimplement only the required pieces.
4. Record dataset geography/domain, because roof/imagery models may not transfer across countries, sensors, or roof styles.
5. Keep simple baseline estimators even when advanced research components are available; they are useful for sanity checks and disagreement detection.



## v0.4 adaptation note

The uploaded draft included manual-review triggers. In this revised commercial/fully automated structure, those triggers are interpreted as **automated escalation triggers**:

- try another source,
- use a fallback estimator,
- widen uncertainty,
- return `cannot_estimate`, or
- block the source until commercial terms are reviewed.

They should not route to a human review step in production.
