# GDAL/OGR Command-Line Cookbook

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) ![GitHub](https://img.shields.io/github/stars/ZQM-Computing/gdal-cookbook?style=social)
[![CI](https://github.com/ZQM-Computing/gdal-cookbook/actions/workflows/ci.yml/badge.svg)](https://github.com/ZQM-Computing/gdal-cookbook/actions/workflows/ci.yml)

## Purpose and scope

A practical **GDAL/OGR command-line cookbook** for geospatial data engineering: vector and raster conversion, reprojection, clipping, mosaicking, format inspection, and repeatable batch processing. The examples are aimed at GIS analysts and data engineers building reproducible data pipelines. Synthetic fixtures and CI help verify documented workflows; the integration suite executes all eight GDAL/OGR shell examples in isolated temporary directories and checks representative raster dimensions, band counts, vector feature counts, and non-empty outputs. The Python-binding example remains a separate environment-dependent workflow; check GDAL versions, CRS assumptions, nodata handling, and input/output paths against your data before production use.

## GIS consulting

These patterns come from real client work. Alex Zelenski — a GIS consultant in New Smyrna Beach, Florida, operating as ZQM Computing — offers PostGIS/QGIS development, spatial ETL, parcel wetland and flood screening, and workflow QA for engineering and environmental teams in Volusia County and beyond. Learn more: [GIS consulting in New Smyrna Beach](https://zqmlabs.com/computing/gis-consulting-new-smyrna-beach/).

### Who this is for

Geospatial developers, GIS analysts, and data engineers who move raster and vector data between formats, projections, and systems. GDAL is the quiet dependency under half the industry; these patterns make its CLI second nature.

## Status

**Status:** Active, public.

**What this repository is:** GDAL/OGR command-line patterns — the conversion, reprojection, clipping, and mosaicking moves that show up in every geospatial data pipeline.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. This repository provides examples and guidance for the tools and workflows described below; validate each example against your own data, software versions, and operating environment before adopting it. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- GDAL >= 3.6 with command-line utilities (`gdal-bin`)
- Python 3.11+ with matching GDAL bindings and NumPy for the Python example (`python3-gdal`, `python3-numpy`)
- Bash

The documented Ubuntu package path targets Ubuntu 24.04 or newer, whose system Python meets the Python 3.11+ requirement. Keep the distribution GDAL executable, bindings, and NumPy together; do not mix apt bindings with an unrelated pip GDAL wheel.

```bash
# Ubuntu
sudo apt-get update
sudo apt-get install gdal-bin python3-gdal python3-numpy
```

## Quickstart

```bash
cd examples/01-ogr2ogr-conversion
chmod +x run.sh
./run.sh
```

Each shell example generates synthetic data and writes its outputs to that example's `output/` directory. The Python example uses GDAL's Python bindings and NumPy; install compatible bindings before running `python3 examples/06-python-integration/run.py`.

## Examples / Patterns

### Usage

Each pattern is a self-contained, runnable example. Start from the
[Quickstart](#quickstart), then open any entry in the [Patterns](#patterns)
list and run it end to end. Copy the pattern into your own project and
swap in your data — the patterns are reference implementations, not a
package to install.

### Patterns

| # | Example | What it demonstrates |
|---|---------|----------------------|
| 01 | `01-ogr2ogr-conversion` | Vector format conversion with `ogr2ogr` on synthetic GeoJSON |
| 02 | `02-gdal-translate` | Raster translation, format conversion, and subsetting |
| 03 | `03-gdalwarp-reprojection` | Raster reprojection between coordinate systems with `gdalwarp` |
| 04 | `04-virtual-rasters` | VRT mosaicking — treating many files as one virtual raster |
| 05 | `05-batch-processing` | Shell-loop batch processing over a directory of rasters |
| 06 | `06-python-integration` | `osgeo.gdal` Python API: in-memory raster, gradient fill, read/write |
| 07 | `07-cog-creation` | Create a tiled Cloud Optimized GeoTIFF with internal overviews and DEFLATE compression |
| 08 | `08-gdal-calc` | Raster algebra with multiple aligned inputs, explicit output type, and nodata metadata |
| 09 | [`09-exhibit-layer-prep`](examples/09-exhibit-layer-prep/README.md) | Rank 1 synthetic vector clip/reprojection to EPSG:2236, with source/date register and limitations |

### Repository layout

```text
gdal-cookbook/
├── examples/
│   ├── 01-ogr2ogr-conversion/run.sh
│   ├── 02-gdal-translate/run.sh
│   ├── 03-gdalwarp-reprojection/run.sh
│   ├── 04-virtual-rasters/run.sh
│   ├── 05-batch-processing/run.sh
│   ├── 06-python-integration/run.py
│   ├── 07-cog-creation/run.sh
│   └── 08-gdal-calc/run.sh
├── tests/
│   └── test_patterns.py     # exact inventory, syntax, and runtime artifact checks
├── pyproject.toml
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```

### Rank 1 environmental GIS exhibit preparation

[Example 09](examples/09-exhibit-layer-prep/README.md) demonstrates
repeatable GDAL/OGR clip and CRS transformation for the type of
environmental figure-series data preparation consulting teams may
subcontract. The example uses **synthetic** polygons only and accompanies
the GeoPackage with source/retrieval date, version, limitations and unknown
coverage flags. EPSG:2236 uses **US survey feet**; this is an intermediate
map-data step, not a complete screening or final map.

**Desktop-only demonstration.** Not a field wetland delineation,
jurisdictional determination, Phase I ESA, survey, professional certification
or permit approval. No client work, real-world NWI/FEMA data or professional
review is represented.

## Validation

```bash
python -m pip install pytest ruff
python -m ruff check examples tests
python -m ruff format --check examples tests
python -m pytest -q
```

The suite checks the exact example inventory, shell syntax, Python syntax, and that examples do not download unpinned external data. CI also enforces Ruff lint and formatting checks across `examples/` and `tests/`. With the required GDAL CLI tools installed, it also executes all eight shell examples against synthetic data and verifies the generated raster/vector artifacts. CI installs `gdal-bin` and runs this integration path. The Python bindings example is syntax-checked only; its runtime requires a Python environment with matching GDAL bindings and NumPy. The shell integration test skips when its GDAL command prerequisites are unavailable.

### Documentation and validation

For setup instructions, reproducible examples, data provenance, CRS/SRID assumptions, security guidance, and dependency labels, follow the [ZQM geospatial repository documentation standard](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/repository-documentation-standard.md).

The configured CI workflow is the source of truth for automated checks. A passing workflow establishes only that its checks passed for that commit; it does not certify production deployment or prove that every dependency and operating environment was covered.

## Coordinate reference systems and spatial semantics

Reprojection and coordinate-system behavior are central to these examples. Confirm the source and target CRS, axis order, units, and transformation grids before running a workflow; do not treat a successful command as proof that the chosen CRS is appropriate. Raster NoData and resolution semantics also require review against the input dataset. The examples do not establish survey accuracy or legal boundary meaning.

## Data provenance and licensing

The runnable shell examples generate synthetic inputs and write outputs beneath each example's `output/` directory. The Python-binding example has a separate environment requirement. Synthetic outputs validate documented processing paths, not real-world positional accuracy, source licensing, or suitability for a particular project. Repository code is MIT-licensed; GDAL, its drivers, Python bindings, and user-supplied data retain their own licenses and terms.

## Performance and operational limits

The integration suite runs the eight GDAL/OGR shell examples in isolated temporary directories and checks representative output structure. It does not establish performance on large production rasters/vectors, every driver, every GDAL build, or every operating system. The Python-binding example remains environment-dependent. Runtime and memory depend on source size, driver, compression, CRS operation, and hardware.

## Security

Run conversion tools only on trusted inputs and inspect commands before execution. Treat archives, remote sources, file paths, and generated outputs as untrusted; use isolated working directories and avoid overwriting source data. Do not commit credentials, private datasets, or sensitive infrastructure information. Report vulnerabilities through [SECURITY.md](SECURITY.md), not a public issue.

## Relationships

- **Pattern references:** [GeoPandas](https://github.com/ZQM-Computing/geopandas-cookbook), [QGIS resources](https://github.com/ZQM-Computing/qgis-resources), and [COG cookbook](https://github.com/ZQM-Computing/cog-cookbook) cover adjacent workflows; they are independently maintained.
- **Portfolio index:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) is a documentation index, not a runtime dependency.

### More from this series

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) — DuckDB Spatial patterns for analytical geospatial SQL: GeoParquet, spatial joins, KNN, H3 aggregation — no server required
- [pgrouting-cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) — pgRouting network analysis on PostGIS: shortest path, driving distance, isochrones, turn restrictions, traffic-aware routing
- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoPandas/Shapely patterns for Python geospatial workflows: spatial joins, CRS handling, overlays, interpolation, performance
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC patterns for geospatial data discovery: catalogs, item validation, search API, bulk operations, cloud deployment
- [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) — MapLibre GL JS patterns for frontend vector tile rendering: custom layers, 3D terrain, performance tuning, interactive maps
- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF patterns: creation, validation, TiTiler serving, xarray integration, performance benchmarking
- [geoparquet-cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook) — GeoParquet patterns for columnar geospatial analytics: partitioning, predicate pushdown, DuckDB/Spark integration
- [h3-cookbook](https://github.com/ZQM-Computing/h3-cookbook) — H3 hexagonal grid patterns: indexing, aggregation, visualization, grid comparisons, performance benchmarks
- [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) — QGIS expressions, PyQGIS snippets, Processing scripts, styles, and QField field-collection guides
- [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) — OGC API – Features reference implementation with FastAPI and PostGIS backends
- [ollama-fleet-cookbook](https://github.com/ZQM-Computing/ollama-fleet-cookbook) — Ollama fleet operations: model management, health checks, load-spreading, VRAM budgeting, dependency-light RAG
- [proxmox-ceph-operations](https://github.com/ZQM-Computing/proxmox-ceph-operations) — Proxmox VE + Ceph operations runbooks: health checks, backup discipline, OSD replacement, upgrade checklists
- [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) — Umbrella index for ZQM Computing geospatial cookbooks

## Maintenance

Maintained by ZQM Computing. The documented GDAL CLI prerequisite is version 3.6 or newer; Python bindings must match the installed GDAL runtime. Current workflow runs are the source of truth for the exact commit and runner environment. Recheck driver behavior and CRS transformations when upgrading GDAL.

### Roadmap

- Extend COG validation with independent byte-range and overview-layout checks; see [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) for deeper COG patterns
- ogr2ogr spatial filtering (`-spat`, `-clipsrc`) walkthrough

## Contributing

See [CONTRIBUTING.md](https://github.com/ZQM-Computing/gdal-cookbook/blob/main/CONTRIBUTING.md). Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see LICENSE file.

*Part of [ZQM Computing](https://github.com/ZQM-Computing) — geospatial engineering, scientific computing, and infrastructure patterns; the geospatial arm of [ZQM Labs](https://zqmlabs.com), makers of Z's Quests & Mischief location games.*
