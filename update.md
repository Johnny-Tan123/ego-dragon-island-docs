# LEGO DRAGON ISLAND — PHASE 03: ASSET BREAKDOWN & PRODUCTION PIPELINE (v1.0.9 DRAFT)

---

## 1. AUTHORIZATION & STATUS

- **Phase 01.2–01.6:** `APPROVED / LOCKED`
- **Phase 01.7 (`v0.9.2`):** `DESIGN APPROVED`
- **Phase 02 (`Asset Bible v1.1.1`):** `APPROVED / LOCKED`
- **Phase 03 (`v1.0.2`–`v1.0.8`):** `DRAFT / NOT APPROVED` (Immutable historical documents)
- **Phase 03 (`v1.0.9`):** **`DRAFT`**
- **Design Approved:** **`NO`**
- **Production Approved:** **`NO`**
- **M0:** **`NOT AUTHORIZED`**
- **Phase 04:** **`LOCKED`**

---

## 2. SOURCE OF TRUTH (`3` CẤP) & `3.` GLOBAL SYSTEM

- **A. Approved Source:** `Phase 01.2–01.6`, `Phase 01.7 v0.9.2` (`DESIGN APPROVED`), `Phase 02 Asset Bible v1.1.1`.
- **B. Unapproved Reference (`PROPOSED / INHERITED`):** `Phase 03 v1.0.2–v1.0.8` (Ocean `8×8` chunks, Volcano `C0–C7`, Cliff Bridge `+28p` / `6.00s`, trần `3.500M` tris).
- **C. Unknown / Unverified:** `Z1_Env_VolcanoNECliff_v01` (`SOURCE REFERENCE REQUIRES VERIFICATION`); Waterfall terrain support (`[UNKNOWN / REQUIRES TD CONFIRMATION]`); Gorge Floor cục bộ `Z=55%`, sườn Nam Núi Lửa (`[UNKNOWN]`), `Actual Plate Body Coverage` (`[NOT CALCULATED]`), `Actual Substrate Contact Area` (`UNVERIFIED`), `TUBE ENGAGEMENT DETAIL UNVERIFIED`, `LEGO VOUSSOIR COMPONENT LAYOUT — PROPOSED / NOT VALIDATED`, Shot 5A `FOV` & `Look-at Targets` (`[UNKNOWN]`), `Hydraulic Validation` (`UNVERIFIED`).
- **Hệ quy chiếu:** `256 × 256` studs (`1% = 2.56s`), gốc `(0,0)` Tây-Bắc, `+X` Đông, `+Z` Nam, `Y-up`, `1s=1.0u`, `1p=0.4u`, `1b=1.2u`, biển `=0p`.

---

## 4. ZONE OWNERSHIP POLICY (OPTION C — `PENDING TD APPROVAL`)

- **Chính sách khuyến nghị (Option C):** Tách riêng **`Spatial Zone`** (vị trí vật lý trên lưới `256×256`) và **`Asset Ownership / Namespace`** (sở hữu chức năng), giữ nguyên `6` zone và `50` Asset IDs:
  - `Z4_Struct_RiverbankZ55_v01` & `Z4_Struct_StoneArchBridge_v01`: `Spatial = Z1–Z3 Gorge Boundary (Z=55%)`, `Ownership = Z4_` (`PENDING TD APPROVAL`).
  - `SHARED_Env_Waterfall_v01`: `Spatial = Inst 1 (32%,32%) & Inst 2 (38%,64%)`, `Ownership = SHARED_` (`Terrain Support [UNKNOWN / REQUIRES TD CONFIRMATION]`).
  - `SHARED_Env_FreshwaterRiver_v01` & `SHARED_Env_KingsRoad_v01`: `Cross-Zone`, `Ownership = SHARED_`.
  - `Z2_Struct_CliffBridge_v01`: `Spatial = Z1–Z2 Fault Gap (X=62.5–70.5%, Z=55%)`, `Ownership = Z2_` (`APPROVED`).

---

## 5. COMPLETE INVENTORY (`50` IDs), `50`-ROW MATERIAL MAPPING & `173`-EDGE LIST

### 5.0. Semantic Clarification: Material Registry vs Usage (`MAJ-01`)
1. **Registry Declaration (`SHARED_Mat_CoreSet_v01`):** Khai báo tập `5` material hợp lệ của toàn dự án (`MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold`, `MAT_LEGO_Metal_Gold`, `MAT_LEGO_Emissive_Lava`, `MAT_LEGO_Water_Ocean`). **Không** đồng nghĩa mọi asset phụ thuộc `SHARED_Mat_CoreSet_v01` đều sử dụng cả `5` material.
2. **Actual Material Usage:** Chỉ các material thực sự gắn lên mesh của asset đó (xem Bảng `5.2`).
3. **Instance Color:** Thuộc tính per-instance (ví dụ `#36AEBF`, `#EEECE4`, `#FFD269`) trên một material đã duyệt (`MAT_LEGO_Water_Ocean` hoặc `MAT_LEGO_ABS_Opaque`) — không tạo material mới.
4. **Approved Material vs Proposed Material:** `5` material trên là `APPROVED` cho mục đích quy định trong `Phase 02 v1.1.1 §02.2`; việc dùng `MAT_LEGO_Emissive_Lava` cho `Z5_Prop_CaveCrystal_v01` chưa có trong `02 v1.1.1` nên là **`PROPOSED / NEEDS APPROVAL`**.

### 5.1. MASTER ASSET INVENTORY (50 ASSET IDs)

| Row | Asset ID | Zone | Cat | Required Deps | Optional Deps | Geometry Deps | Material Deps | LOD | Status |
|---:|---|---|---|---|---|---|---|---|---|
| 1 | `SHARED_Geo_Brick_Variants_v01` | `SHARED_` | `Geo` | None | None | Self | None | 0,1,2 | `DRAFT` |
| 2 | `SHARED_Geo_Plate_Variants_v01` | `SHARED_` | `Geo` | None | None | Self | None | 0,1,2 | `DRAFT` |
| 3 | `SHARED_Geo_Tile_Variants_v01` | `SHARED_` | `Geo` | None | None | Self | None | 0,1,2 | `DRAFT` |
| 4 | `SHARED_Geo_Slope_Variants_v01` | `SHARED_` | `Geo` | None | None | Self | None | 0,1,2 | `DRAFT` |
| 5 | `SHARED_Geo_Stud_8Seg_v01` | `SHARED_` | `Geo` | None | None | Self | None | 0,1 | `DRAFT` |
| 6 | `SHARED_Mat_CoreSet_v01` | `SHARED_` | `Mat` | None | None | None | Self | — | `DRAFT` |
| 7 | `SHARED_Env_OceanGrid_v01` | `SHARED_` | `Env` | SHARED_Geo_Tile_Variants_v01 | None | SHARED_Geo_Tile_Variants_v01 | SHARED_Mat_CoreSet_v01 | 1,2 | `DRAFT` |
| 8 | `SHARED_Env_Waterfall_v01` | `SHARED_` | `Env` | None | None | Procedural/Particle | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 9 | `SHARED_Env_FreshwaterRiver_v01` | `SHARED_` | `Env` | SHARED_Env_Waterfall_v01, Z4_Struct_RiverbankZ55_v01 | None | Procedural/Particle | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 10 | `SHARED_VFX_RiverFoam_v01` | `SHARED_` | `VFX` | SHARED_Env_FreshwaterRiver_v01 | None | Procedural/Particle | SHARED_Mat_CoreSet_v01 | 0,1 | `DRAFT` |
| 11 | `SHARED_Env_KingsRoad_v01` | `SHARED_` | `Env` | Z4_Env_VillageTerrain_v01, Z4_Struct_StoneArchBridge_v01, Z1_Env_SouthernTalus_v01, Z2_Struct_CliffBridge_v01 | None | SHARED_Geo_Plate_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 12 | `Z1_Env_VolcanoCone_C0_v01` | `Z1_` | `Env` | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Geo_Stud_8Seg_v01 | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 13 | `Z1_Env_VolcanoCone_C1_v01` | `Z1_` | `Env` | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Geo_Stud_8Seg_v01 | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 14 | `Z1_Env_VolcanoCone_C2_v01` | `Z1_` | `Env` | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Geo_Stud_8Seg_v01 | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 15 | `Z1_Env_VolcanoCone_C3_v01` | `Z1_` | `Env` | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Geo_Stud_8Seg_v01 | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 16 | `Z1_Env_VolcanoCone_C4_v01` | `Z1_` | `Env` | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Geo_Stud_8Seg_v01 | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 17 | `Z1_Env_VolcanoCone_C5_v01` | `Z1_` | `Env` | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Geo_Stud_8Seg_v01 | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 18 | `Z1_Env_VolcanoCone_C6_v01` | `Z1_` | `Env` | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Geo_Stud_8Seg_v01 | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 19 | `Z1_Env_VolcanoCone_C7_v01` | `Z1_` | `Env` | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Geo_Stud_8Seg_v01 | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 20 | `Z1_Env_VolcanoNECliff_v01` | `Z1_` | `Env` | SHARED_Geo_Brick_Variants_v01 | SHARED_Geo_Stud_8Seg_v01 | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 21 | `Z1_Env_CraterRim_Seg_v01` | `Z1_` | `Env` | Z1_Env_VolcanoCone_C2_v01, Z1_Env_VolcanoCone_C3_v01, Z1_Env_VolcanoCone_C4_v01, Z1_Env_VolcanoCone_C5_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 22 | `Z1_Env_LavaLake_v01` | `Z1_` | `Env` | Z1_Env_CraterRim_Seg_v01 | None | Procedural/Particle | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 23 | `Z1_Env_LavaChannel_Seg_v01` | `Z1_` | `Env` | Z1_Env_LavaLake_v01, Z1_Env_VolcanoCone_C1_v01, Z1_Env_VolcanoCone_C5_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 24 | `Z1_Env_EastRockShelf_v01` | `Z1_` | `Env` | Z1_Env_VolcanoCone_C6_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 25 | `Z1_Env_SouthernTalus_v01` | `Z1_` | `Env` | Z1_Env_EastRockShelf_v01 | None | SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 26 | `Z1_Hero_DragonSeal_v01` | `Z1_` | `Hero` | Z1_Env_VolcanoCone_C7_v01 | None | SHARED_Geo_Plate_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1 | `DRAFT` |
| 27 | `Z1_VFX_VolcanoEmbers_v01` | `Z1_` | `VFX` | Z1_Env_LavaLake_v01 | None | Procedural/Particle | SHARED_Mat_CoreSet_v01 | 0,1 | `DRAFT` |
| 28 | `Z2_Env_EastCliff_Chunk_v01` | `Z2_` | `Env` | SHARED_Geo_Brick_Variants_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 29 | `Z2_Hero_CastleKeep_v01` | `Z2_` | `Hero` | Z2_Env_EastCliff_Chunk_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1 | `DRAFT` |
| 30 | `Z2_Struct_CastleGate_v01` | `Z2_` | `Struct` | Z2_Env_EastCliff_Chunk_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 31 | `Z2_Struct_CliffBridge_v01` | `Z2_` | `Struct` | Z1_Env_VolcanoCone_C7_v01, Z2_Env_EastCliff_Chunk_v01 | None | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Tile_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 32 | `Z2_Prop_DragonStatue_v01` | `Z2_` | `Prop` | Z2_Hero_CastleKeep_v01 | None | SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 33 | `Z3_Env_JungleTerrain_v01` | `Z3_` | `Env` | SHARED_Geo_Plate_Variants_v01 | None | SHARED_Geo_Plate_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 34 | `Z3_Prop_JungleTree_Large_v01` | `Z3_` | `Prop` | Z3_Env_JungleTerrain_v01 | None | SHARED_Geo_Plate_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 35 | `Z4_Env_VillageTerrain_v01` | `Z4_` | `Env` | SHARED_Geo_Plate_Variants_v01 | None | SHARED_Geo_Plate_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 36 | `Z4_Struct_RiverbankZ55_v01` | `Z4_` | `Struct` | SHARED_Geo_Plate_Variants_v01, SHARED_Geo_Brick_Variants_v01 | None | SHARED_Geo_Plate_Variants_v01, SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 37 | `Z4_Struct_StoneArchBridge_v01` | `Z4_` | `Struct` | Z4_Struct_RiverbankZ55_v01, SHARED_Env_FreshwaterRiver_v01, Z1_Env_EastRockShelf_v01, Z3_Env_JungleTerrain_v01 | None | SHARED_Geo_Brick_Variants_v01, SHARED_Geo_Plate_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 38 | `Z4_Struct_VillageHouse_v01` | `Z4_` | `Struct` | Z4_Env_VillageTerrain_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 39 | `Z4_Actor_Villager_v01` | `Z4_` | `Actor` | Z4_Struct_VillageHouse_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1 | `DRAFT` |
| 40 | `Z5_Struct_CaveArch_v01` | `Z5_` | `Struct` | Z1_Env_VolcanoNECliff_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 41 | `Z5_Struct_CaveTunnel_v01` | `Z5_` | `Struct` | Z5_Struct_CaveArch_v01, Z1_Env_VolcanoNECliff_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 42 | `Z5_Env_CaveInterior_v01` | `Z5_` | `Env` | Z5_Struct_CaveTunnel_v01, Z1_Env_VolcanoNECliff_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 43 | `Z5_Struct_CaveLanding_v01` | `Z5_` | `Struct` | Z5_Struct_CaveArch_v01, Z1_Env_VolcanoNECliff_v01 | None | SHARED_Geo_Plate_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 44 | `Z5_Struct_CaveWalkway_v01` | `Z5_` | `Struct` | Z5_Struct_CaveLanding_v01, Z2_Env_EastCliff_Chunk_v01 | None | SHARED_Geo_Plate_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 45 | `Z5_Hero_DragonModel_v01` | `Z5_` | `Hero` | Z5_Env_CaveInterior_v01 | None | SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1 | `DRAFT` |
| 46 | `Z5_Prop_CaveCrystal_v01` | `Z5_` | `Prop` | Z5_Env_CaveInterior_v01 | None | SHARED_Geo_Slope_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1 | `DRAFT` |
| 47 | `Z6_Env_Headlands_v01` | `Z6_` | `Env` | SHARED_Env_OceanGrid_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 48 | `Z6_Struct_HarborDocks_v01` | `Z6_` | `Struct` | Z6_Env_Headlands_v01 | None | SHARED_Geo_Plate_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1,2 | `DRAFT` |
| 49 | `Z6_Hero_Lighthouse_v01` | `Z6_` | `Hero` | Z6_Env_Headlands_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1 | `DRAFT` |
| 50 | `Z6_Hero_SailingShip_v01` | `Z6_` | `Hero` | SHARED_Env_OceanGrid_v01, Z6_Struct_HarborDocks_v01 | None | SHARED_Geo_Brick_Variants_v01 | SHARED_Mat_CoreSet_v01 | 0,1 | `DRAFT` |

### 5.2. 50-ROW MATERIAL MAPPING (`MAJ-01`: REGISTRY VS ACTUAL USAGE)

| Row | Asset ID | Actual Material Assignment | Usage | Approval Status | Source Reference |
|---:|---|---|---|---|---|
| 1 | `SHARED_Geo_Brick_Variants_v01` | `MAT_LEGO_ABS_Opaque` | Base ABS Plastic (`instanceColor`) | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 2 | `SHARED_Geo_Plate_Variants_v01` | `MAT_LEGO_ABS_Opaque` | Base ABS Plastic (`instanceColor`) | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 3 | `SHARED_Geo_Tile_Variants_v01` | `MAT_LEGO_ABS_Opaque` | Base ABS Plastic (`instanceColor`) | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 4 | `SHARED_Geo_Slope_Variants_v01` | `MAT_LEGO_ABS_Opaque` | Base ABS Plastic (`instanceColor`) | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 5 | `SHARED_Geo_Stud_8Seg_v01` | `MAT_LEGO_ABS_Opaque` | Independent 8-Seg Stud Plastic | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 6 | `SHARED_Mat_CoreSet_v01` | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold`, `MAT_LEGO_Metal_Gold`, `MAT_LEGO_Emissive_Lava`, `MAT_LEGO_Water_Ocean` | Registry Declaration Only (5 Materials) | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 7 | `SHARED_Env_OceanGrid_v01` | `MAT_LEGO_Water_Ocean`, `MAT_LEGO_ABS_Opaque` | Ocean Surface + Seabed Skirt | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 8 | `SHARED_Env_Waterfall_v01` | `MAT_LEGO_Water_Ocean` | Waterfall & Plunge Pool Surface | `APPROVED` | Phase 02 v1.1.1 §02.2, 01.7 v0.9.2 |
| 9 | `SHARED_Env_FreshwaterRiver_v01` | `MAT_LEGO_Water_Ocean` | Freshwater River Mesh (`#36AEBF`) | `APPROVED` | Phase 02 v1.1.1 §02.2, 01.7 v0.9.2 |
| 10 | `SHARED_VFX_RiverFoam_v01` | `MAT_LEGO_Water_Ocean` | Foam Surface Strip (`#EEECE4`) | `APPROVED` | Phase 02 v1.1.1 §02.2, 01.7 v0.9.2 |
| 11 | `SHARED_Env_KingsRoad_v01` | `MAT_LEGO_ABS_Opaque` | Stepped Road Plates | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 12 | `Z1_Env_VolcanoCone_C0_v01` | `MAT_LEGO_ABS_Opaque` | Volcano Basalt Chunk C0 | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 13 | `Z1_Env_VolcanoCone_C1_v01` | `MAT_LEGO_ABS_Opaque` | Volcano Basalt Chunk C1 | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 14 | `Z1_Env_VolcanoCone_C2_v01` | `MAT_LEGO_ABS_Opaque` | Volcano Basalt Chunk C2 | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 15 | `Z1_Env_VolcanoCone_C3_v01` | `MAT_LEGO_ABS_Opaque` | Volcano Basalt Chunk C3 | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 16 | `Z1_Env_VolcanoCone_C4_v01` | `MAT_LEGO_ABS_Opaque` | Volcano Basalt Chunk C4 | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 17 | `Z1_Env_VolcanoCone_C5_v01` | `MAT_LEGO_ABS_Opaque` | Volcano Basalt Chunk C5 | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 18 | `Z1_Env_VolcanoCone_C6_v01` | `MAT_LEGO_ABS_Opaque` | Volcano Basalt Chunk C6 | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 19 | `Z1_Env_VolcanoCone_C7_v01` | `MAT_LEGO_ABS_Opaque` | Volcano Basalt Chunk C7 | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 20 | `Z1_Env_VolcanoNECliff_v01` | `MAT_LEGO_ABS_Opaque` | Volcano NE Cliff Basalt | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 21 | `Z1_Env_CraterRim_Seg_v01` | `MAT_LEGO_ABS_Opaque` | Crater Rim Basalt | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 22 | `Z1_Env_LavaLake_v01` | `MAT_LEGO_Emissive_Lava` | Glowing Lava Lake | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 23 | `Z1_Env_LavaChannel_Seg_v01` | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_Emissive_Lava` | Black Basalt Trough + Lava | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 24 | `Z1_Env_EastRockShelf_v01` | `MAT_LEGO_ABS_Opaque` | East Rock Shelf Basalt | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 25 | `Z1_Env_SouthernTalus_v01` | `MAT_LEGO_ABS_Opaque` | Southern Talus Rock | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 26 | `Z1_Hero_DragonSeal_v01` | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_Metal_Gold` | Stone Artifact + Metallic Gold | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 27 | `Z1_VFX_VolcanoEmbers_v01` | `MAT_LEGO_Emissive_Lava` | Ember Particles | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 28 | `Z2_Env_EastCliff_Chunk_v01` | `MAT_LEGO_ABS_Opaque` | Castle East Cliff Masonry | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 29 | `Z2_Hero_CastleKeep_v01` | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold` | Castle Stone + PearlGold + `#FFD269` Plastic | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 30 | `Z2_Struct_CastleGate_v01` | `MAT_LEGO_ABS_Opaque` | Castle Gate Stonework | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 31 | `Z2_Struct_CliffBridge_v01` | `MAT_LEGO_ABS_Opaque` | Cliff Bridge Stonework | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 32 | `Z2_Prop_DragonStatue_v01` | `MAT_LEGO_ABS_PearlGold`, `MAT_LEGO_ABS_Opaque` | Courtyard Dragon Statues | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 33 | `Z3_Env_JungleTerrain_v01` | `MAT_LEGO_ABS_Opaque` | Jungle Ground Plates | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 34 | `Z3_Prop_JungleTree_Large_v01` | `MAT_LEGO_ABS_Opaque` | Ancient Jungle Tree Foliage | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 35 | `Z4_Env_VillageTerrain_v01` | `MAT_LEGO_ABS_Opaque` | Village Foothills Plates | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 36 | `Z4_Struct_RiverbankZ55_v01` | `MAT_LEGO_ABS_Opaque` | Riverbank Plate `2×8` & Brick `1×8` | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 37 | `Z4_Struct_StoneArchBridge_v01` | `MAT_LEGO_ABS_Opaque` | Stone Arch Bridge Masonry | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 38 | `Z4_Struct_VillageHouse_v01` | `MAT_LEGO_ABS_Opaque` | Village Timber/Stone + `#FFD269` Plastic | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 39 | `Z4_Actor_Villager_v01` | `MAT_LEGO_ABS_Opaque` | Minifigure ABS Plastic | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 40 | `Z5_Struct_CaveArch_v01` | `MAT_LEGO_ABS_Opaque` | Cave Entrance Arch | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 41 | `Z5_Struct_CaveTunnel_v01` | `MAT_LEGO_ABS_Opaque` | Cave Tunnel Vault | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 42 | `Z5_Env_CaveInterior_v01` | `MAT_LEGO_ABS_Opaque` | Cave Interior Stone | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 43 | `Z5_Struct_CaveLanding_v01` | `MAT_LEGO_ABS_Opaque` | Exterior Landing Platform | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 44 | `Z5_Struct_CaveWalkway_v01` | `MAT_LEGO_ABS_Opaque` | Stepped Connecting Walkway | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 45 | `Z5_Hero_DragonModel_v01` | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold` | Dragon Bricks + PearlGold | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 46 | `Z5_Prop_CaveCrystal_v01` | `MAT_LEGO_Emissive_Lava`, `MAT_LEGO_ABS_Opaque` | Cave Crystal Accent (Emissive Proposed) | `PROPOSED / NEEDS APPROVAL` | Not in Phase 02 v1.1.1 |
| 47 | `Z6_Env_Headlands_v01` | `MAT_LEGO_ABS_Opaque` | Coastal Headland Basalt | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 48 | `Z6_Struct_HarborDocks_v01` | `MAT_LEGO_ABS_Opaque` | Harbor Wooden Docks | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 49 | `Z6_Hero_Lighthouse_v01` | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold` | Lighthouse Masonry + `#FFD269` Plastic | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 50 | `Z6_Hero_SailingShip_v01` | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold` | Ship Hull & PearlGold Trim | `APPROVED` | Phase 02 v1.1.1 §02.2 |

### 5.3. COMPLETE 173-EDGE DEPENDENCY LIST (`BLK-01`)

| # | Source Asset ID | Dependency Type | Target Asset ID | Src Row | Tgt Row |
|---:|---|---|---|---:|---:|
| 1 | `SHARED_Env_OceanGrid_v01` | `Required` | `SHARED_Geo_Tile_Variants_v01` | 7 | 3 |
| 2 | `SHARED_Env_OceanGrid_v01` | `Geometry` | `SHARED_Geo_Tile_Variants_v01` | 7 | 3 |
| 3 | `SHARED_Env_OceanGrid_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 7 | 6 |
| 4 | `SHARED_Env_Waterfall_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 8 | 6 |
| 5 | `SHARED_Env_FreshwaterRiver_v01` | `Required` | `SHARED_Env_Waterfall_v01` | 9 | 8 |
| 6 | `SHARED_Env_FreshwaterRiver_v01` | `Required` | `Z4_Struct_RiverbankZ55_v01` | 9 | 36 |
| 7 | `SHARED_Env_FreshwaterRiver_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 9 | 6 |
| 8 | `SHARED_VFX_RiverFoam_v01` | `Required` | `SHARED_Env_FreshwaterRiver_v01` | 10 | 9 |
| 9 | `SHARED_VFX_RiverFoam_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 10 | 6 |
| 10 | `SHARED_Env_KingsRoad_v01` | `Required` | `Z4_Env_VillageTerrain_v01` | 11 | 35 |
| 11 | `SHARED_Env_KingsRoad_v01` | `Required` | `Z4_Struct_StoneArchBridge_v01` | 11 | 37 |
| 12 | `SHARED_Env_KingsRoad_v01` | `Required` | `Z1_Env_SouthernTalus_v01` | 11 | 25 |
| 13 | `SHARED_Env_KingsRoad_v01` | `Required` | `Z2_Struct_CliffBridge_v01` | 11 | 31 |
| 14 | `SHARED_Env_KingsRoad_v01` | `Geometry` | `SHARED_Geo_Plate_Variants_v01` | 11 | 2 |
| 15 | `SHARED_Env_KingsRoad_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 11 | 6 |
| 16 | `Z1_Env_VolcanoCone_C0_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 12 | 1 |
| 17 | `Z1_Env_VolcanoCone_C0_v01` | `Required` | `SHARED_Geo_Slope_Variants_v01` | 12 | 4 |
| 18 | `Z1_Env_VolcanoCone_C0_v01` | `Optional` | `SHARED_Geo_Stud_8Seg_v01` | 12 | 5 |
| 19 | `Z1_Env_VolcanoCone_C0_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 12 | 1 |
| 20 | `Z1_Env_VolcanoCone_C0_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 12 | 4 |
| 21 | `Z1_Env_VolcanoCone_C0_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 12 | 6 |
| 22 | `Z1_Env_VolcanoCone_C1_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 13 | 1 |
| 23 | `Z1_Env_VolcanoCone_C1_v01` | `Required` | `SHARED_Geo_Slope_Variants_v01` | 13 | 4 |
| 24 | `Z1_Env_VolcanoCone_C1_v01` | `Optional` | `SHARED_Geo_Stud_8Seg_v01` | 13 | 5 |
| 25 | `Z1_Env_VolcanoCone_C1_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 13 | 1 |
| 26 | `Z1_Env_VolcanoCone_C1_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 13 | 4 |
| 27 | `Z1_Env_VolcanoCone_C1_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 13 | 6 |
| 28 | `Z1_Env_VolcanoCone_C2_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 14 | 1 |
| 29 | `Z1_Env_VolcanoCone_C2_v01` | `Required` | `SHARED_Geo_Slope_Variants_v01` | 14 | 4 |
| 30 | `Z1_Env_VolcanoCone_C2_v01` | `Optional` | `SHARED_Geo_Stud_8Seg_v01` | 14 | 5 |
| 31 | `Z1_Env_VolcanoCone_C2_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 14 | 1 |
| 32 | `Z1_Env_VolcanoCone_C2_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 14 | 4 |
| 33 | `Z1_Env_VolcanoCone_C2_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 14 | 6 |
| 34 | `Z1_Env_VolcanoCone_C3_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 15 | 1 |
| 35 | `Z1_Env_VolcanoCone_C3_v01` | `Required` | `SHARED_Geo_Slope_Variants_v01` | 15 | 4 |
| 36 | `Z1_Env_VolcanoCone_C3_v01` | `Optional` | `SHARED_Geo_Stud_8Seg_v01` | 15 | 5 |
| 37 | `Z1_Env_VolcanoCone_C3_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 15 | 1 |
| 38 | `Z1_Env_VolcanoCone_C3_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 15 | 4 |
| 39 | `Z1_Env_VolcanoCone_C3_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 15 | 6 |
| 40 | `Z1_Env_VolcanoCone_C4_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 16 | 1 |
| 41 | `Z1_Env_VolcanoCone_C4_v01` | `Required` | `SHARED_Geo_Slope_Variants_v01` | 16 | 4 |
| 42 | `Z1_Env_VolcanoCone_C4_v01` | `Optional` | `SHARED_Geo_Stud_8Seg_v01` | 16 | 5 |
| 43 | `Z1_Env_VolcanoCone_C4_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 16 | 1 |
| 44 | `Z1_Env_VolcanoCone_C4_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 16 | 4 |
| 45 | `Z1_Env_VolcanoCone_C4_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 16 | 6 |
| 46 | `Z1_Env_VolcanoCone_C5_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 17 | 1 |
| 47 | `Z1_Env_VolcanoCone_C5_v01` | `Required` | `SHARED_Geo_Slope_Variants_v01` | 17 | 4 |
| 48 | `Z1_Env_VolcanoCone_C5_v01` | `Optional` | `SHARED_Geo_Stud_8Seg_v01` | 17 | 5 |
| 49 | `Z1_Env_VolcanoCone_C5_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 17 | 1 |
| 50 | `Z1_Env_VolcanoCone_C5_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 17 | 4 |
| 51 | `Z1_Env_VolcanoCone_C5_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 17 | 6 |
| 52 | `Z1_Env_VolcanoCone_C6_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 18 | 1 |
| 53 | `Z1_Env_VolcanoCone_C6_v01` | `Required` | `SHARED_Geo_Slope_Variants_v01` | 18 | 4 |
| 54 | `Z1_Env_VolcanoCone_C6_v01` | `Optional` | `SHARED_Geo_Stud_8Seg_v01` | 18 | 5 |
| 55 | `Z1_Env_VolcanoCone_C6_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 18 | 1 |
| 56 | `Z1_Env_VolcanoCone_C6_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 18 | 4 |
| 57 | `Z1_Env_VolcanoCone_C6_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 18 | 6 |
| 58 | `Z1_Env_VolcanoCone_C7_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 19 | 1 |
| 59 | `Z1_Env_VolcanoCone_C7_v01` | `Required` | `SHARED_Geo_Slope_Variants_v01` | 19 | 4 |
| 60 | `Z1_Env_VolcanoCone_C7_v01` | `Optional` | `SHARED_Geo_Stud_8Seg_v01` | 19 | 5 |
| 61 | `Z1_Env_VolcanoCone_C7_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 19 | 1 |
| 62 | `Z1_Env_VolcanoCone_C7_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 19 | 4 |
| 63 | `Z1_Env_VolcanoCone_C7_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 19 | 6 |
| 64 | `Z1_Env_VolcanoNECliff_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 20 | 1 |
| 65 | `Z1_Env_VolcanoNECliff_v01` | `Optional` | `SHARED_Geo_Stud_8Seg_v01` | 20 | 5 |
| 66 | `Z1_Env_VolcanoNECliff_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 20 | 1 |
| 67 | `Z1_Env_VolcanoNECliff_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 20 | 6 |
| 68 | `Z1_Env_CraterRim_Seg_v01` | `Required` | `Z1_Env_VolcanoCone_C2_v01` | 21 | 14 |
| 69 | `Z1_Env_CraterRim_Seg_v01` | `Required` | `Z1_Env_VolcanoCone_C3_v01` | 21 | 15 |
| 70 | `Z1_Env_CraterRim_Seg_v01` | `Required` | `Z1_Env_VolcanoCone_C4_v01` | 21 | 16 |
| 71 | `Z1_Env_CraterRim_Seg_v01` | `Required` | `Z1_Env_VolcanoCone_C5_v01` | 21 | 17 |
| 72 | `Z1_Env_CraterRim_Seg_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 21 | 1 |
| 73 | `Z1_Env_CraterRim_Seg_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 21 | 6 |
| 74 | `Z1_Env_LavaLake_v01` | `Required` | `Z1_Env_CraterRim_Seg_v01` | 22 | 21 |
| 75 | `Z1_Env_LavaLake_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 22 | 6 |
| 76 | `Z1_Env_LavaChannel_Seg_v01` | `Required` | `Z1_Env_LavaLake_v01` | 23 | 22 |
| 77 | `Z1_Env_LavaChannel_Seg_v01` | `Required` | `Z1_Env_VolcanoCone_C1_v01` | 23 | 13 |
| 78 | `Z1_Env_LavaChannel_Seg_v01` | `Required` | `Z1_Env_VolcanoCone_C5_v01` | 23 | 17 |
| 79 | `Z1_Env_LavaChannel_Seg_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 23 | 1 |
| 80 | `Z1_Env_LavaChannel_Seg_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 23 | 6 |
| 81 | `Z1_Env_EastRockShelf_v01` | `Required` | `Z1_Env_VolcanoCone_C6_v01` | 24 | 18 |
| 82 | `Z1_Env_EastRockShelf_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 24 | 1 |
| 83 | `Z1_Env_EastRockShelf_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 24 | 6 |
| 84 | `Z1_Env_SouthernTalus_v01` | `Required` | `Z1_Env_EastRockShelf_v01` | 25 | 24 |
| 85 | `Z1_Env_SouthernTalus_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 25 | 4 |
| 86 | `Z1_Env_SouthernTalus_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 25 | 6 |
| 87 | `Z1_Hero_DragonSeal_v01` | `Required` | `Z1_Env_VolcanoCone_C7_v01` | 26 | 19 |
| 88 | `Z1_Hero_DragonSeal_v01` | `Geometry` | `SHARED_Geo_Plate_Variants_v01` | 26 | 2 |
| 89 | `Z1_Hero_DragonSeal_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 26 | 6 |
| 90 | `Z1_VFX_VolcanoEmbers_v01` | `Required` | `Z1_Env_LavaLake_v01` | 27 | 22 |
| 91 | `Z1_VFX_VolcanoEmbers_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 27 | 6 |
| 92 | `Z2_Env_EastCliff_Chunk_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 28 | 1 |
| 93 | `Z2_Env_EastCliff_Chunk_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 28 | 1 |
| 94 | `Z2_Env_EastCliff_Chunk_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 28 | 6 |
| 95 | `Z2_Hero_CastleKeep_v01` | `Required` | `Z2_Env_EastCliff_Chunk_v01` | 29 | 28 |
| 96 | `Z2_Hero_CastleKeep_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 29 | 1 |
| 97 | `Z2_Hero_CastleKeep_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 29 | 6 |
| 98 | `Z2_Struct_CastleGate_v01` | `Required` | `Z2_Env_EastCliff_Chunk_v01` | 30 | 28 |
| 99 | `Z2_Struct_CastleGate_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 30 | 1 |
| 100 | `Z2_Struct_CastleGate_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 30 | 6 |
| 101 | `Z2_Struct_CliffBridge_v01` | `Required` | `Z1_Env_VolcanoCone_C7_v01` | 31 | 19 |
| 102 | `Z2_Struct_CliffBridge_v01` | `Required` | `Z2_Env_EastCliff_Chunk_v01` | 31 | 28 |
| 103 | `Z2_Struct_CliffBridge_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 31 | 1 |
| 104 | `Z2_Struct_CliffBridge_v01` | `Geometry` | `SHARED_Geo_Tile_Variants_v01` | 31 | 3 |
| 105 | `Z2_Struct_CliffBridge_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 31 | 6 |
| 106 | `Z2_Prop_DragonStatue_v01` | `Required` | `Z2_Hero_CastleKeep_v01` | 32 | 29 |
| 107 | `Z2_Prop_DragonStatue_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 32 | 4 |
| 108 | `Z2_Prop_DragonStatue_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 32 | 6 |
| 109 | `Z3_Env_JungleTerrain_v01` | `Required` | `SHARED_Geo_Plate_Variants_v01` | 33 | 2 |
| 110 | `Z3_Env_JungleTerrain_v01` | `Geometry` | `SHARED_Geo_Plate_Variants_v01` | 33 | 2 |
| 111 | `Z3_Env_JungleTerrain_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 33 | 6 |
| 112 | `Z3_Prop_JungleTree_Large_v01` | `Required` | `Z3_Env_JungleTerrain_v01` | 34 | 33 |
| 113 | `Z3_Prop_JungleTree_Large_v01` | `Geometry` | `SHARED_Geo_Plate_Variants_v01` | 34 | 2 |
| 114 | `Z3_Prop_JungleTree_Large_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 34 | 6 |
| 115 | `Z4_Env_VillageTerrain_v01` | `Required` | `SHARED_Geo_Plate_Variants_v01` | 35 | 2 |
| 116 | `Z4_Env_VillageTerrain_v01` | `Geometry` | `SHARED_Geo_Plate_Variants_v01` | 35 | 2 |
| 117 | `Z4_Env_VillageTerrain_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 35 | 6 |
| 118 | `Z4_Struct_RiverbankZ55_v01` | `Required` | `SHARED_Geo_Plate_Variants_v01` | 36 | 2 |
| 119 | `Z4_Struct_RiverbankZ55_v01` | `Required` | `SHARED_Geo_Brick_Variants_v01` | 36 | 1 |
| 120 | `Z4_Struct_RiverbankZ55_v01` | `Geometry` | `SHARED_Geo_Plate_Variants_v01` | 36 | 2 |
| 121 | `Z4_Struct_RiverbankZ55_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 36 | 1 |
| 122 | `Z4_Struct_RiverbankZ55_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 36 | 6 |
| 123 | `Z4_Struct_StoneArchBridge_v01` | `Required` | `Z4_Struct_RiverbankZ55_v01` | 37 | 36 |
| 124 | `Z4_Struct_StoneArchBridge_v01` | `Required` | `SHARED_Env_FreshwaterRiver_v01` | 37 | 9 |
| 125 | `Z4_Struct_StoneArchBridge_v01` | `Required` | `Z1_Env_EastRockShelf_v01` | 37 | 24 |
| 126 | `Z4_Struct_StoneArchBridge_v01` | `Required` | `Z3_Env_JungleTerrain_v01` | 37 | 33 |
| 127 | `Z4_Struct_StoneArchBridge_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 37 | 1 |
| 128 | `Z4_Struct_StoneArchBridge_v01` | `Geometry` | `SHARED_Geo_Plate_Variants_v01` | 37 | 2 |
| 129 | `Z4_Struct_StoneArchBridge_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 37 | 6 |
| 130 | `Z4_Struct_VillageHouse_v01` | `Required` | `Z4_Env_VillageTerrain_v01` | 38 | 35 |
| 131 | `Z4_Struct_VillageHouse_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 38 | 1 |
| 132 | `Z4_Struct_VillageHouse_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 38 | 6 |
| 133 | `Z4_Actor_Villager_v01` | `Required` | `Z4_Struct_VillageHouse_v01` | 39 | 38 |
| 134 | `Z4_Actor_Villager_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 39 | 1 |
| 135 | `Z4_Actor_Villager_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 39 | 6 |
| 136 | `Z5_Struct_CaveArch_v01` | `Required` | `Z1_Env_VolcanoNECliff_v01` | 40 | 20 |
| 137 | `Z5_Struct_CaveArch_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 40 | 1 |
| 138 | `Z5_Struct_CaveArch_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 40 | 6 |
| 139 | `Z5_Struct_CaveTunnel_v01` | `Required` | `Z5_Struct_CaveArch_v01` | 41 | 40 |
| 140 | `Z5_Struct_CaveTunnel_v01` | `Required` | `Z1_Env_VolcanoNECliff_v01` | 41 | 20 |
| 141 | `Z5_Struct_CaveTunnel_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 41 | 1 |
| 142 | `Z5_Struct_CaveTunnel_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 41 | 6 |
| 143 | `Z5_Env_CaveInterior_v01` | `Required` | `Z5_Struct_CaveTunnel_v01` | 42 | 41 |
| 144 | `Z5_Env_CaveInterior_v01` | `Required` | `Z1_Env_VolcanoNECliff_v01` | 42 | 20 |
| 145 | `Z5_Env_CaveInterior_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 42 | 1 |
| 146 | `Z5_Env_CaveInterior_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 42 | 6 |
| 147 | `Z5_Struct_CaveLanding_v01` | `Required` | `Z5_Struct_CaveArch_v01` | 43 | 40 |
| 148 | `Z5_Struct_CaveLanding_v01` | `Required` | `Z1_Env_VolcanoNECliff_v01` | 43 | 20 |
| 149 | `Z5_Struct_CaveLanding_v01` | `Geometry` | `SHARED_Geo_Plate_Variants_v01` | 43 | 2 |
| 150 | `Z5_Struct_CaveLanding_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 43 | 6 |
| 151 | `Z5_Struct_CaveWalkway_v01` | `Required` | `Z5_Struct_CaveLanding_v01` | 44 | 43 |
| 152 | `Z5_Struct_CaveWalkway_v01` | `Required` | `Z2_Env_EastCliff_Chunk_v01` | 44 | 28 |
| 153 | `Z5_Struct_CaveWalkway_v01` | `Geometry` | `SHARED_Geo_Plate_Variants_v01` | 44 | 2 |
| 154 | `Z5_Struct_CaveWalkway_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 44 | 6 |
| 155 | `Z5_Hero_DragonModel_v01` | `Required` | `Z5_Env_CaveInterior_v01` | 45 | 42 |
| 156 | `Z5_Hero_DragonModel_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 45 | 4 |
| 157 | `Z5_Hero_DragonModel_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 45 | 6 |
| 158 | `Z5_Prop_CaveCrystal_v01` | `Required` | `Z5_Env_CaveInterior_v01` | 46 | 42 |
| 159 | `Z5_Prop_CaveCrystal_v01` | `Geometry` | `SHARED_Geo_Slope_Variants_v01` | 46 | 4 |
| 160 | `Z5_Prop_CaveCrystal_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 46 | 6 |
| 161 | `Z6_Env_Headlands_v01` | `Required` | `SHARED_Env_OceanGrid_v01` | 47 | 7 |
| 162 | `Z6_Env_Headlands_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 47 | 1 |
| 163 | `Z6_Env_Headlands_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 47 | 6 |
| 164 | `Z6_Struct_HarborDocks_v01` | `Required` | `Z6_Env_Headlands_v01` | 48 | 47 |
| 165 | `Z6_Struct_HarborDocks_v01` | `Geometry` | `SHARED_Geo_Plate_Variants_v01` | 48 | 2 |
| 166 | `Z6_Struct_HarborDocks_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 48 | 6 |
| 167 | `Z6_Hero_Lighthouse_v01` | `Required` | `Z6_Env_Headlands_v01` | 49 | 47 |
| 168 | `Z6_Hero_Lighthouse_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 49 | 1 |
| 169 | `Z6_Hero_Lighthouse_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 49 | 6 |
| 170 | `Z6_Hero_SailingShip_v01` | `Required` | `SHARED_Env_OceanGrid_v01` | 50 | 7 |
| 171 | `Z6_Hero_SailingShip_v01` | `Required` | `Z6_Struct_HarborDocks_v01` | 50 | 48 |
| 172 | `Z6_Hero_SailingShip_v01` | `Geometry` | `SHARED_Geo_Brick_Variants_v01` | 50 | 1 |
| 173 | `Z6_Hero_SailingShip_v01` | `Material` | `SHARED_Mat_CoreSet_v01` | 50 | 6 |

---

## 6. BLK-01 — DEPENDENCY GRAPH SEMANTIC AUDIT & CLOSURES

### 6.1. Ý nghĩa từng loại Dependency
- **`Required` (`70` cạnh):** Phụ thuộc thứ tự xây dựng/vận hành bắt buộc — Target phải được nạp/định vị trước Source.
- **`Optional` (`9` cạnh):** Thành phần tăng cường tùy chọn (hiện tại là `SHARED_Geo_Stud_8Seg_v01` trên `C0–C7` & `VolcanoNECliff`), có thể tắt mà không làm hỏng cấu trúc tối thiểu.
- **`Geometry` (`50` cạnh):** Phụ thuộc mesh/template hình học chia sẻ (`SHARED_Geo_*`) để tạo hình khối Source.
- **`Material` (`44` cạnh):** Phụ thuộc vào bundle đăng ký vật liệu (`SHARED_Mat_CoreSet_v01`) để cấp phát shader instance.

### 6.2. Kiểm tra ngữ nghĩa cạnh `SHARED_Env_FreshwaterRiver_v01 -> SHARED_Env_Waterfall_v01`
- **Tại sao River yêu cầu Waterfall:** Theo `Phase 01.7 v0.9.2`, hai thác `Waterfall 1 (32%,32%: +32p→+16p)` và `Waterfall 2 (38%,64%: +8p→+2p)` đóng vai trò **điểm neo cao độ đầu–cuối (`plunge pool anchors`)** cho các đoạn sông hạ lưu nối giữa chúng (`+16p→+9p→+8p` và `+2p→0p`).
- **Phân loại kiến trúc:** Đây là **phụ thuộc thứ tự lắp dựng không gian / pipeline (`Instance-Placement / Build-Order Dependency — PROPOSED`)**, **KHÔNG** phải phụ thuộc thư viện hình học dùng chung. Do đó cạnh này được **bảo toàn** để giữ đúng thứ tự build (`Waterfall Order 3 → FreshwaterRiver Order 4`), kèm ghi nhận đây là phụ thuộc lắp ráp cấp cảnh (*scene-level assembly dependency*).

### 6.3. Thống kê DAG & Closures (Tính độc lập từ `173` cạnh)
- **Edges:** `Required = 70`, `Optional = 9`, `Geometry = 50`, `Material = 44`, `Required ∪ Optional = 79`, `Full Graph = 173`.
- **Cycles / Integrity:** `0` chu trình trên `Required`, `Optional`, `Required ∪ Optional`, `Full Graph`; `Missing nodes = 0`, `Duplicate edges = 0`, `Self refs = 0`.
- **M0 Representative Scene Transitive Closure:**
  - *Primary (`7`):* `Z1_Env_VolcanoCone_C0_v01`, `Z1_Hero_DragonSeal_v01`, `Z2_Hero_CastleKeep_v01`, `Z3_Prop_JungleTree_Large_v01`, `Z4_Struct_VillageHouse_v01`, `Z5_Struct_CaveArch_v01`, `Z6_Struct_HarborDocks_v01`.
  - *Direct Required (`6`):* `Z1_Env_VolcanoCone_C7_v01`, `Z2_Env_EastCliff_Chunk_v01`, `Z3_Env_JungleTerrain_v01`, `Z4_Env_VillageTerrain_v01`, `Z1_Env_VolcanoNECliff_v01`, `Z6_Env_Headlands_v01`.
  - *Transitive Required (`1`):* `SHARED_Env_OceanGrid_v01`.
  - *Required Shared Core (`5`):* `SHARED_Geo_Brick_Variants_v01`, `SHARED_Geo_Plate_Variants_v01`, `SHARED_Geo_Tile_Variants_v01`, `SHARED_Geo_Slope_Variants_v01`, `SHARED_Mat_CoreSet_v01`.
  - *Optional (`1`):* `SHARED_Geo_Stud_8Seg_v01` (từ `C0, C7, VolcanoNECliff`).
  - **Tổng:** **`19` Required Closure** (`20` including Optional).
- **M0-06 Five-Hero Transitive Closure:**
  - *Primary Heroes (`5`):* `Z1_Hero_DragonSeal_v01`, `Z2_Hero_CastleKeep_v01`, `Z5_Hero_DragonModel_v01`, `Z6_Hero_Lighthouse_v01`, `Z6_Hero_SailingShip_v01`.
  - *Direct Required (`6`):* `Z1_Env_VolcanoCone_C7_v01`, `Z2_Env_EastCliff_Chunk_v01`, `Z5_Env_CaveInterior_v01`, `Z6_Env_Headlands_v01`, `Z6_Struct_HarborDocks_v01`, `SHARED_Env_OceanGrid_v01`.
  - *Transitive Required (`3`):* `Z5_Struct_CaveTunnel_v01`, `Z5_Struct_CaveArch_v01`, `Z1_Env_VolcanoNECliff_v01`.
  - *Shared Core (`5`):* `SHARED_Geo_Brick_Variants_v01`, `SHARED_Geo_Plate_Variants_v01`, `SHARED_Geo_Slope_Variants_v01`, `SHARED_Geo_Tile_Variants_v01`, `SHARED_Mat_CoreSet_v01`.
  - *Optional Excluded (`1`):* `SHARED_Geo_Stud_8Seg_v01`.
  - **Tổng:** **`19` Required Closure** (`20` including Optional).

---

## 7. BLK-02 — COMPLETE RIVER `W0–W16` TABLE (`17` WAYPOINTS)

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

---

## 8. MAJ-03 — COMPLETE CAMERA WAYPOINT TABLES & PENDING TD DECISIONS

### 8.1. Orbit `360°` (`8` Waypoints — `Phase 01.4 §1.4`)
| WP | Angle | Position `(X%, Z%, Yp)` | Look-at XYZ | FOV | Source Classification |
|---|---|---|---|---|---|
| `O-1` | `0°` (Nam) | `(50.0%, 118.0%, +88p)` | `(50.0%, 50.0%, Y_target [PROPOSED])` | `[UNKNOWN in 01.4]` (`42°` chung `01.2 §5`) | Pos: `ORIGINAL_EXPLICIT` |
| `O-2` | `45°` (Đ-N) | `(98.1%, 98.1%, +92p)` | `(50.0%, 50.0%, Y_target [PROPOSED])` | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` |
| `O-3` | `90°` (Đông) | `(118.0%, 50.0%, +101p)` | `(50.0%, 50.0%, Y_target [PROPOSED])` | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` |
| `O-4` | `135°` (Đ-B) | `(98.1%, 1.9%, +110p)` | `(50.0%, 50.0%, Y_target [PROPOSED])` | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` |
| `O-5` | `180°` (Bắc) | `(50.0%, -18.0%, +114p)` | `(50.0%, 50.0%, Y_target [PROPOSED])` | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` |
| `O-6` | `225°` (T-B) | `(1.9%, 1.9%, +110p)` | `(50.0%, 50.0%, Y_target [PROPOSED])` | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` |
| `O-7` | `270°` (Tây) | `(-18.0%, 50.0%, +101p)` | `(50.0%, 50.0%, Y_target [PROPOSED])` | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` |
| `O-8` | `315°` (T-N) | `(1.9%, 98.1%, +92p)` | `(50.0%, 50.0%, Y_target [PROPOSED])` | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` |

### 8.2. Shot 5A (`3` pts — `01.3 §3`), Shot 5B (`4` pts — `01.4 §1.3`) & Harbor (`01.3 §4`)
| Sequence | WP | Position `(X%, Z%, Yp)` | Look-at XYZ | FOV | Source Classification |
|---|---|---|---|---|---|
| **Shot 5A** | `5A-1` | `(36.0%, 60.0%, +26p)` | **`[UNKNOWN]`** | **`[UNKNOWN]`** | Pos: `ORIGINAL_EXPLICIT` / Look-at & FOV: `UNKNOWN` |
| **Shot 5A** | `5A-2` | `(42.0%, 55.0%, +28p)` | **`[UNKNOWN]`** | **`[UNKNOWN]`** | Pos: `ORIGINAL_EXPLICIT` / Look-at & FOV: `UNKNOWN` |
| **Shot 5A** | `5A-3` | `(56.0%, 58.0%, +34p)` | **`[UNKNOWN]`** | **`[UNKNOWN]`** | Pos: `ORIGINAL_EXPLICIT` / Look-at & FOV: `UNKNOWN` |
| **Shot 5B** | `5B-1` | `(61.5%, 56.0%, +39p)` | Hướng Đông trục cầu (`XYZ [UNKNOWN]`) | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` / XYZ Look-at: `UNKNOWN` |
| **Shot 5B** | `5B-2` | `(66.5%, 55.0%, +40p)` | Giữa cầu / khe `+16p` (`XYZ [UNKNOWN]`) | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` |
| **Shot 5B** | `5B-3` | `(69.5%, 54.5%, +41p)` | Hướng cổng `+33p` (`XYZ [UNKNOWN]`) | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` |
| **Shot 5B** | `5B-4` | `(72.5%, 52.5%, +48p)` | Sân trong `+33p` & tháp `+60p` (`XYZ [UNKNOWN]`) | `[UNKNOWN in 01.4]` | Pos: `ORIGINAL_EXPLICIT` |
| **Harbor** | `H-1..H-N` | `X=48–57%` (`23.0s` rộng), `+18p→+21p→+22p` | Dọc trục Cảng → Làng (`XYZ [UNKNOWN]`) | **`42°`** (`01.3 §4`) | Corridor & FOV `42°`: `ORIGINAL_EXPLICIT` |

### 8.3. Camera Pending TD Decision Table
| Item | Sequence | Unknown Parameter | Decision Needed from TD |
|---|---|---|---|
| `CAM-01` | `Shot 5A` | `Look-at XYZ` & `FOV` | Phê duyệt tọa độ look-at hướng về Cầu Đá Vòm mới (`X=29–35%`) & FOV `42°`. |
| `CAM-02` | `Orbit 360°` | `Y_target` & `FOV` | Chốt cao độ tâm nhìn `Y_target` và xác nhận `FOV`. |
| `CAM-03` | `Shot 5B` | `Exact Look-at XYZ` & `FOV` | Chốt tọa độ look-at số học cho `5B-1..5B-4`. |

---

## 9. MAJ-05 — DYNAMIC POOL & PERFORMANCE SPECIFICATION (`M1 PRO 16GB`)

### 9.1. Dynamic Pool Capacity & Lifecycle
| Pool | Source Classification | Capacity | Per-Variant / Memory / Overflow / Reset |
|---|---|---|---|
| **Brick Pool** | `SOURCE VERIFIED` (`02 v1.1.1 §02.5.A`) | **`25,000` slots** (`28` tris/brick = `700,000` tris) | 1 `BevelBoxGeometry` + `InstancedBufferAttribute` (`aDrop`, `aExtra`, `instanceColor`); Pre-allocated; Overflow → Static Brick Batch (`Capacity: NOT CALCULATED`). |
| **Stud Pool** | `SOURCE VERIFIED` (`02 v1.1.1 §02.5.A`) | **`18,000` slots** (`24` tris/stud = `432,000` tris) | 1 `8-seg CylinderGeometry`; Pre-allocated; Overflow → Static Stud Batch (`Capacity: NOT CALCULATED`). |
| **Plate Pool** | `PROPOSED` (`NOT IN 02 v1.1.1`) | **`NOT CALCULATED`** | Chưa có số lượng & tris/variant được duyệt. |
| **Tile Pool** | `PROPOSED` (`NOT IN 02 v1.1.1`) | **`NOT CALCULATED`** | Chưa có số lượng & tris/variant được duyệt. |
| **Slope Pool** | `PROPOSED` (`02 v1.1.1 §02.5.B` chỉ ghi `4–6` calls) | **`NOT CALCULATED`** | Chưa có số lượng & tris/variant được duyệt. |

- **Acquire / Release / Reset / Overflow:** Free-list O(1) cấp phát; Release khi `uSimTime >= T_end` và reset `aDrop=0, aExtra=0, scale=0`; Overflow chuyển sang Static Batch pre-allocated (nếu Static Batch đầy → `STATIC_BATCH_FULL_ERROR`, không cấp phát vô hạn); Unsupported variant → `ERR_UNSUPPORTED_VARIANT`.
- **Triangle Budget Formula:** `Dynamic_Brick_Stud_Tris = (25,000 × 28) + (18,000 × 24) = 1,132,000 tris` (`SOURCE VERIFIED` — đã nằm trong `2,509,000` tris baseline `02 v1.1.1`). `Plate/Tile/Slope` = `NOT CALCULATED`.
- **Performance Targets & Measurement (`M1 Pro 16GB`, `1920×1080` & `4K`):**
  - *Draw-call:* `164` submissions (`93` Main + `65` Shadow + `~6` Post; `189–199` nếu có Planar Mirror) (`PROPOSED TARGET`, đo qua `renderer.info.render.calls`).
  - *Frame-time:* `<= 16.67ms` tại `1080p` (`PROPOSED TARGET`, warm-up `10s`, đo `60s`).
  - *RAM:* Unified `<= 1.2 GB`, GPU `<= 256 MB` (`PROPOSED TARGET`, warm-up `30s`, đo `300s` mỗi `5s`).
  - *Actual Benchmark Results:* **`NOT YET MEASURED`**.

---

## 10. MAJ-06 — STONE ARCH BRIDGE IMPLEMENTATION READINESS & CLIFF BRIDGE & LOD

### 10.1. Stone Arch Bridge Implementation Readiness (`7` Sub-Modules)
- **Pivot chuẩn đề xuất:** `_NWCorner (29.0%, 53.4375%, +10p)` — **`PROPOSED / PENDING TD APPROVAL`**.
- **LEGO Voussoir:** **`PROPOSED / NOT VALIDATED`** (chưa có kết nối tube/stud xác thực).
- **East Foundation Terrain Contact:** **`TERRAIN CONTACT UNVERIFIED`**.

| Sub-Module | Local Bounds (`_NWCorner` ref) | Geometry Status | Connection / Contact Status | Readiness |
|---|---|---|---|---|
| `1. WestFoundation` | `dx: 0..2.56s, dy: 0..8p, dz: 0..8.00s` | `DESIGN APPROVED` (`01.7`) | Option B (`+8p` pit): `TERRAIN CONTACT UNVERIFIED` | `NOT READY (TD Pending)` |
| `2. EastFoundation` | `dx: 12.80..15.36s, dy: 0..8p, dz: 0..8.00s` | `DESIGN APPROVED` (`01.7`) | Pocket `+10p`: `TERRAIN CONTACT UNVERIFIED` | `NOT READY (TD Pending)` |
| `3. WestBearingExt` | `dx: 1.56..2.56s, dy: 1..7p, dz: 0..8.00s` | `DESIGN APPROVED` (`01.7`) | `TUBE ENGAGEMENT DETAIL UNVERIFIED` | `NOT READY` |
| `4. EastBearingExt` | `dx: 12.80..13.80s, dy: 1..7p, dz: 0..8.00s` | `DESIGN APPROVED` (`01.7`) | `TUBE ENGAGEMENT DETAIL UNVERIFIED` | `NOT READY` |
| `5. ArchSpan` | `dx: 2.56..12.80s, dy: 1..7p, dz: 0..8.00s` | `19v/18seg` Mesh (`01.7`) | `LEGO VOUSSOIR LAYOUT — NOT VALIDATED` | `NOT READY` |
| `6. Deck_8s` | `dx: 0..15.36s, dy: 7..8p, dz: 0..8.00s` | `PROPOSED` (`8s` width) | Chờ chốt `8s` & Pivot `_NWCorner` | `PENDING TD APPROVAL` |
| `7. Railings` | `dx: 0..15.36s, dy: 8..11p, dz: 0..1s & 7..8s` | `PROPOSED` (`1s`/side) | Phụ thuộc `Deck_8s` | `PENDING TD APPROVAL` |

### 10.2. Cliff Bridge (`Z2_Struct_CliffBridge_v01`) & LOD State Management
- **Cliff Bridge:** `X=64–69%` (`12.80s`), Mố `62.5–64%` & `69–70.5%`, `Z=53.5–56.5%`, Deck `+32p`, Railing `+35p`, Gorge `+16p` (`ORIGINAL_EXPLICIT`); Beam `+28p`, Clearance `12p`, Road `6.00s`, Pivot `(62.5%,53.5%,+28p)` (`PROPOSED`); Rock contact ngoài pad = `[UNKNOWN]`.
- **LOD State Management:** Non-Hero `LOD0` (`Screen > 13% OR Dist < 62s`, exit `< 11% AND > 68s`), `LOD2` (`Screen < 3.5% AND Dist > 150s`, exit `> 4.5% OR < 140s`). Hero `LOD0↔LOD1` (`PENDING TD APPROVAL`), `LOD2 == 0`. `Δpos = sqrt((xt-xt-1)² + (yt-yt-1)² + (zt-zt-1)²)`; `Δpos > 20.0s OR isCameraCut` → chạy lại *Initial LOD Selection*; tại đúng biên `=` → giữ `currentLOD`; Spawn → *Initial Selection*; Despawn → `UNASSIGNED, scale=0`.

---

## 11. MAJ-04 — COMPLETE `M0-01` THROUGH `M0-10` TEST SPECIFICATIONS (`10` COLUMNS)

| Test ID | Objective | Required Assets | Preconditions | Procedure | Measurement | Expected Result | Pass Criteria | Fail Criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| `M0-01` | Verify scene init | Empty Scene + Light | WebGL/WebGPU ready | Init renderer, camera, lights | Console errors | `0` errors | `errors == 0` | `errors >= 1` | `TESTABLE (M0 NOT AUTH)` |
| `M0-02` | Verify M0 asset loading | `19`-asset M0 Closure (`20` w/ Opt) | Manifest valid | Load all `19` assets | Load time (s) & count | `19/19` in `<=3.0s` | `count==19 && t<=3.0s` | Missing or `t>3.0s` | `TESTABLE (M0 NOT AUTH)` |
| `M0-03` | Verify geometry alignment | `19`-asset M0 Closure | Assets loaded | Measure Align, BBox, Seam, Contact | Align (`<=0.01s`), BBox (`<=0.005s`), Seam (`NOT TESTABLE`), Contact (`NOT TESTABLE`) | Align/BBox pass; Seam/Contact pending TD | `Align<=0.01s && BBox<=0.005s` | `Align>0.01s \|\| BBox>0.005s` *(Seam/Contact: `NOT TESTABLE / PENDING TD DEFINITION`)* | `PARTIAL — PENDING TD DEF` |
| `M0-04` | Verify Material Registry & Usage | `SHARED_Mat_CoreSet_v01` + `19` assets | Scene loaded | Dump registry & active materials | Registry count, IDs, usage | `5` registered, `0` `Emissive_Warm` | `reg==5 && unapproved==0` | Extra/unapproved mat | `TESTABLE (M0 NOT AUTH)` |
| `M0-05` | Verify LOD & Hysteresis | `19`-asset M0 Closure | LOD controller active | Sweep `55s↔160s` + teleport `>20s` | LOD level per frame | Smooth `0↔1↔2`, `0` flicker, Hero `LOD2==0` | `flicker==0 && heroLOD2==0` | Pop-in or Hero `LOD2>0` | `PENDING TD APPROVAL` (Hero) |
| `M0-06` | Verify 5-Hero `360°` Orbit | `19`-asset Hero Closure (`5` Heroes) | `R=174.1s` orbit | Rotate `0°..360°` | Min/Max LOD of `5` Heroes | All `5` Heroes `LOD <= 1` | `max(LOD)==1` for `5/5` | Any Hero enters `LOD2` | `TESTABLE (M0 NOT AUTH)` |
| `M0-07` | Verify Dynamic Pool (`5` tests) | Brick (`25k`), Stud (`18k`), test pool | Pool initialized | Run Logic, Exhaustion, Unsupported, GC | Pool metrics & heap delta | Clean reset, safe overflow, `ERR_UNSUPPORTED` | `active==0` post-reset, `0` crash | Crash, wrong count, unhandled variant | `PARTIAL (Plate/Tile/Slope NOT CALC)` |
| `M0-08` | Verify Memory Stability | `19`-asset M0 Closure | `30s` warm-up | Sample every `5s` for `300s` | JS Heap, GPU, Unified RAM | `<=1.2GB`, plateau `<=1MB/min` | `RAM<=1.2GB && growth<=5MB` | `RAM>1.2GB \|\| leak>5MB` | `TESTABLE (M0 NOT AUTH)` |
| `M0-09` | Verify Performance (`M1 Pro`) | `19`-asset M0 Closure | `10s` warm-up (`1080p`/`4K`) | Sample `60s` render loop | `renderer.info` & `ms/frame` | `<=164` calls, `<=16.67ms` (`1080p`) | Meets targets | Exceeds targets | `TESTABLE (M0 NOT AUTH)` |
| `M0-10` | Verify Visual Quality | Rendered M0 Scene | All M0 assets visible | Inspect `9`-point LEGO checklist | Visual pass/fail | `9/9` & TD sign-off | `9/9` + TD approval | Any defect or **TD veto** | `TESTABLE (TD VETO)` |

---

Phase 03 v1.0.9 = DRAFT
Design Approved = NO
Production Approved = NO
M0 = NOT AUTHORIZED
Phase 04 = LOCKED

WAITING FOR TECHNICAL DIRECTOR REVIEW.

# PHASE 03 v1.0.9 — SELF AUDIT REPORT

- **Tài liệu kiểm toán:** `LEGO_DRAGON_ISLAND_PHASE_03_ASSET_BREAKDOWN_PRODUCTION_PIPELINE_v1.0.9_DRAFT.md`
- **Status Taxonomy:** `DOCUMENTED`, `SOURCE VERIFIED`, `TECHNICALLY VERIFIED`, `DESIGN APPROVED`, `PROPOSED`, `PENDING`, `UNKNOWN`, `NOT MEASURED`.

---

## 1. BẢNG KIỂM TOÁN CHI TIẾT (`v1.0.9` — DOCUMENT INDEPENDENCE & SEMANTIC AUDIT)

| Hạng mục kiểm toán | Kết quả & Bằng chứng trong `v1.0.9` | Taxonomy Status |
|---|---|---|
| **1. Document Independence** | Toàn bộ bảng (`50` Inventory, `50` Material, `173` Edges, `W0–W16`, `Orbit/5A/5B`, `M0-01..M0-10`, `Dynamic Pool`, `Bridge Checklist`) đều được tái lập đầy đủ trực tiếp trong `v1.0.9`, không dùng tham chiếu tắt *"Preserved from v1.0.7"*. | `DOCUMENTED` · `TECHNICALLY VERIFIED` |
| **2. `BLK-01` DAG & `River -> Waterfall` Semantics** | Đủ `50` nodes, `173` edges (`70` Req, `9` Opt, `50` Geo, `44` Mat; `0` chu trình, `0` trùng lặp, `0` self-ref); `M0 Closure = 19/20`; `Hero Closure = 19/20`. Làm rõ `FreshwaterRiver -> Waterfall` là *Instance-Placement / Build-Order Dependency* (điểm neo cao độ `+16p`, `+2p`). | `DOCUMENTED` · `TECHNICALLY VERIFIED` (Graph/Counts) · `PROPOSED` (Edge semantics) |
| **3. `MAJ-01` Material Semantics & `50` Rows** | Tách rõ `Registry Declaration` (`SHARED_Mat_CoreSet_v01`), `Actual Material Usage`, `Instance Color`, `Approved` vs `Proposed` (`Z5_Prop_CaveCrystal_v01`). | `DOCUMENTED` · `SOURCE VERIFIED` (`02 v1.1.1`) · `PENDING` (`CaveCrystal`) |
| **4. `BLK-02` River `W0–W16` (`17` Rows)** | Khôi phục đủ `17` hàng (`W0–W16`) với `9` cột chuẩn; `W11` giữ `RIVERBED & SUBSTRATE UNVERIFIED` và `Hydraulic UNVERIFIED`. | `DOCUMENTED` · `DESIGN APPROVED` (`01.7 v0.9.2`) · `UNKNOWN` / `UNVERIFIED` |
| **5. `MAJ-03` Camera Tables & Pending Table** | Đủ `8` điểm Orbit, `3` điểm Shot 5A, `4` điểm Shot 5B, Harbor (`23.0s, FOV 42°`) và bảng Pending TD Decision. | `DOCUMENTED` · `SOURCE VERIFIED` (Positions) · `UNKNOWN` / `PENDING` (5A Look-at/FOV) |
| **6. `MAJ-04` `M0-01` → `M0-10` (`10` Columns)** | Tái lập đầy đủ `10` cột cho cả `10` tests; `M0-03` Seam Gap tol & Geometry Contact giữ `NOT TESTABLE / PENDING TD DEFINITION`. | `DOCUMENTED` · `PROPOSED` · `PENDING` (`M0-03`, `M0-05` Hero) |
| **7. `MAJ-05` Dynamic Pool & Performance** | Brick `25k` + Stud `18k` = `1.132M` tris (`SOURCE VERIFIED` trong `2.509M`); `Plate/Tile/Slope` (`UNKNOWN` / `NOT CALCULATED`); `M1 Pro 16GB` targets (`PROPOSED`); Benchmark (`NOT MEASURED`). | `SOURCE VERIFIED` (Brick/Stud/Baseline) · `PROPOSED` (Targets) · `NOT MEASURED` (Benchmark) |
| **8. `MAJ-06` Bridge Readiness (`7` Sub-Modules)** | Bảng kiểm tra sẵn sàng cho cả `7` sub-modules; Pivot `_NWCorner` (`PROPOSED / PENDING`), LEGO Voussoir (`PROPOSED / NOT VALIDATED`), East Terrain (`UNKNOWN`), Tube (`UNKNOWN`). | `DOCUMENTED` · `DESIGN APPROVED` (Shape `01.7`) · `PROPOSED` / `PENDING` / `UNKNOWN` |

---

Phase 03 v1.0.9 = DRAFT  
Design Approved = NO  
Production Approved = NO  
M0 = NOT AUTHORIZED  
Phase 04 = LOCKED

WAITING FOR TECHNICAL DIRECTOR REVIEW.
