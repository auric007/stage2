# Class mapping — how every UP42 HR, UP42 LR and CartoSat Parent Class reaches the 8 trained classes

Author: AI agent (Claude), 2026-12-10, for the researcher. Human companion: [class_mapping.md](class_mapping.md).
Built from the labels themselves, one row per annotated object, by EXP-2026-12-10-04 ([record](../2026/2026-12/week-2026-12-06/experiments/EXP-2026-12-10-04-class-mapping-readme/record_ai.md)).
Every count below comes from `artifacts/EXP-2026-12-10-04-class-mapping-readme/reports/objects.tsv`.

## 0. Short version

- Every current model predicts **8 classes**, in this index order: `0 vehicle · 1 smallvehicle · 2 camo · 3 missile · 4 tank · 5 radar · 6 arty · 7 aerial`.
  `aerial` is the aircraft class (Parent Class 08: fighters, transports, helicopters, UAVs).
- **The Parent Class (PC) is not the class we train.** The final class comes from the fine label, the PC and the attributes. Three steps:
  1. **Annotation (CVAT):** fine label (e.g. `HQ9`) + `Parent Class` code + attributes (Functionality, Is_Empty(ML), P_Camo, …).
  2. **Label class** (`labels_detailed` col 8 / CartoSat `class_10`): set when each dataset was prepared.
     - UP42: the dataset's `class_mapping.json` + the 2026-11-23 relabels.
     - CartoSat: `build_cartosat_test.map_class` + the v7 rules A–D.
  3. **Trained class:**
     - UP42: the Parent-11 rules R1–R8 (§3).
     - CartoSat: `military-support-vehicle` and `logistic` → vehicle (§4).
- Objects that enter training (mix / v7 training sets):

  | source | objects that enter training |
  |---|--:|
  | UP42 HR | 33,680 |
  | UP42 LR | 34,847 |
  | CartoSat train (9 scenes) | 2,109 |

  For comparison, the CartoSat test set (17 scenes) has 5,287 scored objects.
- **Not trained anywhere:**
  - radome (PC06): UP42 HR 136, LR 126;
  - concealment (PC10) in UP42 LR: 483;
  - structure (UP42 HR PC11): 135, i.e. hangars, aircraft shelters, SAM shelters, ECM, depot.
- **One real policy difference between the sources: Concealment.**
  - UP42 LR `Concealment` (PC10, 483) is *not trained*.
  - CartoSat `Concealment` is merged into **camo**: 25 in train, 75 scored in test (100 annotated in train + test).
  - Every other difference comes from attributes passing through equivalent rules: loaded vs empty launcher, Support, PC05 (§6).

## 1. Which models use which mapping

| model family | experiments | training data | class set |
|---|---|---|---|
| v4 | EXP-2026-11-26-02 `v4_y8m`, `v4_y11l` | UP42 HR + LR, `train` split only (LR train scenes > 0.80 m and the 51 zero-annotation scenes left out). Val = the 121 old UP42 test scenes | the 8 classes, Parent-11 R1–R8 |
| mix | EXP-2026-11-29-01 `y11l_full`, `y8m_hn`, `y11l_ft`, … (hybrid sources) | the v4 UP42 tiles + the **121 old UP42 test scenes as training** + **5 CartoSat scenes** (cartosat_test v5 labels) | the 8 classes. CartoSat part: military-support-vehicle, logistic and ICV → vehicle, other tank → tank, camo incl. Concealment → camo, radome not trained |
| v7 | EXP-2026-12-07-02 (`y11l_base`, …), EXP-2026-12-09-02 (`y11l_val17`), EXP-2026-12-10-03 (`y8m_cs9`, `y11l_full_cs9`, running) | the same 22,414 UP42 entries as mix + **all 9 cartosat_v7 train scenes** | the 8 classes, this document |
| v3 (only `v3_y11l`, the hybrid's tank source) | EXP-2026-11-25-01 | UP42 only, before Parent-11 | **different 8 classes:** arty, camo, logistic, missile, radar, smallvehicle, tank_spa, vehicle; no aerial. Outputs folded at inference by `PRED_MAP`: logistic → vehicle, tank_spa → tank |

- The UP42 counts in this document are the **mix / v7** UP42 part. That part includes the 121 old UP42 test scenes (all LR), so "UP42 LR" here = 379 LR train scenes + 121 LR test scenes.
- The 7 LR train scenes coarser than 0.80 m (137 objects) are annotated but never used.
- Counts are per object in the scene. In training, an object enters a 1024 px tile only if ≥ 40 % of it is inside that tile, and tiles are repeated. Per-epoch instance counts are therefore higher and are in each set's summary JSON.

## 2. Parent Class codes

| PC | meaning | UP42 HR | UP42 LR | CartoSat |
|---|---|---|---|---|
| 00 | vehicle (incl. support vehicles, logistics, small vehicles) | ✓ | ✓ | ✓ |
| 01 | radar | ✓ | ✓ | ✓ |
| 02 | missile | ✓ | ✓ | ✓ |
| 03 | tank (tanks, ICV, SP howitzers) | ✓ | ✓ | ✓ |
| 04 | artillery | ✓ | ✓ | ✓ |
| 05 | camo = an object under camouflage, whatever it is (ICV, tank, launcher, …) | ✓ | ✓ | ✓ |
| 06 | radome | ✓ | ✓ | — |
| 07 | ballistic (ballistic / anti-ship / cruise missiles, some MLRS types in HR) | ✓ | ✓ | — |
| 08 | aerial = **aircraft** | ✓ | ✓ | test only |
| 09 | Delete region (not an object) | — | — | — |
| 10 | concealment | — | ✓ (not trained) | ✓ (→ camo) |
| 11 | HR: structures (→ `structure`, not trained) | ✓ | — | — |

## 3. UP42 (HR and LR): label class, then Parent-11

**Label class** (`labels_detailed` col 8), set by the dataset preparer (`up42_complete/doc/class_mapping.json`), in this order:
1. Functionality = Support → vehicle (camo if PC05).
2. PC05 → camo.
3. The fine label's entry in the `canonical` table (e.g. `HQ9` → missile, `RadarSystem` → radar), else the PC.

In practice, radar and missile fine labels drawn with PC00 come out as **vehicle** in both domains, e.g. `RadarSystem` HR 100, LR 38 (table C, PC00).
Then the researcher's 2026-11-23 changes (`/sfs/data/lowres_poc/README.md`):

- **Dropped** (not in the labels at all):
  - HR `Segment` 1,218 and `Shadow` 494 (no PC);
  - HR `CamoShed` 469 and `InflatableTent` 15;
  - 67 HR PC05 boxes grouped with a non-camo object.
- **HR PC11 → `structure`** (135; hangars / aircraft shelters / SAM shelters / ECM / depot).
- **Relabels** (col 8):
  - tank → vehicle: MilitaryEnggVeh, MEV, ABLV, ArmoredRecoveryVeh, Type84ARV, WZ551;
  - tank → spa: PLZ07, PLZ05, ZBL08;
  - tank → missile: PZH10;
  - arty → spa: PCL181, PCL161, M109A5, K9;
  - arty → missile: LD2000;
  - arty → camo: FB10A;
  - arty → vehicle: CTL181AMS;
  - ballistic → missile only in `labels_simple`.

**Trained class** = Parent-11 (`/sfs/stage2/14_PARENT11_ONEOFF_INSTANCE_REMAPPING_20261126.md`, code `EXP-2026-11-26-02/code/remap.py primary()`). The first rule that matches wins.

| rule | condition | → trained | UP42 HR | UP42 LR |
|---|---|---|--:|--:|
| R1 | label PC is camo (PC05) | camo | 4,307 | 3,390 |
| R2 | PC01 radar with fine label EWS | vehicle | 79 | 75 |
| R3 | fine label ICV | vehicle | 406 | 1,461 |
| R4 | missile or ballistic, Functionality Launcher/Transporter/Transloader **and** Is_Empty(ML) = No | missile | 1,205 | 885 |
| R5 | any other missile / ballistic (empty, support, blank Functionality, …) | vehicle | 755 | 347 |
| R6 | logistic, or fine label Logistics / LargeContainer | vehicle | 2,386 | 2,275 |
| R7 | spa | tank | 134 | 614 |
| R8 | anything else | label class unchanged (radome, concealment and structure are then not trained) | 25,153 | 26,547 |

(Counts are annotated objects, including the few later dropped by Delete or scene exclusion.)

- P_Camo = Yes on a non-PC05 object does **not** make it camo. It trains as its own class (researcher 2026-11-26).
- **R5 matters for missile recall:** 755 HR + 347 LR missile-family objects train as *vehicle*. On CartoSat, v7 rule A applies the same R5, so CartoSat missile truth follows the same definition.

## 4. CartoSat (cartosat_v7 train, 9 scenes): label class, then the 8 classes

**Label class** (`class_10`, 10 classes) = `/sfs/data/lowres_poc/code/build_cartosat_test.py map_class()`, first match wins:

| step | condition | → class_10 | train objects |
|---|---|---|--:|
| Support | Functionality = Support | military-support-vehicle (PC set to 00) | 4 |
| PC05 | Parent Class 05 | camo (every fine label) | 51 |
| Camo/Concealment | fine label Camo or Concealment | camo | 25 |
| Logistics length | fine label Logistics | logistic if long side < 10.5 m, else military-support-vehicle | 139 / 10 |
| EWS | fine label EWS | military-support-vehicle | 0 |
| PCL161/181 | fine label PCL161 / PCL181 | tank | 0 |
| LD2000 | fine label LD2000 | missile | 0 |
| arty list | K9, Type59AA, AAGun, ArtillerySystem | arty | 19 |
| fine-label table | UP42 `canonical` table (same table as UP42) | its category | 2,120 |
| PC fallback | fine label not in that table | the PC's category | 2 |
| empty transporter | missile/ballistic Transporter/Transloader with Is_Empty = Yes | military-support-vehicle | 1 |

Then the **cartosat_v7 rules** (researcher 2026-12-07, `/sfs/data/lowres_poc/cartosat_v7/rules_applied.tsv`):

| rule | effect | train objects |
|---|---|--:|
| A (= Parent-11 R5) | missile that is not a loaded launcher-family object → military-support-vehicle | 0 in train (22 in test) |
| B (= Parent-11 R3) | ICV → military-support-vehicle | 29 |
| C | camo-net boxes over a labelled object removed (the object under the net keeps its own box) | removed, not counted |
| D | Support with Parent Class 05 → camo (Support rule except camo) | 7 |

**Trained class** (`EXP-2026-12-07-02 variants.TRAIN8`; `labels_train8/`):
- military-support-vehicle → vehicle;
- logistic → vehicle;
- smallvehicle, camo, missile, tank, radar, arty, aerial → themselves;
- radome and structure → not trained (none in the 9 train scenes).

So CartoSat camo = PC05 (every fine label) + Camo + Concealment, which is wider than UP42 camo (PC05 only).

## 5. Aircraft (`aerial`, index 7)

- Since v4, Parent Class 08 is trained as `aerial` in UP42 HR and LR. **Every PC08 object becomes aerial**, with no exceptions and no rules.
- In training: UP42 HR 208 + LR 475 = **683**.
- **CartoSat train has no aircraft.** The test set has 42 scored: FighterAircraft 18, Heptr 10, JH7 8, J11 4, Airplane 2, UAV 1. So `aerial` on CartoSat is learned from UP42 alone.
- Aircraft infrastructure is **not** aircraft: HR PC11 hangars and hardened aircraft shelters are `structure`, which is not trained.
- Evaluation: aerial is scored per class but left out of MICRO7 / MACRO7.
- Full list of aircraft fine labels per source: table C, PC 08.

## 6. UP42 vs CartoSat — same object, same class?

| object | UP42 | CartoSat | same? |
|---|---|---|---|
| Object under camouflage (PC05) | camo (R1) | camo (PC05 step) | ✓ |
| Fine label `Camo` | camo (PC05) | camo | ✓ |
| **`Concealment`** | **PC10 concealment — not trained (LR 483)** | **camo** (train 25 + test 75) | ✗ the only policy difference |
| ICV | vehicle (R3) | vehicle (v7 B) | ✓ |
| Loaded launcher (missile / ballistic, Launcher/Transporter/Transloader, Is_Empty = No) | missile (R4) | missile | ✓ |
| Empty / support / other missile-family | vehicle (R5) | vehicle (empty-transporter step, v7 A, Support) | ✓ |
| EWS | vehicle (R2) | vehicle (EWS step) | ✓ |
| Logistics | vehicle (R6) | vehicle (logistic or military-support-vehicle, both → vehicle) | ✓ |
| SPA, PCL161/181, PLZ07/05, M109A5 | tank (relabel → spa, R7) | tank (PCL step / table) | ✓ |
| **K9** | tank (relabel arty → spa, R7; LR 21) | **arty** (arty step) | ✗ but there is no K9 in CartoSat train or test |
| LD2000 | missile → vehicle in practice (all 61 UP42 LD2000 fail R4) | missile (then rule A) | ✓ (none in CartoSat) |
| Radar / missile fine label with Support | vehicle | vehicle (camo if PC05, v7 D) | ✓ |
| Radar / missile fine label drawn under PC00 | vehicle (label class) | follows the fine-label table | different path; CartoSat train has none |
| Aircraft (PC08) | aerial | aerial | ✓ |
| Radome (PC06) | not trained | not trained | ✓ |

Where the counts differ, the cause is the attributes, not the rule. For example:
- UP42 HR HQ9 under PC02: 237 missile (loaded) vs 124 vehicle (R5).
- CartoSat train has HQ9 missile 11 and vehicle 1 (empty transporter).

## 7. Tables

How to read: table A = class totals; table B = Parent Class × trained class; table C = every fine label of every Parent Class, per source.

### A. Objects per trained class and source

UP42 and CartoSat train: objects that enter training (scene used, centre outside Delete). CartoSat test: scored objects (outside Delete), not trained.

| trained class (index) | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|--:|--:|--:|--:|
| vehicle (0) | 18,524 | 20,104 | 1,421 | 2,887 |
| smallvehicle (1) | 8,064 | 6,906 | 468 | 2,044 |
| camo (2) | 4,307 | 3,376 | 83 | 174 |
| missile (3) | 1,204 | 876 | 11 | 29 |
| tank (4) | 250 | 1,574 | 104 | 83 |
| radar (5) | 960 | 696 | 3 | 22 |
| arty (6) | 163 | 840 | 19 | 6 |
| aerial (7) | 208 | 475 | 0 | 42 |
| **total** | **33,680** | **34,847** | **2,109** | **5,287** |
| not trained | radome 136, structure 135 | concealment 483, radome 126 | — | — |

Annotated objects in total (before Delete / scene exclusion): UP42 HR 34,425, UP42 LR 35,594, CartoSat train 2,407, CartoSat test 5,900.

### B. Parent Class → trained class, per source

Cell = objects in training (CartoSat test: scored). ✗ = annotated but not trained.

**UP42 HR**

| PC | vehicle | smallvehicle | camo | missile | tank | radar | arty | aerial | ✗ radome | ✗ structure |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 00 vehicle | 17188 | 8064 |  |  |  |  |  |  |  |  |
| 01 radar | 79 |  |  |  |  | 960 |  |  |  |  |
| 02 missile | 604 |  |  | 1033 |  |  |  |  |  |  |
| 03 tank | 498 |  |  |  | 165 |  |  |  |  |  |
| 04 artillery | 47 |  | 2 |  | 85 |  | 163 |  |  |  |
| 05 camo (camouflaged object) |  |  | 4305 |  |  |  |  |  |  |  |
| 06 radome |  |  |  |  |  |  |  |  | 136 |  |
| 07 ballistic | 108 |  |  | 171 |  |  |  |  |  |  |
| 08 aerial (aircraft) |  |  |  |  |  |  |  | 208 |  |  |
| 11 UP42 HR: structure / CartoSat: unused |  |  |  |  |  |  |  |  |  | 135 |

**UP42 LR**

| PC | vehicle | smallvehicle | camo | missile | tank | radar | arty | aerial | ✗ concealment | ✗ radome |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 00 vehicle | 18183 | 6906 |  |  |  |  |  |  |  |  |
| 01 radar | 75 |  |  |  |  | 696 |  |  |  |  |
| 02 missile | 323 |  |  | 848 |  |  |  |  |  |  |
| 03 tank | 1497 |  |  |  | 1218 |  |  |  |  |  |
| 04 artillery | 21 |  |  |  | 355 |  | 840 |  |  |  |
| 05 camo (camouflaged object) |  |  | 3376 |  |  |  |  |  |  |  |
| 06 radome |  |  |  |  |  |  |  |  |  | 126 |
| 07 ballistic | 5 |  |  | 28 |  |  |  |  |  |  |
| 08 aerial (aircraft) |  |  |  |  |  |  |  | 475 |  |  |
| 10 concealment |  |  |  |  |  |  |  |  | 483 |  |
| ? XML shape not found |  |  |  |  | 1 |  |  |  |  |  |

**CartoSat train**

| PC | vehicle | smallvehicle | camo | missile | tank | radar | arty | aerial |
|---|--:|--:|--:|--:|--:|--:|--:|--:|
| 00 vehicle | 1391 | 468 | 7 |  |  |  |  |  |
| 01 radar |  |  |  |  |  | 3 |  |  |
| 02 missile | 1 |  |  | 11 |  |  |  |  |
| 03 tank | 29 |  |  |  | 104 |  |  |  |
| 04 artillery |  |  |  |  |  |  | 19 |  |
| 05 camo (camouflaged object) |  |  | 51 |  |  |  |  |  |
| 10 concealment |  |  | 25 |  |  |  |  |  |

**CartoSat test**

| PC | vehicle | smallvehicle | camo | missile | tank | radar | arty | aerial |
|---|--:|--:|--:|--:|--:|--:|--:|--:|
| 00 vehicle | 2761 | 2044 | 10 |  |  |  |  |  |
| 01 radar | 4 |  |  |  |  | 22 |  |  |
| 02 missile | 23 |  |  | 29 |  |  |  |  |
| 03 tank | 99 |  |  |  | 83 |  |  |  |
| 04 artillery |  |  |  |  |  |  | 6 |  |
| 05 camo (camouflaged object) |  |  | 89 |  |  |  |  |  |
| 08 aerial (aircraft) |  |  |  |  |  |  |  | 42 |
| 10 concealment |  |  | 75 |  |  |  |  |  |

### C. Every Parent Class, every fine label

Cell: `label class→`**trained class** N/M `rule`. N = objects in training (CartoSat test: scored); M = annotated, shown when different
(Delete regions, the 51 zero-annotation UP42 scenes and the UP42 LR train scenes coarser than 0.80 m are not trained). 
UP42 rules R1–R8 = Parent-11 (§3); CartoSat tags = package mapping step / v7 rule (§4). Rows sorted by total count.

#### PC 00 — vehicle

Objects: UP42 HR 25,712, UP42 LR 25,198, CartoSat train 2,164, CartoSat test 5,427.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| TransportVehicle | **vehicle** 5164/5224 `R8` | **vehicle** 13527/13575 `R8` | military-support-vehicle→**vehicle** 1124/1255 `fine-label table` | military-support-vehicle→**vehicle** 1669/1810 `fine-label table` |
| SmallVehicle | **smallvehicle** 8064/8442 `R8` | **smallvehicle** 6906/6922 `R8` | **smallvehicle** 468/552 `fine-label table` | **smallvehicle** 2044/2493 `fine-label table` |
| MilitaryTransportVeh | **vehicle** 5966/5975 `R8` |  |  |  |
| Logistics | logistic→**vehicle** 2378/2385 `R6` · **vehicle** 1 `R6` | logistic→**vehicle** 2261/2272 `R6` · **vehicle** 3 `R6` | logistic→**vehicle** 136/139 `Logistics length` · military-support-vehicle→**vehicle** 8/10 `Logistics length` | logistic→**vehicle** 304/323 `Logistics length` · military-support-vehicle→**vehicle** 19 `Logistics length` |
| LTV | **vehicle** 858 `R8` | **vehicle** 979/1008 `R8` | military-support-vehicle→**vehicle** 35 `fine-label table` | military-support-vehicle→**vehicle** 169 `fine-label table` |
| EngineeringVehicle | **vehicle** 497/502 `R8` | **vehicle** 1052/1054 `R8` | military-support-vehicle→**vehicle** 76/154 `fine-label table` | military-support-vehicle→**vehicle** 119/122 `fine-label table` |
| Trailer | **vehicle** 558 `R8` | **vehicle** 177 `R8` | military-support-vehicle→**vehicle** 5 `fine-label table` | military-support-vehicle→**vehicle** 30 `fine-label table` |
| MilitaryTransportVehicle |  |  |  | military-support-vehicle→**vehicle** 421 `PC fallback` |
| TankTPTR | **vehicle** 261 `R8` | **vehicle** 57 `R8` | military-support-vehicle→**vehicle** 1 `fine-label table` | military-support-vehicle→**vehicle** 21 `fine-label table` |
| DFMSSquadVeh | **vehicle** 224 `R8` |  |  |  |
| RadarSystem | **vehicle** 100 `R8` | **vehicle** 38 `R8` |  | military-support-vehicle→**vehicle** 2 `Support` |
| Crane | **vehicle** 134/135 `R8` |  |  |  |
| HeavyEquipmentTransporter | **vehicle** 127 `R8` |  |  |  |
| CrawlerExcavator | **vehicle** 116 `R8` |  |  |  |
| Bus | **vehicle** 102 `R8` |  |  |  |
| Frontloader | **vehicle** 98 `R8` |  |  |  |
| HQ9 | **vehicle** 37 `R8` | **vehicle** 20 `R8` | **camo** 4 `v7 D` · military-support-vehicle→**vehicle** 2 `Support` | military-support-vehicle→**vehicle** 2 `Support` |
| TWS312 | **vehicle** 44 `R8` |  | **camo** 3 `v7 D` · military-support-vehicle→**vehicle** 2 `Support` | military-support-vehicle→**vehicle** 2 `Support` |
| 40VSMUMM | **vehicle** 25 `R8` | **vehicle** 24 `R8` |  |  |
| BAZ64022 | **vehicle** 47 `R8` |  |  |  |
| CivlianCargoTPTR | **vehicle** 47 `R8` |  |  |  |
| GroundPowerUnit | **vehicle** 44 `R8` |  |  |  |
| DumpTruck | **vehicle** 44 `R8` |  |  |  |
| OilTanker | **vehicle** 36 `R8` |  |  |  |
| HT233 | **vehicle** 26 `R8` | **vehicle** 6 `R8` |  | **camo** 1 `v7 D` |
| RefuellingTruck | **vehicle** 28 `R8` |  |  |  |
| Kamaz63501 | **vehicle** 21 `R8` |  |  |  |
| MilTPTR | **vehicle** 14 `R8` |  |  |  |
| LX15 | **vehicle** 12 `R8` | **vehicle** 2 `R8` |  |  |
| HQ6 |  | **vehicle** 12 `R8` |  |  |
| Type780 | **vehicle** 9 `R8` | **vehicle** 1 `R8` |  | military-support-vehicle→**vehicle** 2 `Support` |
| GQL111 | **vehicle** 12 `R8` |  |  |  |
| KrAZ260V | **vehicle** 12 `R8` |  |  |  |
| HQ9C2 | **vehicle** 11 `R8` |  |  |  |
| MAZ7910 | **vehicle** 10 `R8` |  |  |  |
| Type610A | **vehicle** 9 `R8` |  |  |  |
| Camo |  |  |  | **camo** 9 `Camo/Concealment` |
| SJ231 | **vehicle** 9 `R8` |  |  |  |
| HQ22 | **vehicle** 7 `R8` |  |  |  |
| MLRS | **vehicle** 2 `R8` | **vehicle** 5 `R8` |  |  |
| MAZ543 | **vehicle** 6 `R8` |  |  |  |
| JY27A | **vehicle** 5 `R8` | **vehicle** 1 `R8` |  |  |
| REBS | **vehicle** 4 `R8` |  | military-support-vehicle→**vehicle** 2 `PC fallback` |  |
| MissileSystem |  | **vehicle** 2/5 `R8` |  |  |
| Ambulance | **vehicle** 5 `R8` |  |  |  |
| HQ12 | **vehicle** 3 `R8` | **vehicle** 2 `R8` |  |  |
| 64N6BigBird | **vehicle** 4 `R8` |  |  |  |
| MZKT7930 | **vehicle** 4 `R8` |  |  |  |
| EWS | **vehicle** 2 `R8` | **vehicle** 1 `R8` |  | military-support-vehicle→**vehicle** 1 `Support` |
| FireTender | **vehicle** 4 `R8` |  |  |  |
| S300 | **vehicle** 4 `R8` |  |  |  |
| ChineseBillBoard | **vehicle** 3 `R8` |  |  |  |
| JYL1 | **vehicle** 3 `R8` |  |  |  |
| BullDozer | **vehicle** 3 `R8` |  |  |  |
| YLC8E | **vehicle** 3 `R8` |  |  |  |
| Type408Z1A​ | **vehicle** 3 `R8` |  |  |  |
| YLC2V | **vehicle** 2 `R8` | **vehicle** 1 `R8` |  |  |
| HQ16C2 | **vehicle** 3 `R8` |  |  |  |
| LD2000 | **vehicle** 3 `R8` |  |  |  |
| ConcreteBoom | **vehicle** 3 `R8` |  |  |  |
| FlapLidMVC | **vehicle** 1 `R8` | **vehicle** 1 `R8` |  |  |
| YLC6 |  | **vehicle** 2 `R8` |  |  |
| ArmouredGuardPost | **vehicle** 2 `R8` |  |  |  |
| TinShieldMVC |  | **vehicle** 2 `R8` |  |  |
| TallKing |  | **vehicle** 2 `R8` |  |  |
| HQ16 | **vehicle** 2 `R8` |  |  |  |
| IBIS150 | **vehicle** 2 `R8` |  |  |  |
| CTL181A | **vehicle** 2 `R8` |  |  |  |
| REL3 | **vehicle** 2 `R8` |  |  |  |
| SLC6 | **vehicle** 2 `R8` |  |  |  |
| 96L6ECheeseBoard |  | **vehicle** 1 `R8` |  |  |
| MPDR45 | **vehicle** 1 `R8` |  |  |  |
| TinShieldMast |  | **vehicle** 1 `R8` |  |  |
| CSZ181 | **vehicle** 1 `R8` |  |  |  |
| HN503 | **vehicle** 1 `R8` |  |  |  |
| FlapLidMast |  | **vehicle** 1 `R8` |  |  |
| Pontoon | **vehicle** 1 `R8` |  |  |  |
| HQ20 |  | **vehicle** 1 `R8` |  |  |
| TPS77 | **vehicle** 1 `R8` |  |  |  |
| HQ6AcqRadar | **vehicle** 1 `R8` |  |  |  |
| H200 | **vehicle** 1 `R8` |  |  |  |
| YLC2A | **vehicle** 1 `R8` |  |  |  |
| YLC8B | **vehicle** 1 `R8` |  |  |  |
| Comms | **vehicle** 1 `R8` |  |  |  |
| JY27WideMat |  | **vehicle** 1 `R8` |  |  |
| 702D | **vehicle** 1 `R8` |  |  |  |
| JY9Mast | **vehicle** 1 `R8` |  |  |  |
| SLC2E | **vehicle** 1 `R8` |  |  |  |
| TG680 | **vehicle** 1 `R8` |  |  |  |
| Type305A | **vehicle** 1 `R8` |  |  |  |
| RLMM | **vehicle** 1 `R8` |  |  |  |
| LX10 | **vehicle** 1 `R8` |  |  |  |
| SLR66 | **vehicle** 1 `R8` |  |  |  |

#### PC 01 — radar

Objects: UP42 HR 1,039, UP42 LR 777, CartoSat train 3, CartoSat test 26.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| RadarSystem | **radar** 119 `R8` | **radar** 375 `R8` | **radar** 2 `fine-label table` | **radar** 11 `fine-label table` |
| EWS | radar→**vehicle** 79 `R2` | radar→**vehicle** 75 `R2` |  | military-support-vehicle→**vehicle** 4 `EWS` |
| HT233 | **radar** 68 `R8` | **radar** 52/54 `R8` | **radar** 1 `fine-label table` | **radar** 3 `fine-label table` |
| H200 | **radar** 36 `R8` | **radar** 34/35 `R8` |  | **radar** 2 `fine-label table` |
| LX15 | **radar** 57 `R8` | **radar** 11 `R8` |  | **radar** 1 `fine-label table` |
| FlapLidMVC | **radar** 24 `R8` | **radar** 22 `R8` |  |  |
| Type780 | **radar** 24 `R8` | **radar** 18 `R8` |  | **radar** 2 `fine-label table` |
| TG680 | **radar** 31 `R8` | **radar** 8 `R8` |  |  |
| 96L6ECheeseBoard | **radar** 20 `R8` | **radar** 17 `R8` |  |  |
| JY27A | **radar** 23 `R8` | **radar** 14 `R8` |  |  |
| JLG43D | **radar** 23 `R8` | **radar** 7 `R8` |  |  |
| YLC2V | **radar** 19 `R8` | **radar** 11 `R8` |  |  |
| IBIS150 | **radar** 25 `R8` | **radar** 2 `R8` |  |  |
| SJ231 | **radar** 25 `R8` | **radar** 2 `R8` |  |  |
| JY11B | **radar** 24 `R8` | **radar** 2 `R8` |  |  |
| ChineseBillBoard | **radar** 26 `R8` |  |  |  |
| SatComms | **radar** 24 `R8` |  |  |  |
| REL3 | **radar** 15 `R8` | **radar** 8 `R8` |  |  |
| Type408Z1A​ | **radar** 22 `R8` |  |  |  |
| YLC8E | **radar** 19 `R8` | **radar** 1 `R8` |  |  |
| Type305A | **radar** 10 `R8` | **radar** 6/7 `R8` |  | **radar** 1 `fine-label table` |
| JY9F | **radar** 17 `R8` |  |  |  |
| YLC6 | **radar** 15 `R8` | **radar** 2 `R8` |  |  |
| LX10 | **radar** 14 `R8` | **radar** 2 `R8` |  |  |
| 64N6BigBird | **radar** 7 `R8` | **radar** 8 `R8` |  |  |
| HeightFinder | **radar** 15 `R8` |  |  |  |
| DWL002 | **radar** 15 `R8` |  |  |  |
| YLC4 | **radar** 8 `R8` | **radar** 6 `R8` |  |  |
| 3DCommander | **radar** 13 `R8` |  |  |  |
| YLC8B | **radar** 8 `R8` | **radar** 5 `R8` |  |  |
| JY9 | **radar** 12 `R8` |  |  |  |
| JY27WideMat | **radar** 1 `R8` | **radar** 9 `R8` |  | **radar** 1 `fine-label table` |
| TinShieldMVC | **radar** 7 `R8` | **radar** 4 `R8` |  |  |
| FlapLidMast | **radar** 3 `R8` | **radar** 8 `R8` |  |  |
| Type408E | **radar** 10 `R8` |  |  |  |
| RadioRelayStation | **radar** 9 `R8` |  |  |  |
| Type610A | **radar** 9 `R8` |  |  |  |
| FanSong | **radar** 3 `R8` | **radar** 6 `R8` |  |  |
| Type305B | **radar** 9 `R8` |  |  |  |
| Comms | **radar** 9 `R8` |  |  |  |
| JYL1 | **radar** 8 `R8` |  |  |  |
| BarLock |  | **radar** 8 `R8` |  |  |
| H200MVC | **radar** 8 `R8` |  |  |  |
| 76N6ClamShell | **radar** 3 `R8` | **radar** 4 `R8` |  |  |
| Type610B | **radar** 7 `R8` |  |  |  |
| REL1 | **radar** 1 `R8` | **radar** 5 `R8` |  |  |
| HN503 | **radar** 6 `R8` |  |  |  |
| A8-TG680 | **radar** 6 `R8` |  |  |  |
| YLC18 | **radar** 2 `R8` | **radar** 4 `R8` |  |  |
| FalcoPlus |  | **radar** 5 `R8` |  | **radar** 1 `PC fallback` |
| TPS77 | **radar** 5 `R8` |  |  |  |
| HGR106 | **radar** 5 `R8` |  |  |  |
| RCQ79 | **radar** 5 `R8` |  |  |  |
| CSZ181 | **radar** 5 `R8` |  |  |  |
| CheeseBoardMast | **radar** 5 `R8` |  |  |  |
| EWVehicleTypeB | **radar** 5 `R8` |  |  |  |
| EWVehicleTypeD | **radar** 5 `R8` |  |  |  |
| TS504 | **radar** 4 `R8` |  |  |  |
| REL4 | **radar** 2 `R8` | **radar** 2 `R8` |  |  |
| 843A | **radar** 4 `R8` |  |  |  |
| TinShieldMast | **radar** 1 `R8` | **radar** 3 `R8` |  |  |
| HQ6EngagementRadar | **radar** 4 `R8` |  |  |  |
| HQ6AcqRadar | **radar** 4 `R8` |  |  |  |
| JY27MVC | **radar** 4 `R8` |  |  |  |
| 1L13 |  | **radar** 3 `R8` |  |  |
| SLR66 | **radar** 3 `R8` |  |  |  |
| SpoonRest |  | **radar** 3 `R8` |  |  |
| Giraffe | **radar** 1 `R8` | **radar** 2 `R8` |  |  |
| Type120 |  | **radar** 1/3 `R8` |  |  |
| YLC2E |  | **radar** 3 `R8` |  |  |
| PRV16ThinSkin |  | **radar** 3 `R8` |  |  |
| YLC12 | **radar** 3 `R8` |  |  |  |
| SLC7 | **radar** 3 `R8` |  |  |  |
| Type104 | **radar** 2 `R8` |  |  |  |
| Skyguard | **radar** 2 `R8` |  |  |  |
| JY9WallEye |  | **radar** 2 `R8` |  |  |
| Type208 | **radar** 2 `R8` |  |  |  |
| CandleLight | **radar** 2 `R8` |  |  |  |
| 702D | **radar** 1 `R8` | **radar** 1 `R8` |  |  |
| YLC2A | **radar** 2 `R8` |  |  |  |
| JY8 |  | **radar** 2 `R8` |  |  |
| JY9Mast | **radar** 2 `R8` |  |  |  |
| JY27V | **radar** 2 `R8` |  |  |  |
| LDJP3D | **radar** 2 `R8` |  |  |  |
| 1L117 | **radar** 2 `R8` |  |  |  |
| YLC8 | **radar** 1 `R8` |  |  |  |
| Type408C | **radar** 1 `R8` |  |  |  |
| MPDR45 | **radar** 1 `R8` |  |  |  |
| 1S91 |  | **radar** 1 `R8` |  |  |
| HQ7SearchCommand | **radar** 1 `R8` |  |  |  |
| LowBlow | **radar** 1 `R8` |  |  |  |
| CHL906 | **radar** 1 `R8` |  |  |  |
| YLC2 | **radar** 1 `R8` |  |  |  |
| 9V914 | **radar** 1 `R8` |  |  |  |
| SLC2E | **radar** 1 `R8` |  |  |  |
| TallKing |  | **radar** 1 `R8` |  |  |
| SquatEye |  | **radar** 1 `R8` |  |  |
| Parol |  | **radar** 1 `R8` |  |  |
| SLC6 | **radar** 1 `R8` |  |  |  |
| JY11 |  | **radar** 1 `R8` |  |  |
| TPS43J | **radar** 1 `R8` |  |  |  |
| LDJPG600 | **radar** 1 `R8` |  |  |  |
| RLMM | **radar** 1 `R8` |  |  |  |
| YLC16 | **radar** 1 `R8` |  |  |  |

#### PC 02 — missile

Objects: UP42 HR 1,637, UP42 LR 1,180, CartoSat train 12, CartoSat test 52.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| HQ9 | **missile** 237 `R4` · missile→**vehicle** 124 `R5` | **missile** 196/199 `R4` · missile→**vehicle** 20 `R5` | **missile** 11 `fine-label table` · military-support-vehicle→**vehicle** 1 `empty transporter` | **missile** 16 `fine-label table` · military-support-vehicle→**vehicle** 8 `v7 A` · military-support-vehicle→**vehicle** 1 `empty transporter` |
| HQ12 | **missile** 118 `R4` · missile→**vehicle** 102 `R5` | **missile** 61 `R4` · missile→**vehicle** 41 `R5` |  | **missile** 6 `fine-label table` |
| MissileSystem | missile→**vehicle** 29 `R5` · **missile** 19 `R4` | **missile** 176/182 `R4` · missile→**vehicle** 72 `R5` |  | military-support-vehicle→**vehicle** 7 `v7 A` |
| HQ16 | **missile** 139 `R4` · missile→**vehicle** 93 `R5` | **missile** 27 `R4` |  | military-support-vehicle→**vehicle** 2 `v7 A` |
| HQ22 | **missile** 111 `R4` · missile→**vehicle** 72 `R5` | **missile** 50 `R4` · missile→**vehicle** 8 `R5` |  | **missile** 5 `fine-label table` · military-support-vehicle→**vehicle** 4 `v7 A` |
| S300 | missile→**vehicle** 64 `R5` · **missile** 35 `R4` | **missile** 134 `R4` · missile→**vehicle** 14 `R5` |  |  |
| MLRS | **missile** 33 `R4` · missile→**vehicle** 16 `R5` | missile→**vehicle** 107 `R5` · **missile** 71 `R4` |  | military-support-vehicle→**vehicle** 1 `v7 A` |
| HQ6 | **missile** 77 `R4` · missile→**vehicle** 2 `R5` | **missile** 48 `R4` · missile→**vehicle** 12 `R5` |  |  |
| S300PT | **missile** 104 `R4` · missile→**vehicle** 7 `R5` | **missile** 14 `R4` |  |  |
| HQ2 | missile→**vehicle** 11 `R5` · **missile** 2 `R4` | missile→**vehicle** 39 `R5` · **missile** 25 `R4` |  |  |
| S75 | **missile** 31 `R4` · missile→**vehicle** 22 `R5` | **missile** 4 `R4` · missile→**vehicle** 1 `R5` |  |  |
| PHL03 | **missile** 38 `R4` · missile→**vehicle** 7 `R5` |  |  |  |
| HQ20 | missile→**vehicle** 21 `R5` · **missile** 20 `R4` | **missile** 4 `R4` |  |  |
| S300SP | **missile** 18 `R4` · missile→**vehicle** 9 `R5` |  |  |  |
| SPADA | **missile** 3 `R4` | **missile** 11 `R4` |  | **missile** 2 `PC fallback` |
| DFMengshiATGM | missile→**vehicle** 16 `R5` |  |  |  |
| HQ11 | **missile** 2 `R4` | **missile** 10 `R4` · missile→**vehicle** 3 `R5` |  |  |
| HQ19 | missile→**vehicle** 7 `R5` · **missile** 5 `R4` |  |  |  |
| PHL16 | **missile** 12 `R4` |  |  |  |
| S400 |  | **missile** 8 `R4` · missile→**vehicle** 1 `R5` |  |  |
| HQ17 | **missile** 9 `R4` |  |  |  |
| HQ9C | **missile** 5 `R4` · missile→**vehicle** 1 `R5` |  |  |  |
| HQ6A |  | **missile** 3 `R4` · missile→**vehicle** 3 `R5` |  |  |
| S300V | **missile** 5 `R4` |  |  |  |
| HQ7 | **missile** 2 `R4` | **missile** 2 `R4` |  |  |
| PHL81 | **missile** 4 `R4` |  |  |  |
| PAC |  | **missile** 3 `R4` |  |  |
| TransportVehicle |  | **vehicle** 2 `R8` |  |  |
| CM401 | **missile** 1 `R4` |  |  |  |
| WeishiMLRS | **missile** 1 `R4` |  |  |  |
| SA6 |  | **missile** 1 `R4` |  |  |
| CSDCS | **missile** 1 `R4` |  |  |  |
| 22T6EChargingMachine | missile→**vehicle** 1 `R5` |  |  |  |
| A100 | **missile** 1 `R4` |  |  |  |

#### PC 03 — tank

Objects: UP42 HR 669, UP42 LR 2,715, CartoSat train 133, CartoSat test 182.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| ICV | tank→**vehicle** 406 `R3` | tank→**vehicle** 1461 `R3` | military-support-vehicle→**vehicle** 29 `v7 B` | military-support-vehicle→**vehicle** 99 `v7 B` |
| Tank | **tank** 57/63 `R8` | **tank** 951 `R8` | **tank** 104 `fine-label table` | **tank** 52 `fine-label table` |
| SPATracked | spa→**tank** 11 `R7` | spa→**tank** 258 `R7` |  | **tank** 31 `fine-label table` |
| MilitaryEnggVeh | **vehicle** 58 `R8` |  |  |  |
| ABLV | **vehicle** 6 `R8` | **vehicle** 25 `R8` |  |  |
| PLZ07 | spa→**tank** 30 `R7` |  |  |  |
| Type15 | **tank** 21 `R8` |  |  |  |
| WZ551 | **vehicle** 19 `R8` |  |  |  |
| MEV |  | **vehicle** 11 `R8` |  |  |
| LightTank |  | **tank** 9 `R8` |  |  |
| T55MBT | **tank** 6 `R8` |  |  |  |
| VT4 | **tank** 6 `R8` |  |  |  |
| SakbC2 | **tank** 6 `R8` |  |  |  |
| PLZ05 | spa→**tank** 5 `R7` |  |  |  |
| PZH10 | missile→**vehicle** 5 `R5` |  |  |  |
| ZBD04 | **tank** 4 `R8` |  |  |  |
| M113 | **tank** 4 `R8` |  |  |  |
| ZBL08 | spa→**tank** 3 `R7` |  |  |  |
| ArmoredRecoveryVeh | **vehicle** 3 `R8` |  |  |  |
| ZZH09 | **tank** 2 `R8` |  |  |  |
| Alqaswa | **tank** 2 `R8` |  |  |  |
| Type84ARV | **vehicle** 1 `R8` |  |  |  |
| MohafizLAV | **tank** 1 `R8` |  |  |  |
| M117ASV | **tank** 1 `R8` |  |  |  |
| Mohafiz04 | **tank** 1 `R8` |  |  |  |
| Alhadeed | **tank** 1 `R8` |  |  |  |
| Type96MBT | **tank** 1 `R8` |  |  |  |
| Type59MBT | **tank** 1 `R8` |  |  |  |
| VN2 | **tank** 1 `R8` |  |  |  |
| Type05AFV | **tank** 1 `R8` |  |  |  |

#### PC 04 — artillery

Objects: UP42 HR 297, UP42 LR 1,216, CartoSat train 19, CartoSat test 6.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| ArtillerySystem | **arty** 37 `R8` | **arty** 668 `R8` | **arty** 19 `arty list` | **arty** 3 `arty list` |
| SPAWheeled |  | spa→**tank** 253 `R7` |  |  |
| PCL181 | spa→**tank** 78 `R7` | spa→**tank** 57 `R7` |  |  |
| AAGun | **arty** 43 `R8` | **arty** 72 `R8` |  | **arty** 3 `arty list` |
| Type59AA |  | **arty** 100 `R8` |  |  |
| PG99 | **arty** 81 `R8` |  |  |  |
| LD2000 | missile→**vehicle** 37 `R5` | missile→**vehicle** 21 `R5` |  |  |
| PCL161 |  | spa→**tank** 24 `R7` |  |  |
| K9 |  | spa→**tank** 21 `R7` |  |  |
| CTL181AMS | **vehicle** 10 `R8` |  |  |  |
| M109A5 | spa→**tank** 7 `R7` |  |  |  |
| FB10A | **camo** 2 `R1` |  |  |  |
| Oerlikon | **arty** 1 `R8` |  |  |  |
| 120MobileMortar | **arty** 1 `R8` |  |  |  |

#### PC 05 — camo (camouflaged object)

Objects: UP42 HR 4,305, UP42 LR 3,390, CartoSat train 51, CartoSat test 89.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| Camo | **camo** 1453 `R1` | **camo** 1137/1151 `R1` | **camo** 14 `PC05` | **camo** 54 `PC05` |
| ICV | **camo** 363 `R1` | **camo** 1182 `R1` |  | **camo** 2 `PC05` |
| MilitaryTransportVeh | **camo** 860 `R1` |  |  |  |
| TransportVehicle | **camo** 164 `R1` | **camo** 318 `R1` | **camo** 14 `PC05` | **camo** 18 `PC05` |
| Tank | **camo** 71 `R1` | **camo** 424 `R1` |  | **camo** 13 `PC05` |
| CamoDugout | **camo** 465 `R1` |  |  |  |
| SPATracked | **camo** 24 `R1` | **camo** 202 `R1` |  |  |
| PLZ07 | **camo** 143 `R1` |  |  |  |
| HQ9 | **camo** 113 `R1` | **camo** 6 `R1` | **camo** 8 `PC05` |  |
| LTV | **camo** 42 `R1` | **camo** 39 `R1` | **camo** 7 `PC05` |  |
| BallisticMissile | **camo** 74 `R1` | **camo** 3 `R1` |  |  |
| HQ22 | **camo** 66 `R1` | **camo** 1 `R1` |  |  |
| TankTPTR | **camo** 48 `R1` |  |  |  |
| MissileSystem | **camo** 20 `R1` | **camo** 19 `R1` | **camo** 8 `PC05` |  |
| Logistics | **camo** 43 `R1` |  |  | **camo** 1 `PC05` |
| DF26 | **camo** 34 `R1` |  |  |  |
| HQ16 | **camo** 27 `R1` | **camo** 5 `R1` |  |  |
| PG99 | **camo** 31 `R1` |  |  |  |
| S300PT | **camo** 26 `R1` |  |  |  |
| ArtillerySystem | **camo** 18 `R1` |  |  |  |
| RadarSystem | **camo** 14 `R1` | **camo** 3 `R1` |  | **camo** 1 `PC05` |
| SmallVehicle | **camo** 18 `R1` |  |  |  |
| DF41 | **camo** 18 `R1` |  |  |  |
| DF31AG | **camo** 17 `R1` |  |  |  |
| HQ12 | **camo** 9 `R1` | **camo** 6 `R1` |  |  |
| DFMSSquadVeh | **camo** 14 `R1` |  |  |  |
| S75 | **camo** 14 `R1` |  |  |  |
| AAGun | **camo** 14 `R1` |  |  |  |
| S300 | **camo** 11 `R1` |  |  |  |
| Trailer | **camo** 9 `R1` |  |  |  |
| SPAWheeled |  | **camo** 9 `R1` |  |  |
| CruiseMissile | **camo** 8 `R1` |  |  |  |
| EWS | **camo** 4 `R1` | **camo** 4 `R1` |  |  |
| MLRS |  | **camo** 7 `R1` |  |  |
| EngineeringVehicle | **camo** 7 `R1` |  |  |  |
| DF26D | **camo** 6 `R1` |  |  |  |
| PHL16 | **camo** 6 `R1` |  |  |  |
| LightTank |  | **camo** 6 `R1` |  |  |
| HQ6 | **camo** 5 `R1` |  |  |  |
| Type780 | **camo** 2 `R1` | **camo** 2 `R1` |  |  |
| PHL191 | **camo** 3 `R1` |  |  |  |
| HQ9C2 | **camo** 3 `R1` |  |  |  |
| ABLV | **camo** 2 `R1` | **camo** 1 `R1` |  |  |
| TWS312 | **camo** 3 `R1` |  |  |  |
| YLC6 | **camo** 2 `R1` |  |  |  |
| CSZ181 | **camo** 2 `R1` |  |  |  |
| HQ20 | **camo** 2 `R1` |  |  |  |
| ArmoredRecoveryVeh | **camo** 2 `R1` |  |  |  |
| Type15 | **camo** 2 `R1` |  |  |  |
| DF15B | **camo** 2 `R1` |  |  |  |
| HQ7SearchCommand | **camo** 2 `R1` |  |  |  |
| HT233 | **camo** 2 `R1` |  |  |  |
| Concealment |  | **camo** 2 `R1` |  |  |
| LDJP3D | **camo** 2 `R1` |  |  |  |
| Crane | **camo** 2 `R1` |  |  |  |
| HQ19 | **camo** 2 `R1` |  |  |  |
| 702D | **camo** 1 `R1` |  |  |  |
| DF17 | **camo** 1 `R1` |  |  |  |
| IBIS150 | **camo** 1 `R1` |  |  |  |
| YJ62 | **camo** 1 `R1` |  |  |  |
| HQ9C | **camo** 1 `R1` |  |  |  |
| PLZ05 | **camo** 1 `R1` |  |  |  |
| YLC8B | **camo** 1 `R1` |  |  |  |
| FlapLidMVC | **camo** 1 `R1` |  |  |  |
| 96L6ECheeseBoard | **camo** 1 `R1` |  |  |  |
| JY9 | **camo** 1 `R1` |  |  |  |
| HQ16C2 | **camo** 1 `R1` |  |  |  |

#### PC 06 — radome

Objects: UP42 HR 136, UP42 LR 126.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| Radome | **✗ radome** 0/124 `R8` | **✗ radome** 0/121 `R8` |  |  |
| RadomeMast | **✗ radome** 0/7 `R8` | **✗ radome** 0/5 `R8` |  |  |
| SIAR | **✗ radome** 0/5 `R8` |  |  |  |

#### PC 07 — ballistic

Objects: UP42 HR 286, UP42 LR 33.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| YJ62 | ballistic→**vehicle** 41/47 `R5` · ballistic→**missile** 25/26 `R4` · **vehicle** 5 `R8` |  |  |  |
| YJ12 | ballistic→**vehicle** 28 `R5` · ballistic→**missile** 12 `R4` |  |  |  |
| BallisticMissile | ballistic→**vehicle** 3 `R5` | ballistic→**missile** 28 `R4` · ballistic→**vehicle** 5 `R5` |  |  |
| DF26D | ballistic→**missile** 25 `R4` · ballistic→**vehicle** 1 `R5` |  |  |  |
| DF15B | ballistic→**missile** 16 `R4` · ballistic→**vehicle** 7 `R5` |  |  |  |
| DF100 | ballistic→**missile** 20 `R4` |  |  |  |
| DF10 | ballistic→**missile** 18 `R4` |  |  |  |
| DF17 | ballistic→**missile** 17 `R4` |  |  |  |
| PHL191 | ballistic→**vehicle** 12 `R5` · ballistic→**missile** 2 `R4` |  |  |  |
| DF26 | ballistic→**missile** 7 `R4` · ballistic→**vehicle** 3 `R5` |  |  |  |
| DF21 | ballistic→**missile** 7 `R4` · ballistic→**vehicle** 1 `R5` |  |  |  |
| DFMengshiATGM | ballistic→**missile** 6 `R4` |  |  |  |
| MLRS | **missile** 5 `R4` |  |  |  |
| DF16 | ballistic→**missile** 2 `R4` · ballistic→**vehicle** 1 `R5` |  |  |  |
| DF31A | ballistic→**missile** 2 `R4` |  |  |  |
| NASR | ballistic→**vehicle** 2 `R5` |  |  |  |
| DF21A | ballistic→**missile** 2 `R4` |  |  |  |
| YJ18 | ballistic→**vehicle** 2 `R5` |  |  |  |
| PHL03 | ballistic→**missile** 2 `R4` |  |  |  |
| BABUR | ballistic→**vehicle** 2 `R5` |  |  |  |
| DF31AG | ballistic→**missile** 1 `R4` |  |  |  |
| DF12 | ballistic→**missile** 1 `R4` |  |  |  |
| DF41 | ballistic→**missile** 1 `R4` |  |  |  |

#### PC 08 — aerial (aircraft)

Objects: UP42 HR 209, UP42 LR 475, CartoSat test 43.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| FighterAircraft | **aerial** 62 `R8` | **aerial** 248 `R8` |  | **aerial** 17/18 `fine-label table` |
| Airplane | **aerial** 38/39 `R8` | **aerial** 89 `R8` |  | **aerial** 2 `fine-label table` |
| Heptr | **aerial** 23 `R8` | **aerial** 64 `R8` |  | **aerial** 10 `fine-label table` |
| UAV | **aerial** 19 `R8` | **aerial** 11 `R8` |  | **aerial** 1 `fine-label table` |
| J11 | **aerial** 6 `R8` | **aerial** 14 `R8` |  | **aerial** 4 `PC fallback` |
| J10 | **aerial** 2 `R8` | **aerial** 18 `R8` |  |  |
| J6 | **aerial** 18 `R8` |  |  |  |
| JH7 |  | **aerial** 7 `R8` |  | **aerial** 8 `PC fallback` |
| C130 |  | **aerial** 10 `R8` |  |  |
| Mi17 | **aerial** 9 `R8` |  |  |  |
| H6Bomber | **aerial** 8 `R8` |  |  |  |
| WZ7SoaringDragon | **aerial** 4 `R8` | **aerial** 3 `R8` |  |  |
| J16 | **aerial** 5 `R8` |  |  |  |
| CN235 |  | **aerial** 4 `R8` |  |  |
| SAAB2000 |  | **aerial** 4 `R8` |  |  |
| TransportAircraft | **aerial** 3 `R8` |  |  |  |
| Aerostat | **aerial** 3 `R8` |  |  |  |
| AWACS | **aerial** 1 `R8` | **aerial** 1 `R8` |  |  |
| IL78 |  | **aerial** 2 `R8` |  |  |
| Uqab | **aerial** 1 `R8` |  |  |  |
| Shahpar | **aerial** 1 `R8` |  |  |  |
| WZ9DivineEagle | **aerial** 1 `R8` |  |  |  |
| WingLoong1 | **aerial** 1 `R8` |  |  |  |
| CH06UCAV | **aerial** 1 `R8` |  |  |  |
| ASN209 | **aerial** 1 `R8` |  |  |  |
| BZK005 | **aerial** 1 `R8` |  |  |  |

#### PC 10 — concealment

Objects: UP42 LR 483, CartoSat train 25, CartoSat test 75.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| Concealment |  | **✗ concealment** 0/483 `R8` | **camo** 25 `Camo/Concealment` | **camo** 75 `Camo/Concealment` |

#### PC 11 — UP42 HR: structure / CartoSat: unused

Objects: UP42 HR 135.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| AircraftHangar | **✗ structure** 0/58 `R8` |  |  |  |
| HardenedAircraftShelter | **✗ structure** 0/56 `R8` |  |  |  |
| RetractableSAMShelter | **✗ structure** 0/12 `R8` |  |  |  |
| ECM | **✗ structure** 0/8 `R8` |  |  |  |
| SupplyDepot | **✗ structure** 0/1 `R8` |  |  |  |

#### PC ? — XML shape not found

Objects: UP42 LR 1.

| fine label | UP42 HR | UP42 LR | CartoSat train | CartoSat test |
|---|---|---|---|---|
| PLC |  | spa→**tank** 1 `R7` |  |  |

