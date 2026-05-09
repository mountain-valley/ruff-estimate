# Remote Roof-Measurement Estimation Plan, v2

**Date:** 2026-05-09  
**Purpose:** Build a low-cost or free pipeline that starts from a **house address** and estimates **roof surface area** remotely using public records, open geospatial data, LiDAR, imagery, machine learning, scripted API calls, respectful web crawling where permitted, and optional human review.  
**Constraint:** Avoid paid roof-measurement APIs as the default production dependency. Paid APIs may still be useful as optional benchmarks, or validation labels.

## 1. Core measurement problem

A building footprint is the roof's **horizontal projection**. The roof surface area is larger when the roof has pitch, hips, valleys, dormers, or multiple facets.

For a roof facet with horizontal polygon $P_i$ and fitted plane

$$
z_i(x,y)=a_i x+b_i y+c_i,
$$

the 3D surface area is

$$
A_i = \operatorname{area}_{xy}(P_i)\sqrt{1+a_i^2+b_i^2}.
$$

The total roof estimate is

$$
A_{\text{roof}}
= \sum_i \operatorname{area}_{xy}(P_i)\sqrt{1+a_i^2+b_i^2}.
$$

Everything in the system is about estimating:

1. the correct building for the address;
2. the roof/facet polygons $P_i$;
3. the slope parameters $a_i,b_i$ or equivalent pitch/azimuth;
4. which structures are included or excluded;
5. the uncertainty and provenance of the result.

---

## 2. Important CRS rule

Do **not** compute area directly in longitude/latitude coordinates such as EPSG:4326. Those coordinates are angular degrees, not meters or feet. Before calculating area, length, distance, buffer, or roof-plane slopes, reproject geometries into a local projected CRS.

For one house, a local UTM CRS is usually enough:

```python
import geopandas as gpd

gdf = gdf.set_crs("EPSG:4326")
local_crs = gdf.estimate_utm_crs()
gdf_local = gdf.to_crs(local_crs)

area_m2 = gdf_local.geometry.area.iloc[0]
area_ft2 = area_m2 * 10.7639
```

For LiDAR roof-plane fitting, $x,y,z$ should be in compatible linear units. If $x,y$ are degrees and $z$ is meters, then the plane slopes become meaningless.

Do **not** use Web Mercator (EPSG:3857) for accurate building area unless you understand the distortion and accept the error budget.

Useful references:

- GeoPandas `estimate_utm_crs`: https://geopandas.org/en/stable/docs/reference/api/geopandas.GeoDataFrame.estimate_utm_crs.html
- GeoPandas `to_crs`: https://geopandas.org/en/stable/docs/reference/api/geopandas.GeoDataFrame.to_crs.html
- GeoPandas CRS/projection guide: https://geopandas.org/en/stable/docs/user_guide/projections.html

---

## 3. Best overall architecture

The best design is a **cascaded mixture-of-experts** system:

```text
address
  -> address normalization
  -> geocoding
  -> parcel/building resolution
  -> evidence collection
  -> expert estimators
  -> validity checks
  -> quality-gated model combination
  -> roof area + uncertainty + warnings + provenance
```

The system should have two layers:

1. **Hard decision tree:** determines which data sources and estimators are valid for a case.
2. **Soft mixture/gating model:** combines valid estimates using confidence, source quality, and cross-estimator agreement.

Do not force one global estimator. Different counties expose different records; LiDAR quality varies; roofs vary; and public imagery can be stale, misaligned, or tree-obscured.

---

## 4. Recommended decision tree

```text
START: address

1. Normalize address
   -> addr_normalize

2. Geocode
   -> geocode_census
   -> optional geocode_nominatim or county geocoder cross-check
   -> reject/flag if ambiguous

3. Resolve parcel and building
   -> county_arcgis_discovery
   -> parcel_query_arcgis
   -> building_footprints_county
      fallback: building_footprints_microsoft_us
      fallback: building_footprints_osm
   -> footprint_selection

4. Project geometry
   -> projected_crs_area

5. Collect roof evidence
   -> lidar_3dep_ept or opentopography_lidar
   -> naip_imagery or local orthophotos
   -> optional DSM/photogrammetric surface
   -> assessor_records and permit_records

6. Run expert estimators
   -> simple LiDAR plane fitting
   -> Point2Roof-style LiDAR reconstruction
   -> RGB+DSM PLANES4LOD2-style reconstruction
   -> footprint × pitch fallback
   -> public-record/assessor fallback
   -> usable-area/obstruction branch if needed

7. Reject invalid estimates
   -> low point density
   -> bad building match
   -> stale data after known addition
   -> impossible roof topology
   -> extreme cross-model disagreement

8. Combine valid estimates
   -> quality_gate_moe

9. Return
   -> roof_area_ft2
   -> roofing_squares
   -> uncertainty/range
   -> confidence
   -> method weights
   -> warnings
   -> provenance
```

---

## 5. Expert estimators

### 5.1 LiDAR plane-fit expert

This is the best transparent free estimator.

Inputs:

- selected building footprint;
- cropped LiDAR point cloud;
- local projected CRS;
- ground estimate/classification;
- optional imagery mask.

Process:

1. crop LiDAR to building footprint plus buffer;
2. remove ground and vegetation where possible;
3. keep likely roof points;
4. fit roof planes with RANSAC or robust clustering;
5. polygonize plane inliers;
6. compute $A_i = A_{xy}\sqrt{1+a_i^2+b_i^2}$;
7. sum facets.

Strengths:

- interpretable;
- works without training data;
- gives slopes and areas directly;
- useful as a sanity check for neural/research models.

Weaknesses:

- facet polygonization is often harder than plane fitting;
- low point density can miss dormers and small facets;
- trees and stale LiDAR can dominate error;
- overhangs may be missing if using wall footprints.

### 5.2 Point2Roof-style LiDAR reconstruction expert

Use Point2Roof as the high-end LiDAR reconstruction expert. Point2Roof is a PyTorch implementation for end-to-end 3D building roof modeling from airborne LiDAR point clouds, and the repository lists an MIT license.

Recommended usage:

```text
if LiDAR is dense/current and crop/building match is reliable:
    run simple roof_plane_fit_lidar
    run Point2Roof-style reconstruction
    compare estimates and topology
else:
    skip or heavily downweight Point2Roof branch
```

Resource:

- Point2Roof GitHub: https://github.com/Li-Li-Whu/Point2Roof
- Point2Roof paper: https://www.sciencedirect.com/science/article/pii/S0924271622002362

### 5.3 Classical roof-plane segmentation from LiDAR

The roof-plane segmentation paper/repository is useful as an algorithmic template for a non-neural expert using hierarchical clustering, region growing, and boundary relabeling.

Recommended usage:

- treat as a transparent algorithm reference;
- reimplement if license is unclear;
- compare against both simple RANSAC and Point2Roof.

Resources:

- Paper: https://www.mdpi.com/2072-4292/12/9/1363
- Repository: https://github.com/Li-Li-Whu/RoofPlaneSementation

### 5.4 RGB+DSM roof-plane expert

Use a PLANES4LOD2-style branch when high-quality orthophotos and DSM data are available. PLANES4LOD2 predicts building sections and roof planes from orthorectified RGB imagery plus a photogrammetric DSM, then vectorizes planes and constructs LoD2 models.

Recommended usage:

```text
if aligned RGB orthophoto + DSM are available:
    run PLANES4LOD2-style roof-plane prediction
    vectorize predicted sections/planes
    fit heights/slopes from DSM
    compute 3D surface area
```

Resources:

- PLANES4LOD2 paper: https://www.sciencedirect.com/science/article/pii/S0924271624001758
- DLR PDF: https://elib.dlr.de/204005/1/1-s2.0-S0924271624001758-main.pdf
- GPUB dataset repository: https://github.com/dlrPHS/GPUB

### 5.5 Point2Building / full mesh expert

Point2Building reconstructs buildings as 3D polygonal meshes from airborne LiDAR point clouds. This is potentially useful for complex roofs, but it may output full building meshes rather than roof-only facets, so you may need roof-face classification and area extraction.

Resources:

- Point2Building GitHub: https://github.com/prs-eth/point2building
- arXiv paper: https://arxiv.org/abs/2403.02136

### 5.6 3DBAG Roofer LoD2.2 reconstruction

3DBAG Roofer can reconstruct LoD2.2 buildings from point clouds and roofprint polygons. It is technically relevant, but license compatibility matters: the component-library note treats it as GPL-3.0 and therefore potentially incompatible with an MIT-only or proprietary codebase.

Resource:

- 3DBAG Roofer: https://github.com/3DBAG/roofer

### 5.7 Automatic Roof Plane Extraction from aerial images

This is a research/prototype framework for extracting inner roof planes from aerial images and generating LoD2 models. It may be useful as a comparator or algorithmic reference for imagery-based roof-plane delineation.

Resource:

- Automatic Roof Plane Extraction GitHub: https://github.com/carecamp93/Automatic_Roof_Plane_Extraction

### 5.8 Footprint × pitch fallback

This remains the cheap fallback when there is no usable LiDAR/DSM:

$$
A_{\text{roof}}
\approx
A_{\text{footprint}}
\sqrt{1+\left(\frac{r}{12}\right)^2},
$$

where $r/12$ is the pitch. If pitch is unknown, use a wide prior and report broad uncertainty.

Common pitch multipliers (single-plane approximation):

| Pitch | Multiplier $\sqrt{1+(r/12)^2}$ |
|---:|---:|
| 3/12 | 1.031 |
| 4/12 | 1.054 |
| 5/12 | 1.083 |
| 6/12 | 1.118 |
| 7/12 | 1.158 |
| 8/12 | 1.202 |
| 9/12 | 1.250 |
| 10/12 | 1.302 |
| 12/12 | 1.414 |

If no pitch is known, a coarse prior by building style (still report wide uncertainty):

| Case | Suggested multiplier |
|---|---:|
| Flat / low slope | 1.00–1.05 |
| Typical residential | 1.10–1.20 |
| Steep roof | 1.25–1.45 |
| Unknown fallback | 1.15 |

---

## 6. LiDAR + imagery + sun/shadow fusion

A strong research-grade free pipeline should fuse three noisy signals:

1. **LiDAR/DSM:** gives sparse/noisy 3D height evidence.
2. **Imagery:** gives roof outlines, ridges, valleys, material changes, and visual boundaries.
3. **Sun/shadows:** gives auxiliary height and slope constraints if image timestamp and sun position are known.

This should be treated as **sensor fusion**, not deterministic geometry extraction.

A clean optimization viewpoint is:

$$
\min_{\text{roof model}}
\lambda_L E_{\text{LiDAR}}
+\lambda_I E_{\text{image}}
+\lambda_S E_{\text{shadow}}
+\lambda_G E_{\text{geometry prior}}.
$$

Where:

- $E_{\text{LiDAR}}$ penalizes distances from LiDAR roof points to fitted planes;
- $E_{\text{image}}$ penalizes mismatch between projected roof edges and image edges/segments;
- $E_{\text{shadow}}$ penalizes mismatch between rendered shadows and observed shadows;
- $E_{\text{geometry prior}}$ penalizes impossible slopes, broken topology, tiny spurious planes, and implausible roof geometry.

Sun/shadow branch caveats:

- needs image timestamp and sun position;
- shadows may fall on trees, neighboring buildings, terrain, or other roof facets;
- orthorectification can distort shadow geometry;
- tree shadows and roof material can confuse segmentation;
- use shadows mostly as a weak constraint or validation signal, not the primary estimator.

---

## 7. Usable-roof and obstruction branch

Total roof area is not always the downstream target. For solar, insurance, maintenance, or installable-area estimates, you may need to detect:

- solar panels;
- skylights;
- chimneys;
- vents;
- HVAC equipment;
- dormers;
- tree occlusion;
- roof superstructures.

Relevant components:

- STDL `proj-rooftops`: MIT-licensed workflows using aerial imagery and/or LiDAR to evaluate occupied/free rooftop surface.
- RID/RID2: roof segments and roof superstructure data for PV-potential workflows; license review needed and not MIT by default.
- NREL Panel-Segmentation: MIT-licensed PV panel detector/characterization component.

Use this branch **after** total roof surface area is estimated:

```text
total roof area
  -> roof object/superstructure detection
  -> obstruction masks
  -> usable roof area
  -> warnings
```

For roofing-material estimates, obstruction detection is optional. For solar-suitable or usable roof area, it becomes central.

---

## 8. Model combination and confidence

Each estimator should return a structured estimate:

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

Start with rule-based inverse-uncertainty weighting:

```text
raw_weight_k = quality_score_k / max(sigma_ft2_k, sigma_floor)^2
weight_k = raw_weight_k / sum_j raw_weight_j
final_area = sum_k weight_k * area_k
```

Later, replace `quality_score_k` with a calibrated probability that estimator $k$ is reliable for the current case:

$$
w_k(x)=\frac{p_k(x)/\sigma_k^2(x)}{\sum_j p_j(x)/\sigma_j^2(x)}.
$$

Where $p_k(x)$ comes from a learned/calibrated gating model. For probability calibration patterns in scikit-learn, see [Probability calibration](https://scikit-learn.org/stable/modules/calibration.html) and [`CalibratedClassifierCV`](https://scikit-learn.org/stable/modules/generated/sklearn.calibration.CalibratedClassifierCV.html). Expanded mixture notation (including $w_k(x) \propto q_k(x)\sigma_k(x)^{-2}$) is in **§21**.

Do not blindly average estimates. If one high-quality LiDAR model and one crude assessor heuristic disagree, it may be better to select the high-quality model and attach a warning rather than average them.

---

## 9. Quality features for the gating model

Use features like:

| Feature group | Examples |
|---|---|
| Geocode confidence | rooftop vs street-interpolated, disagreement between geocoders |
| Building match confidence | address point inside footprint, distance to parcel centroid, number of structures |
| Footprint quality | source type, source date, agreement across county/OSM/Microsoft |
| LiDAR quality | point density, date, classifications, tree cover, residuals |
| Plane fit quality | RANSAC residuals, inlier fraction, number of planes, slope plausibility |
| Imagery quality | resolution, date, occlusion, segmentation confidence |
| DSM quality | cell size, alignment, height normalization, voids |
| Roof complexity | number of facets, compactness, hips/valleys/dormers indicators |
| Cross-model agreement | variance/range among expert estimates |
| License/source risk | license status, terms-of-service compatibility, reuse restrictions |

---

## 10. Manual-review triggers

Trigger human review when:

- top two expert estimates differ by more than 15–20%;
- multiple candidate buildings exist on the parcel;
- selected footprint is far from the geocode/address point;
- LiDAR point density is below threshold;
- LiDAR or imagery predates a known addition/permit;
- tree cover/occlusion is high;
- roof topology is implausible;
- source licenses/terms are unclear for intended use;
- only a footprint × pitch fallback is available and the use case requires high confidence.

Manual review should produce training labels and corrected geometry, not just a one-off answer.

---

## 11. Updated component registry summary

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

---

## 12. Paper-derived / research components

| ID | Name | Category | Role | License / caveat note | Links |
|---|---|---|---|---|---|
| `id_point2roof_lidar_reconstruction` | Point2Roof LiDAR roof reconstruction | research_lidar_geometry | End-to-end research implementation for reconstructing 3D roof wireframes/models from airborne LiDAR point clouds; candidate high-end LiDAR expert for roof surface-area estimation. | GitHub repository lists MIT license | [Point2Roof GitHub](https://github.com/Li-Li-Whu/Point2Roof); [Point2Roof paper](https://www.sciencedirect.com/science/article/pii/S0924271622002362) |
| `id_roof_plane_segmentation_lidar_research` | Research roof-plane segmentation from airborne LiDAR | research_lidar_geometry | Classical roof-plane segmentation method using hierarchical clustering, region growing, and boundary relabeling for airborne LiDAR roof points. | Repository license was not verified here; treat as algorithm reference until legal review | [Remote Sensing paper](https://www.mdpi.com/2072-4292/12/9/1363); [Research source repository](https://github.com/Li-Li-Whu/RoofPlaneSementation) |
| `id_planes4lod2_rgb_dsm` | PLANES4LOD2 RGB+DSM LoD2 reconstruction | research_rgb_dsm_geometry | Depth-attention FCN approach that predicts building sections and roof planes from orthorectified RGB imagery plus photogrammetric DSM, then vectorizes planes and constructs LoD2 models. | Code/license not verified here; use as architecture template unless a permissive repo is confirmed | [PLANES4LOD2 paper](https://www.sciencedirect.com/science/article/pii/S0924271624001758); [PLANES4LOD2 PDF](https://elib.dlr.de/204005/1/1-s2.0-S0924271624001758-main.pdf); [GPUB dataset repository](https://github.com/dlrPHS/GPUB) |
| `id_roof3d_gpub_dataset` | ROOF3D / GPUB roof-plane dataset | research_dataset | Dataset/resource for individual building roof-plane and building-section detection; useful for training/evaluating RGB+DSM roof-plane instance segmentation. | Dataset license/terms need verification before incorporation | [ROOF3D paper](https://isprs-annals.copernicus.org/articles/X-1-W1-2023/971/2023/); [GPUB GitHub](https://github.com/dlrPHS/GPUB) |
| `id_point2building_mesh_reconstruction` | Point2Building LiDAR mesh reconstruction | research_lidar_geometry | Learning-based method to reconstruct buildings as 3D polygonal meshes from airborne LiDAR point clouds; potentially useful as a full-building mesh expert. | License not confirmed as MIT in this update; perform license review before direct reuse | [Point2Building GitHub](https://github.com/prs-eth/point2building); [Point2Building arXiv](https://arxiv.org/abs/2403.02136) |
| `id_stdl_proj_rooftops` | STDL proj-rooftops usable-surface workflows | research_rooftop_usable_area | MIT-licensed workflows using aerial imagery and/or LiDAR point clouds to evaluate available rooftop surface by detecting occupied/free rooftop objects. | GitHub repository lists MIT license | [proj-rooftops GitHub](https://github.com/swiss-territorial-data-lab/proj-rooftops); [Project site](https://tech.stdl.ch/PROJ-ROOFTOPS/) |
| `id_rid_roof_information_dataset` | RID roof information dataset | research_dataset | Dataset and code for semantic segmentation of roof segments and roof superstructures for photovoltaic potential assessment. | Repository license is not MIT; prior search indicated LGPL-style licensing should be reviewed | [RID GitHub](https://github.com/TUMFTM/RID); [RID paper](https://www.mdpi.com/2072-4292/14/10/2299); [RID2 Zenodo dataset](https://zenodo.org/records/14062580) |
| `id_nrel_panel_segmentation` | NREL Panel-Segmentation | research_pv_obstruction_detection | MIT-licensed computer-vision package for detecting, locating, and characterizing solar PV installations from satellite and aerial imagery. | GitHub/OSTI listing indicates MIT license | [Panel-Segmentation GitHub](https://github.com/NREL/Panel-Segmentation); [OSTI code record](https://www.osti.gov/servlets/purl/code-49010); [NREL paper/report PDF](https://docs.nlr.gov/docs/fy23osti/82613.pdf) |
| `id_rooftop_unet_segmentation_baseline` | MIT U-Net rooftop segmentation baseline | research_imagery_segmentation | MIT-licensed baseline repository for rooftop detection/segmentation from satellite imagery using U-Net-style image segmentation. | GitHub repository lists MIT license | [Rooftop Detection U-Net GitHub](https://github.com/abhirup-ghosh/rooftop-detection-unet-image-segmentation); [Repository license file](https://github.com/abhirup-ghosh/rooftop-detection-unet-image-segmentation/blob/main/LICENSE) |
| `id_3dbag_roofer_lod22` | 3DBAG Roofer LoD2.2 reconstruction | research_lidar_geometry_optional_gpl | Automatic LoD2.2 building reconstruction from a point cloud and 2D roofprint polygon; useful as a technical reference or optional GPL-compatible component. | GPL-3.0 license; may be incompatible with permissive/proprietary distribution; May be best treated as reference unless GPL use is acceptable | [3DBAG Roofer GitHub](https://github.com/3DBAG/roofer) |
| `id_automatic_roof_plane_extraction` | Automatic Roof Plane Extraction from aerial images | research_imagery_geometry_optional | Research repository/framework for extracting inner roof planes from aerial images and generating LoD2 3D models. | License not verified; do not reuse code until license review passes | [Automatic Roof Plane Extraction GitHub](https://github.com/carecamp93/Automatic_Roof_Plane_Extraction) |

---

## 13. Updated blueprints

### Blueprint A: Free best-quality LiDAR estimator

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
  -> id_point2roof_lidar_reconstruction optional high-end expert
  -> quality_gate_moe
  -> result
```

Best when 3DEP LiDAR is available, current, dense enough, and not obstructed by trees.

### Blueprint B: Free RGB+DSM research estimator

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

Best when high-quality orthophotos and DSM data are available and well aligned.

### Blueprint C: LiDAR + imagery + shadow fusion

```text
address
  -> geocode + parcel + selected footprint
  -> LiDAR/DSM crop
  -> orthophoto/multi-view imagery crop
  -> image timestamp + sun position if available
  -> initialize planes from LiDAR
  -> refine boundaries from imagery
  -> shadow consistency check/refinement
  -> roof surface area
  -> quality_gate_moe
```

Best as a research-grade route when imagery metadata is good enough for shadow use.

### Blueprint D: Free fast fallback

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

Best for fast screening or areas without usable LiDAR/DSM.

### Blueprint E: Public-record enriched pipeline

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

### Blueprint F: Usable-roof and obstruction pipeline

```text
total roof estimate
  -> id_stdl_proj_rooftops
  -> id_rid_roof_information_dataset optional model/data reference
  -> id_nrel_panel_segmentation optional PV panel detector
  -> obstruction masks / occupied surface
  -> usable roof area
  -> warnings
```

Best when the downstream target is solar/PV suitability, usable roof area, or roof surface excluding obstructions.

### Blueprint G: Human-in-the-loop validation

```text
low-confidence automated case
  -> create imagery/footprint/LiDAR overlay
  -> manual_review_workbench
  -> corrected footprint/facets/pitch
  -> final estimate
  -> save labels for training/calibration
```

Use this for bootstrapping a labeled validation set.

---

## 14. Implementation priorities

### MVP 1: Reliable low-cost geometry baseline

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
12. `footprint_pitch_estimator`
13. `quality_gate_moe`
14. `manual_review_workbench`

### MVP 2: Research-grade reconstruction branch

1. Add `id_point2roof_lidar_reconstruction` as a high-end LiDAR expert.
2. Add a classical roof-plane segmentation reimplementation/reference branch.
3. Add Point2Building or 3DBAG Roofer only after license review.
4. Compare all outputs against the simple LiDAR plane-fit estimator.

### MVP 3: RGB+DSM and imagery branch

1. Implement or prototype a PLANES4LOD2-style RGB+DSM branch.
2. Use ROOF3D/GPUB as training/evaluation references after license review.
3. Use the U-Net roof segmentation baseline for simple roof-mask extraction.
4. Integrate imagery-derived edges as constraints for LiDAR plane boundaries.

### MVP 4: Usable-area branch

1. Add STDL `proj-rooftops` for occupied/free rooftop workflows.
2. Add NREL Panel-Segmentation to detect PV panels.
3. Add RID/RID2-style roof superstructure segmentation if license permits.
4. Report both total roof area and usable roof area.

---

## 15. Validation plan

Validation should use geography-stratified splits, not random splits, because local data quality, roof styles, imagery dates, and LiDAR density are spatially correlated.

Potential ground truth:

- limited purchased roof reports used only for validation;
- manual measurements from high-quality orthophotos/LiDAR;
- contractor takeoffs;
- permit/architectural drawings;
- synthetic roofs with known geometry;
- public sample reports.

Metrics:

- MAE in ft²;
- MAPE and median absolute percentage error;
- 90th percentile absolute error;
- coverage of prediction intervals;
- manual-review flag rate;
- false-confidence rate: high-confidence cases with large error;
- per-county/per-source bias.

---

## 16. Legal and operational risk

- Check terms of service, robots.txt, API rate limits, and licensing before crawling or bulk querying.
- Keep provenance for every estimate: URLs, timestamps, CRS, data dates, source versions, model version, and diagnostics.
- Treat public records as inconsistent; assessor living area is not roof area.
- Avoid claiming exactness unless the method genuinely supports it.
- For research repos, distinguish between paper license, code license, dataset license, and model-weight license.
- MIT-licensed code is easier to integrate, but datasets and pretrained weights may have different terms.
- GPL components such as 3DBAG Roofer may be useful references but can be incompatible with permissive/proprietary distribution.

---

## 17. Recommended output object

```json
{
  "address": "...",
  "roof_area_ft2": 2430,
  "roof_area_range_ft2": [2260, 2600],
  "roofing_squares": 24.3,
  "confidence": 0.78,
  "review_required": false,
  "selected_building": {
    "source": "county_building_footprints",
    "area_ft2_projected": 2175,
    "match_confidence": 0.92
  },
  "method_weights": [
    {"component_id": "roof_plane_fit_lidar", "weight": 0.40, "area_ft2": 2410},
    {"component_id": "id_point2roof_lidar_reconstruction", "weight": 0.42, "area_ft2": 2445},
    {"component_id": "footprint_pitch_estimator", "weight": 0.18, "area_ft2": 2360}
  ],
  "warnings": [
    "Detached garage excluded",
    "LiDAR date is older than latest permit record",
    "North roof plane partially tree-covered"
  ],
  "provenance": {
    "geocode_source": "Census Geocoder",
    "footprint_source": "County GIS",
    "lidar_source": "USGS 3DEP EPT",
    "imagery_source": "NAIP or local orthophoto",
    "model_versions": [],
    "source_urls": []
  }
}
```

---

## 18. Bottom line

The best free/low-cost system is not simply “footprint times pitch.” It should be:

```text
public geospatial plumbing
+ projected geometry
+ LiDAR roof-plane reconstruction
+ imagery/DSM/shadow fusion when available
+ paper-derived research experts
+ fallback estimators
+ calibrated mixture-of-experts gate
+ manual-review queue
```

The most important production rule is to return an estimate with **provenance, uncertainty, and warnings**, not a falsely precise number.

---

## 19. External resource index

### Core geospatial and public data

- U.S. Census Geocoder: https://www.census.gov/programs-surveys/geography/technical-documentation/complete-technical-documentation/census-geocoder.html
- Census Geocoding Services API: https://geocoding.geo.census.gov/geocoder/Geocoding_Services_API.html
- ArcGIS Feature Service Query: https://developers.arcgis.com/rest/services-reference/enterprise/query-feature-service/
- Microsoft U.S. Building Footprints: https://github.com/microsoft/USBuildingFootprints
- Microsoft Planetary Computer (building footprints): https://planetarycomputer.microsoft.com/dataset/ms-buildings
- OpenStreetMap Overpass API: https://wiki.openstreetmap.org/wiki/Overpass_API
- Overpass examples: https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_API_by_Example
- USGS 3DEP: https://www.usgs.gov/3d-elevation-program
- USGS announcement — 3DEP LiDAR public dataset on AWS: https://www.usgs.gov/news/technical-announcement/usgs-3dep-lidar-point-cloud-now-available-amazon-public-dataset
- USGS 3DEP LiDAR AWS Open Data: https://registry.opendata.aws/usgs-lidar/
- PDAL readers.ept: https://pdal.io/en/2.9.0/stages/readers.ept.html
- PDAL 3DEP EPT tutorial (Iowa Entwine): https://pdal.io/en/2.9.1/tutorial/iowa-entwine.html
- Entwine Point Tile format: https://entwine.io/entwine-point-tile.html
- OpenTopography developers / API: https://opentopography.org/developers
- OpenTopography getting started: https://opentopography.org/start
- NAIP Hub: https://naip-usdaonline.hub.arcgis.com/
- NAIP on Data.gov: https://catalog.data.gov/dataset/national-agriculture-imagery-program-naip-imagery
- USGS National Map NAIP imagery service: https://imagery.nationalmap.gov/arcgis/rest/services/USGSNAIPImagery/ImageServer
- Google Earth measure distances/areas: https://support.google.com/earth/answer/9010337?co=GENIE.Platform%3DDesktop&hl=en
- GeoPandas projections guide: https://geopandas.org/en/stable/docs/user_guide/projections.html
- GeoPandas `estimate_utm_crs`: https://geopandas.org/en/stable/docs/reference/api/geopandas.GeoDataFrame.estimate_utm_crs.html
- GeoPandas `to_crs`: https://geopandas.org/en/stable/docs/reference/api/geopandas.GeoDataFrame.to_crs.html

### Academic / research components

- Point2Roof GitHub: https://github.com/Li-Li-Whu/Point2Roof
- Point2Roof paper: https://www.sciencedirect.com/science/article/pii/S0924271622002362
- RoofPlaneSegmentation repo: https://github.com/Li-Li-Whu/RoofPlaneSementation
- Roof-plane segmentation paper: https://www.mdpi.com/2072-4292/12/9/1363
- PLANES4LOD2 paper: https://www.sciencedirect.com/science/article/pii/S0924271624001758
- PLANES4LOD2 PDF: https://elib.dlr.de/204005/1/1-s2.0-S0924271624001758-main.pdf
- ROOF3D paper: https://isprs-annals.copernicus.org/articles/X-1-W1-2023/971/2023/
- GPUB dataset repository: https://github.com/dlrPHS/GPUB
- Point2Building GitHub: https://github.com/prs-eth/point2building
- Point2Building arXiv: https://arxiv.org/abs/2403.02136
- STDL proj-rooftops: https://github.com/swiss-territorial-data-lab/proj-rooftops
- STDL project report: https://tech.stdl.ch/PROJ-ROOFTOPS/
- RID GitHub: https://github.com/TUMFTM/RID
- RID paper: https://www.mdpi.com/2072-4292/14/10/2299
- RID2 Zenodo: https://zenodo.org/records/14062580
- NREL Panel-Segmentation: https://github.com/NREL/Panel-Segmentation
- Rooftop U-Net baseline: https://github.com/abhirup-ghosh/rooftop-detection-unet-image-segmentation
- 3DBAG Roofer: https://github.com/3DBAG/roofer
- Automatic Roof Plane Extraction: https://github.com/carecamp93/Automatic_Roof_Plane_Extraction

### Calibration / ensemble

- scikit-learn probability calibration: https://scikit-learn.org/stable/modules/calibration.html
- `CalibratedClassifierCV`: https://scikit-learn.org/stable/modules/generated/sklearn.calibration.CalibratedClassifierCV.html

---

The sections below consolidate the detailed component specs, operational artifacts, and alternate visualizations from the prior single-document plan so this file can stand alone.

## 20. Alternate decision-tree visualization (reference)

### Reference diagram (high-level)

```text
START: address

1. Normalize and geocode address
   ├── high-confidence geocode?
   │     ├── no → return low-confidence / manual review
   │     └── yes
   ↓

2. Resolve parcel and candidate building footprints
   ├── county GIS available?
   ├── Microsoft footprint available?
   ├── OSM footprint available?
   ├── imagery segmentation needed?
   ↓

3. Select correct building
   ├── address point inside footprint?
   ├── footprint inside parcel?
   ├── largest residential-like structure?
   ├── plausible area vs assessor?
   └── multiple buildings?
   ↓

4. Run available expert estimators
   ├── LiDAR plane-fit estimator
   ├── DSM/raster-slope estimator
   ├── county sketch / permit estimator
   ├── imagery segmentation estimator
   ├── footprint + pitch-prior estimator
   ├── assessor-area heuristic estimator
   └── manual-review-assisted estimator
   ↓

5. Reject invalid estimates
   ├── bad geocode
   ├── wrong building likely
   ├── insufficient LiDAR density
   ├── high plane-fit residual
   ├── inconsistent source geometries
   └── stale data
   ↓

6. Combine estimates
   ├── hard rules
   ├── quality weights
   ├── uncertainty weights
   ├── calibrated gating model
   └── disagreement penalty
   ↓

7. Return
   ├── roof area estimate
   ├── roof area range
   ├── roofing squares
   ├── expert estimates
   ├── confidence
   ├── source provenance
   └── warnings / manual-review flag
```


## 21. Formal mixture-of-experts notation (expanded)

Each pipeline is an “expert” that returns an estimate and diagnostics.

For a house $x$, expert $k$ gives:

$$
\hat A_k(x),\quad \sigma_k(x),\quad q_k(x),\quad \text{warnings}_k(x),
$$

where:

- $\hat A_k(x)$: roof area estimate,
- $\sigma_k(x)$: estimated uncertainty,
- $q_k(x)$: quality score,
- `warnings`: failure modes and caveats.

The mixture estimate is:

$$
\hat A(x)
=
\sum_{k=1}^K w_k(x)\hat A_k(x),
\qquad
w_k(x)\ge 0,\quad \sum_k w_k(x)=1.
$$

A simple starting rule is:

$$
w_k(x)
\propto
q_k(x)\sigma_k(x)^{-2}.
$$

Then normalize the weights so they sum to one.

A more advanced rule uses a learned calibrated reliability model:

$$
w_k(x)
=
\frac{p_k(x)/\sigma_k^2(x)}
{\sum_j p_j(x)/\sigma_j^2(x)},
$$

where $p_k(x)$ is the predicted probability that expert $k$ is reliable on that house.

Relevant docs:

- scikit-learn probability calibration: https://scikit-learn.org/stable/modules/calibration.html
- `CalibratedClassifierCV`: https://scikit-learn.org/stable/modules/generated/sklearn.calibration.CalibratedClassifierCV.html


## 22. Detailed component library (inputs, outputs, notes)

# Component library

### 1. Address normalization component

### Purpose

Clean and standardize the input address before geocoding.

### Inputs

```json
{
  "raw_address": "123 Main St, City, ST 12345"
}
```

### Outputs

```json
{
  "normalized_address": "...",
  "address_parts": {
    "street": "...",
    "city": "...",
    "state": "...",
    "zip": "..."
  },
  "normalization_confidence": 0.0
}
```

### Possible implementations

- Regex-based normalizer
- USPS-style parser
- libpostal
- geocoder-provided normalized address
- LLM-assisted parsing for messy inputs

### Notes

This component is not measuring anything, but bad normalization can poison every downstream step.

---

### 2. Geocoder component

### Purpose

Convert address to latitude/longitude.

### Inputs

```json
{
  "normalized_address": "..."
}
```

### Outputs

```json
{
  "lat": 0.0,
  "lon": 0.0,
  "geocode_type": "rooftop | parcel | interpolated | centroid | unknown",
  "geocode_confidence": 0.0,
  "source": "..."
}
```

### Free / low-cost options

- U.S. Census Geocoder
- County GIS address locator
- OpenStreetMap / Nominatim
- State address point datasets
- City open-data address points

### Useful links

- Census Geocoder documentation: https://www.census.gov/programs-surveys/geography/technical-documentation/complete-technical-documentation/census-geocoder.html
- Census Geocoding Services API: https://geocoding.geo.census.gov/geocoder/Geocoding_Services_API.html

### Cautions

The Census Geocoder is free and batch-friendly, but it often geocodes along address ranges rather than true rooftop points. Use multiple geocoders when possible and flag disagreement.

---

### 3. County/city GIS discovery component

### Purpose

Determine whether the local government exposes parcel, building, address, zoning, permit, or imagery layers.

### Inputs

```json
{
  "lat": 0.0,
  "lon": 0.0,
  "county": "...",
  "state": "..."
}
```

### Outputs

```json
{
  "gis_services": [
    {
      "service_url": "...",
      "layers": ["Parcels", "Building Footprints", "Address Points"],
      "service_type": "ArcGIS REST | WMS | WFS | HTML only"
    }
  ]
}
```

### Possible implementations

- Search engine queries
- ArcGIS REST service discovery
- Known county adapter registry
- State open-data portal lookup
- Manual seed list of county GIS services

### Useful links

- ArcGIS REST Feature Service query docs: https://developers.arcgis.com/rest/services-reference/enterprise/query-feature-service/

### Cautions

Some county viewers are public for interactive use but not appropriate for bulk scraping. Respect rate limits, terms of service, robots.txt, and public-record-use restrictions.

---

### 4. Parcel resolver component

### Purpose

Identify the parcel containing the geocoded address.

### Inputs

```json
{
  "lat": 0.0,
  "lon": 0.0
}
```

### Outputs

```json
{
  "parcel_id": "...",
  "parcel_polygon": "GeoJSON geometry",
  "parcel_source": "...",
  "parcel_confidence": 0.0
}
```

### Sources

- County parcel GIS
- State parcel data
- Regrid / Landgrid (paid or freemium depending on use)
- Assessor parcel search
- Recorder plat maps

### Cautions

Parcel data may be stale or have geometry errors. A house can sit near parcel boundaries, or the geocode point may fall in the street.

---

### 5. Building footprint component

### Purpose

Find building polygons on or near the parcel.

### Inputs

```json
{
  "parcel_polygon": "...",
  "lat": 0.0,
  "lon": 0.0
}
```

### Outputs

```json
{
  "candidate_buildings": [
    {
      "geometry": "GeoJSON polygon",
      "source": "...",
      "area_ft2_projected": 0.0,
      "footprint_confidence": 0.0
    }
  ]
}
```

### Sources

1. County/city building-footprint GIS
2. Microsoft US Building Footprints
3. OpenStreetMap building polygons
4. Imagery segmentation model
5. Manual tracing from Google Earth / local orthophotos

### Useful links

- Microsoft US Building Footprints: https://github.com/microsoft/USBuildingFootprints
- Microsoft Planetary Computer building footprints: https://planetarycomputer.microsoft.com/dataset/ms-buildings
- OpenStreetMap Overpass API: https://wiki.openstreetmap.org/wiki/Overpass_API
- Overpass examples: https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_API_by_Example

### Example Overpass query

```overpass
[out:json][timeout:25];
(
  way["building"](around:40, LAT, LON);
  relation["building"](around:40, LAT, LON);
);
out body geom;
```

### Cautions

Microsoft/OSM footprints may not capture roof overhangs, covered porches, or small structures. County building footprints may trace walls rather than roof edge.

---

### 6. Building-selection component

### Purpose

Select the correct structure from candidate footprints.

### Inputs

```json
{
  "candidate_buildings": [...],
  "parcel_polygon": "...",
  "address_point": [lon, lat],
  "assessor_data": {}
}
```

### Outputs

```json
{
  "selected_building": {
    "geometry": "...",
    "source": "...",
    "match_confidence": 0.0,
    "inclusion_policy": "main_house_only | attached_roofs | all_structures"
  },
  "rejected_buildings": [...]
}
```

### Possible scoring rule

```python
score = (
    0.35 * contains_address_point
  + 0.25 * intersects_or_inside_parcel
  + 0.15 * nearest_to_address_point
  + 0.15 * area_plausible_vs_assessor
  + 0.10 * largest_residential_like_structure
)
```

### Cautions

A parcel may contain a detached garage, shed, ADU, barn, or multiple residential units. The system must explicitly say whether these are included.

---

### 7. Projected CRS component

### Purpose

Convert geometries to local metric or foot-based coordinates before measuring.

### Inputs

```json
{
  "geometry": "GeoJSON polygon",
  "input_crs": "EPSG:4326"
}
```

### Outputs

```json
{
  "geometry_projected": "...",
  "projected_crs": "...",
  "area_m2": 0.0,
  "area_ft2": 0.0
}
```

### Recommended implementation

```python
gdf = gdf.set_crs("EPSG:4326")
gdf_local = gdf.to_crs(gdf.estimate_utm_crs())
area_ft2 = gdf_local.area.iloc[0] * 10.7639
```

### Cautions

Do not use Web Mercator / EPSG:3857 for accurate area unless you understand the distortion and the error is acceptable.

---

### 8. LiDAR availability component

### Purpose

Determine whether public LiDAR/point-cloud data exist near the building.

### Inputs

```json
{
  "building_bbox": "...",
  "state": "...",
  "county": "..."
}
```

### Outputs

```json
{
  "lidar_available": true,
  "lidar_sources": [
    {
      "source": "USGS 3DEP EPT",
      "url": "...",
      "year": 2021,
      "point_density_estimate": 0.0
    }
  ]
}
```

### Sources

- USGS 3DEP
- AWS Open Data 3DEP LiDAR EPT
- OpenTopography
- State/local LiDAR portals

### Useful links

- USGS 3DEP overview: https://www.usgs.gov/3d-elevation-program
- USGS 3DEP LiDAR on AWS Open Data: https://registry.opendata.aws/usgs-lidar/
- USGS announcement on 3DEP LiDAR public dataset: https://www.usgs.gov/news/technical-announcement/usgs-3dep-lidar-point-cloud-now-available-amazon-public-dataset
- OpenTopography developers/API: https://opentopography.org/developers
- OpenTopography getting started: https://opentopography.org/start

### Important CRS rule

Do not compute building area directly in longitude/latitude coordinates.

Most web geospatial data are in WGS84 / EPSG:4326, with coordinates like:

```text
(-111.8910, 40.7608)
```

Those are **degrees**, not meters or feet. If you call `.area` on a polygon in EPSG:4326, you get degree-squared, which is not meaningful for roof measurement.

Use a local projected CRS before computing:

- area,
- length,
- distance,
- buffers,
- roof-plane slopes.

For one house, a local UTM CRS is usually sufficient.

```python
import geopandas as gpd

gdf = gdf.set_crs("EPSG:4326")
local_crs = gdf.estimate_utm_crs()
gdf_local = gdf.to_crs(local_crs)

area_m2 = gdf_local.geometry.area.iloc[0]
area_ft2 = area_m2 * 10.7639
```

Relevant docs:

- GeoPandas `estimate_utm_crs`: https://geopandas.org/en/stable/docs/reference/api/geopandas.GeoDataFrame.estimate_utm_crs.html
- GeoPandas `to_crs`: https://geopandas.org/en/stable/docs/reference/api/geopandas.GeoDataFrame.to_crs.html
- GeoPandas CRS/projection guide: https://geopandas.org/en/latest/docs/user_guide/projections.html

---

### 9. LiDAR fetch/crop component

### Purpose

Download or stream only the point-cloud data near the target building.

### Inputs

```json
{
  "building_polygon_projected": "...",
  "ept_url": "...",
  "buffer_m": 3.0
}
```

### Outputs

```json
{
  "point_cloud_path": "house_crop.laz",
  "point_count": 0,
  "points_per_m2": 0.0,
  "point_cloud_crs": "..."
}
```

### Tools

- PDAL
- EPT / Entwine Point Tiles
- laspy
- USGS 3DEP AWS bucket
- OpenTopography API

### Useful links

- PDAL `readers.ept`: https://pdal.io/en/2.9.0/stages/readers.ept.html
- PDAL tutorial for reading 3DEP EPT: https://pdal.io/en/2.9.1/tutorial/iowa-entwine.html
- Entwine Point Tile format: https://entwine.io/entwine-point-tile.html

### Example PDAL pipeline shape

```json
[
  {
    "type": "readers.ept",
    "filename": "https://s3-us-west-2.amazonaws.com/usgs-lidar-public/PROJECT/ept.json",
    "bounds": "([xmin,xmax],[ymin,ymax])"
  },
  {
    "type": "filters.crop",
    "polygon": "POLYGON ((...))"
  },
  {
    "type": "writers.las",
    "filename": "house_crop.laz"
  }
]
```

---

### 10. LiDAR roof-point filter component

### Purpose

Separate likely roof points from ground, vegetation, and noise.

### Inputs

```json
{
  "point_cloud": "house_crop.laz",
  "building_polygon": "..."
}
```

### Outputs

```json
{
  "roof_points": "...",
  "ground_estimate": 0.0,
  "filter_diagnostics": {
    "roof_point_count": 0,
    "classification_codes_used": true,
    "vegetation_removed": true
  }
}
```

### Possible methods

- Use LAS classification codes when reliable
- Keep points above local ground threshold
- Crop strictly to building footprint plus small buffer
- Remove outliers
- Remove vegetation by height/roughness/return structure
- Use DSM minus DTM height threshold

### Cautions

Trees over roofs are a major failure mode. If a roof is under dense canopy, LiDAR and imagery may both be unreliable.

---

### 11. Roof plane-fitting component

### Purpose

Fit one or more planes to roof points.

### Inputs

```json
{
  "roof_points": "Nx3 array"
}
```

### Outputs

```json
{
  "roof_planes": [
    {
      "a": 0.0,
      "b": 0.0,
      "c": 0.0,
      "inlier_count": 0,
      "median_residual_m": 0.0,
      "polygon_xy": "..."
    }
  ]
}
```

### Possible methods

- RANSAC plane fitting
- Region growing on normals
- Hough transform for planes
- Clustering by normal vector and height
- Robust least squares
- Mesh/triangulation and planar simplification

### Recommended starting algorithm

```text
1. Fit RANSAC plane to remaining roof points.
2. Save inliers if enough points and residual is small.
3. Remove inliers.
4. Repeat until too few points remain.
5. Polygonize projected inlier clusters.
6. Clip to building footprint / roof mask.
```

---

### 12. Roof-facet polygonization component

### Purpose

Convert fitted-plane inlier points into 2D roof facet polygons.

### Inputs

```json
{
  "plane_inlier_points": "...",
  "building_polygon": "..."
}
```

### Outputs

```json
{
  "facet_polygon_xy": "...",
  "facet_area_xy_m2": 0.0
}
```

### Possible methods

- Convex hull
- Concave hull / alpha shape
- Rasterization + contour extraction
- Voronoi/triangulation cleanup
- Clip by building footprint
- Combine with imagery segmentation

### Cautions

Convex hull may overestimate valleys/gaps. Alpha-shape parameters matter.

---

### 13. LiDAR roof-area estimator

### Purpose

Compute roof surface area from fitted roof planes and facet polygons.

### Inputs

```json
{
  "roof_planes": [...],
  "facet_polygons": [...]
}
```

### Outputs

```json
{
  "method": "lidar_plane_fit",
  "area_ft2": 0.0,
  "sigma_ft2": 0.0,
  "quality_score": 0.0,
  "diagnostics": {
    "num_planes": 0,
    "points_per_m2": 0.0,
    "median_residual_m": 0.0
  }
}
```

### Core formula

```python
area_3d = area_xy * sqrt(1 + a*a + b*b)
```

### Typical quality

High when:

- LiDAR is recent,
- point density is good,
- tree cover is low,
- footprint alignment is good,
- residuals are small.

Low when:

- roof is tree-covered,
- LiDAR is old or sparse,
- roof is complex or flat with equipment,
- selected building is uncertain.

---

### 14. DSM/raster slope estimator

### Purpose

Estimate roof surface area from raster DSM or derived slope.

### Inputs

```json
{
  "dsm_raster": "...",
  "building_polygon": "..."
}
```

### Outputs

```json
{
  "method": "dsm_slope",
  "area_ft2": 0.0,
  "quality_score": 0.0
}
```

### Method

1. Crop DSM to building footprint.
2. Compute local slope per cell.
3. Estimate surface area per cell:

\[
A_{\text{cell, surface}} = A_{\text{cell, horizontal}}\sqrt{1+z_x^2+z_y^2}.
\]

4. Sum over roof cells.

### Cautions

DSM includes trees, chimneys, HVAC, and noise. It can overestimate on rough/noisy surfaces.

---

### 15. Imagery acquisition component

### Purpose

Fetch aerial/satellite imagery for roof segmentation or manual review.

### Inputs

```json
{
  "lat": 0.0,
  "lon": 0.0,
  "bbox": "..."
}
```

### Outputs

```json
{
  "image_path": "...",
  "image_resolution_m": 0.6,
  "image_date": "...",
  "source": "NAIP | county orthophoto | state imagery | other"
}
```

### Sources

- NAIP
- USGS National Map imagery services
- State/local orthophotos
- County imagery services
- Google Earth manual QA
- Esri basemaps, depending on terms

### Useful links

- NAIP Hub: https://naip-usdaonline.hub.arcgis.com/
- NAIP on Data.gov: https://catalog.data.gov/dataset/national-agriculture-imagery-program-naip-imagery
- USGS NAIP imagery service: https://imagery.nationalmap.gov/arcgis/rest/services/USGSNAIPImagery/ImageServer
- Google Earth measurement docs: https://support.google.com/earth/answer/9010337?co=GENIE.Platform%3DDesktop&hl=en

---

### 16. Imagery segmentation component

### Purpose

Detect roof/building masks from overhead imagery.

### Inputs

```json
{
  "image": "...",
  "candidate_footprint": "optional"
}
```

### Outputs

```json
{
  "roof_mask": "...",
  "roof_polygon_xy": "...",
  "segmentation_confidence": 0.0
}
```

### Possible methods

- Classical image processing
- U-Net / DeepLab / Mask R-CNN
- Segment Anything Model (SAM) with prompts
- Weak supervision from Microsoft/OSM/county footprints
- Fine-tune on manually traced roofs
- Combine imagery with LiDAR height mask

### Strength

Good for plan-view roof outline, especially when public footprints are missing.

### Weakness

Imagery alone usually does not estimate roof pitch well.

---

### 17. Footprint + pitch estimator

### Purpose

Cheap scalable fallback when no LiDAR/DSM is available.

### Inputs

```json
{
  "footprint_area_ft2": 0.0,
  "pitch": "6/12 | unknown",
  "roof_style": "gable | hip | flat | unknown"
}
```

### Outputs

```json
{
  "method": "footprint_pitch",
  "area_ft2": 0.0,
  "quality_score": 0.0
}
```

### Formula

For pitch \(r/12\),

\[
\text{pitch multiplier}
=
\sqrt{1+\left(\frac{r}{12}\right)^2}.
\]

Then

\[
A_{\text{roof}}
\approx
A_{\text{footprint}}\cdot \text{pitch multiplier}.
\]

### Common pitch multipliers

| Pitch | Multiplier |
|---:|---:|
| 3/12 | 1.031 |
| 4/12 | 1.054 |
| 5/12 | 1.083 |
| 6/12 | 1.118 |
| 7/12 | 1.158 |
| 8/12 | 1.202 |
| 9/12 | 1.250 |
| 10/12 | 1.302 |
| 12/12 | 1.414 |

### Default prior

If no pitch is known:

| Case | Suggested multiplier |
|---|---:|
| Flat / low slope | 1.00–1.05 |
| Typical residential | 1.10–1.20 |
| Steep roof | 1.25–1.45 |
| Unknown fallback | 1.15 |

### Cautions

This can be badly wrong for complex roofs, dormers, multiple pitches, big eaves, and attached garages/porches.

---

### 18. County assessor / property-card component

### Purpose

Extract property facts, building sketches, dimensions, year built, stories, garage/porch info, and roof attributes from county records.

### Inputs

```json
{
  "address": "...",
  "parcel_id": "..."
}
```

### Outputs

```json
{
  "assessor_data": {
    "living_area_ft2": 0,
    "building_area_ft2": 0,
    "stories": 1,
    "garage_area_ft2": 0,
    "porch_area_ft2": 0,
    "roof_type": "...",
    "roof_material": "...",
    "sketch_available": true
  },
  "source_url": "..."
}
```

### Possible methods

- ArcGIS REST query
- Assessor search API
- HTML scraping
- PDF extraction
- OCR if necessary
- Manual county adapter

### Strength

Useful when sketches/dimensions are available.

### Weakness

Definitions vary by county. Living area is not roof area. Garages, porches, basements, and unfinished areas may be treated differently.

---

### 19. Permit and plan lookup component

### Purpose

Find permit records, architectural drawings, additions, remodels, solar permits, or roof replacements.

### Inputs

```json
{
  "address": "...",
  "parcel_id": "..."
}
```

### Outputs

```json
{
  "permits": [
    {
      "date": "...",
      "type": "roof | addition | remodel | solar | garage",
      "documents": ["..."],
      "geometry_or_area": "optional"
    }
  ]
}
```

### Possible methods

- City/county permit portal API
- Accela/CivicPlus/OpenGov/Socrata endpoints
- HTML scraping
- PDF extraction
- Public records request

### Strength

Can reveal additions and current roof changes that old LiDAR misses.

### Weakness

Highly jurisdiction-specific. Many documents are not machine-readable or not public online.

---

### 20. Manual-review component

### Purpose

Handle the cases where automation is likely wrong.

### Inputs

```json
{
  "address": "...",
  "imagery": "...",
  "footprint": "...",
  "expert_estimates": [...]
}
```

### Outputs

```json
{
  "corrected_roof_polygon": "...",
  "corrected_pitch": "...",
  "review_notes": "...",
  "final_area_ft2": 0.0
}
```

### Tools

- Google Earth polygon measurement
- QGIS
- Web map UI with editable polygons
- Internal annotation tool
- Human-in-the-loop polygon correction

### Trigger conditions

- Expert estimates disagree by more than 15–20%
- Multiple buildings on parcel
- Poor geocode
- LiDAR sparse or stale
- Heavy tree cover
- Roof complexity high
- Footprint disagreement high

---

### 21. Confidence scoring component

### Purpose

Produce a transparent confidence score and uncertainty range.

### Inputs

```json
{
  "expert_estimates": [...],
  "source_quality": {...},
  "diagnostics": {...}
}
```

### Outputs

```json
{
  "confidence": 0.0,
  "roof_area_range_ft2": [0.0, 0.0],
  "review_required": false,
  "warnings": [...]
}
```

### Suggested factors

$$
C
=
C_{\text{geocode}}
C_{\text{building}}
C_{\text{source}}
C_{\text{fit}}
C_{\text{agreement}}.
$$

Possible definitions:

- $C_{\text{geocode}}$: address location reliability
- $C_{\text{building}}$: confidence in selected structure
- $C_{\text{source}}$: data freshness/source quality
- $C_{\text{fit}}$: LiDAR/segmentation/plane-fit quality
- $C_{\text{agreement}}$: agreement among expert estimates

Example agreement score:

```python
C_agreement = exp(-std_relative_error / 0.10)
```

---

### 22. Validation and calibration component

### Purpose

Learn how wrong each estimator tends to be, by region/source/roof type.

### Inputs

```json
{
  "predictions": [...],
  "ground_truth_roof_areas": [...]
}
```

### Outputs

```json
{
  "expert_error_models": {...},
  "calibrated_gate": "...",
  "validation_metrics": {
    "MAE_ft2": 0.0,
    "MAPE": 0.0,
    "p90_absolute_error_ft2": 0.0,
    "interval_coverage": 0.0
  }
}
```

### Possible ground truth sources

- Manual roof reports for a small validation set
- Contractor takeoffs
- Architectural/as-built drawings
- High-quality manual annotations
- Public sample reports
- Synthetic roof geometries

### Important evaluation rule

Split validation by **geography**, not only random rows. Nearby houses often share source quality, LiDAR dates, county schemas, and roof styles.

---

## 23. Optional and weak-signal components

The subsections below correspond to the prior plan’s “optional / sub-optimal” sources. They may still be useful as fallbacks or weak signals.

### Zillow / Redfin / real-estate listing component

### Possible information

- Living area
- Old photos
- Floor plans
- Listing remarks
- Room counts
- Sometimes aerial-like listing images

### Why sub-optimal

Living area is not roof area. Listings may be stale or inaccurate. Terms of service may limit automated scraping.

### Use case

Use only as weak contextual evidence or manual-review aid.

---

### Assessor living-area heuristic

### Formula example

```text
rough roof area ≈ living area / stories × roof multiplier + garage/porch correction
```

### Why sub-optimal

Living area excludes garages, unfinished spaces, porches, and sometimes basements. It may not correspond to footprint.

### Use case

Last-resort rough estimate when no footprint is available.

---

### Google Earth manual measurement

### Strength

Fast one-off QA and visual inspection.

### Weakness

Not scalable and not guaranteed exact. Google says measurements may not be 100% accurate, especially with 3D terrain/buildings, and recommends top-down view.

Useful link:

- Google Earth measure distances/areas: https://support.google.com/earth/answer/9010337?co=GENIE.Platform%3DDesktop&hl=en

---

### Default regional pitch prior

### Strength

Works everywhere.

### Weakness

Can be very wrong.

### Use case

Fallback multiplier when no pitch data exist.

---

### Image-only roof pitch estimator

### Strength

Possible with oblique imagery, shadows, sun angles, or learned models.

### Weakness

Fragile. Overhead imagery alone is usually insufficient for reliable pitch.

### Use case

Research component, not first production estimator.

---

### Paid data aggregators, not paid roof APIs

These are not roof-measurement APIs, but they may provide useful inputs.

### Examples

- Regrid / Landgrid parcels/buildings
- ATTOM property data
- CoreLogic/Cotality
- PropertyRadar/PropStream
- MLS access through a licensed agent

### Use case

Use if public data quality is too inconsistent and the budget allows property-data aggregation, but not roof-report APIs.

---

## 24. Intermediate JSON data model

Suggested shapes for persistence and API contracts (reference):

#### Address job

```json
{
  "job_id": "...",
  "raw_address": "...",
  "normalized_address": "...",
  "created_at": "...",
  "status": "pending | complete | review_required | failed"
}
```

#### Geocode result

```json
{
  "lat": 0.0,
  "lon": 0.0,
  "source": "census",
  "confidence": 0.75,
  "type": "range_interpolated"
}
```

#### Building result

```json
{
  "selected_building_id": "...",
  "geometry": "GeoJSON",
  "source": "county_arcgis | microsoft | osm | segmentation",
  "area_ft2_projected": 0.0,
  "match_confidence": 0.0,
  "included_structures": ["main_house", "attached_garage"]
}
```

#### Expert estimate

```json
{
  "method": "lidar_plane_fit",
  "area_ft2": 2430.0,
  "sigma_ft2": 120.0,
  "quality_score": 0.82,
  "weight": 0.72,
  "valid": true,
  "diagnostics": {
    "num_planes": 4,
    "points_per_m2": 8.4,
    "median_residual_m": 0.09,
    "lidar_year": 2021
  },
  "warnings": [
    "Detached garage excluded"
  ]
}
```

#### Final output

```json
{
  "address": "...",
  "roof_area_ft2": 2430.0,
  "roof_area_range_ft2": [2260.0, 2600.0],
  "roofing_squares": 24.3,
  "confidence": 0.78,
  "review_required": false,
  "method_summary": "Weighted mixture of LiDAR plane fit and footprint-pitch fallback",
  "expert_estimates": [],
  "sources": [],
  "warnings": []
}
```


## 25. Alternate phased roadmap (reference)

An alternate breakdown from the prior plan (compare to §14 Implementation priorities):

### Phase 1: MVP rule-based system

Build:

1. Census geocoder
2. Building footprint lookup from Microsoft + OSM
3. Local projected CRS area calculation
4. Footprint × default pitch multiplier
5. Basic JSON output with confidence and warnings

Goal: get an end-to-end pipeline working.

---

### Phase 2: County GIS adapters

Add:

1. County ArcGIS service discovery
2. Parcel lookup
3. County building footprint lookup
4. Assessor property-card scraping for selected counties
5. County-specific adapters

Goal: improve footprint and building selection accuracy.

---

### Phase 3: LiDAR estimator

Add:

1. 3DEP availability lookup
2. PDAL EPT crop
3. Roof-point filtering
4. RANSAC roof plane fitting
5. Facet polygonization
6. 3D surface-area computation

Goal: make the best free estimator.

---

### Phase 4: Ensemble/gating layer

Add:

1. Multiple expert estimates
2. Quality features
3. Rule-based weights
4. Disagreement flags
5. Manual-review trigger

Goal: make estimates robust and honest.

---

### Phase 5: Validation/calibration

Add:

1. Ground-truth collection
2. Error metrics by source/county/roof type
3. Calibrated reliability model
4. Learned mixture weights
5. Prediction intervals

Goal: learn when the pipeline is trustworthy.

---

## 26. End-to-end pseudocode

# Minimal pseudocode

```python
def estimate_roof_area(address):
    # 1. Normalize and geocode
    normalized = normalize_address(address)
    geocodes = run_geocoders(normalized)
    geocode = select_best_geocode(geocodes)

    if geocode.confidence < 0.5:
        return fail_or_review("Low geocode confidence")

    # 2. Resolve parcel and buildings
    parcel = resolve_parcel(geocode)
    footprints = get_candidate_footprints(geocode, parcel)
    building = select_building(geocode, parcel, footprints)

    if building.match_confidence < 0.5:
        return review("Cannot identify correct building")

    # 3. Project geometry
    building_local = project_to_local_crs(building.geometry)

    # 4. Run experts
    estimates = []

    estimates.append(run_footprint_pitch_prior(building_local))

    assessor = try_get_assessor_data(address, parcel)
    if assessor:
        estimates.append(run_assessor_heuristic(building_local, assessor))

    imagery = try_get_imagery(geocode, building)
    if imagery:
        estimates.append(run_imagery_segmentation(imagery, building_local))

    lidar = try_get_lidar(geocode, building)
    if lidar:
        estimates.append(run_lidar_plane_fit(lidar, building_local))

    county_sketch = try_get_county_sketch(address, parcel)
    if county_sketch:
        estimates.append(run_county_sketch_estimator(county_sketch))

    # 5. Validate and combine
    estimates = apply_validity_checks(estimates)
    disagreement = compute_disagreement(estimates)
    final = combine_estimates(estimates, disagreement)

    # 6. Review trigger
    final.review_required = should_review(final, estimates, disagreement)

    return final
```


## 27. First practical build checklist

# First practical build checklist

- [ ] Create `AddressJob` JSON schema.
- [ ] Implement Census geocoder.
- [ ] Implement projected CRS helper.
- [ ] Load Microsoft building footprints for a test county/state.
- [ ] Implement OSM/Overpass fallback.
- [ ] Implement building selection scoring.
- [ ] Compute footprint area in ft².
- [ ] Implement pitch-multiplier fallback.
- [ ] Add manual warnings.
- [ ] Add source provenance.
- [ ] Test on 20 houses with manually checked Google Earth outlines.
- [ ] Add county ArcGIS adapter for one county.
- [ ] Add 3DEP/PDAL LiDAR crop for one region.
- [ ] Add RANSAC plane fitting.
- [ ] Create validation table and error metrics.


## 28. Example user-facing warning strings

Examples:

```text
- Geocode was street-interpolated, not rooftop-level.
- Multiple buildings exist on the parcel; selected largest residential-like footprint.
- Detached garage excluded.
- Roof overhangs are not captured by wall-based footprint.
- LiDAR date predates recent permit activity.
- LiDAR point density was low.
- Tree cover may obscure roof.
- Expert estimates disagree by more than 20%.
- Roof pitch was assumed, not measured.
- County assessor area is living area, not roof area.
```


## 29. Suggested confidence bands by primary method

| Method | Confidence band |
|---|---:|
| LiDAR plane fit + good footprint + low residuals | 0.70–0.90 |
| DSM slope estimator + good DSM | 0.60–0.85 |
| County sketch + known/estimated pitch | 0.55–0.80 |
| Imagery segmentation + pitch prior | 0.40–0.70 |
| Footprint + default pitch prior | 0.25–0.55 |
| Assessor living-area heuristic | 0.15–0.40 |


## 30. Supplemental external links (merged index)

###  external resources

