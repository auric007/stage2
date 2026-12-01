# Class remapping for UP42 + CartoSat training and the CartoSat test

Prepared by an AI agent (Claude) on 2026-12-01 from the code that built the training data and scored the test. Human companion: [class_remapping.md](class_remapping.md).

This document covers experiment EXP-2026-11-29-01 (CartoSat mix training). It describes every class mapping applied between the original annotations and the 8 classes the detectors learn and are scored on. Counts are object counts taken from the label files; they are not model results.

## Contents

1. [The 8 final classes](#1-the-8-final-classes)
2. [Label files and the columns the rules read](#2-label-files-and-the-columns-the-rules-read)
3. [UP42 training data](#3-up42-training-data)
4. [CartoSat data (5 training scenes and 10 test scenes)](#4-cartosat-data-5-training-scenes-and-10-test-scenes)
5. [Where the UP42 and CartoSat rules differ](#5-where-the-up42-and-cartosat-rules-differ)
6. [How the training set is assembled](#6-how-the-training-set-is-assembled)
7. [How the test is scored](#7-how-the-test-is-scored)
8. [Reference code](#8-reference-code)
9. [Appendix: UP42 fine label to category table](#appendix-up42-fine-label-to-category-table)

## 1. The 8 final classes

| id | class | holds |
|---:|---|---|
| 0 | vehicle | military and support vehicles, logistics trucks, ICVs, EWS, empty or non-launcher missile vehicles (rules differ by dataset, see §5) |
| 1 | smallvehicle | small vehicles |
| 2 | camo | camouflaged objects (Parent Class 05); in CartoSat also Concealment |
| 3 | missile | missile systems and ballistic missiles (rules differ by dataset, see §5) |
| 4 | tank | tanks, light tanks, ABLV, MEV, self-propelled artillery (SPA) |
| 5 | radar | radar systems except EWS |
| 6 | arty | towed artillery, AA guns |
| 7 | aerial | aircraft, helicopters, UAVs |

Never trained and never scored: **radome** and **structure**. UP42 **concealment** is not trained either (it is camo in CartoSat, see §5).

Objects with `P_Camo = Yes` keep their own class in training and in scoring (STRICT rule). There is no second "camo" target for them.

## 2. Label files and the columns the rules read

Each scene has three line-aligned text files. Line *n* of `labels_simple` and line *n* of `labels_detailed` describe the same object.

- `labels_simple/<scene>.txt`: 8 corner coordinates `x1 y1 … x4 y4`, then the simple class name (column 9).
- `labels_detailed/<scene>.txt`: the same coordinates, then the attributes below.
- `labels_delete/<scene>.txt`: "Delete" polygons, which are areas excluded from training and scoring.

Coordinates are in **images2x pixels**, which is 2 × native pixels.

Columns of `labels_detailed` used by the rules (0-indexed):

| col | field | values seen |
|---:|---|---|
| 8 | category (UP42: resolved super-category, e.g. `camo` for any Parent Class 05 object; CartoSat: the 10-class name) | |
| 9 | fine label | `Tank`, `ICV`, `HQ9`, `TransportVehicle`, … |
| 13 | Quality | `01`, `02`, `03` |
| 14 | Functionality | `Launcher`, `Transporter`, `Transloader`, `Support`, `Dump`, `C2`, `Nil` |
| 16 | P_Camo | `Yes` / `No` |
| 20 | Is_Empty(ML) | `Yes` / `No` / `Nil` (blank) |
| 21 | SOC | `Pixels`, `Site`, `Temporal`, `Third_Party`, `Nil` |

Rules compare values case-insensitively, after removing spaces and punctuation.

## 3. UP42 training data

Source: `/sfs/data/lowres_poc/up42_complete`, 911 scenes. These are the train split plus the 121 scenes of the former test split, all used for training here. Two groups were removed first:
- the 51 scenes with zero annotations;
- the 10 low-resolution train scenes coarser than 0.80 m.

### 3a. Raw annotation → simple class (done when the dataset was built)

The first rule that matches wins:

0. Fine label is `camo` (any case) → **camo**.
1. Functionality = `Support` → **vehicle**, or **camo** if Parent Class is 05.
2. Parent Class = 05 → **camo**. This includes Parent Class 05 tanks, ICVs, launchers and so on.
3. The fine label is looked up in the canonical table ([appendix](#appendix-up42-fine-label-to-category-table)).
4. A label that is not in the table is resolved by its Parent Class:

| Parent Class | category |
|---|---|
| 00 | vehicle |
| 01 | radar |
| 02 | missile |
| 03 | tank |
| 04 | arty |
| 05 | camo |
| 06 | radome |
| 07 | ballistic |
| 08 | aerial |
| 10 | concealment |
| 11 | spa |

This gives 13 simple classes: radar, vehicle, logistic, smallvehicle, tank, arty, aerial, missile, camo, spa, radome, concealment, structure.

In the label files used, K9, PCL161 and PCL181 appear as **spa**, and LD2000 appears under the **missile** parent, although the canonical table lists all four as arty. The rules in §3b work on the label files as they are.

### 3b. Simple class → final 8 classes ("Parent-11" rules)

These rules were approved by the owner on 2026-11-26. The first rule that matches wins.

| # | Condition | Final class | UP42 objects |
|---:|---|---|---:|
| R1 | category (col 8) is `camo` (Parent Class 05) | **camo** | 7,683 |
| R2 | category is `radar` and fine label is `EWS` | **vehicle** | 154 |
| R3 | fine label is `ICV` (and not Parent Class 05) | **vehicle** | 1,867 |
| R4 | category is `missile` or `ballistic`, Functionality is Launcher / Transporter / Transloader, **and** Is_Empty = No | **missile** | 2,081 |
| R5 | any other `missile` / `ballistic` object | **vehicle** | 1,102 |
| R6 | simple class `logistic`, or fine label `Logistics` / `LargeContainer` | **vehicle** | 4,650 |
| R7 | simple class or category `spa` | **tank** | 748 |
| R8 | anything else | unchanged | 51,597 |

The classes radome (262), concealment (471) and structure (135) come out of R8 unchanged. They are not trained: they get no box in the training labels, so their pixels act as background.

R5 in detail: how UP42 missile and ballistic objects end up, by Functionality and Is_Empty.

| Functionality | Is_Empty = No | Is_Empty = Yes | Is_Empty blank |
|---|---|---|---|
| Launcher | missile 1,792 | vehicle 366 | vehicle 115 |
| Transporter | missile 160 | vehicle 109 | — |
| Transloader | missile 129 | vehicle 145 | vehicle 19 |
| Dump / C2 | vehicle 14 | — | vehicle 193 |
| blank | vehicle 22 | vehicle 6 | vehicle 113 |

Final UP42 object counts. These are label rows before objects centred in Delete areas are removed.

| vehicle | smallvehicle | camo | tank | missile | radar | arty | aerial |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 38,717 | 15,360 | 7,683 | 1,830 | 2,081 | 1,656 | 1,003 | 684 |

## 4. CartoSat data (5 training scenes and 10 test scenes)

Source: `/sfs/data/lowres_poc/cartosat_test` (15 scenes, Cartosat-2 pansharpened, 0.6 m).

| Role | Scenes |
|---|---|
| Training (5) | 268807111, 268895121, 42SXB0088452971, 268895161, 268329211 |
| Test (10) | 25493, 41906, 45RYM4607398702, 46RCT1117971995, 50QJL9586171595, 268895111, 268895131, 268895141, 268895151, 269146581 |

The same rules apply to the training scenes and the test scenes.

### 4a. Raw annotation → CartoSat 10-class label (done when the dataset was built)

The first rule that matches wins:

0. Functionality = `Support` → **military-support-vehicle**. This applies to every fine label and every Parent Class.
1. Fine label `Camo` or `Concealment` → **camo**.
2. `Logistics` → **logistic** if its long side is under 10.5 m, otherwise **military-support-vehicle**.
3. `EWS` → **military-support-vehicle**.
4. `PCL161`, `PCL181` → **tank**.
5. `LD2000` → **missile**.
6. `K9`, `Type59AA`, `AAGun`, `ArtillerySystem` → **arty**.
7. Any other label: category from the UP42 canonical table ([appendix](#appendix-up42-fine-label-to-category-table)), or from its Parent Class if the label is not in the table. Then:
   - missile or ballistic with Functionality Transporter / Transloader **and** Is_Empty = Yes → **military-support-vehicle**;
   - otherwise missile / ballistic → **missile**, spa → **tank**, vehicle → **military-support-vehicle**, concealment → **camo**, and every other category keeps its name;
   - **v5.1 only:** an object that resolves to tank but has Parent Class 05 → **camo**.

The 10 classes are radar, missile, military-support-vehicle, tank, arty, camo, aerial, radome, smallvehicle and logistic. `structure` is excluded.

Unlike UP42, the CartoSat rules do **not** send all Parent Class 05 objects to camo. P_Camo never changes the class.

### 4b. CartoSat 10 classes → final 8 classes

| CartoSat label | Final class |
|---|---|
| military-support-vehicle | vehicle |
| logistic | vehicle |
| tank with fine label `ICV` | vehicle |
| radome | not trained, not scored |
| everything else | unchanged |

### 4c. Label version

The CartoSat set was rebuilt as **v5.1** on 2026-12-01 at 14:01 IST. v5.1 adds the rule "Parent Class 05 tank → camo". It changes 15 objects, all in test scene 269146581:
- 13 `Tank` move from tank to camo;
- 2 `ICV` move from vehicle to camo.

**Every result of this experiment up to 2026-12-01 14:00 IST used v5 labels**: the training set (built 2026-11-28), the per-class tables, the false-alarm-budget tables and the per-class breakdowns. The 5 training scenes contain no Parent Class 05 tanks, so the training data is the same under v5 and v5.1.

Scored objects in the 10 test scenes, after removing objects centred in Delete areas:

| version | vehicle | smallvehicle | camo | tank | missile | aerial | radar | arty |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| v5 (used for the results so far) | 1,511 | 1,124 | 109 | 56 | 30 | 22 | 14 | 6 |
| v5.1 (current files) | 1,509 | 1,124 | 124 | 43 | 30 | 22 | 14 | 6 |

Training objects in the 5 CartoSat scenes, after removing objects centred in Delete areas (1,061 in total):

| vehicle | smallvehicle | arty | camo | missile | radar |
|---:|---:|---:|---:|---:|---:|
| 734 | 285 | 19 | 17 | 5 | 1 |

## 5. Where the UP42 and CartoSat rules differ

Training mixes UP42 (Parent-11 rules) with 5 CartoSat scenes (CartoSat rules), and the test uses the CartoSat rules. The rows below are the objects whose final class depends on which rule set is used. "Test-10 objects" counts label rows in the 10 test scenes.

| Object | UP42 rules (most of the training data) | CartoSat rules (5 train scenes and the test) | Test-10 objects |
|---|---|---|---:|
| Missile **Transporter / Transloader**, Is_Empty blank | vehicle (UP42 always fills Is_Empty for transporters; 19 blank transloaders → vehicle) | **missile** | 10 |
| Missile **Launcher**, Is_Empty blank | vehicle (115) | **missile** | 2 |
| Missile-family object, Functionality and Is_Empty both blank | vehicle (113) | **missile** | 4 |
| Missile **Launcher**, Is_Empty = Yes | vehicle (366) | missile (only empty transporters and transloaders go to vehicle) | 0 |
| Missile-family object with Functionality Dump / C2 | vehicle (207) | missile | 0 |
| **Concealment** | not trained, so background (471) | **camo** | 68 (and 6 in the training scenes) |
| Parent Class 05 **non-tank** object (e.g. TransportVehicle, Logistics) | camo | vehicle | 18 |
| Parent Class 05 object with Functionality Support | camo | vehicle | 1 |
| Parent Class 05 **tank / ICV** | camo | v5: tank / vehicle; **v5.1: camo** | 15 |
| `LD2000` | vehicle (61: 58 under the missile parent but not loaded launchers, 3 Support) | missile | 0 |
| `K9` | tank (via spa, 21) | arty | 0 |

Mapped the same way in both:

| Object | Final class |
|---|---|
| PCL161, PCL181 | tank |
| EWS | vehicle |
| ICV (not Parent Class 05) | vehicle |
| Logistics | vehicle |
| SPA | tank |
| AAGun, ArtillerySystem, Type59AA | arty |
| Loaded launcher / transporter / transloader (Is_Empty = No) | missile |
| Radome | not used |

The first three rows of the difference table are 16 of the 30 test missiles. In the UP42 training data, objects like these are taught as **vehicle**.

## 6. How the training set is assembled

The class rules are the ones in §3 and §4. The steps around them:

- **Ground sampling distance:** every image is resampled to 0.30 m per pixel.
  - UP42 high-resolution scenes are first degraded to a GSD drawn from the test-GSD list.
  - Half of the UP42 low-resolution scenes finer than 0.60 m are degraded to U(0.60, 0.80) m.
  - CartoSat is resampled bilinearly from 0.6 m.
- **Colour:** R, G and B bands are chosen from the scene metadata. Each channel gets a 2–98 % stretch over the scene's valid pixels.
- **Delete areas:** blacked out in the image. Objects whose centre lies in a Delete area are dropped.
- **Tiles:** 1024 × 1024 px with a step of 819. An object is labelled in a tile if at least 40 % of its area is inside that tile.
- **Repeats, UP42:** repeat-factor sampling at t = 0.15, with floors radar 3, missile 2.5, SPA 3. UP42 background tiles make up to 35 % of the tiles.
- **Repeats, CartoSat:** tiles with objects × 4 (`mix`) or × 8 plus hard-negative repeats (`mix_hn`). Background tiles: every one × 1 (more in `mix_hn` if the UP42-only detectors gave a false alarm there).
- **Validation (used only to pick `best.pt`):** the 10 CartoSat test scenes.

All models trained in this experiment use the same 8 classes in the order of §1:

| Model | Starting weights | Training data |
|---|---|---|
| y8m_ft, y11l_ft | UP42-only v4 detectors | `mix` |
| y8m_hn, y11l_hn | UP42-only v4 detectors | `mix_hn` |
| y11l_full | DOTA-pretrained yolo11l-obb | `mix` |

## 7. How the test is scored

1. **Ground truth:** §4a + §4b on the 10 test scenes. Objects centred in a Delete area are dropped.
2. **Prediction class names → final classes:**
   - `logistic` → vehicle;
   - `spa` → tank;
   - `tank_spa` → tank;
   - when two source names merge into one class, overlapping boxes (rotated IoU ≥ 0.4) are de-duplicated and the higher score is kept;
   - predictions of any class outside the 8 are dropped;
   - predictions centred in a Delete area are dropped.

   Only the older UP42-only models need these name mappings. v2 has outputs `logistic` and `spa`; v3 has `logistic` and `tank_spa`. Both were trained on the UP42 simple classes without the Parent-11 rules. v4 and every model in this experiment already output the 8 final classes.
3. **Matching:** per class, predictions in descending score order are matched greedily to an unmatched ground-truth object of the same class at **rotated-polygon IoU ≥ 0.3**. Each object can be matched once. An unmatched prediction is a false alarm of its class.
4. **STRICT camo rule:** an object with `P_Camo = Yes` counts only for its own class. A camo box on it is a false alarm.
5. **Inference:**
   - same reader as training (0.30 m, tiles 1024 / step 819);
   - test-time augmentation at 1024 and 1536 px, each with and without a horizontal flip;
   - confidence ≥ 0.05, with boxes merged per tile and per scene;
   - boxes are written back in images2x pixels to match the labels.
6. **Operating points:** a confidence cut-off per class, chosen for the best F1 on these 10 scenes. The false-alarm-budget tables instead take, per class, the most objects found while that class's false alarms (summed over the 10 scenes) stay ≤ 20 / 50 / 100.

## 8. Reference code

Paths are on the research server.

| What | Where |
|---|---|
| UP42 simple labels (§3a) | `/sfs/data/lowres_poc/up42_complete/doc/class_mapping.json` |
| UP42 Parent-11 rules (§3b) | `/sfs/stage2/artifacts/EXP-2026-11-26-02-lowres-poc-v4-parent11/code/remap.py` (`primary()`); owner spec `/sfs/stage2/14_PARENT11_ONEOFF_INSTANCE_REMAPPING_20261126.md` |
| CartoSat 10-class labels (§4a) | `/sfs/data/lowres_poc/code/build_cartosat_test.py` (`map_class()`); `/sfs/data/lowres_poc/cartosat_test/README.md` |
| CartoSat → 8 classes, training tiles (§4b, §6) | `/sfs/stage2/artifacts/EXP-2026-11-29-01-cartosat-mix-train/code/build_mix.py` (`gt_class()`), `build_variant.py` |
| Test scoring (§7) | `/sfs/stage2/artifacts/EXP-2026-11-29-01-cartosat-mix-train/code/score10.py` |

The same logic in compact form:

```python
import re
norm = lambda s: re.sub(r"[^a-z0-9]", "", (s or "").lower())

def up42_final(simple, category, fine, functionality, is_empty):
    """UP42 simple class + detailed cols 8, 9, 14, 20 -> final class (Parent-11, §3b)."""
    s, p, c, f, e = map(norm, (simple, category, fine, functionality, is_empty))
    if p == "camo": return "camo"                                   # R1
    if p == "radar" and c == "ews": return "vehicle"                # R2
    if c == "icv": return "vehicle"                                 # R3
    if p in ("missile", "ballistic"):                               # R4 / R5
        return "missile" if f in ("launcher", "transporter", "transloader") and e == "no" else "vehicle"
    if s == "logistic" or c in ("logistics", "largecontainer"): return "vehicle"   # R6
    if s == "spa" or p == "spa": return "tank"                      # R7
    return s                                                        # R8 (radome / concealment / structure: not trained)

def cartosat_final(simple10, fine):
    """CartoSat 10-class label (labels_simple col 9) + fine label -> final class (§4b)."""
    if simple10 == "tank" and fine == "ICV": return "vehicle"
    return {"military-support-vehicle": "vehicle", "logistic": "vehicle"}.get(simple10, simple10)  # radome: not used

PRED_MAP = {"logistic": "vehicle", "spa": "tank", "tank_spa": "tank"}   # prediction names of older models (§7)
```

## Appendix: UP42 fine label to category table

This is the canonical table from `up42_complete/doc/class_mapping.json`. CartoSat uses the same table (§4a, rule 7) after its own rules 0–6.

| category | fine labels |
|---|---|
| radar | 1L13, 1S91, 64N6BigBird, 702D, 76N6ClamShell, 96L6ECheeseBoard, BackTrap, BarLock, EWS, FanSong, FlapLidMVC, FlapLidMast, H200, HT233, JLG43D, JY11, JY11B, JY27A, JY27WideMat, JY8, JY9WallEye, LX15, PRV16ThinSkin, Parol, REL1, REL3, RadarSystem, SLC7, SpoonRest, SquatEye, TallKing, TinShieldMVC, TinShieldMast, Type305A, Type780, YLC18, YLC2V, YLC4, YLC6, YLC8B, YLC8E |
| missile | HQ11, HQ12, HQ16, HQ2, HQ20, HQ22, HQ6, HQ6A, HQ7, HQ9, MLRS, MissileSystem, PAC, S300, S75, SA6 |
| ballistic | BallisticMissile |
| tank | ABLV, ICV, LightTank, MEV, Tank |
| spa | PLC181, SPATracked, SPAWheeled |
| arty | AAGun, ArtillerySystem, K9, LD2000, PCL161, PCL181, Type59AA |
| vehicle | 40VSMUMM, EngineeringVehicle, LTV, TankTPTR, Trailer, TransportVehicle |
| logistic | Logistics |
| smallvehicle | SmallVehicle |
| aerial | AWACS, Airplane, FighterAircraft, Heptr, UAV |
| camo | Camo, camo |
| concealment | Concealment |
| radome | Radome, RadomeMast |
