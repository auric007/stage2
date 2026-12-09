# EXP-2026-12-09-01-cartosat-reliable-class-list — AI-authored

Author: AI agent (Claude). Generated: 2026-12-09T14:25:38+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-09-01-cartosat-reliable-class-list`

Status: complete (analysis only, no training).

## Request summary and authorization

2026-12-09 ~14:20 IST, researcher: "what was the problem with all our last training on the test set of 17 … I have to give [the client] the class list that is reliable … post-processing or merging/collapsing 2–3 classes … what is failing continuously … give me the analysis." Analysis of existing predictions only; no training, no change to data, test set or models.

## Question and design

Which classes (or merged groups) can be reported reliably on CartoSat (0.6 m), judged over all YOLO models with predictions on the v7 test scenes?
- Test: the 16 distinct cartosat_v7 test scenes (test17 minus `CARTOSAT_46RCT`, a second annotation of `2691465201`); v7 base labels (EXP-2026-12-07-02 `data/gt_base`), Delete dropped, IoU 0.3.
- Models (package infer.py sets): v4_y11l (UP42 only), v3_y11l, y11l_full, y8m_hn, hybrid (EXP-2026-12-04-01, same images); ref_y11l_ft, y11l_base, y11l_nilmis, y11l_pc05fine (EXP-2026-12-07-02).
- 7 class schemes (8 classes; vehicle+smallvehicle; military vs smallvehicle; wheeled / tracked / missile+radar; all ground vehicles one class; vehicles+camo one class; rare classes ignored). Merged predicted classes de-duplicated (IoU ≥ 0.4). Per group: F1-optimal cut-off, recall at P ≥ 0.5 / 0.7, per-scene counts, scene-bootstrap 95 % interval (2,000 draws) for the best model. Class-agnostic confusion at per-class F1 cut-offs. Object size from GT (long side × 0.6 m GSD).

## Actual setup and changes

- Script `code/analyze.py` (env `/sfs/envs/yolo_models`), output `reports/analysis.json`, log `logs/analyze.log`; crops `reports/crops/`. Stage2 code HEAD `e5af44c` (dirty, artifacts not committed).

## Execution

- 14:35–15:2x IST `code/analyze.py` (exit 0). Follow-up summaries run inline from analysis.json.

## Results and failures

**1. Detection is the ceiling, not class confusion.** All ground vehicles merged into one class: F1 0.54–0.59 for all 9 models (UP42-only v4_y11l 0.56, best y11l_full / hybrid 0.59, P 0.58 / R 0.61; 95 % scene-bootstrap F1 [0.50, 0.66]). At P ≥ 0.7 recall is 0.36–0.45. Confusion (y11l_full, per-class F1 cut-offs): of 2,548 vehicles 1,086 and of 1,887 smallvehicles 809 are not found by any class; vehicle↔smallvehicle swaps are 76 + 125. Among detected vehicles the size class (vehicle vs smallvehicle) is right ~94 % (y11l_base 1,453/1,548 and 1,039/1,109). Merging vehicle+smallvehicle raises F1 only 0.54–0.58 → 0.60.

**2. Per-scene spread is large.** Merged-vehicle recall per scene (y11l_full): 0.79–0.83 in 268895151 / 2691465111 … 0.05–0.20 in CARTOSAT_41906 (1/20) and CARTOSAT_25493 (9/46); median scene 0.46. Labels in those two scenes are aligned (crops); the vehicles are small, under trees or in a snowy built-up area.

**3. Object size at 0.6 m (median long side):** smallvehicle 5.5 m (~9 px), vehicle 8.1 m (~14 px), tank 8.9 m (~15 px), arty 7.7 m (~13 px), missile 12.7 m (~21 px), radar 12.5 m (~21 px), camo 13.6 × 10.5 m, aerial 17.5 m (~29 px).

**4. Per class, best model (8 classes; F1-optimal cut-off):**

| class | GT (scenes) | best model | P / R / F1 | F1 range over 9 models | scenes found ≥ 1 / with class | clean scenes with a false alarm |
|---|---|---|---|---|---|---|
| vehicle | 2,548 (16) | y11l_base | .58 / .57 / .58 | .53–.58 | — | — |
| smallvehicle | 1,887 (15) | y11l_nilmis | .51 / .58 / .54 | .49–.54 | — | — |
| aerial | 37 (4) | y11l_nilmis | .87 / .73 / .79 | 0 (v3) / .56–.79 | 3/4 (pc05fine, 0 FP) | 0/12 (pc05fine) |
| missile | 29 (6) | y11l_full = hybrid | .59 / .55 / .57 (16 TP, 11 FP) | .10–.57 | 5/6 | 3/10 |
| radar | 22 (9) | y8m_hn = hybrid | .64 / .32 / .42 (7 TP, 4 FP) | .26–.42 | 6/9 | 1/7 |
| camo | 174 (12) | y11l_pc05fine | .59 / .30 / .40 | .13–.40 | 6/12 | 3/4 |
| tank | 83 (4) | y11l_base | .33 / .19 / .24 | .13–.24; R@P.5 ≤ .05 | 1–2/4 | 1–7/12 |
| arty | 6 (2) | — | ≤ .04 (0 TP for 6 of 9 models) | 0–.04 | — | — |

Tank: of 83 tanks 26–35 are detected as vehicle and 16–21 as tank. Missile is model-dependent: the new EXP-2026-12-07-02 fine-tunes fire 128–150 false missiles (solar-panel rows in 268895111), y11l_full 11.

**5. Merges of rare classes do not help:** missile+radar F1 0.44 (vs missile 0.57 alone); tank+arty ("tracked") 0.23; "military vs smallvehicle" 0.56.

## Conclusions and next steps

- What fails in every model: tank (tracked vs wheeled at ~15 px), arty (6 objects), camo recall (≤ 0.30), radar recall (≤ 0.32), and ~40 % of vehicles not detected at all. These are limits of 0.6 m imagery plus few CartoSat training objects (v7 train: missile 11, radar 3, arty 19, tank 104 from one scene), not of one training run.
- Reliable to report: one **vehicle** class (all ground vehicles; tank / arty / missile / radar also counted as vehicle), with a **large / small** size attribute; **aircraft** (strong but only 37 in 4 scenes).
- Report as analyst-review alerts, not counts: missile/launcher (y11l_full or hybrid), radar (hybrid), camouflage (pc05fine).
- Do not offer: tank as a separate class, artillery.
- Proposed (not executed): per-class source selection for this list (vehicle y11l_full or hybrid, missile y11l_full, radar hybrid, camo pc05fine, aerial pc05fine) scored as one deliverable; hard negatives for the solar-panel field.

## Follow-up 17:10 IST — does vehicle performance predict radar / missile? (`code/quality_corr.py`, `reports/quality_corr.json`)

- Scene vehicle rate vs radar+missile recall: Spearman ρ 0.24 (p 0.53, 9 scenes); per model −0.22 … 0.57.
- Vehicle detection within 300 m of each radar / missile vs number of models finding it: ρ −0.02 (p 0.90, 36 objects).
- Local sharpness (150 m window) vs models finding it: ρ 0.21 (p 0.13, 51 objects); scene sharpness / contrast / snow vs vehicle rate not significant.
- Only a near-total vehicle failure co-occurs with radar / missile failure (CARTOSAT_41906: vehicle 0.03, 0 of 7 radar / missile). Radar / missile success is object-specific (missile: 12 of 29 found by ≥ 5 of 9 models, 10 by none; radar: 5 of 22 / 11 of 22).
- Conclusion: vehicle performance cannot stand in for radar / missile reliability in an image. Per-scene radar / missile tables: daily note 2026-12-09_ai.md 17:10.

## Follow-up 2 (2026-12-09 17:25 IST): object-level factors for radar / missile

See the daily note `daily/2026-12-09_ai.md` at 17:25 for the full findings. Script `code/object_factors.py` → `reports/object_factors.{json,tsv}`, `reports/object_crops/`.

- SOC Third_Party/Temporal (8 objects) → 0/9 models for every one.
- Radar length ≥ 14 m: mean 5.0/9 models; < 14 m: 0.4/9 (ρ 0.78).
- Missed missiles are either called vehicle (6 of 15) or not localised (8 of 15); found ones sit in distinctive launcher sites.
