# Component Kind Guide

## `source`

A component that retrieves data from one specific API, dataset, portal, or service.

Two APIs that both provide LiDAR are two source components.

## `transformation`

A component that converts one artifact into another without making a core estimate.

Example: reprojecting geometry into a projected CRS.

## `estimator`

A component that produces a quantitative estimate, such as roof area, pitch, or roof-plane count.

## `quality_assessor`

A component that scores data or estimate quality.

## `selector`

A component that chooses among candidate components or sources.

## `fusion`

A component that combines multiple estimates or selects the best estimate.

## `product_decision`

A component that decides whether the product returns an estimate, uses fallbacks, or returns `cannot_estimate`.

## `development_only`

A component used for labeling, QA, or debugging. These are forbidden in production pipelines.
