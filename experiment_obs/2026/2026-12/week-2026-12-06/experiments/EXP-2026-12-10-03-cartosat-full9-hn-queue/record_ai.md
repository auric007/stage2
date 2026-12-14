# EXP-2026-12-10-03-cartosat-full9-hn-queue — AI-authored

Author: AI agent (Claude). Generated: 2026-12-10T18:41:08+05:30. Results added 2026-12-12T13:00+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-10-03-cartosat-full9-hn-queue`

Status: **done** (QUEUE END 2026-12-12 02:59 IST). Nothing promoted.

> Note: this file was found reverted on disk to its pre-redesign (hn9) text, the same incident as `code/run_queue.sh` and `code/build_set.py` (see Execution). It is rewritten here from the logs, configs and set summary.

## Request summary and authorization

- **2026-12-10 ~18:40 IST, researcher:** "can you queue all this experiment and in the end tell, which one is working or not working and why?" This was the go-ahead for:
  - hard negatives on all 9 CartoSat train scenes;
  - full-length YOLO11-L from DOTA;
  - the y8m_hn recipe on 9 scenes;
  - scoring the top-3 epochs, plus hybrid3.
- **2026-12-10 ~19:00 IST, researcher clarification:**
  - Train a better model on UP42 that works on CartoSat.
  - The 9 CartoSat scenes are only a reference for the sensor look.
  - Do not overfit CartoSat radar/missile; use UP42 radar/missile in a usable form.
  - Choices, all the recommended options:
    - "0.6 m look, 50 %";
    - "×1 + clutter extras";
    - checkpoint weights 0.30 / 0.30 / 0.40.
  - Then: "use whatever method is best".

## Question and design (as run, the "cs9" redesign, launched 2026-12-10 19:11 IST)

**Question:** does training on UP42 made CartoSat-like, with the 9 CartoSat scenes used only as appearance and clutter reference, beat the current hybrid recipes on the 16 distinct test scenes? Radar and missile are judged first.

| run | recipe it extends | init | batch | epochs (patience) | lr per 16 | warm-up |
|---|---|---|--:|---|--:|--:|
| `y8m_cs9` | `y8m_hn` (hybrid radar source) | v4 y8m best.pt (UP42-only) | 16 | 15 (15) | 0.0005 | 1 |
| `y11l_full_cs9` | `y11l_full` (hybrid missile source) | DOTA `yolo11l-obb.pt` | 12 | 45 (15) | 0.001 | 3 |

**Training data** (`data/set_cs9`, `config/set_summary.json`):
- **UP42:** 22,414 entries (the EXP-2026-11-29-01 `data/mix` UP42 part, v7-base labels). Instances:
  - radar 8,567;
  - missile 10,495;
  - vehicle 122,663.
- **CartoSat, 9 train scenes (v7 base):**
  - Object tiles ×1 (669 tiles; radar 6, missile 20 instances). Before this, `y11l_full` had object tiles ×4 and `y8m_hn` ×8 + extras.
  - Background tiles 1 + min(3, ⌈2·h_bg⌉) copies (11,328 entries: ×1 8,575 / ×2 854 / ×3 191 / ×4 118).
  - CartoSat share is 0.349.
- **Hard negatives** (`code/mine_hn9.py`): the EXP-2026-11-29-01 rule, with the UP42-only v4 y8m and y11l as miners.
  - 1,163 of 9,738 background tiles have h_bg > 0.
- **UP42 CartoSat look** (`code/cs_look.py`, applied on 50 % of UP42 loads):
  - scenes finer than 0.5 m GSD are taken down to 0.6 m and back;
  - contrast is multiplied by U(0.65, 0.95).
  - Check (`reports/look_check.json`): edge-strength median for sharp UP42 goes 0.142 → 0.085; CartoSat is 0.084.
- **Loss:** v4 confusion-weighted loss (`code/cal_loss.py`).
- **Checkpoint fitness:** 0.30 R@P30 radar + 0.30 R@P30 missile + 0.40 mAP50, on the tiles of the 17 test scenes.

**Evaluation** (`code/run_eval.sh`, `code/final.py`):
- The top-3 epochs go through the released package pipeline (4 TTA views, noisy-or, scene dedup).
- Scoring: 16 distinct scenes, v7 base GT, Delete dropped, IoU 0.3 / 0.5, F1-heavy (F1-optimal) and recall-heavy (F2-optimal) per-class cut-offs.
- Hybrid3 = per class, the best single model.

**Success criterion:** beat hybrid2 (EXP-2026-12-10-01) on F1-heavy MICRO7/MACRO7, or on recall-heavy recall at equal or better precision. Radar and missile are judged first.

## Execution

| step | time (IST) |
|---|---|
| tiles + mining | 12-10 18:45–19:11 |
| set_cs9 built; queue relaunched (pid 40161) | 12-10 19:11 |
| `y8m_cs9` training (15 epochs, ~20 min each) | 12-10 19:18 → 12-11 00:22 |
| eval (epochs 8, 13, 15) | → 12-11 02:31 |
| **Incident** | 12-11 02:32 |
| relaunch via `code/run_queue_cs9.sh` (frozen copy) | 12-11 03:19 |
| `y11l_full_cs9` training: early stop at 42 epochs (best epoch 27 + patience 15), ~30 min each | 12-11 03:29 → 12-12 00:32 |
| eval (epochs 27, 28, 31) | → 12-12 02:58 |
| QUEUE END | 12-12 02:59 |

- **The incident:**
  - At 12-10 19:54 IST, `code/run_queue.sh`, `code/build_set.py` and this record were rewritten on disk to the hn9 text, and `code/cs_look.py` disappeared. The cause is unknown.
  - The running bash read the changed script after the eval and exited without an error.
  - `y8m_cs9` had loaded everything at 19:18, so it is unaffected.
  - `cs_look.py` was restored from the session transcript (2,655 bytes = the size in the `__pycache__` header).
  - The reverted files were left as found.
- **Weights:** the 6 picked epochs (optimizer stripped) are in `artifacts/…/weights/`. Full runs are in the local scratchpad `exp1003_runs` (rebuildable, not durable).
- **Research code:** e5af44c, dirty (64 paths, mostly untracked artifacts).

## Results and failures

16 distinct cartosat_v7 test scenes, v7 base GT, IoU 0.3. Cells are TP / FP out of the objects present (missile 29, radar 22, tank 83).

### F1-heavy (F1-optimal cut-off per class)

| model | MICRO7 P / R / F1 | MACRO7 | missile | radar | tank | vehicle F1 | camo TP/FP |
|---|---|--:|---|---|---|--:|---|
| y11l_full (released) | 0.536 / 0.498 / 0.516 | 0.340 | **16 / 11** | 5 / 4 | 16 / 68 | 0.55 | 38 / 120 |
| y8m_hn (released) | 0.442 / 0.508 / 0.473 | 0.308 | 13 / 23 | **7 / 4** | 13 / 43 | 0.53 | 56 / 612 |
| y11l_val17_best | 0.511 / 0.536 / 0.523 | 0.321 | 12 / 15 | 5 / 6 | 15 / 66 | 0.58 | 75 / 404 |
| **y8m_cs9_e15** | 0.514 / 0.519 / 0.517 | 0.320 | 9 / 10 | 8 / 15 | 13 / 17 | **0.59** | 46 / 212 |
| **y11l_full_cs9_e27** | 0.494 / 0.530 / 0.511 | 0.314 | 9 / 13 | 6 / 8 | 11 / 4 | 0.58 | 66 / 366 |
| **y11l_full_cs9_e31** | 0.500 / 0.522 / 0.511 | 0.308 | 9 / 18 | 6 / 11 | 18 / 46 (F1 **0.24**) | 0.59 | 58 / 309 |
| hybrid2 | 0.539 / 0.531 / 0.535 | 0.380 | 16 / 11 | 7 / 4 | 21 / 76 | 0.58 | 35 / 35 |
| **hybrid3_f1** | 0.547 / 0.535 / **0.541** | **0.383** | 16 / 11 | 7 / 4 | 18 / 46 | 0.59 | 35 / 35 |

### Recall-heavy (F2-optimal cut-off per class)

| model | MICRO7 P / R | MACRO7 | missile | radar |
|---|---|--:|---|---|
| hybrid2 | 0.398 / 0.651 | 0.352 | 17 / 15 | 8 / 15 |
| hybrid3_f2 | 0.391 / 0.654 | 0.352 | 17 / 15 | 8 / 12 |
| y11l_full_cs9_e31 | 0.370 / 0.630 | 0.281 | 16 / **76** | 6 / 11 |
| y8m_cs9_e15 | 0.365 / 0.639 | 0.288 | 9 / 10 | 10 / 38 |

### Other views

- **IoU 0.5, F1-heavy:** hybrid3_f1 0.514 / 0.353 vs hybrid2 0.512 / 0.350.
- **Hybrid3 sources that changed vs hybrid2:**
  - vehicle (F1-heavy) → `y8m_cs9_e15` (cut 0.78);
  - tank (F1-heavy) → `y11l_full_cs9_e31` (0.21);
  - radar (recall-heavy) → `y8m_cs9_e8` (0.82);
  - aerial (recall-heavy) → `y8m_cs9_e13`.
  - Missile, radar (F1-heavy), camo, arty and smallvehicle are unchanged.
- **False alarms at the F1-heavy cut** (background / other class / localisation+duplicate):
  - vehicle: y8m_hn 1022/205/46 → y8m_cs9_e15 551/150/39;
  - camo: y8m_hn 363/237/12 → 131/74/7;
  - tank: y11l_full 21/47/0 → y11l_full_cs9_e27 3/1/0.

### Training-time vs scene-level

- `y11l_full_cs9` epoch 27 tile-level R@P30: missile 0.55, radar 0.25.
- Scene level at the F1 cut: missile 9/29, radar 6/22.
- The tile metric (overlapping tiles, 46RCT included, P ≥ 0.30 only) overstated missile.

## Conclusions and next steps

### What works

- **Clutter hard negatives from all 9 CartoSat scenes (background ×1–4) work for false alarms.**
  - `y8m_cs9` vs its parent `y8m_hn`: precision 0.442 → 0.514 and MICRO7 F1 0.473 → 0.517.
  - Background false alarms roughly halved: vehicle 1022 → 551, camo 363 → 131.
  - Tank confusion nearly disappears in `y11l_full_cs9`: other-class FP 47 → 1.
- **Vehicle and tank** from the new runs are the best single sources:
  - vehicle F1 0.59 (`y8m_cs9_e15`);
  - tank F1 0.24 with 46 FP instead of 76 (`y11l_full_cs9_e31`).
- **hybrid3_f1** = hybrid2 with vehicle from `y8m_cs9_e15` and tank from `y11l_full_cs9_e31`:
  - MICRO7 0.541 / MACRO7 0.383 vs 0.535 / 0.380;
  - IoU 0.5: 0.514 vs 0.512.
  - A small gain. Recall-heavy is unchanged (R 0.654 at P 0.391 vs R 0.651 at P 0.398).

### What does not work

- **Missile drops sharply:** 9/29 vs 16/29 for `y11l_full` (F1 −0.22 to −0.25 at the F1 cut).
  - The new models still localise missiles: `y11l_full_cs9_e31` finds 16/29 at the recall cut.
  - But they give missile scores to many vehicles and background objects (76 false at that cut), so missile no longer separates from vehicle by score.
  - The likely cause is removing the CartoSat object repeats (×4 / ×8 → ×1; only 20 CartoSat missile instances). UP42 missiles, even with the CartoSat look, do not teach what a CartoSat missile site looks like versus a vehicle park.
  - Object ×1, the look and the fitness weights changed together, so this run cannot separate their effects.
- **Radar:** no gain. At best 8/22, but with 15 false; `y8m_hn` stays at 7/22 with 4 false.
  - Radars under ~14 m remain the limit (EXP-2026-12-09-01).
- **Full-length YOLO11-L from DOTA on cs9:** MICRO7 F1 0.511, below `y11l_full` (0.516) and `y11l_val17_best` (0.523).
  - Higher recall, lower precision. It helps only tank and aerial.
- **The UP42 CartoSat look:** no measurable benefit on radar/missile in this design. It was not ablated, so it cannot be judged in isolation.

### Next steps (proposals, not authorized)

- Ablate one factor at a time on the y8m recipe (~7.5 h each):
  - CartoSat object ×4 with clutter extras, look on;
  - the same with look off.
  - This tells whether missile needs the CartoSat object repeats or whether the look hurts.
- Hybrid3_f1 can replace hybrid2 if the researcher wants the small gain: vehicle and tank sources change, radar and missile are unchanged.
  - Not promoted: models/BEST is the researcher's call.
- Evidence:
  - `artifacts/…/reports/final.md` and `final.json`;
  - `preds/hybrid3_{f1,f2}/`, `config/hybrid3.yaml`;
  - `reports/results_*.csv`, `logs/fitness_*.jsonl`.
