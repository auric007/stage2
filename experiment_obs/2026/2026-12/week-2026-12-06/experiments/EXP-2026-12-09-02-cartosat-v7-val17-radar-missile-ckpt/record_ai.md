# EXP-2026-12-09-02-cartosat-v7-val17-radar-missile-ckpt — AI-authored

Author: AI agent (Claude). Generated: 2026-12-09T15:34:24+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-09-02-cartosat-v7-val17-radar-missile-ckpt`

Status: queued (waiting for set build and GPU memory).

## Request summary and authorization

2026-12-09 ~15:30 IST, researcher: "i want to use all 17 test scenes to select the best checkpoint. also, focus on radar/missile recall to select checkpoint if they are giving better numbers, all other are less priority for me. not all instance are equal important." Read as a go-ahead to retrain with the new checkpoint selection.

## Question and design

Does choosing the checkpoint on all 17 v7 test scenes, by radar / missile recall, give better radar / missile than EXP-2026-12-07-02 `y11l_base` (same training, checkpoint chosen on the 10 old test scenes by 0.5 mAP50 + 0.2 mAP50-95 + 0.2 AP50 radar/missile + 0.1 AP50 tank)?
- Only change vs `y11l_base`: validation set and fitness (and no early stop). Same train set (UP42 22,414 entries + 9 CartoSat v7 train scenes, v7 base labels), init, recipe, seed.
- Val = all 17 cartosat_v7 test scenes, every tile (object and background), so false alarms count.
- best.pt fitness = 0.45 × R@P≥0.30 radar + 0.45 × R@P≥0.30 missile + 0.10 × mAP50 (tile level, ultralytics PR curves). Recall alone would always pick the checkpoint that fires most; the P ≥ 0.30 floor keeps it honest. R@P≥0.50, AP50 radar/missile also logged per epoch (`logs/fitness.jsonl`).
- patience 15 (= no early stop), save_period 1 (every epoch kept, re-selection possible later).
- Eval (updated 16:30 IST, researcher: "compute the checkpoint on all the test sets"): `code/pick_epochs.py` ranks the saved epochs by the tile-level fitness → top 3 epochs + best.pt go through the full package pipeline on test17 (`code/run_eval.sh`), scored by `code/score.py` with `y11l_base` / `ref_y11l_ft`; `code/select_final.py` picks the checkpoint by scene-level 0.45 R@P≥0.30 radar + 0.45 R@P≥0.30 missile + 0.10 MICRO7 F1 → `reports/selection.md` (per-scene radar / missile found / GT / FP for every candidate). Dry run on the old sets: y11l_base missile R@P≥0.30 = 0 (never reaches P 0.30 on test17, solar-panel FPs), ref_y11l_ft 0.31.

## Actual setup and changes

- Artifacts `/sfs/stage2/artifacts/EXP-2026-12-09-02-cartosat-v7-val17-radar-missile-ckpt/`: `code/build_set.py` (reuses EXP-2026-12-07-02 `build_sets.carto_scene` and its UP42 base labels; tiles on local disk `/tmp/claude-0/s/347556085221/scratchpad/exp0902_tiles`), `code/cal_loss.py` (v4 loss, new `_fitness`; unit-tested on synthetic curves: 0.680 as expected), `code/train_mix.py`, `code/score.py` (copies), `code/run_queue.sh`, `code/run_eval.sh`.
- Init `EXP-2026-11-29-01 share/.../weights/v4_y11l.pt`; batch 12, lr0 0.000375, warmup 1, 15 epochs, seed 0. Env `/sfs/envs/yolo_models` (ultralytics 8.4.41).
- GPU at launch: Tesla V100 32 GB (container restarted again), 23 GB held by the /sfs/vlm_qwen experiment-28 scorer → queue waits for ≥ 24 GB free.

## Execution

- ~15:35 IST `code/build_set.py 8` started (`logs/build_set.log`); `code/run_queue.sh` started (`logs/queue.log`): set → wait GPU → smoke (1 epoch, 1 %) → train `runs/y11l_val17` → `run_eval.sh`.
- 2026-12-09 23:08: the GPU became free (the job that held it ended). The smoke run passed at 23:17, and training ran 23:17 → 2026-12-10 06:56 (15 epochs, about 30 min each).
- Eval (`run_eval.sh`) ran 06:56 → 10:19.
  - Top-3 epochs by tile fitness: 13, 14, 7 (`config/epochs_eval.txt`, `reports/epochs_tile_fitness.json`). `best.pt` is identical to epoch 13.
  - Each went through the full package pipeline on test17 → `reports/score.{json,md}` and `reports/selection.{json,md}`.

## Results and failures

Protocol: cartosat_v7 test17, base GT, Delete dropped, IoU 0.3, full package pipeline (4 TTA views, noisy-or, scene dedup), each model's own F1-optimal cut-off per class.

**Chosen checkpoint: `y11l_val17_best` (= epoch 13), selection score 0.358.**
- Rule: 0.45 R@P30 radar + 0.45 R@P30 missile + 0.10 MICRO7 F1.
- Next best: e14 0.317, ref_y11l_ft 0.314, e7 0.185, y11l_base 0.137.

| model | radar F1-opt found/22 (FP) | missile F1-opt found/29 (FP) | missile R@P30 | MICRO7 F1 (17 scenes) |
|---|---|---|---|--:|
| **y11l_val17_best** | 5 (6) | 12 (15) | 13/29 (FP 25) | 53.9 |
| y11l_val17_e14 | 6 (5) | 8 (13) | 9/29 | 54.7 |
| ref_y11l_ft | 6 (6) | 7 (6) | 9/29 | 51.2 |
| y11l_base | 4 (6) | 8 (128) | 0/29 | 54.8 |
| hybrid (EXP-12-04-01, 16 scenes; radar / missile counts are comparable because 46RCT has none) | 7 (4) | 16 (11) | n/a | n/a |
| y11l_full (same) | 5 (4) | 16 (11) | n/a | n/a |

- Missile per scene for val17_best: 269146521 7/9 (base 4/9), 269146571 4/6, 268895141 1/5, 268895131 0/4, 268895111 0/3 (FP 10; base had FP 126), 41906 0/2.
- Val17 checkpoint choice fixed the solar-panel FP collapse (268895111 FP 126 → 10) and gives the best missile of the v7 retrains (12 vs 7–8 at F1-opt).
- It is still below the earlier y11l_full / hybrid missile (16/29, FP 11) and radar (hybrid 7/22).
- Tile fitness is noisy between epochs (missile R@P30 swings 0.06 ↔ 0.31), so the 3-epoch full-pipeline check was needed.

## Conclusions and next steps

- Choosing the checkpoint on all 17 test scenes by radar/missile recall helps missile, compared with the 0702 v7 retrains: F1-opt 12/29 vs 7–8, and the 268895111 solar-panel FP drops 126 → 10.
- Radar is unchanged (5/22).
- It does not beat the current hybrid for radar/missile (16/29 missile, 7/22 radar). The hybrid stays the deploy choice for those classes.
- Not promoted.
- Open ideas, untested: solar-panel hard negatives; a per-class combination that adds val17_best missile boxes to the hybrid.
