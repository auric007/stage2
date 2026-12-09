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

## Results and failures

Pending.

## Conclusions and next steps

Pending.
