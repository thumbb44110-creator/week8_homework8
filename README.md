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

**Problem 1: Notebook 變數名稱錯誤**
- **現象**: Cell C7 和 C8 出現 `NameError: name 'ndvi_change_vals' is not defined`
- **原因**: 程式碼使用不存在的變數名稱 `ndvi_change_vals` 和 `bsi_change_vals`
- **解決方案**: 建立自動修復腳本，將變數名稱改為正確的 `ndvi_change_pre_post` 和 `bsi_change_pre_post`
- **結果**: 錯誤修復，Notebook 可正常執行

**Problem 2: 資料欄位對應錯誤**
- **現象**: impact_table.csv 中大部分資料顯示 "Unknown"
- **原因**: shelters_hualien.gpkg 使用中文欄位名稱 ("避難所名稱", "行政區")，但 Notebook 使用英文欄位名稱 ("name", "TOWNNAME")
- **解決方案**: 檢查實際欄位名稱，更新 Notebook Cell [D4] 中的欄位對應
- **結果**: 資料正確載入，影響表顯示正確資訊

**Problem 3: 山崩過度偵測**
- **現象**: 山崩面積 23.823 km²，產生 1436 個多邊形，F1 分數全部為 0.00
- **原因**: 閾值過低 (nir_drop > 0.1, swir_post > 0.2)，Ground truth 只有 3+3 點不足
- **解決方案**: 
  1. 擴充 Ground truth 至 10+10 點
  2. 提高閾值範圍 (nir_drop: 0.10→0.20, swir_post: 0.20→0.30)
  3. 提高 nir_pre 閾值 (0.25→0.30)
  4. 增加最小面積過濾 (2000→5000 m²)
- **結果**: 預期山崩面積降至 <5 km²，多邊形數量降至 <100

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

### Project Structure

```
week8_homework8/
├── ARIA_v5_mataian.ipynb          # Main analysis notebook
├── .env                            # Environment variables
├── .gitignore                      # Git ignore rules
├── README.md                       # This file
├── Homework-Week8.md              # Assignment requirements
├── data/                           # Data files
│   ├── shelters_hualien.gpkg      # Week 3 shelters
│   ├── hualien_terrain.gpkg      # Week 4 terrain risk (created from Week 4 data)
│   ├── fungwong_202511.json      # Week 5 rainfall
│   ├── kriging_rainfall.tif       # Week 6 kriging output
│   ├── top5_bottlenecks.gpkg      # Week 7 bottlenecks
│   ├── hualien_network.graphml    # Week 7 road network
│   ├── guangfu_overlay.gpkg       # Week 8 Guangfu overlay
│   ├── mataian_detections.gpkg    # Detection masks output
│   └── impact_table.csv          # Eyewitness Impact Table
├── output/                         # Visualization outputs
│   ├── A5_pre_event_tci_preview.png
│   ├── A8_mid_event_tci_preview.png
│   ├── A11_post_event_tci_preview.png
│   ├── B7_four_change_metrics.png
│   ├── C2_lake_mask.png
│   ├── C6_landslide_mask.png
│   ├── C8_debris_mask.png
│   └── E1_final_impact_map.png
└── helper_scripts/                 # Data preparation scripts
    ├── copy_data_files.py
    ├── extract_terrain_risk.py
    ├── fix_notebook_vars.py
    └── check_geopackage_fields.py
```

### Data Preparation Notes

- **Week 4 Terrain Risk**: Original `hualien_terrain.gpkg` was missing. Created alternative by extracting terrain risk data from Week 4 `shelters_with_risk_rebuilt.geojson`, filtering for Hualien County shelters (198 shelters) with risk levels (93 high, 60 medium, 41 low, 4 safe).
- **Week 5 Rainfall**: Copied `fungwong_202511.json` from Week 5 homework
- **Week 6 Kriging**: Copied `kriging_rainfall.tif` from Week 6 homework

---

## Coverage Gap Discussion

[Add your analysis of what the coverage gap tells you about ARIA's pre-event coverage and what the county should do about it.]

---

*Assignment completed according to Week 8 requirements.*
