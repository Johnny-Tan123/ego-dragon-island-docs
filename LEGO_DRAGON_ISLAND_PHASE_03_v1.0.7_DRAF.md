# LEGO DRAGON ISLAND — PHASE 03: ASSET BREAKDOWN & PRODUCTION PIPELINE (v1.0.7 DRAFT)

---

## 1. MANDATORY AUTHORIZATION & STATUS

- **Phase 01.2–01.6:** `APPROVED / LOCKED`
- **Phase 01.7 (`v0.9.2`):** `DESIGN APPROVED`
- **Phase 02 (`Asset Bible v1.1.1`):** `APPROVED / LOCKED`
- **Phase 03 (`v1.0.2`–`v1.0.6`):** `DRAFT / NOT APPROVED` (Immutable historical documents)
- **Phase 03 (`v1.0.7`):** **`DRAFT`**
- **Design Approved:** **`NO`**
- **Production Approved:** **`NO`**
- **M0:** **`NOT AUTHORIZED`**
- **Phase 04:** **`LOCKED`**

---

## 2. SOURCE OF TRUTH (`3` CẤP)

- **A. Approved Source:** `Phase 01.2–01.6`, `Phase 01.7 v0.9.2` (`DESIGN APPROVED`), `Phase 02 Asset Bible v1.1.1`.
- **B. Unapproved Reference (`PROPOSED / INHERITED FROM UNAPPROVED DRAFT`):** `Phase 03 v1.0.2–v1.0.6` (Ocean `8×8` chunks, Volcano `C0–C7`, Cliff Bridge beam `+28p` & roadway `6.00s`, trần `3.500M` tris).
- **C. Unknown / Unverified:** `Z1_Env_VolcanoNECliff_v01` split (`SOURCE REFERENCE REQUIRES VERIFICATION`); Waterfall terrain support (`[UNKNOWN / REQUIRES TD CONFIRMATION]`); Gorge Floor cục bộ `Z=55%`, sườn Nam Núi Lửa (`[UNKNOWN]`), `Actual Plate Body Coverage` (`[NOT CALCULATED]`), `Actual Substrate Contact Area` (`UNVERIFIED`), `TUBE ENGAGEMENT DETAIL UNVERIFIED`, `LEGO VOUSSOIR COMPONENT LAYOUT — PROPOSED / NOT VALIDATED`, Shot 5A `FOV` & `Look-at Targets` (`[UNKNOWN]`), `Hydraulic Validation` (`UNVERIFIED`).

---

## 3. NEW-01 — ZONE OWNERSHIP POLICY (TÁCH BIỆT `SPATIAL ZONE` & `ASSET OWNERSHIP`)

### 3.1. Phân tích `3` phương án xử lý xung đột ranh giới
- **Phương án A (Strict Spatial Ownership):** Mọi asset ngoài biên `Z4` (`Z=63–75%`) đều chuyển sang `SHARED_` hoặc zone khác. *Nhược điểm:* Xé lẻ cụm cầu–bờ kè `Z=55%` khỏi đội sở hữu hạ tầng đường cầu, làm phình `SHARED_`.
- **Phương án B (Functional / Assembly Ownership):** Gán `Z4_` theo chức năng kết nối Làng. *Nhược điểm:* Gây mâu thuẫn khi đối chiếu tọa độ `X/Z` với biên `Z4` trong `Phase 01.2`.
- **Phương án C (Khuyến nghị — `PENDING TD APPROVAL`): Tách riêng hai trường `Spatial Zone` (tọa độ vật lý trên lưới `256×256`) và `Asset Ownership / Namespace` (đơn vị sở hữu chức năng).** *Ưu điểm:* Không phải đổi tên asset hàng loạt, bảo toàn `6` zone gốc, minh bạch cả vị trí không gian lẫn quyền sở hữu lắp dựng.

### 3.2. Áp dụng nhất quán cho các Asset liên vùng (`PENDING TD APPROVAL`)
| Asset ID | Spatial Zone (Tọa độ thực tế) | Asset Ownership (Chức năng) | Trạng thái |
|---|---|---|---|
| `Z4_Struct_RiverbankZ55_v01` | `Z1–Z3 Gorge Boundary` (`X=30.4375–33.5625%, Z=55%`) | `Z4_` (Gắn cụm lắp ráp Cầu Đá Vòm) | `PENDING TD APPROVAL` |
| `Z4_Struct_StoneArchBridge_v01` | `Z1–Z3 Gorge Boundary` (`X=29–35%, Z=55%`) | `Z4_` (Trục giao thông Làng–Lâu Đài) | `PENDING TD APPROVAL` |
| `Z2_Struct_CliffBridge_v01` | `Z1–Z2 Fault Gap` (`X=62.5–70.5%, Z=55%`) | `Z2_` (Cổng tiếp cận Lâu Đài) | `APPROVED` (`01.4 §1.1`) |
| `SHARED_Env_Waterfall_v01` | `Inst 1: Z1–Z3 Gorge (32%,32%)`; `Inst 2: Z3–Z4 Exit (38%,64%)` | `SHARED_` (Cross-Zone Water) | `PENDING TD CONFIRMATION` |
| `SHARED_Env_FreshwaterRiver_v01` | `Cross-Zone (Z1 → Z1–Z3 Gorge → Z4 → Z6)` | `SHARED_` (Cross-Zone Water) | `APPROVED` (`01.7 v0.9.2`) |
| `SHARED_Env_KingsRoad_v01` | `Cross-Zone (Z4 → Z3/Z1 Gorge → Z1 South → Z2)` | `SHARED_` (Cross-Zone Road) | `APPROVED` (`01.7 v0.9.2`) |

---

## 4. INVENTORY, NAMING & DEPENDENCY GRAPH PRESERVATION (`50` ASSETS / `173` EDGES)

- **Bảo toàn nguyên vẹn từ `v1.0.6`:** Toàn bộ `50` Asset IDs (Row `1–50`), `173` cạnh DAG (`70` Required, `9` Optional, `50` Geometry, `44` Material; `Required ∪ Optional = 79`), `0` chu trình trên mọi tập cạnh, `0` wildcard, `M0 Required Closure = 19` (`20` gồm Optional `SHARED_Geo_Stud_8Seg_v01`), và `M0-06 Five-Hero Required Closure = 19` (`20` gồm Optional).

---

## 5. COMPLETE MATERIAL MAPPING (`50` ASSET IDs — `MAJ-04` + PER-ASSET TABLE)

- **Registry (`Phase 02 v1.1.1`):** Chỉ có `5` material: `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold`, `MAT_LEGO_Metal_Gold`, `MAT_LEGO_Emissive_Lava`, `MAT_LEGO_Water_Ocean`. (`Emissive_Warm` = `0`.)

| Asset ID(s) | Material ID(s) | Usage | Approval Status | Source Reference |
|---|---|---|---|---|
| `SHARED_Geo_Brick_Variants_v01`, `Plate`, `Tile`, `Slope`, `Stud_8Seg` (`5` IDs) | `MAT_LEGO_ABS_Opaque` | Base ABS Plastic (`instanceColor`) | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `SHARED_Mat_CoreSet_v01` (`1` ID) | All `5` `MAT_LEGO_*` | Core Material Registry Bundle | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `SHARED_Env_OceanGrid_v01` (`1` ID) | `MAT_LEGO_Water_Ocean`, `MAT_LEGO_ABS_Opaque` | Ocean Surface + Seabed Skirt | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `SHARED_Env_Waterfall_v01`, `FreshwaterRiver_v01`, `VFX_RiverFoam_v01` (`3` IDs) | `MAT_LEGO_Water_Ocean` | Water Mesh (`#36AEBF`) & Foam (`#EEECE4`) | `APPROVED` | `Phase 02 v1.1.1 §02.2`, `01.7 v0.9.2` |
| `SHARED_Env_KingsRoad_v01` (`1` ID) | `MAT_LEGO_ABS_Opaque` | Road Plates & Proposed Talus | `APPROVED` (Mat) | `Phase 02 v1.1.1 §02.2` |
| `Z1_Env_VolcanoCone_C0..C7_v01`, `VolcanoNECliff`, `CraterRim`, `EastRockShelf`, `SouthernTalus` (`12` IDs) | `MAT_LEGO_ABS_Opaque` | Basalt Rock (`instanceColor`) | `APPROVED` (Mat) | `Phase 02 v1.1.1 §02.2` |
| `Z1_Env_LavaLake_v01`, `Z1_VFX_VolcanoEmbers_v01` (`2` IDs) | `MAT_LEGO_Emissive_Lava` | Glowing Lava & Embers | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `Z1_Env_LavaChannel_Seg_v01` (`1` ID) | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_Emissive_Lava` | Black Basalt Trough + Lava | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `Z1_Hero_DragonSeal_v01` (`1` ID) | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_Metal_Gold` | Stone Artifact + Metallic Gold | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `Z2_Env_EastCliff_Chunk_v01`, `CastleGate`, `CliffBridge` (`3` IDs) | `MAT_LEGO_ABS_Opaque` | Castle Cliff & Stonework | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `Z2_Hero_CastleKeep_v01` (`1` ID) | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold` | Stone + PearlGold + `#FFD269` Plastic | `APPROVED` (Mat) | `Phase 02 v1.1.1 §02.2` |
| `Z2_Prop_DragonStatue_v01` (`1` ID) | `MAT_LEGO_ABS_PearlGold`, `MAT_LEGO_ABS_Opaque` | Courtyard Statues | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `Z3_Env_JungleTerrain_v01`, `Prop_JungleTree_Large_v01` (`2` IDs) | `MAT_LEGO_ABS_Opaque` | Jungle Ground & Foliage | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `Z4_Env_VillageTerrain_v01`, `RiverbankZ55`, `StoneArchBridge`, `VillageHouse`, `Actor_Villager` (`5` IDs) | `MAT_LEGO_ABS_Opaque` | Village, Bridge, Riverbank (`#FFD269` Plastic) | `APPROVED` (Mat) | `Phase 02 v1.1.1 §02.2` |
| `Z5_Struct_CaveArch_v01`, `Tunnel`, `Interior`, `Landing`, `Walkway` (`5` IDs) | `MAT_LEGO_ABS_Opaque` | Cave Stonework | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `Z5_Hero_DragonModel_v01` (`1` ID) | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold` | Dragon Bricks + PearlGold | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `Z5_Prop_CaveCrystal_v01` (`1` ID) | `MAT_LEGO_Emissive_Lava` / `MAT_LEGO_ABS_Opaque` | Glowing Crystal Accent | **`PROPOSED / NEEDS APPROVAL`** | Not in `02 v1.1.1` |
| `Z6_Env_Headlands_v01`, `Struct_HarborDocks_v01` (`2` IDs) | `MAT_LEGO_ABS_Opaque` | Coastal Rock & Wood Docks | `APPROVED` | `Phase 02 v1.1.1 §02.2` |
| `Z6_Hero_Lighthouse_v01`, `Z6_Hero_SailingShip_v01` (`2` IDs) | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold` | Masonry/Hull + PearlGold (`#FFD269` Plastic) | `APPROVED` (Mat) | `Phase 02 v1.1.1 §02.2` |

---

## 6. COMPLETE LOD STATE MANAGEMENT (`MAJ-05`)

- **Ngưỡng (`Phase 02 v1.1.1 §02.5.C`):** Non-Hero `LOD0` (`Screen > 13% OR Dist < 62s`, exit `Screen < 11% AND Dist > 68s`), `LOD2` (`Screen < 3.5% AND Dist > 150s`, exit `Screen > 4.5% OR Dist < 140s`). Hero `LOD0↔LOD1` dùng cùng ngưỡng đề xuất (**`PENDING TD APPROVAL`**), **`LOD2` CẤM (`LOD2 == 0`)**.
- **Quy tắc trạng thái đầy đủ (không bỏ sót bất kỳ tổ hợp `(Screen, Dist)` nào):**
  1. **Initial LOD Selection (tại frame nạp `t=0`):** Non-Hero: nếu `Screen > 13% OR Dist < 62s` → `LOD0`; nếu `Screen < 3.5% AND Dist > 150s` → `LOD2`; mọi trường hợp còn lại (kể cả dải đệm) → **`LOD1`**. Hero: nếu `Screen > 13% OR Dist < 62s` → `LOD0`; còn lại → **`LOD1`**.
  2. **State Retention:** Khi không thỏa mãn điều kiện Enter của mức khác hoặc Exit của mức hiện tại → giữ nguyên `currentLOD`.
  3. **Exact Transition & Boundary Behavior:** Chỉ dùng bất đẳng thức chặt (`>`, `<`). Tại đúng biên (`=13%, =62s, =11%, =68s, =3.5%, =150s, =4.5%, =140s`), **giữ nguyên `currentLOD`**.
  4. **Camera Teleport Behavior:** Khi camera nhảy bước `Δpos > 20s` trong 1 frame hoặc cắt cảnh (`Shot 5A → 5B`), **bỏ qua retention** và chạy lại *Initial LOD Selection* ngay trong frame đó.
  5. **Object Spawn / Despawn Behavior:** Khi spawn/acquire, chạy *Initial LOD Selection*; khi despawn/release, đặt `lodState = UNASSIGNED`, `scale = 0`.

---

## 7. BLK-04 — COMPLETE TECHNICAL BREAKDOWN (`2.1` → `2.5`)

### 7.1. River `W0–W16` Complete Table (`17` Waypoints)
| WP | `X%` | `Z%` | Water Elev | Riverbed Elev | Width (Water / Channel) | Source Classification | Source Reference | Validation Status |
|---|---|---|---|---|---|---|---|---|
| `W0` | `38.0%` | `26.0%` | `+32p` | `+30p` | `5.0s` / `6.0s` | `X,Z,W,WW`: `ORIGINAL_EXPLICIT`; `B,CW`: `PROPOSED` | `01.2 §4.2`, `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) / `Hydraulic UNVERIFIED` |
| `W1` | `35.0%` | `29.0%` | `+32p` | `+30p` | `5.0s` / `6.0s` | `PROPOSED` | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W2` | `32.0%` | `32.0%` | `+32p` | `+30p` | `5.0s` / `6.0s` | `X,Z,W,WW`: `ORIGINAL_EXPLICIT`; `B,CW`: `PROPOSED` | `01.2 §4.2`, `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W3` | `32.0%` | `32.5%` | `+16p` | `+14p` | `6.0s` / `7.5s` | `PROPOSED` (Plunge Pool 1) | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W4` | `32.0%` | `34.0%` | `+16p` | `+14p` | `5.0s` / `6.5s` | `PROPOSED` | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W5` | `32.0%` | `36.0%` | `+16p→+14p` | `+14p→+12p` | `5.0s` / `6.0s` | `PROPOSED` (Rapid 1) | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W6` | `32.0%` | `38.0%` | `+14p` | `+12p` | `5.5s` / `6.5s` | `PROPOSED` (Pool 1) | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W7` | `32.0%` | `40.0%` | `+14p→+12p` | `+12p→+10p` | `5.0s` / `6.0s` | `PROPOSED` (Rapid 2) | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W8` | `32.0%` | `42.0%` | `+12p` | `+10p` | `5.5s` / `6.5s` | `PROPOSED` (Pool 2) | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W9` | `32.0%` | `44.0%` | `+12p→+10p` | `+10p→+8p` | `5.0s` / `6.0s` | `PROPOSED` (Rapid 3) | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W10` | `32.0%` | `46.0%` | `+10p` | `+8p` | `5.5s` / `6.5s` | `PROPOSED` | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W11` | `32.0%` | `55.0%` | `+9p` | `+7p` | `5.6s` / `6.0s` (+`2×1s` kè) | `Z`: `ORIGINAL_EXPLICIT`; `X,W,B,WW,CW,Kè`: `PROPOSED` | `01.7 v0.9.2 §2–3, §5` | `RIVERBED & SUBSTRATE UNVERIFIED` |
| `W12` | `35.0%` | `60.0%` | `+8.5p` | `+6.5p` | `5.5s` / `6.5s` | `PROPOSED` | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W13` | `38.0%` | `64.0%` | `+8p` | `+6p` | `5.5s` / `6.5s` | `X,Z`: `ORIGINAL_EXPLICIT`; `W,B,WW,CW`: `PROPOSED` | `01.2 §4.2`, `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W14` | `38.5%` | `64.5%` | `+2p` | `0p` | `6.5s` / `8.0s` | `PROPOSED` (Plunge Pool 2) | `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W15` | `41.0%` | `72.0%` | `+1p` | `-1p` | `5.5–6.0s` / `7.0s` | `WW`: `ORIGINAL_RANGE`; `X,Z,W,B,CW`: `PROPOSED` | `01.2 §4.2`, `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |
| `W16` | `44.0%` | `79.0%` | `0p` | `-2p` | `6.0s` / `8.0s` | `X,Z,W`: `ORIGINAL_EXPLICIT`; `B,WW,CW`: `PROPOSED` | `01.2 §4.2`, `01.7 v0.9.2 §5` | `DESIGN APPROVED` (A3) |

### 7.2. Stone Arch Bridge Complete Breakdown (`Z4_Struct_StoneArchBridge_v01`)
1. **Overall Footprint:** `X=29.0–35.0%` (`15.36s`), `Z=53.4375–56.5625%` (`8.00s`) `[PROPOSED — 01.7 v0.9.2]`.
2. **Roadway & Railings:** Lòng đường `6.00s` (`Z=53.828125–56.171875%`), 2 lan can `1.00s` mỗi bên (`+18p→+21p`) `[PROPOSED]`.
3. **Deck & Underside:** Deck `+18p` `[ORIGINAL_EXPLICIT]`, Underside `+17p` `[PROPOSED]`.
4. **Arch Geometry:** `X=30–34%` (`10.24s`), `19`-vertex / `18`-segment piecewise-linear ($e_{\max}=0.011719\text{p}$), Clearance `+4.1028p` (nước `5.6s`) / `+3.9700p` (kênh `6.0s`) `[PROPOSED]`.
5. **Voussoir Component Layout:** `LEGO VOUSSOIR COMPONENT LAYOUT — PROPOSED / NOT VALIDATED` (mối nối trung tâm `[UNKNOWN]`).
6. **Bearing Extensions:** Tây `X=29.609375–30.00%`, Đông `X=34.00–34.390625%`, đáy phẳng `+11p`, đỉnh `+17p` (`8.00s²`) `[PROPOSED]`.
7. **West Foundation (Option B):** `X=29–30%`, hố đào `3.56×9.00s` (`+8p`), đệm `+8→+10p`, thân `+10→+18p` `[PROPOSED]`.
8. **East Foundation:** `X=34–35%`, Assembly `20.48s² = 8.00s² + 12.48s²`, hốc `+10p`, Support Plate `+10→+11p` `[PROPOSED]`.
9. **Terrain Contact:** Tây phụ thuộc `[ORIGINAL_RANGE +10–14p]`; Đông giữ `EAST POCKET GEOMETRY PROPOSED — TERRAIN CONTACT UNVERIFIED`.
10. **Stud/Tube Engagement:** `TUBE ENGAGEMENT DETAIL UNVERIFIED`.
11. **Pivot:** `_NWCorner` `(29.0%, 53.4375%, +10p)` hoặc `_BottomCenter` `(32.0%, 55.0%, +18p)` `[PROPOSED]`.
12. **Modules:** `WestFoundation`, `EastFoundation`, `WestBearingExt`, `EastBearingExt`, `ArchSpan`, `Deck_8s`, `Railings` (`7` sub-modules).
13. **Assembly Order & Deps:** Order `5`, sau `Z4_Struct_RiverbankZ55_v01`, `SHARED_Env_FreshwaterRiver_v01`, `Z1_Env_EastRockShelf_v01`, `Z3_Env_JungleTerrain_v01`.

### 7.3. Cliff Bridge Audit (`Z2_Struct_CliffBridge_v01`)
| Thông số | Giá trị | Source Reference | Classification | Verified? |
|---|---|---|---|---|
| Nhịp chính `X` / `Z` | `X=64.0–69.0%` (`12.80s`), `Z=55.0%` | `01.2 §4.4–4.5`, `01.4 §1.1` | `ORIGINAL_EXPLICIT` | Yes |
| Mố Tây & Mố Đông | Tây `62.5–64.0%`, Đông `69.0–70.5%`, `Z=53.5–56.5%` (`3.84×7.68s`) | `01.4 §1.1` | `ORIGINAL_EXPLICIT` | Yes |
| Deck / Railing / Gorge Floor | Deck `+32p`, Railing `+35p`, Gorge `+16p` | `01.2 §4.4`, `01.4 §1.1` | `ORIGINAL_EXPLICIT` | Yes |
| Beam underside / Clearance / Road width / Pivot | Beam `+28p`, Clearance `12p`, Road `6.00s`, Pivot `(62.5%,53.5%,+28p)` | `03 v1.0.2 §3.2` (`Unapproved`) | **`PROPOSED`** *(không phải Original)* | No (`PROPOSED`) |
| Local rock contact ngoài pad `+32p` | — | Không có trong nguồn | **`UNKNOWN`** | No |

### 7.4. Camera Requirements Table (`Orbit`, `Shot 5A`, `Shot 5B`)
| Sequence | Waypoint | Position `(X%, Z%, Yp)` | Look-at Target | FOV | Source Ref | Status |
|---|---|---|---|---|---|---|
| **Orbit `360°`** (`8` điểm) | `0°..315°` | `(50,118,+88p)`..`(1.9,98.1,+92p)` (`R=174.1s`) | `(50%,50%,Y_target)` | `[UNKNOWN in 01.4]` (`42°` chung `01.2 §5`) | `01.4 §1.4` | `ORIGINAL_EXPLICIT` (Pos) |
| **Shot 5A** | `5A-1, 5A-2, 5A-3` | `(36,60,+26p)`, `(42,55,+28p)`, `(56,58,+34p)` | **`[UNKNOWN]`** | **`[UNKNOWN]`** | `01.3 §3` | `ORIGINAL_EXPLICIT` (Pos) / `UNKNOWN` (Look-at, FOV) |
| **Shot 5B** | `5B-1..5B-4` | `(61.5,56,+39p)`, `(66.5,55,+40p)`, `(69.5,54.5,+41p)`, `(72.5,52.5,+48p)` | Hướng Đông qua cầu/cổng (`XYZ [UNKNOWN]`) | `[UNKNOWN in 01.4]` | `01.4 §1.3` | `ORIGINAL_EXPLICIT` (Pos, Height) |

### 7.5. Reproducible Performance Benchmark Protocol (`MacBook Pro M1 Pro 16GB`)
- **Phân loại:** `2.509M` tris = **`Approved Baseline`** (`02 v1.1.1`); `164` (`189–199`) submissions, `<= 1.2GB` RAM, `<= 256MB` GPU, `<= 16.67ms` (`1080p`), `<= 3.0s` load = **`Proposed Target`**; **`Actual Measured Result = NOT YET MEASURED`**.
- **Giao thức tái lập:** Chạy trên `M1 Pro 16GB` ở `1920×1080` (và `4K` phụ); `Warm-up = 30s` (memory) / `10s` (perf); `Measurement Duration = 300s` (memory, sample mỗi `5s`) / `60s` (frame time & `renderer.info.render.calls`); đo riêng `M0 Representative Scene (19 assets)` và không suy diễn cho Full Scene.

---

## 8. MAJ-06 — COMPLETE `M0-01` TO `M0-10` TEST DEFINITIONS

| Test ID | Purpose | Setup | Procedure | Measurement | Pass Criteria | Fail Criteria | Evidence | Status |
|---|---|---|---|---|---|---|---|---|
| `M0-01` | Scene Init | WebGL/WebGPU + Orbit | Load empty scene + lights | Console errors | `0` errors | `>= 1` error/exception | Console log | `TESTABLE (M0 NOT AUTH)` |
| `M0-02` | Asset Loading | `19`-asset M0 Closure | Load all `19` assets | Load time (s) & count | `19/19` loaded in `<=3.0s` | Missing asset or `>3.0s` | Timing JSON | `TESTABLE (M0 NOT AUTH)` |
| `M0-03` | Geometry Alignment | Loaded M0 `19` assets | Measure Align, Seam, Contact, BBox | Delta (studs) | Align `<=0.01s`, BBox `<=0.005s` | Align `>0.01s` or BBox `>0.005s` *(Seam/Contact: `NOT TESTABLE`)* | BBox CSV | `PARTIAL — REQUIRES TD DEF` |
| `M0-04` | Material Registry & Usage | `SHARED_Mat_CoreSet_v01` | Inspect registry & scene meshes | Material count & IDs | Registry `==5`, `0` `Emissive_Warm`, Usage valid | Extra/unapproved mat | Mat dump | `TESTABLE (M0 NOT AUTH)` |
| `M0-05` | LOD State & Hysteresis | M0 scene + Hero/Non-Hero | Sweep camera `55s↔160s` + teleport | LOD level per frame | `0` flicker, Hero `LOD2==0` | Pop-in or Hero `LOD2>0` | LOD CSV | `PENDING TD APPROVAL` (Hero) |
| `M0-06` | 5-Hero `360°` Orbit | `M0-06` `19`-asset Hero Closure | Orbit `R=174.1s`, `0°..360°` | Min/Max LOD for `5` Heroes | `LOD2 == 0` for all `5` | Any Hero enters `LOD2` | Orbit CSV | `TESTABLE (M0 NOT AUTH)` |
| `M0-07` | Dynamic Pool (`5` tests) | Brick/Stud + finite test pool | Run Logic, Exhaustion, Unsupported, GC | Pool metrics & heap delta | Clean reset, safe overflow, `ERR_UNSUPPORTED` | Crash, leak, wrong count | Pool CSV | `PARTIAL (Prod Cap NOT CALC)` |
| `M0-08` | Memory Stability | M0 `19`-asset scene | `30s` warm-up + `300s` run (`5s` step) | Heap, GPU, Unified RAM | `<=1.2GB`, slope `<=1MB/min` | `>1.2GB` or `>5MB` post-plateau | Mem CSV | `TESTABLE (M0 NOT AUTH)` |
| `M0-09` | Performance (`M1 Pro`) | M0 `19` assets (`1080p`/`4K`) | `10s` warm-up + `60s` sample | Submissions & `ms/frame` | `<=164` calls, `<=16.67ms` (`1080p`) | Exceeds target | Perf CSV | `TESTABLE (M0 NOT AUTH)` |
| `M0-10` | Visual Inspection | Rendered M0 scene | Check `9`-point LEGO checklist | Visual pass/fail | `9/9` & TD sign-off | Any defect or **TD veto** | Screenshots | `TESTABLE (TD VETO)` |

---

Phase 03 v1.0.7 = DRAFT
Design Approved = NO
Production Approved = NO
M0 = NOT AUTHORIZED
Phase 04 = LOCKED

WAITING FOR TECHNICAL DIRECTOR REVIEW.

# PHASE 03 v1.0.7 — SELF AUDIT REPORT

- **Tài liệu kiểm toán:** `LEGO_DRAGON_ISLAND_PHASE_03_ASSET_BREAKDOWN_PRODUCTION_PIPELINE_v1.0.7_DRAFT.md`
- **Trạng thái:** `DRAFT` (`Design Approved = NO`, `Production Approved = NO`, `M0 = NOT AUTHORIZED`, `Phase 04 = LOCKED`)

---

## 1. BẢNG KIỂM TOÁN TOÀN DIỆN `16` HẠNG MỤC

| STT | Hạng mục kiểm toán | Kết quả & Bằng chứng trực tiếp trong `v1.0.7` | Trạng thái |
|---:|---|---|---|
| 1 | **`50` Asset IDs** | Bảo toàn nguyên vẹn `50` Asset IDs (Row `1–50` từ `v1.0.6`), `0` trùng lặp, `0` đổi tên tùy tiện. | `CONSISTENT` |
| 2 | **`173` Dependency Edges** | Bảo toàn nguyên vẹn `173` cạnh (`70` Req, `9` Opt, `50` Geo, `44` Mat; `Req ∪ Opt = 79`), `0` chu trình trên mọi tập cạnh. | `CONSISTENT` |
| 3 | **All Dependency Types** | Đủ `Required`, `Optional`, `Geometry`, `Material`; `M0 Required Closure = 19` (`20` gồm Optional); `M0-06 Hero Closure = 19` (`20` gồm Optional). | `CONSISTENT` |
| 4 | **Zone Ownership (`NEW-01`)** | Phân tích 3 phương án; chọn **Option C** (tách `Spatial Zone` và `Asset Ownership`) cho `RiverbankZ55`, `StoneArchBridge`, `Waterfall`, `FreshwaterRiver`, `KingsRoad`. | `PENDING TD APPROVAL` |
| 5 | **Waterfall Instances** | Giữ `SHARED_Env_Waterfall_v01` (Asset Type) tách khỏi `Inst 1 (32%,32%)` và `Inst 2 (38%,64%)`; Terrain Support = `[UNKNOWN / REQUIRES TD CONFIRMATION]`. | `PARTIAL (UNKNOWN TERRAIN)` |
| 6 | **River `W0–W16`** | Bảng đầy đủ `17` hàng (`W0–W16`) với `9` cột chuẩn; `W11` giữ `RIVERBED & SUBSTRATE UNVERIFIED` và `Hydraulic UNVERIFIED`. | `CONSISTENT (DRAFT)` |
| 7 | **Stone Arch Bridge** | Đủ `13` tiểu mục (Footprint `15.36×8.00s`, `19v/18seg` vs `LEGO VOUSSOIR PROPOSED`, Bearing Ext., Option B, East `20.48s²`, `TUBE ENGAGEMENT DETAIL UNVERIFIED`). | `CONSISTENT (DRAFT)` |
| 8 | **Cliff Bridge** | Tách rõ `ORIGINAL_EXPLICIT` (`01.2`, `01.4 §1.1`: `X=62.5–70.5%`, `+32p/+35p`, `+16p`) khỏi `PROPOSED` (`03 v1.0.2 §3.2`: beam `+28p`, clearance `12p`, `6.00s` width) và `UNKNOWN` (rock contact ngoài pad). | `VERIFIED AGAINST SOURCE` |
| 9 | **Camera (`Orbit, 5A, 5B`)** | Bảng đầy đủ `8` điểm Orbit, `3` điểm `5A`, `4` điểm `5B`; giữ `Shot 5A FOV` & `Look-at Targets = [UNKNOWN]`. | `CONSISTENT (UNKNOWN KEPT)` |
| 10 | **Materials (`50` IDs)** | Giữ `5` `MAT_LEGO_*` (`0` `Emissive_Warm`); bổ sung bảng per-Asset-ID cho cả `50` IDs; `Z5_Prop_CaveCrystal_v01` giữ `PROPOSED / NEEDS APPROVAL`. | `CONSISTENT` |
| 11 | **LOD State Management** | Đầy đủ `Initial`, `Retention`, `Transition`, `Boundary (=)`, `Camera Teleport (Δpos > 20s)`, `Spawn/Despawn`; Hero `LOD0↔LOD1` = `PENDING TD APPROVAL`, `LOD2 == 0`. | `PENDING TD APPROVAL` (Hero) |
| 12 | **Dynamic Pool** | Brick `25k` (`28t`) + Stud `18k` (`24t`) = `1.132M` tris; `Plate/Tile/Slope = NOT CALCULATED`; `5` bài test `M0-07`. | `PARTIAL (Prod Cap NOT CALC)` |
| 13 | **`M0-01` → `M0-10`** | Đầy đủ `9` cột định nghĩa cho cả `10` tests; tách rõ `TESTABLE` vs `NOT TESTABLE / REQUIRES TD DEF` (`M0-03` Seam/Contact) & `TD VETO` (`M0-10`). | `CONSISTENT (M0 NOT AUTH)` |
| 14 | **Performance Targets** | Tách `Approved Baseline (2.509M)`, `Proposed Target`, và `Actual Measured Result = NOT YET MEASURED` kèm giao thức `M1 Pro 16GB`. | `NOT YET MEASURED` |
| 15 | **Source References** | Mọi trích dẫn khớp `Phase 01.2–01.6`, `01.7 v0.9.2`, `02 v1.1.1`; `Z1_Env_VolcanoNECliff_v01` giữ `SOURCE REFERENCE REQUIRES VERIFICATION`. | `VERIFIED` (trừ `NECliff`) |
| 16 | **Unknowns & Unverified** | Bảo toàn `100%` không tự suy diễn thành `APPROVED` hay `VERIFIED`. | `PRESERVED` |

---

## 2. TÓM TẮT CÁC MỤC CHỜ QUYẾT ĐỊNH CỦA TECHNICAL DIRECTOR

1. Phê duyệt **Zone Ownership Policy (Option C)** cho `Z4_Struct_RiverbankZ55_v01`, `Z4_Struct_StoneArchBridge_v01` và `SHARED_Env_Waterfall_v01` (`Terrain Support`).
2. Phê duyệt **Hero `LOD0↔LOD1` Thresholds** (`MAJ-05`), **Cliff Bridge `PROPOSED` params (`+28p`, `6.00s`)** từ `v1.0.2`, và **`Z5_Prop_CaveCrystal_v01`** dùng `MAT_LEGO_Emissive_Lava`.
3. Xác nhận **Seam Gap tolerance & Geometry Contact** (`M0-03`), **`Plate/Tile/Slope` Dynamic Pool capacity**, **Shot 5A `FOV` & `Look-at`**, và **`Z1_Env_VolcanoNECliff_v01`** source reference.

---

Phase 03 v1.0.7 = DRAFT
Design Approved = NO
Production Approved = NO
M0 = NOT AUTHORIZED
Phase 04 = LOCKED

WAITING FOR TECHNICAL DIRECTOR REVIEW.
Beta
AI can make mistakes, so double-check it.
0 / 0
used queries
1