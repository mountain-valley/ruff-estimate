# Pipeline Blueprints

## Blueprint 1: Free best-quality estimator

```text
address
  -> addr_normalize
  -> geocode_census + optional geocode_nominatim
  -> county_arcgis_discovery
  -> parcel_query_arcgis
  -> building_footprints_county
      fallback -> building_footprints_microsoft_us
      fallback -> building_footprints_osm
  -> footprint_selection
  -> projected_crs_area
  -> lidar_3dep_ept
  -> roof_plane_fit_lidar
  -> id_point2roof_lidar_reconstruction (optional high-end LiDAR expert)
  -> quality_gate_moe
  -> result
```

Best when 3DEP LiDAR is available, current, dense enough, and not obstructed by trees. Run `roof_plane_fit_lidar` and `id_point2roof_lidar_reconstruction` in parallel when possible so the simple geometric estimator can sanity-check the research model.

## Blueprint 2: Free RGB+DSM research estimator

```text
address
  -> addr_normalize
  -> geocode
  -> parcel/building footprint resolution
  -> naip_imagery or local orthophoto source
  -> DSM source or photogrammetric DSM
  -> id_planes4lod2_rgb_dsm
  -> projected_crs_area
  -> quality_gate_moe
  -> result
```

Best when high-quality orthophotos and DSM data are available and well aligned. Use ROOF3D/GPUB-style resources for training or benchmarking, subject to license review.

## Blueprint 3: Free fast fallback

```text
address
  -> addr_normalize
  -> geocode_census
  -> footprint source
  -> projected_crs_area
  -> footprint_pitch_estimator
  -> quality_gate_moe
  -> result with wide uncertainty
```

Best for fast screening or areas without usable LiDAR/DSM. It should report a broad confidence interval.

## Blueprint 4: Public-record enriched pipeline

```text
address
  -> geocode
  -> parcel
  -> assessor_records
  -> permit_records
  -> footprint/pitch estimator
  -> compare against LiDAR/RGB+DSM/footprint estimate
  -> quality_gate_moe
```

Best when a county exposes building sketches, permits, or roof attributes.

## Blueprint 5: Usable-roof and obstruction pipeline

```text
total roof estimate
  -> id_stdl_proj_rooftops
  -> id_rid_roof_information_dataset optional model/data reference
  -> id_nrel_panel_segmentation optional PV panel detector
  -> obstruction masks / occupied surface
  -> usable roof area
  -> warnings
```

Best when the downstream target is solar/PV suitability, usable roof area, or roof surface excluding obstructions. For pure roofing-material area, this branch is optional.

## Blueprint 6: Human-in-the-loop validation

```text
low-confidence automated case
  -> create imagery/footprint/LiDAR overlay
  -> manual_review_workbench
  -> corrected footprint/facets/pitch
  -> final estimate
  -> save labels for training/calibration
```

Use this for bootstrapping a labeled validation set.

## Research component decision rules

```text
if LiDAR is dense/current and building crop is reliable:
    run roof_plane_fit_lidar
    run id_point2roof_lidar_reconstruction
    optionally run id_point2building_mesh_reconstruction

if RGB orthophoto + DSM are aligned and high quality:
    run id_planes4lod2_rgb_dsm
    use id_roof3d_gpub_dataset for training/evaluation if license permits

if estimating usable roof area or PV potential:
    run id_stdl_proj_rooftops
    run id_rid_roof_information_dataset-derived detector if license permits
    run id_nrel_panel_segmentation for PV panels

if only footprint exists:
    run footprint_pitch_estimator
```

## Mixture-of-experts combination

Let each estimator produce:

```text
(area_ft2, sigma_ft2, quality_score, validity, diagnostics, warnings)
```

Reject invalid estimators, then compute an initial rule-based weight:

```text
raw_weight_k = quality_score_k / max(sigma_ft2_k, sigma_floor)^2
weight_k = raw_weight_k / sum_j raw_weight_j
final_area = sum_k weight_k * area_k
```

Later, replace `quality_score_k` with a calibrated probability that estimator `k` is reliable for the current case.

## Recommended final output

```json
{
  "address": "...",
  "roof_area_ft2": 2430,
  "roof_area_range_ft2": [2260, 2600],
  "roofing_squares": 24.3,
  "confidence": 0.78,
  "review_required": false,
  "method_weights": [
    {"component_id": "roof_plane_fit_lidar", "weight": 0.40, "area_ft2": 2410},
    {"component_id": "id_point2roof_lidar_reconstruction", "weight": 0.42, "area_ft2": 2445},
    {"component_id": "footprint_pitch_estimator", "weight": 0.18, "area_ft2": 2360}
  ],
  "warnings": []
}
```
