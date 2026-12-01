# CartoSat test: what the best model per class finds at a fixed false-alarm budget

Prepared by an AI agent (Claude) on 2026-12-01 from EXP-2026-11-29-01. Human companion: [team_summary.md](team_summary.md).

## Setup

**Test set**
- 10 Cartosat-2 pansharpened scenes at 0.6 m.
- Labels: `cartosat_test` **v5.1** (2026-12-01).
- None of these scenes was used for training.

**Scoring**
- Oriented boxes, matched at rotated IoU ≥ 0.3.
- One class per object. Objects with P_Camo = Yes count only for their own class.
- Delete areas are excluded.

**False-alarm budget**
- "≤ 50 FP" means the model's confidence cut-off for that class is set as low as possible while that class's false alarms, summed over the 10 scenes, stay at or under 50.
- "Found" is the number of objects matched at that cut-off.

**"Identifiable" subset**
- Objects with SOC = Pixels, meaning the analyst identified them from the image itself, not from site knowledge, other dates or third-party sources.
- For missile, it is also limited to Launchers with Is_Empty = No, which is how the training data defines a missile.

**Models**

| Model | Trained on |
|---|---|
| y11l_full | UP42 + 5 other CartoSat scenes; YOLO11-L, started from DOTA weights |
| y8m_hn | UP42 + 5 other CartoSat scenes, with extra weight on hard negatives; YOLOv8-M |
| v4_y11l | UP42 only (8 classes); YOLO11-L |
| v3_y11l | UP42 only (earlier class set); YOLO11-L |

## Summary: best model per class at ≤ 50 false alarms

| Class | Test objects | Identifiable subset | Best model | Found, identifiable | Found, all | False alarms | Precision | Conf cut-off |
|---|---:|---|---|---:|---:|---:|---:|---:|
| **Missile** | 30 | 12 loaded launchers, Pixels | y11l_full | **10 / 12** | 10 / 30 | 47 | 18 % | 0.28 |
| **Radar** | 14 | 9 Pixels | y8m_hn | **7 / 9** | 7 / 14 | 43 | 14 % | 0.55 |
| **Camo** | 124 | 123 Pixels | v4_y11l | **32 / 123** | 32 / 124 | 50 | 39 % | 0.90 |
| **Tank** | 43 | 43 Pixels | v3_y11l | **21 / 43** | 21 / 43 | 45 | 32 % | 0.10 |
| **Arty** | 6 | 6 Pixels | v4_y11l | **2 / 6** | 2 / 6 | 39 | 5 % | 0.41 |

The same models at the other budgets ("all boxes" means the model never reaches the budget, even at confidence 0.05):

| Class (model) | ≤ 20 FP: found, identifiable (FP) | ≤ 50 FP | ≤ 100 FP | Any model, any box |
|---|---|---|---|---|
| Missile (y11l_full) | 8 / 12 (9 FP) | 10 / 12 (47 FP) | 10 / 12 (47 FP) | 12 / 12 identifiable; 21 / 30 all |
| Radar (y8m_hn) | 5 / 9 (2 FP) | 7 / 9 (43 FP) | 7 / 9 (43 FP) | 9 / 9 |
| Camo (v4_y11l) | 28 / 123 (20 FP) | 32 / 123 (50 FP) | 40 / 123 (100 FP) | 111 / 124 |
| Tank (v3_y11l) | 13 / 43 (11 FP) | 21 / 43 (45 FP) | 21 / 43 (45 FP, all boxes) | 32 / 43 |
| Arty (v4_y11l) | 0 / 6 (1 FP) | 2 / 6 (39 FP) | 2 / 6 (39 FP) | 4 / 6 |

For radar, ens_hn (the ensemble of the two hard-negative models) finds 6 / 9 with only **12** false alarms.

## Missile

**By Functionality**

| Functionality | Missiles | Where | y11l_full ≤ 20 FP | y11l_full ≤ 50 FP | y8m_hn ≤ 100 FP | Any model, any box |
|---|---:|---|---:|---:|---:|---:|
| Launcher | 16 | 268895111 (4), 268895131 (4), 268895141 (5), 41906 (2), 50QJL (1) | 8 | **10** | 6 | 14 |
| Transloader | 5 | 268895141 (4), 268895131 (1) | 0 | 0 | **3** | 4 |
| Transporter | 5 | 268895131 (5) | 0 | 0 | 0 | 2 |
| blank | 4 | 50QJL (1 HQ16, 3 MissileSystem) | 0 | 0 | 0 | 1 |
| **All** | 30 | | 8 | 10 | 9 | 21 |

**By Is_Empty**

| Is_Empty | Missiles | y11l_full ≤ 50 FP | y8m_hn ≤ 100 FP | Any model, any box |
|---|---:|---:|---:|---:|
| No | 14 | **10** | 6 | 12 |
| blank | 16 | 0 | 3 | 9 |

**The 14 launchers with Is_Empty = No, by SOC**

| SOC | Launchers | Found by y11l_full (≤ 50 FP) | Missed |
|---|---:|---:|---|
| Pixels | 12 | **10** | 268895111 line 103 (HQ9), 268895141 line 195 (HQ22) |
| Third_Party | 1 | 0 | 41906 line 10 (SPADA) |
| Temporal | 1 | 0 | 41906 line 15 (SPADA) |

**What y11l_full calls the other 16 (Is_Empty blank)**

| Called | Count | Objects (confidence) |
|---|---:|---|
| vehicle, confident | 8 | 268895131 transporters 148–151 and 1230 (0.94–0.99); 268895141 transloaders 147 (0.88), 166 (0.94), 167 (0.98) |
| vehicle, weak | 4 | 268895131 transloader 147 (0.12); 268895141 transloader 165 (0.08); 50QJL HQ16 124 (0.27) and 129 (0.08) |
| camo | 1 | 268895111 line 105, HQ9 launcher under camouflage (0.65) |
| nothing | 3 | 50QJL MissileSystem 169–171 (SOC Site; no box of any class) |

**Takeaway:**
- y11l_full finds **10 of the 12** loaded launchers that the analyst identified from the pixels.
- The other 16 missiles have Is_Empty blank. In the UP42 training labels, a transporter, transloader or launcher counts as missile only when Is_Empty = No; otherwise it is taught as vehicle. So the model calls these objects vehicle, as it was trained to.
- The CartoSat test labels call them missile. The model is following the training definition, not failing to see the objects.

## Radar

**By SOC** (Quality gives the same split)

| SOC | Radars | Where | y8m_hn ≤ 20 / 50 / 100 FP | ens_hn ≤ 20 / 50 / 100 FP | Any model, any box |
|---|---:|---|---|---|---:|
| Pixels (all Quality 01) | 9 | 45RYM 2, 268895111 2, 268895131 2, 268895141 3 | 5 / **7** / 7 | **6** / 6 / 7 | 9 |
| Temporal (Quality 02) | 3 | 41906 | 0 / 0 / 0 | 0 / 0 / 0 | 0 |
| Third_Party (Quality 02) | 2 | 41906 | 0 / 0 / 0 | 0 / 0 / 0 | 0 |
| **All** | 14 | | 5 / 7 / 7 | 6 / 6 / 7 | 9 |

**Pixels radars missed**

| Radar | Missed by | Boxes on it | Meaning |
|---|---|---|---|
| 268895141 line 199, H200 | y8m_hn ≤ 50; ens_hn ≤ 20 | vehicle 1.00, radar 0.24 (ens_hn) | called **vehicle** |
| 268895131 line 1208, Type780 | y8m_hn ≤ 50 | missile 0.95 (y8m_hn) | called **missile** |
| 268895141 line 200, LX15 | ens_hn ≤ 20 | vehicle 0.94, radar 0.64 (ens_hn) | called vehicle; the radar box is below the cut-off |
| 268895111 line 129, Type305A | ens_hn ≤ 20 | radar 0.26, camo 0.10, vehicle 0.06 (ens_hn) | only weak boxes |

**Takeaway:**
- The models find 7 of the 9 radars that are identifiable from the image.
- The 5 radars in 41906 were identified from other dates or third-party sources. No model puts a radar box on any of them.

## Camo

Of the 124 camo objects:
- 68 are **Concealment**: 64 in 268895151 and 4 in 25493;
- 15 are the Parent Class 05 tanks and ICVs that v5.1 moved to camo (all in 269146581);
- the rest are labelled Camo.

At ≤ 50 FP, v4_y11l (UP42 only) finds 32. The best new model, y11l_full, finds 25 (44 FP).

- **Concealment** was never labelled as camo in the UP42 training data, yet the models still call many of them camo. Few false alarms land on them: at each model's F1-optimal cut-off, 0–3 per model, all duplicate camo boxes.
- **The 15 relabelled Parent Class 05 tanks and ICVs:** v4_y11l and y11l_full put a **vehicle** box on all 15, mostly at 0.9 or more. v3_y11l has tank boxes on 10 of them. Each of these three models has at most one camo box on them above its ≤ 50 FP cut-off.
- **Other misses** were mostly weak camo boxes or no box at all, rarely another class. This comes from the analysis on the earlier v5 labels.

## Tank

At ≤ 50 FP, v3_y11l finds 21 of 43, using every box it produces (45 FP).

- **50QJL:** 7 SPATracked, none found by any model at these budgets.
- **268895151:** 1 tank, missed.
- **269146581:** 14 of the 35 tanks missed. In the earlier v5 analysis, misses were called vehicle or camo, or got only weak boxes.
- **Effect of the v5.1 relabel:** v3_y11l had tank boxes on 10 of the 13 Parent Class 05 tanks that became camo. Those 10 boxes, previously correct, now count as tank false alarms. That is why tank recall dropped from 31 / 56 (v5) to 21 / 43 (v5.1) at the same budget.

## Arty

- **AAGun (3, 50QJL):** essentially no box from any model.
- **ArtillerySystem (3, 268895151):** every model boxes all three, but mostly as **vehicle** or **smallvehicle** (0.41–0.88). The arty score is only 0.06–0.47.
- **Best result:** v4_y11l finds 2 of 6 with 39 false alarms.

## Label notes

**Parent Class 05 objects in the test**

| Fine label (Parent Class 05) | Test objects | v5 | v5.1 (current) |
|---|---:|---|---|
| Camo | 32 | camo | camo |
| Tank | 13 | tank | **camo** |
| ICV | 2 | vehicle | **camo** |
| TransportVehicle | 17 | vehicle | vehicle |
| Logistics | 1 | vehicle | vehicle |
| HT233 (Functionality Support) | 1 | vehicle | vehicle |

In UP42 training, every Parent Class 05 object is camo. The last three rows are still labelled differently in the test.

**Missile definition**
- UP42 training: missile only if Launcher / Transporter / Transloader **and** Is_Empty = No.
- CartoSat test: everything is missile except empty transporters and transloaders. CartoSat never fills Is_Empty, so 16 of 30 test missiles are objects the training data would call vehicle.

**Concealment:** camo in the CartoSat test; not trained from UP42.

The full mapping rules are in [class_remapping_ai.md](class_remapping_ai.md).

## Source

Code and reports are in `artifacts/EXP-2026-11-29-01-cartosat-mix-train/`:
- `code/team_summary.py` → `reports/team_summary.json`;
- `fp_budget_radar_missile.*`, `fp_budget_camo_tank.*` (v5.1), `missed_<class>_ALL.json`, `concealment_fp.md`.

The v5 versions of the camo / tank reports are kept as `*_v5.*`.
