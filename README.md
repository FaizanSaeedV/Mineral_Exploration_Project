# ASTER-Based Mineral Mapping and Prospectivity Analysis

Remote sensing–based mineral exploration workflow using ASTER multispectral imagery. The project combines spectral processing, statistical transforms, and machine learning to map lithology, detect hydrothermal alteration minerals, and generate a mineral prospectivity model.

## Overview

This project processes a 9-band ASTER image stack to identify and map minerals associated with hydrothermal alteration (e.g., Kaolinite, Hematite, Dolomite, Quartz, Barite), delineate lithological units, and produce an exploration-grade mineral prospectivity map by integrating spectral, structural, and classification results.

## Methods & Workflow

1. **Preprocessing** — Loading and stacking ASTER bands (`ASTER_Stack`), background statistics computation.
2. **Matched Filtering (MF)** — Target detection against spectral library endmembers to identify candidate mineral signatures.
3. **Minimum Noise Fraction (MNF) + Matched Filtering** — Noise-whitened transform applied before MF to improve detection accuracy and reduce false positives.
4. **Output Enhancement** — Percentile clipping, normalization, contrast stretching, and binary thresholding of MF results.
5. **Principal Component Analysis (PCA)** — PC1–PC3 and PC4–PC6 RGB composites for lithological discrimination and alteration zone visualization.
6. **Random Forest Classification** — Supervised 11-class mineral/lithology classification using labeled point data, with accuracy assessment (classification report, confusion matrix, Cohen's Kappa).
7. **Structural Analysis** — Fault proximity raster generation via Euclidean distance transform from fault shapefiles.
8. **AHP-Based Mineral Prospectivity Modeling** — Multi-criteria decision analysis (Analytic Hierarchy Process) combining spectral, structural, and classification layers — including structural intersection weighting and major-fault distance decay — into a final prospectivity map.

## Data Inputs

| Input | Description |
|---|---|
| `ASTER_Stack.dat` / `.hdr` | 9-band ASTER surface reflectance stack |
| Spectral library (`.sli` / `.hdr`) | Reference mineral spectra for matched filtering |
| `Fault.shp` | Fault line shapefile for structural analysis |
| Training point shapefile | Labeled points for Random Forest classification |

> Note: Raw imagery and shapefiles are not included in this repository due to file size / data-sharing restrictions. See Data Access below.

## Outputs

- Per-mineral matched filter maps (raw and MNF-enhanced)
- Normalized, stretched, and binary anomaly maps per mineral
- 10-band mineral composite (ArcMap/GIS-compatible GeoTIFF)
- PCA RGB composites (PC1–3, PC4–6) for lithological mapping
- 11-class Random Forest classification raster
- Fault proximity raster
- Final AHP mineral prospectivity map

