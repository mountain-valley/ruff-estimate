# Runtime Output Contract

The runtime contract is **not** that every component returns a roof-area estimate.

Instead, every component returns a common envelope:

```json
{
  "component_id": "source.lidar_usgs_3dep_ept",
  "run_id": "uuid",
  "status": "success",
  "valid": true,
  "output_type": "lidar_point_cloud",
  "payload": {},
  "diagnostics": {},
  "warnings": [],
  "errors": [],
  "provenance": {}
}
```

The `payload` is type-specific and should validate against one of the schemas in `schema/payloads/`.

Examples:

- Geocoder -> `geocoded_point_v1`
- LiDAR source -> `lidar_point_cloud_v1`
- Footprint source -> `building_footprint_set_v1`
- Roof-area estimator -> `roof_area_estimate_v1`
- Selector -> `selected_component_plan_v1`
- Product decision -> `product_decision_v1`

This gives consistent orchestration and provenance while preserving different output types.
