# Homework 8 手動填寫指引

本文件說明需要手動填寫的項目和步驟。

---

## 📋 需要手動填寫的項目

### 1. 個人資訊 (README.md)

**檔案**: `README.md` (第 4-6 行)

需要填寫:
- **Student**: 您的姓名
- **Submission Date**: 提交日期

**範例**:
```markdown
**Student**: 張三
**Submission Date**: 2026-04-16
```

---

### 2. STAC 場景 ID (README.md)

**檔案**: `README.md` (第 24-28 行)

需要填寫從 Notebook 執行後取得的實際場景 ID:

```markdown
- **Pre**: S2A_MSIL2A_20250615T023141_R046_T51QUG_20250615T070417
- **Mid**: S2C_MSIL2A_20250911T022551_R046_T51QUG_20250911T055914
- **Post**: S2B_MSIL2A_20251016T022559_R046_T51QUG_20251016T042804
```

**取得方式**: 重新執行 Notebook 後，從 Cell [A6], [A9], [A12] 的輸出中複製

---

### 3. 偵測結果面積 (README.md)

**檔案**: `README.md` (第 32-36 行)

需要填寫從 Notebook 執行後取得的實際偵測面積:

```markdown
- **Barrier Lake**: 1.046 km² (NCDR reference: ~0.86 km² peak)
- **Landslide Source**: [待執行後填寫] km²
- **Debris Flow**: 3.221 km² over Guangfu
```

**取得方式**: 重新執行 Notebook 後，從 Cell [C1], [C5], [C7] 的輸出中複製

---

### 4. Coverage Gap 分析 (README.md)

**檔案**: `README.md` (第 40-44 行)

需要填寫從 Notebook 執行後取得的實際命中數據:

```markdown
- **W3 Shelters Hit**: [數字] / 5888
- **W7 Bottlenecks Hit**: [數字] / 5
- **Guangfu Overlay Hit**: [數字] / 5
```

**取得方式**: 重新執行 Notebook 後，從 Cell [D6] 的輸出中複製

---

### 5. Notebook 討論答案

**檔案**: `ARIA_v5_mataian.ipynb`

#### 5.1 Act 1 Pre-event 選擇理由 (Cell 8)

**位置**: Part A, Cell [A5] 之後的 markdown cell

**要求**: 2 句話說明為何選擇此 Pre-event 場景

**考慮因素**:
- 雲量覆蓋率 (8.5%)
- 馬太鞍溪谷地的雲量狀況
- 時間點 (2025-06-15，湖形成前)

**範例**:
```markdown
選擇此 Pre-event 場景因為雲量僅 8.5%，且馬太鞍溪谷地區幾乎無雲層遮蔽，能清楚顯示災前原始森林狀態。此時間點為 2025-06-15，距離湖形成 (7/21) 有一個月緩衝，確保為真正的災前基準。
```

---

#### 5.2 Act 2 Mid-event 選擇理由 (Cell 13)

**位置**: Part A, Cell [A8] 之後的 markdown cell

**要求**: 2 句話說明為何選擇此 Mid-event 場景

**考慮因素**:
- 雲量覆蓋率 (13.5%)
- 是否清楚顯示堰塞湖
- 時間點 (2025-09-11，湖存在期間)

**範例**:
```markdown
選擇此 Mid-event 場景因為雲量 13.5% 為最低，且 TCI 顯示馬太鞍溪谷地有明顯的深色水域，對應 NCDR 報告的堰塞湖高峰期 (9/11)。此時間點距離湖決堤 (9/23) 還有 12 天，能捕捉湖體最大範圍。
```

---

#### 5.3 Act 3 Post-event 選擇理由 (Cell 18)

**位置**: Part A, Cell [A11] 之後的 markdown cell

**要求**: 2 句話說明為何選擇此 Post-event 場景

**考慮因素**:
- 雲量覆蓋率 (2.5%)
- 是否顯示湖體排空和土石流
- 時間點 (2025-10-16，湖決堤後)

**範例**:
```markdown
選擇此 Post-event 場景因為雲量僅 2.5% 為所有候選中最低，能清楚顯示馬太鞍溪湖體排空後的乾涸河床。TCI 顯示光復鄉地區有明顯的沉積物痕跡，對應土石流災後影響。
```

---

#### 5.4 Debris Rule 物理解釋 (Cell 40)

**位置**: Part C, Cell [C8] 之後的 markdown cell

**要求**: 2-3 句話說明 Debris rule 與 C2 山崩規則的物理差異

**考慮因素**:
- 上游山崩: 裸露基岩 → NIR 下降 + SWIR 上升
- 下游土石流: 濕沉積物覆蓋稻田 → NDVI 下降 + BSI 上升

**範例**:
```markdown
Debris rule 與 C2 山崩規則的物理差異在於偵測目標不同。上游山崩是裸露基岩，特徵是 NIR 劇降 (植被消失) 和 SWIR 上升 (基岩反射); 下游土石流是濕沉積物覆蓋稻田，特徵是 NDVI 下降 (水稻被淹) 和 BSI 上升 (裸露土壤增加)，因此使用不同的光譜指標組合。
```

---

#### 5.5 Coverage Gap 討論 (Cell 49)

**位置**: Part D, Cell [D6] 之後的 markdown cell

**要求**: 分析覆蓋缺口對 ARIA 預事件覆蓋的意義

**考慮因素**:
- W3/W7 覆蓋花蓮市，未覆蓋光復鄉
- Guangfu overlay 捕捉到實際影響區
- 縣政府應如何擴展 ARIA 覆蓋範圍

**範例**:
```markdown
Coverage Gap 顯示 ARIA 的預事件覆蓋 (W3 避難所、W7 瓶頸) 集中在花蓮市區，完全錯過光復鄉的實際災害影響區。這表示縣政府應將 ARIA 擴展至全縣各鄉鎮，特別是山區和易災地帶，而不僅限於城市走廊，以確保災害預警系統的全面覆蓋。
```

---

## 🔄 執行順序

1. **重新執行 Notebook**: 取得修正後的執行結果
2. **填寫 README.md**: 個人資訊、場景 ID、偵測結果、Coverage Gap 數據
3. **填寫 Notebook 討論答案**: 5 個 markdown cells
4. **驗證輸出檔案**: 確認所有 PNG 檔案和 GeoPackage 正確生成
5. **推送到 GitHub**: 完成提交

---

## 📊 預期執行結果

修正後應達到:
- impact_table.csv 無 "Unknown" 值
- 山崩 F1 分數 > 0.5
- 山崩面積 < 5 km²
- 山崩多邊形 < 100 個
- 整體邏輯性 > 80%

---

## ⚠️ 注意事項

1. **Ground Truth 座標**: Cell C3 中的座標是範例值，建議根據實際偵測結果調整
2. **重新執行**: 修正後需要重新執行 Notebook (特別是 Part C 和 Part D)
3. **備份**: 執行前建議備份原始 Notebook
4. **時間**: Notebook 執行可能需要 10-20 分鐘 (STAC 查詢和影像處理)
