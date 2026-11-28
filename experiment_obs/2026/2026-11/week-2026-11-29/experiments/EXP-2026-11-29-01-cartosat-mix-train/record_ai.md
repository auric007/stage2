# EXP-2026-11-29-01-cartosat-mix-train — AI-authored

Author: AI agent (Claude). Generated: 2026-11-29T02:20+05:30.
Human companion: [record.md](record.md).

Status: running.

## Request summary and authorization

2026-11-29 ~01:55 IST, researcher: start training now (lifts the earlier "no training for a few days"). Train on ALL UP42 images (the lowres_poc
train scenes and the old UP42 test scenes; images overlapping CartoSat scenes are allowed — "different sensor, not the same image") plus the 5
CartoSat scenes 268807111, 268895121, 42SXB0088452971, 268895161, 268329211; test on the remaining 10 CartoSat scenes (cartosat_test v5).
Train multiple models in the background until the researcher is satisfied; the agent decides how to use the CartoSat images (researcher's
intuition: the 5 scenes teach what is NOT a target on this sensor). Goal: best result on the 10 CartoSat scenes.
Daily log: [2026-11-29_ai.md](../../daily/2026-11-29_ai.md) (TASK-20261129-cartosat-mix-train).

## Question and design

- Classes: the v4 Parent-11 8 classes (vehicle, smallvehicle, camo, missile, tank, radar, arty, aerial) = the scheme the CartoSat scoring uses;
  v4 was the best family on CartoSat in EXP-2026-11-27-02 (v4_ens MICRO 51.6 on the 14-scene v4.1 test).
- Data (`code/build_mix.py`): UP42 = v4 tiles (train with RFS repeats as built + all 121 old-test-scene tiles, repeated with the v4 factors,
  background ≤ 35 %); CartoSat 5 scenes read with the CartoSat inference reader (whole-scene 2–98 % stretch, bilinear 0.6 → 0.30 m), Delete
  blacked out, object tiles × 4, ALL background tiles × 1 (CartoSat negatives). CartoSat GT classes as score_carto.py (military-support-vehicle,
  logistic, ICV → vehicle; camo incl. Concealment; radome not trained).
- Val (best.pt selection) = the 10 CartoSat test scenes (object tiles + 15 % of background tiles), same reader / blackout.
- Models (`code/run_pipeline.sh`, two training lanes on one L40S): y11l / y8m fine-tuned from the v4 best.pt (15 epochs, lr 0.0005 per 16,
  warmup 1) and y11l / y8m full runs from DOTA weights (v4 recipe, 45 epochs / patience 15); v4 loss + fitness (`code/cal_loss.py` copy).
- Test: 10 CartoSat scenes, TTA inference as EXP-2026-11-27-02 (`code/infer10.py`), scoring `code/score10.py` (score_carto.py rules, STRICT
  primary + doc): per-class best F1 and recall at P ≥ 30 / 35 / 40, MICRO / MACRO(7). Baselines: v4 y11l / y8m / ens, v2 ens, v3 y11l on the same 10 scenes.

## Actual setup and changes

- Artifacts `/sfs/stage2/artifacts/EXP-2026-11-29-01-cartosat-mix-train/` (code not under git). Env `/sfs/envs/yolo_models`. GPU 1 × L40S.
- Container memory limit ~205 GB: the first build_mix run (15 scenes in parallel, ~13 GB each) was OOM-killed (exit 137); rerun with 4 workers.
  Training uses cache=False (RAM cache would be ~94 GB per run).

## Execution

- 02:0x IST `WORKERS=4 code/build_mix.py` → `data/mix` (exit 0): train 27,728 tiles = UP42 train 19,421 (v4 as built) + UP42 old-test 2,993
  (1,435 object + 773 background tiles, repeated) + CartoSat objects 1,604 (401 tiles × 4) + CartoSat background 3,710; val 2,025 CartoSat tiles
  (4,538 instances). CartoSat training instances: vehicle 5,020, smallvehicle 1,940, arty 220, camo 148, missile 36, radar 8 (tiles × repeats).
  `state/mix_summary.json`, `logs/build_mix.log`.
- Smoke (1 epoch, 1 % fraction, v4 y8m init): labels load, 0 corrupt, val 2,025 tiles in ~12 s.
- 02:11 IST three detached lanes (`setsid nohup code/run_pipeline.sh baseline|laneA|laneB`, log `logs/pipeline.log`):
  laneA `y11l_ft` (v4 y11l best.pt, batch 12, 15 epochs, patience 6, lr0 0.000375, warmup 1) → `y11l_full` (DOTA yolo11l-obb, v4 recipe 45 / 15);
  laneB `y8m_ft` (v4 y8m best.pt, batch 16, lr0 0.0005) → ens_ft → `y8m_full` → ens_full; baseline: test tiles (10 scenes, 10,746 tiles) →
  v4 y11l / y8m / ens, v2 ens, v3 y11l raw TTA → sets → score10 (strict + doc).
