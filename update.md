# LEGO DRAGON ISLAND — PHASE 03: ASSET BREAKDOWN & PRODUCTION PIPELINE (v1.0.8 DRAFT)

---

## 1. AUTHORIZATION & STATUS

- **Phase 01.2–01.6:** `APPROVED / LOCKED`
- **Phase 01.7 (`v0.9.2`):** `DESIGN APPROVED`
- **Phase 02 (`Asset Bible v1.1.1`):** `APPROVED / LOCKED`
- **Phase 03 (`v1.0.2`–`v1.0.7`):** `DRAFT / NOT APPROVED` (Immutable historical documents)
- **Phase 03 (`v1.0.8`):** **`DRAFT`**
- **Design Approved:** **`NO`**
- **Production Approved:** **`NO`**
- **M0:** **`NOT AUTHORIZED`**
- **Phase 04:** **`LOCKED`**

---

## 2. SOURCE OF TRUTH (`3` CẤP) & `3.` GLOBAL SYSTEM

- **A. Approved Source:** `Phase 01.2–01.6`, `Phase 01.7 v0.9.2` (`DESIGN APPROVED`), `Phase 02 Asset Bible v1.1.1`.
- **B. Unapproved Reference (`PROPOSED / INHERITED`):** `Phase 03 v1.0.2–v1.0.7` (Ocean `8×8`, Volcano `C0–C7`, Cliff Bridge `+28p` / `6.00s`, trần `3.500M` tris).
- **C. Unknown / Unverified:** `Z1_Env_VolcanoNECliff_v01` (`SOURCE REFERENCE REQUIRES VERIFICATION`); Waterfall terrain (`[UNKNOWN / REQUIRES TD CONFIRMATION]`); Gorge Floor `Z=55%`, sườn Nam Núi Lửa (`[UNKNOWN]`), `Actual Plate Body Coverage` (`[NOT CALCULATED]`), `Actual Substrate Contact Area` (`UNVERIFIED`), `TUBE ENGAGEMENT DETAIL UNVERIFIED`, `LEGO VOUSSOIR COMPONENT LAYOUT — PROPOSED / NOT VALIDATED`, Shot 5A `FOV` & `Look-at Targets` (`[UNKNOWN]`), `Hydraulic Validation` (`UNVERIFIED`).
- **Hệ quy chiếu:** `256 × 256` studs (`1% = 2.56s`), gốc `(0,0)` Tây-Bắc, `+X` Đông, `+Z` Nam, `Y-up`, `1s=1.0u`, `1p=0.4u`, `1b=1.2u`, biển `=0p`.

---

## 4. ZONE OWNERSHIP POLICY (OPTION C — `PENDING TD APPROVAL`)

- **Chính sách khuyến nghị (Option C):** Tách riêng **`Spatial Zone`** (vị trí vật lý trên lưới `256×256`) và **`Asset Ownership / Namespace`** (sở hữu chức năng), giữ nguyên `6` zone và `50` Asset IDs:
  - `Z4_Struct_RiverbankZ55_v01` & `Z4_Struct_StoneArchBridge_v01`: `Spatial = Z1–Z3 Gorge Boundary (Z=55%)`, `Ownership = Z4_` (`PENDING TD APPROVAL`).
  - `SHARED_Env_Waterfall_v01`: `Spatial = Inst 1 (32%,32%) & Inst 2 (38%,64%)`, `Ownership = SHARED_` (`Terrain Support [UNKNOWN / REQUIRES TD CONFIRMATION]`).
  - `SHARED_Env_FreshwaterRiver_v01` & `SHARED_Env_KingsRoad_v01`: `Cross-Zone`, `Ownership = SHARED_`.
  - `Z2_Struct_CliffBridge_v01`: `Spatial = Z1–Z2 Fault Gap (X=62.5–70.5%, Z=55%)`, `Ownership = Z2_` (`APPROVED`).

---

## 5. COMPLETE INVENTORY (`50` IDs), `50`-ROW MATERIAL MAPPING (`MAJ-01`) & `173`-EDGE DAG (`BLK-01`)

- **Kết quả tính toán lại từ danh sách `173` cạnh bên dưới:**
  - `Required` = **`70`** | `Optional` = **`9`** | `Geometry` = **`50`** | `Material` = **`44`** | **Total Edges** = **`173`** (`Required ∪ Optional` = **`79`**).
  - **Cycle Detection:** `Required` = **`0` chu trình**, `Optional` = **`0` chu trình**, `Combined (Required ∪ Optional)` = **`0` chu trình**, `Full Graph` = **`0` chu trình**.
  - **Integrity:** `Missing nodes = 0`, `Duplicate edges = 0`, `Self references = 0`.
  - **Closures:** `M0 Required Closure` = **`19`**, `M0 Optional-inclusive Closure` = **`20`**, `Five-Hero Required Closure` = **`19`** (`20` incl. Optional).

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

### 5.2. COMPLETE 50-ROW PER-ASSET MATERIAL MAPPING (`MAJ-01`)

| Row | Asset ID | Material ID(s) | Usage | Approval Status | Source Reference |
|---:|---|---|---|---|---|
| 1 | `SHARED_Geo_Brick_Variants_v01` | `MAT_LEGO_ABS_Opaque` | Base ABS Plastic (`instanceColor`) | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 2 | `SHARED_Geo_Plate_Variants_v01` | `MAT_LEGO_ABS_Opaque` | Base ABS Plastic (`instanceColor`) | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 3 | `SHARED_Geo_Tile_Variants_v01` | `MAT_LEGO_ABS_Opaque` | Base ABS Plastic (`instanceColor`) | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 4 | `SHARED_Geo_Slope_Variants_v01` | `MAT_LEGO_ABS_Opaque` | Base ABS Plastic (`instanceColor`) | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 5 | `SHARED_Geo_Stud_8Seg_v01` | `MAT_LEGO_ABS_Opaque` | Independent 8-Seg Stud Plastic | `APPROVED` | Phase 02 v1.1.1 §02.2 |
| 6 | `SHARED_Mat_CoreSet_v01` | `MAT_LEGO_ABS_Opaque`, `MAT_LEGO_ABS_PearlGold`, `MAT_LEGO_Metal_Gold`, `MAT_LEGO_Emissive_Lava`, `MAT_LEGO_Water_Ocean` | Core 5-Material Registry Bundle | `APPROVED` | Phase 02 v1.1.1 §02.2 |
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

## 6. MAJ-02 — STONE ARCH BRIDGE (`Z4_Struct_StoneArchBridge_v01`)

### 6.1. Đánh giá & Chọn Pivot chuẩn (`PENDING TD APPROVAL`)
- **`_NWCorner (29.0%, 53.4375%, +10p)` vs `_BottomCenter (32.0%, 55.0%, +18p)`:**
  - `_BottomCenter` nằm ở tâm mặt cầu `+18p`, khiến tọa độ các phần tử dưới đáy (`+10p`, `+8p` hố đào) bị âm theo `Y` và âm theo `X/Z` phía Tây-Bắc.
  - **`_NWCorner (X=29.0% = 74.24s, Y=+10p = 4.00u, Z=53.4375% = 136.80s)` [Khuyến nghị — `PENDING`]:** Đặt tại góc Tây-Bắc-Đáy của toàn khối cầu; toàn bộ `7` sub-modules kế thừa chung một hệ tọa độ cục bộ dương `(dx, dy, dz)` với gốc `(0, 0, 0)` khớp lưới `1s`:
    1. `WestFoundation` (`dx: 0..2.56s`, `dy: 0..8p`, `dz: 0..8.00s`)
    2. `EastFoundation` (`dx: 12.80..15.36s`, `dy: 0..8p`, `dz: 0..8.00s`)
    3. `WestBearingExt` (`dx: 1.56..2.56s`, `dy: 1..7p`, `dz: 0..8.00s`)
    4. `EastBearingExt` (`dx: 12.80..13.80s`, `dy: 1..7p`, `dz: 0..8.00s`)
    5. `ArchSpan` (`dx: 2.56..12.80s`, `dy: 1..7p`, `dz: 0..8.00s`)
    6. `Deck_8s` (`dx: 0..15.36s`, `dy: 7..8p`, `dz: 0..8.00s`)
    7. `Railings` (`dx: 0..15.36s`, `dy: 8..11p`, `dz: 0..1.00s` & `7.00..8.00s`)

### 6.2. LEGO Voussoir Construction Layout (Tách `3` lớp)
1. **Actual LEGO Brick Geometry:** `WestBearingExt` (`1.00s`), `EastBearingExt` (`1.00s`), `Deck_8s` (`Plate +17→+18p`), `Railings` (`Brick 1×N +18→+21p`), và `West/East Abutments`.
2. **Mesh Approximation:** Lưới đa tuyến `19` đỉnh / `18` phân đoạn parabol tại `ArchSpan` (`X=30–34%`, $e_{\max}=0.011719\text{p}$).
3. **Decorative Surface Treatment:** Stud, bevel, và `seam gap 0.025s` trên mặt lộ thiên.
- **Trạng thái bắt buộc:** `LEGO VOUSSOIR COMPONENT LAYOUT — PROPOSED / NOT VALIDATED` (chưa xác thực cho tới khi khóa kết nối cấu kiện và `TUBE ENGAGEMENT DETAIL UNVERIFIED`).

### 6.3. East Foundation
- Giữ nguyên: `20.48s² = 8.00s² (Bearing Ext.) + 12.48s² (Abutment Body)` trong hốc `+10p`, và **`TERRAIN CONTACT UNVERIFIED`**.

---

## 7. MAJ-03 — CAMERA (`Orbit`, `Shot 5A`, `Shot 5B`) & PENDING-DECISION TABLE

- **Dữ liệu đã khóa (`ORIGINAL_EXPLICIT`):** Orbit `360°` (`8` điểm `0°..315°`, `R=174.1s`, `+88p..+114p`), Shot 5A (`3` vị trí `(36,60,+26p)`, `(42,55,+28p)`, `(56,58,+34p)`), Shot 5B (`4` vị trí `5B-1..5B-4`, `+39p..+48p`), Harbor (`23.0s`, `FOV 42°`).

| Camera Sequence | Parameter | Current Value | Source Status | Action Required |
|---|---|---|---|---|
| **Shot 5A** (`5A-1, 5A-2, 5A-3`) | `Look-at Target (XYZ)` | **`[UNKNOWN]`** | `UNKNOWN` (`01.3 §3`) | **PENDING TD DECISION** |
| **Shot 5A** (`5A-1, 5A-2, 5A-3`) | `FOV` | **`[UNKNOWN]`** | `UNKNOWN` (`01.3 §3`) | **PENDING TD DECISION** |
| **Orbit `360°`** (`8` waypoints) | `FOV` & exact `Y_target` | `[UNKNOWN in 01.4]` (`42°` chung `01.2 §5`) | `UNKNOWN` / `PROPOSED` | **PENDING TD CONFIRMATION** |
| **Shot 5B** (`5B-1..5B-4`) | `Exact Look-at XYZ` & `FOV` | Hướng Đông mô tả chữ (`XYZ [UNKNOWN]`) | `UNKNOWN` (`01.4 §1.3`) | **PENDING TD CONFIRMATION** |

---

## 8. MAJ-04 — LOD TELEPORT RULE & STATE MANAGEMENT

- **Ngưỡng bảo toàn (`Phase 02 v1.1.1 §02.5.C`):** Non-Hero `LOD0` (`Screen > 13% OR Dist < 62s`, exit `Screen < 11% AND Dist > 68s`), `LOD2` (`Screen < 3.5% AND Dist > 150s`, exit `Screen > 4.5% OR Dist < 140s`). Hero `LOD0↔LOD1` vẫn **`PENDING TD APPROVAL`**; Hero `LOD2` vẫn **CẤM (`LOD2 == 0`)**.
- **Cách tính `Δpos`:** **Khoảng cách Euclid 3D** giữa vị trí camera tại frame `t` và frame `t-1` (đơn vị `studs`):
  $$\Delta\text{pos} = \sqrt{(x_t - x_{t-1})^2 + (y_t - y_{t-1})^2 + (z_t - z_{t-1})^2}$$
- **Xử lý Camera Cut / Teleport:** Nếu `Δpos > 20.0s` trong 1 frame **OR** `isCameraCut == true`, hệ thống **bỏ qua hysteresis retention** và chạy lại **Initial LOD Selection** ngay tại frame `t`:
  - *Initial Selection Priority:* (1) Kiểm tra Hero `LOD2` prohibition; (2) Nếu `Screen > 13% OR Dist < 62s` → `LOD0`; (3) Nếu Non-Hero và `Screen < 3.5% AND Dist > 150s` → `LOD2`; (4) Còn lại → `LOD1`.
- **Chuyển động liên tục (`Δpos <= 20.0s` AND `isCameraCut == false`):** Áp dụng Enter/Exit + giữ nguyên `currentLOD` trong dải đệm và tại đúng biên (`=`).
- **State Reset & Spawn/Despawn:** Khi `Despawn/Release` → đặt `lodState = UNASSIGNED`, `scale = 0`; khi `Spawn/Acquire` → chạy *Initial LOD Selection* ngay tại frame spawn.

---

## 9. RIVER `W0–W16`, CLIFF BRIDGE, DYNAMIC POOL & PERFORMANCE PROTOCOL

- **River `W0–W16`:** Bảo toàn nguyên vẹn `17` waypoints từ `v1.0.7` (`W0` `(38%,26%,+32p)` → `W11` `(32%,55%,+9p/+7p)` → `W16` `(44%,79%,0p)`), giữ `RIVERBED & SUBSTRATE UNVERIFIED`, `Hydraulic UNVERIFIED`.
- **Cliff Bridge:** Bảo toàn kiểm toán `v1.0.7` (`X=62.5–70.5%`, `+32p/+35p`, `+16p` = `ORIGINAL_EXPLICIT`; beam `+28p`, clearance `12p`, `6.00s` = `PROPOSED`; tiếp xúc đá ngoài pad = `UNKNOWN`).
- **Dynamic Pool & Performance (`M1 Pro 16GB`):** Brick `25,000` (`28t`) + Stud `18,000` (`24t`) = `1.132M` tris (`APPROVED`), `Plate/Tile/Slope = NOT CALCULATED`; `2.509M` baseline (`ORIGINAL_EXPLICIT`), targets `<=164` submissions / `<=1.2GB` RAM / `<=16.67ms` (`1080p`) / `<=3.0s` load (`PROPOSED`); mọi số đo thực tế = **`NOT YET MEASURED`**.

---

## 10. MAJ-05 — `M0-03` GEOMETRY TEST & `M0-01..M0-10`

| Measurement (`M0-03`) | Method | Tolerance | Status |
|---|---|---|---|
| **Alignment Error** | Euclidean delta giữa 2 anchor/vertex liền kề trên world grid | `<= 0.01s` (`PROPOSED`) | `TESTABLE (M0 NOT AUTH)` |
| **BBox Error** | AABB max axis delta (`|measured - spec|`) | `<= 0.005s` (`PROPOSED`) | `TESTABLE (M0 NOT AUTH)` |
| **Seam Gap** | Khoảng cách pháp tuyến giữa 2 mặt gạch kề (`0.050s` cặp) | **`NOT TESTABLE / PENDING TD DEFINITION`** | `NOT TESTABLE / PENDING TD DEFINITION` |
| **Geometry Contact** | Kiểm tra khe hở/xuyên cắt bề mặt tiếp xúc (substrate, tube) | **`NOT TESTABLE / PENDING TD DEFINITION`** | `NOT TESTABLE / PENDING TD DEFINITION` |

*(Bảo toàn nguyên vẹn `M0-01, M0-02 (19/20 assets), M0-04A/B, M0-05, M0-06 (5/5 Heroes, 19/20 assets), M0-07 (5 tests), M0-08, M0-09, M0-10 (TD Veto)` từ `v1.0.7`.)*

---

Phase 03 v1.0.8 = DRAFT
Design Approved = NO
Production Approved = NO
M0 = NOT AUTHORIZED
Phase 04 = LOCKED

WAITING FOR TECHNICAL DIRECTOR REVIEW.


# PHASE 03 v1.0.8 — SELF AUDIT REPORT

- **Tài liệu kiểm toán:** `LEGO_DRAGON_ISLAND_PHASE_03_ASSET_BREAKDOWN_PRODUCTION_PIPELINE_v1.0.8_DRAFT.md`
- **Status Taxonomy (`MAJ-06`):** Chỉ sử dụng `8` nhãn chuẩn: `DOCUMENTED`, `SOURCE VERIFIED`, `TECHNICALLY VERIFIED`, `DESIGN APPROVED`, `PROPOSED`, `PENDING`, `UNKNOWN`, `NOT MEASURED`.

---

## 1. BẢNG KIỂM TOÁN CHI TIẾT THEO STATUS TAXONOMY (`MAJ-06`)

| Hạng mục kiểm toán | Chi tiết kết quả | Taxonomy Status |
|---|---|---|
| **1. `50` Asset IDs & `173` Edges (`BLK-01`)** | Khôi phục đầy đủ `50` Asset IDs (`Row 1–50`) và `173` cạnh (`70` Req, `9` Opt, `50` Geo, `44` Mat; `Req∪Opt = 79`) trực tiếp trong `v1.0.8`. | `DOCUMENTED` · `TECHNICALLY VERIFIED` (Python check) |
| **2. Cycle Detection & Integrity (`BLK-01`)** | `Required`: `0` chu trình; `Optional`: `0` chu trình; `Combined (Req∪Opt)`: `0` chu trình; `Full Graph`: `0` chu trình; `Missing nodes = 0`; `Duplicate edges = 0`; `Self refs = 0`. | `TECHNICALLY VERIFIED` |
| **3. M0 & Hero Closures (`BLK-01`)** | `M0 Required Closure = 19`, `M0 Optional-inclusive = 20`, `Five-Hero Required Closure = 19` (`20` incl. Optional). | `TECHNICALLY VERIFIED` |
| **4. `50`-Row Material Mapping (`MAJ-01`)** | Đủ `50` hàng riêng lẻ (`5` `MAT_LEGO_*`), `0` `Emissive_Warm`. | `DOCUMENTED` · `SOURCE VERIFIED` (`02 v1.1.1`) |
| **5. `Z5_Prop_CaveCrystal_v01` Emissive** | Đề xuất dùng `MAT_LEGO_Emissive_Lava`. | `DOCUMENTED` · `PROPOSED` · `PENDING` |
| **6. Stone Arch Bridge Geometry & Pivot (`MAJ-02`)** | Footprint `15.36×8.00s`, `19v/18seg` arch, Bearing Ext., Option B, East `20.48s²` (`DESIGN APPROVED` tại `01.7 v0.9.2`); Pivot `_NWCorner (29%, 53.4375%, +10p)` & `LEGO VOUSSOIR LAYOUT`. | `DESIGN APPROVED` (Hình học `01.7`) · `PROPOSED` / `PENDING` (Pivot & Voussoir) |
| **7. East Foundation & Riverbed Substrate** | Tiếp xúc đá nền Đông & đáy hố sông `Z=55%`. | `UNKNOWN` |
| **8. Zone Ownership Policy Option C** | Tách `Spatial Zone` và `Asset Ownership` (`RiverbankZ55`, `StoneArchBridge`, `Waterfall`). | `DOCUMENTED` · `PROPOSED` · `PENDING` |
| **9. Cliff Bridge (`Z2_Struct_CliffBridge_v01`)** | `X=62.5–70.5%`, `+32p/+35p`, `+16p` (`SOURCE VERIFIED`: `01.2`, `01.4`); beam `+28p`, `12p` clearance, `6.00s` width (`PROPOSED` từ `v1.0.2`); rock contact ngoài pad (`UNKNOWN`). | `SOURCE VERIFIED` (Pad/Deck) · `PROPOSED` (`+28p/6s`) · `UNKNOWN` (Rock Contact) |
| **10. Camera (`Orbit`, `5A`, `5B`) (`MAJ-03`)** | Tọa độ các waypoint (`SOURCE VERIFIED`: `01.3`, `01.4`); `Shot 5A Look-at & FOV`, `Orbit FOV`, `5B XYZ Look-at` (`UNKNOWN` / `PENDING`). | `SOURCE VERIFIED` (Positions) · `UNKNOWN` / `PENDING` (Targets/FOV) |
| **11. LOD Teleport Rule & Hero Thresholds (`MAJ-04`)** | `Δpos` Euclid 3D (`>20.0s` = cut), Non-Hero thresholds (`SOURCE VERIFIED`: `02 v1.1.1`), Hero `LOD0↔LOD1` (`PROPOSED` / `PENDING`), Hero `LOD2 == 0` (`SOURCE VERIFIED`). | `SOURCE VERIFIED` (Non-Hero & `LOD2=0`) · `PROPOSED` / `PENDING` (Hero `0↔1` & Teleport) |
| **12. `M0-01`..`M0-10` & `M0-03` Methods (`MAJ-05`)** | Phương pháp đo `Alignment Error` (`<=0.01s`) & `BBox Error` (`<=0.005s`) (`DOCUMENTED` / `PROPOSED`); `Seam Gap` tol & `Geometry Contact` (`PENDING` TD definition). | `DOCUMENTED` · `PROPOSED` · `PENDING` (`M0-03` Seam/Contact) |
| **13. Dynamic Pool & Performance (`M1 Pro 16GB`)** | Brick `25k` + Stud `18k` = `1.132M` tris & `2.509M` baseline (`SOURCE VERIFIED`: `02 v1.1.1`); `Plate/Tile/Slope` (`UNKNOWN` / `NOT CALCULATED`); Benchmark thực tế. | `SOURCE VERIFIED` (Baseline) · `PROPOSED` (Targets) · `NOT MEASURED` (Benchmark) |

---

Phase 03 v1.0.8 = DRAFT
Design Approved = NO
Production Approved = NO
M0 = NOT AUTHORIZED
Phase 04 = LOCKED

WAITING FOR TECHNICAL DIRECTOR REVIEW.
