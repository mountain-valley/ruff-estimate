# Roof Measurement Pipeline Component Library

**Version:** 0.2.0  
**Date:** 2026-05-09  
**Purpose:** A reusable component registry for building a low-cost or free remote roof-measurement pipeline from an address.

This update adds paper-derived and open-source research components for LiDAR roof reconstruction, RGB+DSM roof-plane extraction, rooftop usable-area estimation, roof/superstructure datasets, and PV/obstruction detection.

The companion files are:

- `components.json`: machine-readable registry.
- `component_registry.csv`: spreadsheet-friendly registry.
- `agent_component_schema.md`: suggested schemas and agent contracts.
- `pipeline_blueprints.md`: example decision-tree and mixture-of-experts blueprints.
- `source_notes.md`: external source and paper references.

## Recommended storage strategy

Use **both**:

1. **`components.json` as the source of truth**  
   Agents can load this directly, filter by category, and compose pipeline plans.

2. **`README.md` / Markdown documentation for human review**  
   Humans can skim, edit, and audit assumptions/caveats.

3. **`component_registry.csv` for triage and spreadsheet review**  
   Useful for quickly marking implementation status, priority, ownership, and license review.

## Core idea

Roof measurement from an address can be decomposed as:

```text
address
  -> normalized address
  -> geocode
  -> parcel/building footprint
  -> projected CRS geometry
  -> roof pitch/facet/surface model
  -> area estimate
  -> confidence + warnings
```

The system should be a **cascaded mixture-of-experts**:

- deterministic decision tree for data availability,
- multiple independent estimators,
- quality-gated model combination,
- manual-review trigger for low-confidence cases.

## Component registry summary

| ID | Category | Component | Role |
|---|---|---|---|
| `addr_normalize` | address | Address normalization and parsing | Convert messy user-provided addresses into structured address fields and canonical strings. |
| `geocode_census` | geocoding | U.S. Census Geocoder | Free U.S. address-to-coordinate and geography lookup. |
| `geocode_nominatim` | geocoding | OpenStreetMap Nominatim geocoder | Open-source geocoder and reverse geocoder using OSM data. |
| `county_arcgis_discovery` | data_discovery | County/city ArcGIS REST service discovery | Find public parcel, address point, building footprint, permit, imagery, and zoning layers exposed by local GIS servers. |
| `parcel_query_arcgis` | parcel | County parcel query | Resolve geocode point to parcel polygon and parcel attributes. |
| `building_footprints_county` | building_footprints | County/city building footprints | Retrieve local building footprint polygons, often higher quality than national ML-generated footprints. |
| `building_footprints_microsoft_us` | building_footprints | Microsoft U.S. Building Footprints | Nationwide open fallback for building footprint polygons. |
| `building_footprints_osm` | building_footprints | OpenStreetMap building polygons via Overpass | Retrieve community-mapped building polygons and tags. |
| `footprint_selection` | matching | Correct-building selector | Choose the target roof/building among multiple candidate structures on or near a parcel. |
| `projected_crs_area` | geometry | Projected CRS geometry operations | Reproject geometries before computing area, length, distance, or buffer operations. |
| `lidar_3dep_ept` | elevation_lidar | USGS 3DEP LiDAR / EPT access | Fetch public point-cloud data around a building for roof-plane fitting. |
| `opentopography_lidar` | elevation_lidar | OpenTopography LiDAR/data API | Alternative or supplementary API access to topographic/LiDAR datasets. |
| `naip_imagery` | imagery | NAIP aerial imagery | Free U.S. aerial imagery for roof/footprint segmentation and visual QA. |
| `imagery_segmentation` | computer_vision | Roof/building segmentation from imagery | Estimate roof footprint/mask from overhead imagery. |
| `roof_plane_fit_lidar` | geometry_estimation | LiDAR roof-plane fitting | Fit planar roof facets from cropped point clouds and compute surface area. |
| `dsm_slope_area` | geometry_estimation | DSM/raster slope roof-area estimator | Estimate roof area from a digital surface model clipped to roof footprint/mask. |
| `footprint_pitch_estimator` | fallback_estimator | Footprint × pitch multiplier estimator | Cheap approximate roof surface area from projected footprint and pitch. |
| `assessor_records` | public_records | County assessor/property record retrieval | Retrieve property attributes and, where available, building sketches/roof attributes. |
| `permit_records` | public_records | Permit and plan-record retrieval | Find remodel/addition/roof permits and sometimes plan drawings that reveal roof geometry or data freshness. |
| `quality_gate_moe` | model_combination | Mixture-of-experts quality gate | Combine multiple roof-area estimates using data quality, uncertainty, and cross-model agreement. |
| `manual_review_workbench` | human_in_loop | Manual-review workbench | Handle difficult or low-confidence cases with a remote human-in-the-loop correction interface. |
| `google_solar_optional` | optional_paid_or_quota_api | Google Solar API optional benchmark | Optional direct roof segment/statistics source or validation benchmark; may not fit the 'free only' constraint at scale. |
| `paid_property_data_optional` | optional_paid_data | Paid property/parcel/building data aggregators | Optional fallback/enrichment for parcel/building/assessor attributes when public sources are inconsistent. |
| `id_point2roof_lidar_reconstruction` | research_lidar_geometry | Point2Roof LiDAR roof reconstruction | End-to-end research implementation for reconstructing 3D roof wireframes/models from airborne LiDAR point clouds; candidate high-end LiDAR expert for roof surface-area estimation. |
| `id_roof_plane_segmentation_lidar_research` | research_lidar_geometry | Research roof-plane segmentation from airborne LiDAR | Classical roof-plane segmentation method using hierarchical clustering, region growing, and boundary relabeling for airborne LiDAR roof points. |
| `id_planes4lod2_rgb_dsm` | research_rgb_dsm_geometry | PLANES4LOD2 RGB+DSM LoD2 reconstruction | Depth-attention FCN approach that predicts building sections and roof planes from orthorectified RGB imagery plus photogrammetric DSM, then vectorizes planes and constructs LoD2 models. |
| `id_roof3d_gpub_dataset` | research_dataset | ROOF3D / GPUB roof-plane dataset | Dataset/resource for individual building roof-plane and building-section detection; useful for training/evaluating RGB+DSM roof-plane instance segmentation. |
| `id_point2building_mesh_reconstruction` | research_lidar_geometry | Point2Building LiDAR mesh reconstruction | Learning-based method to reconstruct buildings as 3D polygonal meshes from airborne LiDAR point clouds; potentially useful as a full-building mesh expert. |
| `id_stdl_proj_rooftops` | research_rooftop_usable_area | STDL proj-rooftops usable-surface workflows | MIT-licensed workflows using aerial imagery and/or LiDAR point clouds to evaluate available rooftop surface by detecting occupied/free rooftop objects. |
| `id_rid_roof_information_dataset` | research_dataset | RID roof information dataset | Dataset and code for semantic segmentation of roof segments and roof superstructures for photovoltaic potential assessment. |
| `id_nrel_panel_segmentation` | research_pv_obstruction_detection | NREL Panel-Segmentation | MIT-licensed computer-vision package for detecting, locating, and characterizing solar PV installations from satellite and aerial imagery. |
| `id_rooftop_unet_segmentation_baseline` | research_imagery_segmentation | MIT U-Net rooftop segmentation baseline | MIT-licensed baseline repository for rooftop detection/segmentation from satellite imagery using U-Net-style image segmentation. |
| `id_3dbag_roofer_lod22` | research_lidar_geometry_optional_gpl | 3DBAG Roofer LoD2.2 reconstruction | Automatic LoD2.2 building reconstruction from a point cloud and 2D roofprint polygon; useful as a technical reference or optional GPL-compatible component. |
| `id_automatic_roof_plane_extraction` | research_imagery_geometry_optional | Automatic Roof Plane Extraction from aerial images | Research repository/framework for extracting inner roof planes from aerial images and generating LoD2 3D models. |

## Detailed components

### `addr_normalize` — Address normalization and parsing

**Category:** `address`

**Role:** Convert messy user-provided addresses into structured address fields and canonical strings.

**Inputs:**
- `raw_address_string`
- `optional city/state/zip hints`
- `country`

**Outputs:**
- `normalized_address`
- `address_parts`
- `parse_confidence`
- `warnings`

**Free/open sources and tools:**
- `libpostal`
- `usaddress`
- `custom regex/rules`

**Paid/optional sources and tools:**
- `Smarty`
- `Melissa`
- `Loqate`
- `Google Address Validation API`

**Resource/documentation links:**
- [libpostal GitHub](https://github.com/openvenues/libpostal)
- [usaddress GitHub](https://github.com/datamade/usaddress)

**Limits and caveats:**
- _None specified._

**Agent notes:** Run before geocoding. Preserve the original address. Normalize but do not destructively overwrite.

---

### `geocode_census` — U.S. Census Geocoder

**Category:** `geocoding`

**Role:** Free U.S. address-to-coordinate and geography lookup.

**Inputs:**
- `normalized_address OR batch CSV with ID, street, city, state, zip`

**Outputs:**
- `lat`
- `lon`
- `matched_address`
- `match_type`
- `tiger_line_id`
- `geographies`
- `geocode_confidence`

**Free/open sources and tools:**
- `Census Geocoder REST API`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [Census Geocoder documentation](https://www.census.gov/programs-surveys/geography/technical-documentation/complete-technical-documentation/census-geocoder.html)
- [Census Geocoder landing page](https://geocoding.geo.census.gov/geocoder/)
- [Batch address processing](https://geocoding.geo.census.gov/geocoder/geographies/addressbatch?form=)

**Limits and caveats:**
- `U.S.-focused`
- `Derived from MAF/TIGER address ranges; may interpolate and may not be true rooftop coordinates`
- `Batch files have documented record/size limits.`

**Agent notes:** Good default free geocoder. Use with a second geocoder or county address-point service when building-level precision matters.

---

### `geocode_nominatim` — OpenStreetMap Nominatim geocoder

**Category:** `geocoding`

**Role:** Open-source geocoder and reverse geocoder using OSM data.

**Inputs:**
- `address string OR lat/lon`

**Outputs:**
- `lat`
- `lon`
- `OSM object`
- `display_name`
- `address_parts`
- `importance`

**Free/open sources and tools:**
- `Nominatim public API`
- `self-hosted Nominatim`

**Paid/optional sources and tools:**
- `commercial Nominatim hosts`

**Resource/documentation links:**
- [Nominatim docs](https://nominatim.org/)
- [Reverse API docs](https://nominatim.org/release-docs/latest/api/Reverse/)
- [Usage policy](https://operations.osmfoundation.org/policies/nominatim/)

**Limits and caveats:**
- `Public endpoint usage is rate-limited by policy`
- `Reverse geocoding finds closest suitable OSM object, not necessarily the exact address`

**Agent notes:** Use sparingly or self-host for scale. Good cross-check for Census/Google/county results.

---

### `county_arcgis_discovery` — County/city ArcGIS REST service discovery

**Category:** `data_discovery`

**Role:** Find public parcel, address point, building footprint, permit, imagery, and zoning layers exposed by local GIS servers.

**Inputs:**
- `county_name`
- `state`
- `jurisdiction URLs`
- `search engine results`
- `ArcGIS REST service catalog URL`

**Outputs:**
- `candidate_service_urls`
- `layer_ids`
- `layer_names`
- `field_schema`
- `query_capabilities`
- `license_terms`

**Free/open sources and tools:**
- `ArcGIS REST Services Directory`
- `CKAN/open-data catalogs`
- `Socrata portals`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [ArcGIS Feature Service query operation](https://developers.arcgis.com/rest/services-reference/enterprise/query-feature-service/)
- [Esri query features documentation](https://developers.arcgis.com/documentation/portal-and-data-services/data-services/feature-services/query-features/)

**Limits and caveats:**
- `Layer schemas differ by county`
- `Some services require tokens`
- `Public viewing does not always imply bulk scraping permission`

**Agent notes:** Build adapters per jurisdiction. Store discovered service metadata and last successful query.

---

### `parcel_query_arcgis` — County parcel query

**Category:** `parcel`

**Role:** Resolve geocode point to parcel polygon and parcel attributes.

**Inputs:**
- `lat`
- `lon`
- `ArcGIS parcel layer URL`
- `optional address/APN`

**Outputs:**
- `parcel_polygon`
- `APN_or_PIN`
- `owner_name_if_public`
- `site_address`
- `land_area`
- `jurisdiction`
- `parcel_query_confidence`

**Free/open sources and tools:**
- `County GIS FeatureServer query`
- `state parcel aggregations`

**Paid/optional sources and tools:**
- `Regrid`
- `ATTOM`
- `CoreLogic/Cotality`

**Resource/documentation links:**
- [ArcGIS Feature Service query operation](https://developers.arcgis.com/rest/services-reference/enterprise/query-feature-service/)

**Limits and caveats:**
- `Parcel may contain multiple buildings`
- `Attributes and update frequency vary widely`
- `Ownership/contact fields may raise privacy/process concerns`

**Agent notes:** Use spatialRel=intersects for point-in-parcel. Store source URL and query timestamp.

---

### `building_footprints_county` — County/city building footprints

**Category:** `building_footprints`

**Role:** Retrieve local building footprint polygons, often higher quality than national ML-generated footprints.

**Inputs:**
- `parcel_polygon OR lat/lon`
- `building footprint layer URL`

**Outputs:**
- `footprint_polygons`
- `structure_type`
- `building_id`
- `source_date`
- `footprint_area_projected`
- `match_confidence`

**Free/open sources and tools:**
- `County/city ArcGIS FeatureServer layers`
- `local open data portals`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [ArcGIS Feature Service query operation](https://developers.arcgis.com/rest/services-reference/enterprise/query-feature-service/)

**Limits and caveats:**
- `May trace walls rather than roof eaves`
- `May omit porches/decks/outbuildings`
- `Coverage varies by jurisdiction`

**Agent notes:** Prefer over OSM/Microsoft when recent and locally maintained.

---

### `building_footprints_microsoft_us` — Microsoft U.S. Building Footprints

**Category:** `building_footprints`

**Role:** Nationwide open fallback for building footprint polygons.

**Inputs:**
- `lat/lon or bounding box`
- `state/region GeoJSON download`

**Outputs:**
- `building_footprint_polygons`
- `footprint_area_projected`
- `source_metadata`

**Free/open sources and tools:**
- `Microsoft USBuildingFootprints GitHub data`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [Microsoft U.S. Building Footprints](https://github.com/microsoft/USBuildingFootprints)
- [Raw README](https://raw.githubusercontent.com/Microsoft/USBuildingFootprints/master/README.md)

**Limits and caveats:**
- `Computer-generated from imagery`
- `May be stale or shifted`
- `May miss small/obscured structures`
- `ODbL license requirements`

**Agent notes:** Useful national fallback. Spatial-index by state/region before production use.

---

### `building_footprints_osm` — OpenStreetMap building polygons via Overpass

**Category:** `building_footprints`

**Role:** Retrieve community-mapped building polygons and tags.

**Inputs:**
- `lat`
- `lon`
- `radius OR bounding box`
- `Overpass QL query`

**Outputs:**
- `OSM ways/relations`
- `building_polygons`
- `tags`
- `OSM IDs`
- `source_timestamp`

**Free/open sources and tools:**
- `Overpass API`
- `OSM extracts`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API)
- [Overpass QL reference](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)
- [building=house tag](https://wiki.openstreetmap.org/wiki/Tag%3Abuilding%3Dhouse)

**Limits and caveats:**
- `Coverage/quality varies`
- `Public servers have fair-use constraints`
- `OSM tags are not guaranteed authoritative`

**Agent notes:** Great fallback and cross-check. Consider local extracts for bulk use.

---

### `footprint_selection` — Correct-building selector

**Category:** `matching`

**Role:** Choose the target roof/building among multiple candidate structures on or near a parcel.

**Inputs:**
- `geocode_point`
- `parcel_polygon`
- `candidate_footprints`
- `address_point`
- `assessor_attributes`
- `imagery_optional`

**Outputs:**
- `selected_footprint`
- `included_auxiliary_structures`
- `excluded_structures`
- `building_match_confidence`
- `warnings`

**Free/open sources and tools:**
- `Shapely/GeoPandas spatial predicates`
- `custom scoring rules`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [GeoPandas projections guide](https://geopandas.org/en/stable/docs/user_guide/projections.html)
- [GeoDataFrame.to_crs](https://geopandas.org/en/stable/docs/reference/api/geopandas.GeoDataFrame.to_crs.html)

**Limits and caveats:**
- `Parcels may include detached garage, shed, ADU, barn, or multiple residences`
- `Geocode point may fall on street segment rather than structure`

**Agent notes:** Return uncertainty. Do not silently assume largest polygon is the house.

---

### `projected_crs_area` — Projected CRS geometry operations

**Category:** `geometry`

**Role:** Reproject geometries before computing area, length, distance, or buffer operations.

**Inputs:**
- `geometry with known CRS`
- `target CRS choice`

**Outputs:**
- `geometry_projected`
- `area_m2_or_ft2`
- `length_m_or_ft`
- `projection_metadata`

**Free/open sources and tools:**
- `GeoPandas`
- `pyproj`
- `Shapely`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [GeoPandas estimate_utm_crs](https://geopandas.org/en/stable/docs/reference/api/geopandas.GeoDataFrame.estimate_utm_crs.html)
- [GeoDataFrame.to_crs](https://geopandas.org/en/stable/docs/reference/api/geopandas.GeoDataFrame.to_crs.html)
- [GeoPandas CRS guide](https://geopandas.org/en/stable/docs/user_guide/projections.html)

**Limits and caveats:**
- `Do not compute area in EPSG:4326 degrees`
- `Web Mercator is convenient for maps but not generally ideal for accurate area`

**Agent notes:** For one house, local UTM via estimate_utm_crs is usually fine. State Plane may be better if local data uses it.

---

### `lidar_3dep_ept` — USGS 3DEP LiDAR / EPT access

**Category:** `elevation_lidar`

**Role:** Fetch public point-cloud data around a building for roof-plane fitting.

**Inputs:**
- `building footprint/bounds in correct CRS`
- `EPT dataset URL or project index`
- `crop bounds/polygon`

**Outputs:**
- `cropped LAS/LAZ/point array`
- `point_density`
- `classification_summary`
- `source_project`
- `lidar_date_if_available`

**Free/open sources and tools:**
- `USGS 3DEP`
- `AWS Open Data EPT`
- `PDAL readers.ept`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [USGS 3DEP overview](https://www.usgs.gov/3d-elevation-program)
- [USGS 3DEP LiDAR AWS Open Data](https://registry.opendata.aws/usgs-lidar/)
- [PDAL readers.ept](https://pdal.io/en/2.9.0/stages/readers.ept.html)
- [Entwine Point Tile format](https://entwine.io/entwine-point-tile.html)

**Limits and caveats:**
- `Coverage, point density, and dates vary`
- `Tree cover and stale data can dominate error`
- `Some raw LAZ resources may be requester-pays or have missing CRS`

**Agent notes:** Prefer EPT for small spatial queries. Log EPT source, point density, CRS, and date.

---

### `opentopography_lidar` — OpenTopography LiDAR/data API

**Category:** `elevation_lidar`

**Role:** Alternative or supplementary API access to topographic/LiDAR datasets.

**Inputs:**
- `bounding box`
- `dataset ID`
- `API key if required`
- `classification filters`

**Outputs:**
- `point cloud tiles`
- `DEM/DSM rasters`
- `job metadata`
- `data source metadata`

**Free/open sources and tools:**
- `OpenTopography APIs`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [OpenTopography API docs](https://portal.opentopography.org/apidocs/)
- [OpenTopography developers](https://opentopography.org/developers)
- [Getting started](https://opentopography.org/start)

**Limits and caveats:**
- `Account/API limits can apply`
- `Dataset availability is regional`
- `Processing jobs may be asynchronous`

**Agent notes:** Useful for areas where OpenTopography indexes relevant local LiDAR or processed DSM/DEM data.

---

### `naip_imagery` — NAIP aerial imagery

**Category:** `imagery`

**Role:** Free U.S. aerial imagery for roof/footprint segmentation and visual QA.

**Inputs:**
- `lat/lon or bounding box`
- `year/filter`
- `image service or STAC/catalog access`

**Outputs:**
- `orthophoto tile/window`
- `RGB/NIR bands`
- `acquisition_year`
- `resolution`
- `cloud/tree cover indicators`

**Free/open sources and tools:**
- `USDA/NAIP`
- `USGS National Map NAIP ImageServer`
- `Google Earth Engine NAIP dataset`
- `Microsoft Planetary Computer NAIP`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [NAIP Hub Site](https://naip-usdaonline.hub.arcgis.com/)
- [NAIP data.gov entry](https://catalog.data.gov/dataset/national-agriculture-imagery-program-naip-imagery)
- [USGS NAIP archive](https://www.usgs.gov/centers/eros/science/usgs-eros-archive-aerial-photography-national-agriculture-imagery-program-naip)
- [USGS NAIP ImageServer](https://imagery.nationalmap.gov/arcgis/rest/services/USGSNAIPImagery/ImageServer)

**Limits and caveats:**
- `Leaf-on imagery can obscure roofs with trees`
- `Acquisition year varies`
- `Resolution may be insufficient for small roof details`

**Agent notes:** Good for QA, roof mask segmentation, vegetation detection using NIR, and manual-review overlays.

---

### `imagery_segmentation` — Roof/building segmentation from imagery

**Category:** `computer_vision`

**Role:** Estimate roof footprint/mask from overhead imagery.

**Inputs:**
- `orthophoto tile`
- `geotransform/CRS`
- `optional existing footprint priors`
- `trained model weights`

**Outputs:**
- `roof_mask_raster`
- `roof_polygon`
- `mask_confidence`
- `occlusion_score`
- `segmentation_warnings`

**Free/open sources and tools:**
- `OpenCV`
- `scikit-image`
- `PyTorch`
- `Segment Anything-style models`
- `SpaceNet-style datasets`

**Paid/optional sources and tools:**
- `commercial high-res imagery`

**Resource/documentation links:**
- [SpaceNet open data AWS registry](https://registry.opendata.aws/spacenet/)
- [Roboflow rooftop datasets search](https://universe.roboflow.com/search?q=class%3Arooftop)

**Limits and caveats:**
- `Imagery alone does not provide pitch/slope reliably`
- `Trees, shadows, solar panels, and roof color can cause errors`

**Agent notes:** Use for footprint/facet boundaries, not as a standalone roof surface area estimator unless pitch is known.

---

### `roof_plane_fit_lidar` — LiDAR roof-plane fitting

**Category:** `geometry_estimation`

**Role:** Fit planar roof facets from cropped point clouds and compute surface area.

**Inputs:**
- `cropped point cloud`
- `selected footprint`
- `local projected CRS`
- `ground estimate`
- `classification fields optional`

**Outputs:**
- `roof_facets`
- `plane_coefficients`
- `facet_areas_3d`
- `total_roof_area`
- `fit_residuals`
- `point_density`
- `quality_score`

**Free/open sources and tools:**
- `PDAL`
- `laspy`
- `numpy`
- `scikit-learn RANSAC`
- `shapely/geopandas`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [PDAL documentation](https://pdal.io/)
- [PDAL readers.ept](https://pdal.io/en/2.9.0/stages/readers.ept.html)
- [scikit-learn RANSACRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.RANSACRegressor.html)

**Limits and caveats:**
- `Can fail with low point density, trees, flat roofs with equipment, or stale LiDAR`
- `Facet polygonization is often harder than plane fitting`

**Agent notes:** Core formula: area_xy * sqrt(1 + a^2 + b^2) for plane z=ax+by+c.

---

### `dsm_slope_area` — DSM/raster slope roof-area estimator

**Category:** `geometry_estimation`

**Role:** Estimate roof area from a digital surface model clipped to roof footprint/mask.

**Inputs:**
- `DSM raster`
- `roof/footprint polygon`
- `local projected CRS`
- `cell size`

**Outputs:**
- `slope_raster`
- `surface_area_estimate`
- `quality_metrics`
- `warnings`

**Free/open sources and tools:**
- `rasterio`
- `richdem/GDAL`
- `USGS DEM/DSM if available`

**Paid/optional sources and tools:**
- `commercial DSM providers`

**Resource/documentation links:**
- [Rasterio documentation](https://rasterio.readthedocs.io/)
- [USGS 3DEP](https://www.usgs.gov/3d-elevation-program)

**Limits and caveats:**
- `DEM often represents bare earth, not roof; need DSM or first-surface data`
- `Coarse rasters blur roof planes`

**Agent notes:** Useful if a high-resolution DSM exists; otherwise prefer point-cloud plane fitting.

---

### `footprint_pitch_estimator` — Footprint × pitch multiplier estimator

**Category:** `fallback_estimator`

**Role:** Cheap approximate roof surface area from projected footprint and pitch.

**Inputs:**
- `projected footprint/facet area`
- `pitch_rise_per_12 OR pitch_prior_distribution`

**Outputs:**
- `roof_area_estimate`
- `roofing_squares`
- `pitch_multiplier`
- `uncertainty_range`

**Free/open sources and tools:**
- `GeoPandas/Shapely`
- `simple math`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [GeoPandas area/projection tools](https://geopandas.org/en/stable/docs/user_guide/projections.html)

**Limits and caveats:**
- `Weak for complex roofs with multiple pitches, dormers, hips/valleys, or large overhangs`
- `Pitch priors can be regionally biased`

**Agent notes:** Baseline fallback. Keep uncertainty wide unless pitch is observed.

---

### `assessor_records` — County assessor/property record retrieval

**Category:** `public_records`

**Role:** Retrieve property attributes and, where available, building sketches/roof attributes.

**Inputs:**
- `address`
- `parcel_id/APN`
- `county adapter`

**Outputs:**
- `living_area`
- `stories`
- `year_built`
- `garage_area`
- `basement_area`
- `property_card`
- `building_sketch`
- `roof_material/type optional`

**Free/open sources and tools:**
- `County assessor websites`
- `ArcGIS/public portals`
- `PDF/HTML parsers`

**Paid/optional sources and tools:**
- `ATTOM`
- `CoreLogic/Cotality`
- `Regrid enrichments`

**Resource/documentation links:**
- [Example: Cook County record cards](https://www.cookcountyassessor.com/records-directory)

**Limits and caveats:**
- `Definitions of living area vary`
- `Sketch availability varies`
- `HTML/PDF scraping is brittle`

**Agent notes:** Good for cross-checking selected footprint and stories; do not treat living area as roof area.

---

### `permit_records` — Permit and plan-record retrieval

**Category:** `public_records`

**Role:** Find remodel/addition/roof permits and sometimes plan drawings that reveal roof geometry or data freshness.

**Inputs:**
- `address`
- `parcel_id`
- `jurisdiction permit portal adapter`

**Outputs:**
- `permit_records`
- `permit_dates`
- `work_description`
- `attachments/plans_if_public`
- `roof_replacement/addition flags`

**Free/open sources and tools:**
- `City/county permit portals`
- `public-record request systems`

**Paid/optional sources and tools:**
- `permit-data aggregators`

**Resource/documentation links:**
- _None specified._

**Limits and caveats:**
- `Access varies widely`
- `Some attachments require records requests`
- `Old/unpermitted work may be missing`

**Agent notes:** Useful for data-date validation: if a major addition happened after LiDAR/imagery, downweight old geometry.

---

### `quality_gate_moe` — Mixture-of-experts quality gate

**Category:** `model_combination`

**Role:** Combine multiple roof-area estimates using data quality, uncertainty, and cross-model agreement.

**Inputs:**
- `expert_estimates`
- `expert_uncertainties`
- `source_quality_features`
- `building_match_features`
- `disagreement_features`

**Outputs:**
- `final_area_estimate`
- `confidence_score`
- `method_weights`
- `manual_review_flag`
- `warnings`

**Free/open sources and tools:**
- `scikit-learn`
- `xgboost/lightgbm optional`
- `custom rules`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [scikit-learn calibration guide](https://scikit-learn.org/stable/modules/calibration.html)

**Limits and caveats:**
- `Needs ground truth for honest calibration`
- `Weighted averaging can be worse than selecting a single high-quality estimator`

**Agent notes:** Start rule-based; later train/calibrate weights using validation roof reports or manual measurements.

---

### `manual_review_workbench` — Manual-review workbench

**Category:** `human_in_loop`

**Role:** Handle difficult or low-confidence cases with a remote human-in-the-loop correction interface.

**Inputs:**
- `imagery overlay`
- `footprint candidates`
- `LiDAR facets`
- `expert estimates`
- `warnings`

**Outputs:**
- `corrected roof/footprint polygons`
- `manual pitch labels`
- `review decision`
- `training labels`

**Free/open sources and tools:**
- `QGIS`
- `GeoJSON editors`
- `Leaflet/MapLibre web map`
- `Jupyter notebooks`

**Paid/optional sources and tools:**
- `Mapbox/Google basemap tiles if desired`

**Resource/documentation links:**
- [QGIS](https://qgis.org/)

**Limits and caveats:**
- `Not fully automated`
- `Basemap licensing must be respected for stored screenshots/derived data`

**Agent notes:** Essential for bootstrapping validation labels and preventing confident failures.

---

### `google_solar_optional` — Google Solar API optional benchmark

**Category:** `optional_paid_or_quota_api`

**Role:** Optional direct roof segment/statistics source or validation benchmark; may not fit the 'free only' constraint at scale.

**Inputs:**
- `lat`
- `lon`
- `API key`
- `quality filters`

**Outputs:**
- `buildingInsights`
- `wholeRoofStats.areaMeters2`
- `roofSegmentStats`
- `solarPotential`

**Free/open sources and tools:**
- `possible free-tier/limited testing depending on account/pricing`

**Paid/optional sources and tools:**
- `Google Maps Platform Solar API`

**Resource/documentation links:**
- [Building Insights request guide](https://developers.google.com/maps/documentation/solar/building-insights)
- [buildingInsights.findClosest reference](https://developers.google.com/maps/documentation/solar/reference/rest/v1/buildingInsights/findClosest)
- [Solar API overview](https://developers.google.com/maps/documentation/solar/overview)

**Limits and caveats:**
- `Pricing/coverage/terms apply`
- `Solar-oriented output may differ from total roofing-material area`
- `Must verify correct building and fields`

**Agent notes:** Useful as a benchmark or optional source, not required for the free pipeline.

---

### `paid_property_data_optional` — Paid property/parcel/building data aggregators

**Category:** `optional_paid_data`

**Role:** Optional fallback/enrichment for parcel/building/assessor attributes when public sources are inconsistent.

**Inputs:**
- `address OR APN OR lat/lon`

**Outputs:**
- `parcel attributes`
- `assessor data`
- `tax/deed fields`
- `building characteristics`
- `some footprint/roof-related enrichments depending on vendor`

**Free/open sources and tools:**
- _None specified._

**Paid/optional sources and tools:**
- `Regrid`
- `ATTOM`
- `CoreLogic/Cotality`

**Resource/documentation links:**
- [Regrid API](https://regrid.com/api)
- [ATTOM assessor data](https://www.attomdata.com/data/property-data/assessor-data/)
- [Cotality parcel data](https://www.cotality.com/products/parcel-data)

**Limits and caveats:**
- `Cost and licensing`
- `May aggregate same imperfect public records`
- `Not a substitute for measured roof geometry`

**Agent notes:** Treat as enrichment or fallback; track provenance to avoid circular validation.

---

### `id_point2roof_lidar_reconstruction` — Point2Roof LiDAR roof reconstruction

**Category:** `research_lidar_geometry`

**Role:** End-to-end research implementation for reconstructing 3D roof wireframes/models from airborne LiDAR point clouds; candidate high-end LiDAR expert for roof surface-area estimation.

**Inputs:**
- `cropped airborne LiDAR/roof point cloud`
- `building crop or footprint context`
- `model weights/training configuration`
- `local projected CRS`

**Outputs:**
- `predicted roof vertices`
- `predicted roof edges/wireframe`
- `3D roof model candidates`
- `derived roof facets after post-processing`
- `surface-area estimate after facet polygonization`

**Free/open sources and tools:**
- `Point2Roof PyTorch implementation`
- `PyTorch`
- `NumPy`
- `point-cloud preprocessing tools`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [Point2Roof GitHub](https://github.com/Li-Li-Whu/Point2Roof)
- [Point2Roof paper](https://www.sciencedirect.com/science/article/pii/S0924271622002362)

**Limits and caveats:**
- `GitHub repository lists MIT license`
- `Research implementation may assume specific point-cloud formats, training data, and preprocessing`
- `Must validate against USGS 3DEP point density and noise before production use`
- `May need custom post-processing to convert predicted roof model into area/facet outputs`

**Agent notes:** Use as the high-end LiDAR geometry expert. Run alongside simpler RANSAC/plane-fit estimates and compare disagreement before trusting it.

---

### `id_roof_plane_segmentation_lidar_research` — Research roof-plane segmentation from airborne LiDAR

**Category:** `research_lidar_geometry`

**Role:** Classical roof-plane segmentation method using hierarchical clustering, region growing, and boundary relabeling for airborne LiDAR roof points.

**Inputs:**
- `cropped roof point cloud`
- `building footprint/crop boundary`
- `local projected CRS`
- `seed/neighbor parameters`

**Outputs:**
- `roof plane labels`
- `plane coefficients`
- `roof plane boundaries`
- `segmentation diagnostics`
- `candidate roof facets for area computation`

**Free/open sources and tools:**
- `Reference paper algorithm`
- `GitHub source code if license review passes`
- `PDAL/laspy/scikit-learn style reimplementation`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [Remote Sensing paper](https://www.mdpi.com/2072-4292/12/9/1363)
- [Research source repository](https://github.com/Li-Li-Whu/RoofPlaneSementation)

**Limits and caveats:**
- `Repository license was not verified here; treat as algorithm reference until legal review`
- `Sensitive to point density, vegetation, and boundary accuracy`
- `Boundary relabeling/polygonization may require adaptation to small residential roofs`

**Agent notes:** Good template for a transparent, non-neural LiDAR plane expert. Prefer reimplementation unless the code license is explicitly acceptable.

---

### `id_planes4lod2_rgb_dsm` — PLANES4LOD2 RGB+DSM LoD2 reconstruction

**Category:** `research_rgb_dsm_geometry`

**Role:** Depth-attention FCN approach that predicts building sections and roof planes from orthorectified RGB imagery plus photogrammetric DSM, then vectorizes planes and constructs LoD2 models.

**Inputs:**
- `orthorectified RGB imagery`
- `photogrammetric DSM`
- `optional DTM/height normalization`
- `building footprint/crop`
- `model weights or reimplementation`

**Outputs:**
- `building-section masks`
- `roof-plane masks`
- `vectorized roof planes`
- `derived 3D planes`
- `ridge/intersection lines`
- `LoD2 model`
- `surface-area estimate after facet area computation`

**Free/open sources and tools:**
- `PLANES4LOD2 paper architecture`
- `PyTorch/TensorFlow reimplementation`
- `GPUB/Roof3D-style training data`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [PLANES4LOD2 paper](https://www.sciencedirect.com/science/article/pii/S0924271624001758)
- [PLANES4LOD2 PDF](https://elib.dlr.de/204005/1/1-s2.0-S0924271624001758-main.pdf)
- [GPUB dataset repository](https://github.com/dlrPHS/GPUB)

**Limits and caveats:**
- `Code/license not verified here; use as architecture template unless a permissive repo is confirmed`
- `Requires good DSM, orthophoto alignment, and height normalization`
- `European dataset/domain may not transfer directly to U.S. residential imagery`

**Agent notes:** Use as the main RGB+DSM fusion expert after the LiDAR branch. Especially useful when DSM/imagery are good and LiDAR-only plane boundaries are weak.

---

### `id_roof3d_gpub_dataset` — ROOF3D / GPUB roof-plane dataset

**Category:** `research_dataset`

**Role:** Dataset/resource for individual building roof-plane and building-section detection; useful for training/evaluating RGB+DSM roof-plane instance segmentation.

**Inputs:**
- `dataset download`
- `orthophoto/DSM tiles`
- `building-section/roof-plane labels`
- `license review`

**Outputs:**
- `training samples`
- `roof-plane labels`
- `building-section labels`
- `benchmark data for segmentation models`

**Free/open sources and tools:**
- `GPUB GitHub repository`
- `ROOF3D paper`
- `open geodata sources referenced by dataset`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [ROOF3D paper](https://isprs-annals.copernicus.org/articles/X-1-W1-2023/971/2023/)
- [GPUB GitHub](https://github.com/dlrPHS/GPUB)

**Limits and caveats:**
- `Dataset license/terms need verification before incorporation`
- `Data domain is Germany/Europe; model transfer to U.S. houses may require fine-tuning`
- `Useful for training/evaluation, not a standalone estimator`

**Agent notes:** Use as a training/evaluation source for roof-plane instance segmentation. Track license separately from code licenses.

---

### `id_point2building_mesh_reconstruction` — Point2Building LiDAR mesh reconstruction

**Category:** `research_lidar_geometry`

**Role:** Learning-based method to reconstruct buildings as 3D polygonal meshes from airborne LiDAR point clouds; potentially useful as a full-building mesh expert.

**Inputs:**
- `cropped airborne LiDAR point cloud`
- `building-level crop`
- `model weights/configuration`
- `local projected CRS`

**Outputs:**
- `3D polygonal mesh`
- `vertices/faces`
- `building/roof mesh diagnostics`
- `surface-area candidate from mesh faces`

**Free/open sources and tools:**
- `Point2Building GitHub repository`
- `PyTorch-style ML stack`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [Point2Building GitHub](https://github.com/prs-eth/point2building)
- [Point2Building arXiv](https://arxiv.org/abs/2403.02136)

**Limits and caveats:**
- `License not confirmed as MIT in this update; perform license review before direct reuse`
- `May output full mesh rather than roof-only facets, requiring roof-face classification`
- `Research code may be sensitive to training domain and point density`

**Agent notes:** Candidate advanced expert for complex roofs. Use as an optional comparator to Point2Roof and classical plane fitting.

---

### `id_stdl_proj_rooftops` — STDL proj-rooftops usable-surface workflows

**Category:** `research_rooftop_usable_area`

**Role:** MIT-licensed workflows using aerial imagery and/or LiDAR point clouds to evaluate available rooftop surface by detecting occupied/free rooftop objects.

**Inputs:**
- `aerial imagery`
- `LiDAR point cloud optional`
- `roof/building geometries`
- `trained/random-forest/segmentation workflow assets`

**Outputs:**
- `occupied/free rooftop surface classification`
- `obstruction masks`
- `usable rooftop area estimate`
- `QA artifacts`

**Free/open sources and tools:**
- `swiss-territorial-data-lab/proj-rooftops`
- `Open3D`
- `segment-geospatial`
- `random forest workflows`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [proj-rooftops GitHub](https://github.com/swiss-territorial-data-lab/proj-rooftops)
- [Project site](https://tech.stdl.ch/PROJ-ROOFTOPS/)

**Limits and caveats:**
- `GitHub repository lists MIT license`
- `Aimed at available/usable rooftop surface rather than total roofing-material area`
- `Swiss data/workflows may require adaptation to U.S. imagery and roof materials`

**Agent notes:** Use after total-area estimation to classify usable/occupied surface and support solar/obstruction workflows.

---

### `id_rid_roof_information_dataset` — RID roof information dataset

**Category:** `research_dataset`

**Role:** Dataset and code for semantic segmentation of roof segments and roof superstructures for photovoltaic potential assessment.

**Inputs:**
- `aerial images`
- `roof segment masks`
- `roof superstructure masks`
- `training/evaluation scripts`

**Outputs:**
- `roof segment labels`
- `roof superstructure labels`
- `trained segmentation model candidates`
- `PV/usable-area features`

**Free/open sources and tools:**
- `TUMFTM/RID repository`
- `Remote Sensing RID paper`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [RID GitHub](https://github.com/TUMFTM/RID)
- [RID paper](https://www.mdpi.com/2072-4292/14/10/2299)
- [RID2 Zenodo dataset](https://zenodo.org/records/14062580)

**Limits and caveats:**
- `Repository license is not MIT; prior search indicated LGPL-style licensing should be reviewed`
- `Designed for roof segments/superstructures and PV potential, not exact total roof surface area`
- `Dataset geography/domain may require adaptation`

**Agent notes:** Use for roof segment/superstructure detection and usable-area correction. Do not treat as a direct total roof area estimator.

---

### `id_nrel_panel_segmentation` — NREL Panel-Segmentation

**Category:** `research_pv_obstruction_detection`

**Role:** MIT-licensed computer-vision package for detecting, locating, and characterizing solar PV installations from satellite and aerial imagery.

**Inputs:**
- `satellite/aerial imagery`
- `candidate roof/parcel context`
- `model/scripts configuration`

**Outputs:**
- `solar panel masks/detections`
- `PV installation metadata`
- `roof-obstruction features`
- `quality diagnostics`

**Free/open sources and tools:**
- `NREL Panel-Segmentation`
- `Python CV/ML stack`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [Panel-Segmentation GitHub](https://github.com/NREL/Panel-Segmentation)
- [OSTI code record](https://www.osti.gov/servlets/purl/code-49010)
- [NREL paper/report PDF](https://docs.nlr.gov/docs/fy23osti/82613.pdf)

**Limits and caveats:**
- `GitHub/OSTI listing indicates MIT license`
- `Detects panels/metadata, not roof geometry itself`
- `Useful mostly for subtracting/flagging PV-obstructed roof area`

**Agent notes:** Optional obstruction expert for solar panels. Feed detections into usable-area estimates and warning flags.

---

### `id_rooftop_unet_segmentation_baseline` — MIT U-Net rooftop segmentation baseline

**Category:** `research_imagery_segmentation`

**Role:** MIT-licensed baseline repository for rooftop detection/segmentation from satellite imagery using U-Net-style image segmentation.

**Inputs:**
- `satellite/aerial imagery tiles`
- `roof masks/labels`
- `training configuration`
- `georeferencing information for production use`

**Outputs:**
- `roof mask raster`
- `roof polygon after vectorization`
- `segmentation confidence/diagnostics`

**Free/open sources and tools:**
- `abhirup-ghosh rooftop U-Net repository`
- `PyTorch/Keras-style CV stack`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [Rooftop Detection U-Net GitHub](https://github.com/abhirup-ghosh/rooftop-detection-unet-image-segmentation)
- [Repository license file](https://github.com/abhirup-ghosh/rooftop-detection-unet-image-segmentation/blob/main/LICENSE)

**Limits and caveats:**
- `GitHub repository lists MIT license`
- `Likely a baseline/prototype rather than production-grade model`
- `Imagery segmentation alone does not estimate pitch or 3D surface area`

**Agent notes:** Good simple baseline for roof-mask extraction. Use as an imagery expert and compare against footprint/parcel data.

---

### `id_3dbag_roofer_lod22` — 3DBAG Roofer LoD2.2 reconstruction

**Category:** `research_lidar_geometry_optional_gpl`

**Role:** Automatic LoD2.2 building reconstruction from a point cloud and 2D roofprint polygon; useful as a technical reference or optional GPL-compatible component.

**Inputs:**
- `point cloud`
- `2D roofprint polygon`
- `reconstruction parameters`

**Outputs:**
- `LoD1.2/LoD1.3/LoD2.2 building model`
- `roof surfaces`
- `mesh/model output`

**Free/open sources and tools:**
- `3DBAG Roofer`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [3DBAG Roofer GitHub](https://github.com/3DBAG/roofer)

**Limits and caveats:**
- `GPL-3.0 license; may be incompatible with permissive/proprietary distribution`
- `Requires roofprint polygon and point cloud`
- `May be best treated as reference unless GPL use is acceptable`

**Agent notes:** Optional GPL branch/reference for LoD2 reconstruction. Do not mix into MIT-only codebase without license review.

---

### `id_automatic_roof_plane_extraction` — Automatic Roof Plane Extraction from aerial images

**Category:** `research_imagery_geometry_optional`

**Role:** Research repository/framework for extracting inner roof planes from aerial images and generating LoD2 3D models.

**Inputs:**
- `aerial images`
- `roof plane labels or trained model`
- `building footprint/crop`
- `optional DSM/height information for 3D modeling`

**Outputs:**
- `roof plane delineations`
- `roof plane masks`
- `LoD2 model artifacts`
- `geometry diagnostics`

**Free/open sources and tools:**
- `Automatic_Roof_Plane_Extraction repository`

**Paid/optional sources and tools:**
- _None specified._

**Resource/documentation links:**
- [Automatic Roof Plane Extraction GitHub](https://github.com/carecamp93/Automatic_Roof_Plane_Extraction)

**Limits and caveats:**
- `License not verified; do not reuse code until license review passes`
- `Research/prototype workflow likely requires adaptation`
- `Image-only plane delineation still needs height/pitch source for surface area`

**Agent notes:** Useful as an algorithmic reference for imagery-based roof-plane delineation, especially as a comparator to PLANES4LOD2-style fusion.

---

## High-priority MVP components

For the free/low-cost MVP, implement in this order:

1. `addr_normalize`
2. `geocode_census`
3. `county_arcgis_discovery`
4. `parcel_query_arcgis`
5. `building_footprints_county`
6. `building_footprints_microsoft_us`
7. `building_footprints_osm`
8. `footprint_selection`
9. `projected_crs_area`
10. `lidar_3dep_ept`
11. `roof_plane_fit_lidar`
12. `id_point2roof_lidar_reconstruction` when compatible LiDAR data is available
13. `id_planes4lod2_rgb_dsm` when DSM+RGB data is available
14. `footprint_pitch_estimator` as fallback
15. `quality_gate_moe`
16. `manual_review_workbench`

## Notes on legal and operational risk

- Check terms of service, licensing, robots.txt, and fair-use policies before crawling or bulk querying.
- Store provenance with every estimate: source URLs, timestamps, CRS, data date, and quality diagnostics.
- Avoid claiming exactness unless the method truly supports it. Prefer “estimate,” “confidence,” and “warnings.”
- Treat public records as useful but inconsistent; assessor living area is not roof area.
- Do not compute area directly in longitude/latitude degrees. Reproject first.
- Treat paper code and datasets with “license unknown” as references until legal review is complete.
