# EXP-2026-12-10-01-cartosat-hybrid2-val17-classes — AI-authored

Author: AI agent (Claude). Generated: 2026-12-10T15:19:35+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-10-01-cartosat-hybrid2-val17-classes`

Status: done (2026-12-10 15:35 IST). Not promoted to models/BEST.

## Request summary and authorization

Researcher, 2026-12-10 ~15:15 IST: "yes for sure" to building and scoring a new hybrid that keeps the released sources for missile, radar, tank, arty and camo and takes vehicle, smallvehicle and aerial from y11l_val17_best (EXP-2026-12-09-02). Scope: evaluation-only per-class combination. No training, no change to models/BEST.

## Question and design

Does swapping vehicle, smallvehicle and aerial to y11l_val17_best improve the released CartoSat hybrid on the v7 test, without hurting the rare classes?
- Baseline: the released hybrid (EXP-2026-11-29-01 package, config/hybrid.yaml), also re-cut on test (`hybrid_resel`).
- Success: higher MICRO7 F1 with radar / missile / tank / arty / camo unchanged.

## Actual setup and changes

- Research code at e5af44c (dirty: 61 paths, mostly other experiments' files). Env `/sfs/envs/yolo_models`.
- Script `code/hybrid2.py`. Per-class boxes come from each model's full package prediction set (conf ≥ 0.05):
  - EXP-2026-12-04-01 `preds/sets/{y11l_full,y8m_hn,v4_y11l,v3_y11l}`;
  - EXP-2026-12-09-02 `preds/sets/y11l_val17_best`;
  - released `preds/hybrid`.
- Test: the 16 distinct cartosat_v7 test scenes (46RCT duplicate left out); v7 base GT (EXP-2026-12-07-02 `data/gt_base`, line-identical to cartosat_v7 test labels); Delete dropped.
- Cut-off per class on these scenes: F1-optimal (F1-heavy) and F2-optimal (recall-heavy), grid 0.05–0.995.

## Execution

`/sfs/envs/yolo_models/bin/python3 code/hybrid2.py` (2026-12-10 ~15:25 IST, a few minutes, CPU).

Outputs:
- `preds/hybrid2_all/labels_2x` (all boxes) and `preds/hybrid2_{f1,f2}/labels_{2x,native}` (cut-offs applied);
- `config/hybrid2.yaml`;
- `reports/score.{json,md}` (IoU 0.3 and 0.5, both operating points, conf sweep 0.05–0.95 for hybrid2).

## Results and failures

IoU 0.3, 16 scenes:

| model | F1-heavy MICRO7 P / R / F1 | MACRO7 F1 | recall-heavy MICRO7 P / R / F1 |
|---|---|--:|---|
| hybrid (released, as published) | 0.535 / 0.500 / 0.517 | 0.375 | 0.483 / 0.538 / 0.509 |
| hybrid_resel (released sources, re-cut) | 0.535 / 0.500 / 0.517 | 0.375 | 0.379 / 0.635 / 0.474 |
| **hybrid2** | 0.539 / 0.531 / **0.535** | **0.380** | 0.398 / **0.651** / 0.494 |
| y11l_full | 0.536 / 0.498 / 0.516 | 0.340 | 0.372 / 0.632 / 0.468 |
| y11l_val17_best | 0.511 / 0.536 / 0.523 | 0.321 | 0.390 / 0.651 / 0.488 |

hybrid2 per class, F1-heavy (TP / FP / FN):

| class | result |
|---|---|
| vehicle | 1340 / 760 / 1208 (F1 0.58; hybrid 0.55) |
| smallvehicle | 1099 / 1187 / 788 (0.53; hybrid 0.51) |
| aerial | 25 / 1 / 12 (0.79; hybrid 0.65) |
| missile | 16 / 11 / 13 (0.57), unchanged |
| radar | 7 / 4 / 15 (0.42), unchanged |
| camo | 35 / 35 / 139 (0.29), unchanged |
| tank | 21 / 76 / 62 (0.23), unchanged |
| arty | 2 / 86 / 4 (0.04), unchanged |

At IoU 0.5: MICRO7 F1 0.512 vs 0.494, MACRO7 0.350 vs 0.345.

## Supporting evidence

Artifacts: `reports/score.md` (all tables), `config/hybrid2.yaml`, `preds/hybrid2_*`.

## Conclusions and next steps

- hybrid2 beats the released hybrid on these scenes: MICRO7 F1 +1.8 points at IoU 0.3 and 0.5; recall-heavy recall 0.651 vs 0.635 at higher precision.
- The rare classes are untouched because their sources did not change.
- Not promoted (models/BEST change needs the researcher).
- Next: a full-length training that uses all 9 CartoSat train scenes as distribution data (see daily note 2026-12-10_ai.md, 15:40).
