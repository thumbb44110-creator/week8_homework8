# ARIA v5.0 — Matai'an Three-Act Auditor

**Week 8 Assignment: Satellite-based eyewitness audit of the 2025 Matai'an Creek barrier lake event**

**Student**: [Your Name]  
**Submission Date**: [Date]

---

## Overview

This project upgrades ARIA from v4.0 (Network Accessibility) to v5.0 (Matai'an Three-Act Auditor) by integrating Sentinel-2 L2A optical imagery via the STAC API. The system produces an optical forensic audit of the 2025 Matai'an Creek barrier lake event, which formed on Jul 21, 2025 and breached on Sep 23, 2025, resulting in 18+ lives lost.

---

## Three-Act Timeline

- **Act 1 (Pre)**: Forested Matai'an valley before the disaster
- **Act 2 (Mid)**: Barrier lake present (64-day existence, Jul 21 → Sep 23)
- **Act 3 (Post)**: Lake drained, debris flow over Guangfu township

---

## Selected STAC Scene IDs

- **Pre**: [To be filled after execution]
- **Mid**: [To be filled after execution]
- **Post**: [To be filled after execution]

---

## Detection Results

- **Barrier Lake**: [To be filled] km² (NCDR reference: ~0.86 km² peak)
- **Landslide Source**: [To be filled] km²
- **Debris Flow**: [To be filled] km² over Guangfu

---

## Coverage Gap Analysis

- **W3 Shelters Hit**: [To be filled] / [total]
- **W7 Bottlenecks Hit**: [To be filled] / [total]
- **Guangfu Overlay Hit**: [To be filled] / [total]

This demonstrates that ARIA's pre-event coverage (W3/W7 Hualien City) completely missed Guangfu, while the Guangfu overlay captured the actual impact zone.

---

## AI Diagnostic Log

### Problem Solved

[Describe at least one problem you solved during implementation, such as:]
- "Mid-event STAC window returned only cloudy scenes — how did I find a usable one?"
- "Barrier lake mask picked up river shadows as false positives — how did I filter them out?"
- "Landslide mask had false positives on river sandbars — how did I use pre_NIR > 0.3 or a slope gate?"
- "Debris flow mask overlapped with the landslide mask — how did I decide which to keep?"
- "Threshold tuning gave me F1 < 0.5 — what went wrong and how did I fix it?"

---

## Deliverables

1. **`ARIA_v5_mataian.ipynb`** — Complete analysis notebook with all outputs executed
2. **`data/mataian_detections.gpkg`** — Multi-layer GeoPackage (barrier_lake, landslide_source, debris_flow)
3. **`data/impact_table.csv`** — Eyewitness Impact Table
4. **`output/` folder** — Visualization outputs
5. **`README.md`** — This file with AI diagnostic log and scene IDs

---

## Professional Standards

- Environment variables configured in `.env` file
- Captain's logs included in all code cells explaining the purpose of each step
- Reproducible scene IDs saved as Python constants
- All visualizations saved with descriptive filenames

---

## Technical Stack

- **STAC API**: Microsoft Planetary Computer
- **Sentinel-2 L2A**: 10m resolution, bands B02/B03/B04/B08/B11/B12
- **Processing**: pystac-client, stackstac, rioxarray, xarray
- **Spatial Analysis**: geopandas, shapely, rasterio
- **Machine Learning**: scikit-learn (confusion matrix, F1 score)
- **Visualization**: matplotlib

---

## Instructions for Execution

1. Install required packages (see auto-install in notebook Cell [A1])
2. Configure `.env` file with STAC endpoint and API keys (optional for AI Advisor)
3. Run `ARIA_v5_mataian.ipynb` from top to bottom
4. All outputs will be saved to `data/` and `output/` folders

---

## Coverage Gap Discussion

[Add your analysis of what the coverage gap tells you about ARIA's pre-event coverage and what the county should do about it.]

---

*Assignment completed according to Week 8 requirements.*
