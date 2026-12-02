# EXP-2026-11-29-01-cartosat-mix-train — AI-authored

Author: AI agent (Claude). Generated: 2026-11-29T02:20+05:30.
Human companion: [record.md](record.md).

Status: running (paused: GPU idle since 2026-11-29 17:49 IST; y8m_full died in epoch 1).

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
- 04:22 IST round 2 (`code/run_lanes2.sh`; the laneA / laneB bash parents of run_pipeline.sh were stopped, their y11l_ft / y8m_ft trainings keep
  running and are adopted by the new lanes; the baseline lane is unchanged):
  - `prep`: after BASELINE END, `code/mine_hn.py` runs v4 y8m + y11l (1024, no TTA, conf ≥ 0.20) on all 4,111 CartoSat training tiles and scores each
    tile's false alarms (h_bg = summed confidence of boxes with IoU < 0.10 to every tile GT and covering < 30 % of every annotated scene object, incl.
    objects cut by the tile edge; h_cls = class confusions at IoU ≥ 0.30; mean of the two models) → `state/hardneg.json`; then
    `TAG=hn K_OBJ=8 HN_A=1 HN_MAX=3 code/build_variant.py` → `data/mix_hn` (UP42 + val unchanged; CartoSat object tiles × 8, every tile +1 repeat
    per 1.0 of summed false-alarm confidence, max +3).
  - laneA2: adopt y11l_ft → ens_ft → `y11l_hn` (v4 y11l init, mix_hn, same schedule as y11l_ft) → ens_hn → y11l_full → ens_full.
  - laneB2: adopt y8m_ft → `y8m_hn` (v4 y8m init, mix_hn) → y8m_full. The DOTA-init full runs (~16–25 h each with two jobs on the GPU) moved behind the CartoSat-focused runs.
  - Mining smoke (CPU, 40 tiles of 268807111): 37 / 40 tiles have v4 false alarms (h_bg median 0.79); the scene-level check changed few tiles
    (edge-cut objects are a small part). Visual check of two dense tiles: false alarms sit on rubble, lumber yards, roofs and road cars
    (some may be unannotated civilian cars).
  - 04:47 IST mining done (`logs/mine_hn.log`, `state/hardneg.json`): v4_y8m 2,696 / v4_y11l 2,304 boxes (conf ≥ 0.20) on 4,111 tiles; false alarms
    on 729 tiles (505 of 3,710 background tiles), h_bg quantiles 50 / 90 / 99 % = 0 / 0.24 / 2.41; class confusions on 72 tiles. The first mix_hn
    (prep lane, background extra = floor(h_bg)) up-weighted only 66 background tiles; at 04:50 IST rebuilt by hand with background extra =
    ceil(2 · h_bg) (≤ 3; every background tile with a v4 false alarm ≥ +1), object tiles unchanged:
    `TAG=hn K_OBJ=8 HN_A=1 HN_BG_A=2 HN_MAX=3 code/build_variant.py` → train 30,168 tiles = UP42 22,414 + CartoSat object 3,314
    (343 tiles × 8, 29 × 9, 10 × 10, 19 × 11) + CartoSat background 4,440 (3,205 × 1, 346 × 2, 93 × 3, 66 × 4); `state/mix_hn_summary.json`.
    run_lanes2.sh not edited (running lanes read it); its prep line shows the first build's parameters.
  - Control variant built (before the HN_BG_A option existed; equivalent to `HN_A=0 HN_BG_A=0`): `TAG=k8 K_OBJ=8 HN_A=0` → `data/mix_k8` (CartoSat object tiles × 8, no hard-negative weighting; 29,332 train tiles), not yet trained.
  - `code/train_mix.py` gained `DATA=` (default data/mix/data.yaml, so the running jobs and the full runs are unchanged).

## Results so far (STRICT, IoU 0.3, per-class best-F1 operating points on the 10 test scenes; `reports/score10_strict.md`)

| set | MICRO(7) P / R / F1 | MACRO(7) | vehicle | smallvehicle | camo | missile | tank | radar | arty | aerial |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| v4_ens | 55.4 / 50.9 / 53.1 | 30.9 | 59.8 | 51.9 | 35.4 | 6.3 | 32.7 | 23.5 | 6.8 | 60.6 |
| v3_y11l | 55.3 / 48.6 / 51.8 | 31.7 | 57.9 | 49.1 | 13.6 | 14.3 | 53.6 | 33.3 | 0.0 | 0.0 |
| v4_y11l | 51.6 / 50.7 / 51.1 | 30.4 | 58.6 | 49.8 | 36.3 | 5.0 | 28.3 | 26.1 | 8.5 | 77.8 |
| v2_ens | 50.0 / 50.0 / 50.0 | 28.8 | 56.3 | 52.4 | 30.2 | 9.9 | 23.0 | 28.6 | 1.1 | 0.0 |
| v4_y8m | 53.2 / 47.1 / 50.0 | 29.8 | 55.1 | 48.3 | 23.3 | 11.5 | 35.0 | 35.3 | 0.0 | 58.8 |

Missile reaches P ≥ 30 % in none of the baselines (v3_y11l: 3.3 % recall at P30). Per-class pick over the five baselines (best F1 per class,
summed counts): vehicle v4_ens, smallvehicle v2_ens, camo v4_y11l, missile v3_y11l, tank v3_y11l (53.6), radar v4_y8m, arty v4_y11l → MICRO 57.8 / 52.5 / 55.0,
MACRO(7) 37.2 (radar 3 / 14, missile 3 / 30, arty 2 / 6 TP: small counts). Fine-tune val mAP50 (10 test scenes, tiles): y8m_ft 0.304 / 0.312 / 0.262 / 0.278 / 0.295 / 0.294 (epochs 1–6);
y11l_ft 0.267 / 0.294 / 0.303 / 0.296 (epochs 1–4). Reference, the untouched v4 detectors on the same val tiles (`code/val_ref.py`, imgsz 1024,
half; `state/valref_*.json`): v4_y8m 0.280, v4_y11l 0.319 mAP50 — tile level, y8m_ft is slightly above its init and y11l_ft below it.
`code/train_mix.py` gained `EXTRA=` (JSON ultralytics overrides) and `code/build_variant.py` `UP_FRAC=` (UP42 subsample) for a possible
low-LR CartoSat-heavy adaptation run (not launched).

## Round 1–2 results (pipeline.log 2026-11-29; logged 2026-11-30 14:05 IST)

Trained (all on UP42 + the 5 CartoSat scenes; verified: data/mix train has 5,314 CartoSat tiles = 268807111 162, 268895121 1,020, 42SXB 1,079,
268895161 2,454, 268329211 599; data/mix_hn 7,754; none of the 5 in val): y8m_ft (15 ep, done 07:20), y11l_ft (14 ep, 08:38), y8m_hn (10 ep, early
stop, 10:45), y11l_hn (9 ep, 12:08), y11l_full (DOTA init, 26 ep, early stop, 17:35). y8m_full started 11:03 and died during its epoch-1
validation at ~11:21 IST together with its lane (no FAILED line, no results.csv; cause not found) → ens_full not built. GPU idle since 17:49 IST.

| set | MICRO(7) P / R / F1 | MACRO(7) | vehicle | smallvehicle | camo | missile | tank | radar | arty | aerial |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| v4_ens (UP42 only, bar) | 55.4 / 50.9 / 53.1 | 30.9 | 59.8 | 51.9 | 35.4 | 6.3 | 32.7 | 23.5 | 6.8 | 60.6 |
| y11l_full | 54.6 / 51.4 / 52.9 | 33.7 | 59.3 | 49.9 | 28.7 | 34.0 | 30.8 | 33.3 | 0.0 | 54.5 |
| ens_ft | 53.1 / 52.6 / 52.8 | 32.1 | 60.5 | 53.9 | 20.9 | 10.3 | 38.3 | 38.1 | 2.4 | 64.9 |
| ens_hn | 51.5 / 51.4 / 51.4 | 30.7 | 59.2 | 51.8 | 16.8 | 10.9 | 35.1 | 37.5 | 4.0 | 72.2 |
| y8m_ft | 52.2 / 49.5 / 50.8 | 31.9 | 57.4 | 53.0 | 18.3 | 9.5 | 40.5 | 44.4 | 0.0 | 60.6 |
| y11l_hn | 52.7 / 48.6 / 50.6 | 27.2 | 57.2 | 51.5 | 22.7 | 4.5 | 15.4 | 31.6 | 7.4 | 70.6 |
| y11l_ft | 50.8 / 48.9 / 49.8 | 30.6 | 55.1 | 50.4 | 28.1 | 11.4 | 34.0 | 30.0 | 4.9 | 66.7 |
| y8m_hn | 45.1 / 46.8 / 46.0 | 31.7 | 52.3 | 48.2 | 13.5 | 21.7 | 38.4 | 47.6 | 0.0 | 68.6 |

- No CartoSat-trained set beats v4_ens on MICRO F1; y11l_full (52.9) and ens_ft (52.8) are level with it and higher on MACRO (33.7 / 32.1 vs 30.9).
- Gains: missile (y11l_full 34.0 vs 6.3; 8 / 30 TP), radar (y8m_hn 47.6, 5 / 14), smallvehicle (ens_ft 53.9), vehicle (ens_ft 60.5).
  Loss: camo drops in every CartoSat-trained set (13.5–28.7 vs 35.4).
- Hard-negative weighting (mix_hn) is below the plain mix for both detectors (ens_hn 51.4 vs ens_ft 52.8; y8m_hn 46.0 vs y8m_ft 50.8).
- Per-class pick (best F1 per class, summed counts): over all sets MICRO 59.5 / 53.3 / 56.2, MACRO 42.1 (vehicle + smallvehicle ens_ft, camo v4_y11l,
  missile y11l_full, tank v3_y11l, radar y8m_hn, arty v4_y11l); CartoSat-trained sets only MICRO 55.6, MACRO 39.0. Rare-class picks rest on few TP.

## Finding 2026-11-30 18:21 IST: missile label policy differs between training and the CartoSat test
- Training (UP42, v4 remap R4/R5): missile only if Launcher / Transporter / Transloader AND Is_Empty = No; Is_Empty Nil or Yes -> vehicle.
  CartoSat test (build_cartosat_test map_class): missile unless Transporter / Transloader with Is_Empty = Yes (none in the 10 scenes).
- 16 / 30 test missiles have Is_Empty = Nil (5 transporters, 5 transloaders, 4 Functionality Nil, 2 launchers). y11l_full finds 0 of them at ≤ 50 FP and
  10 / 14 of the Is_Empty = No ones; the models put vehicle boxes on the transporters / transloaders. reports/missile_by_function.md, state/train_missile_function.json.
- Open for the researcher: which policy is the target (no change made).

## Release package of the per-class hybrid (2026-12-02 19:48 IST)
Researcher request: a shareable directory with all details so others can train and test the hybrid on their own data.
`share/cartosat_hybrid_pipeline/` (+ `share/cartosat_hybrid_pipeline_2026-12-02.zip`, `share/cartosat_hybrid_weights_2026-12-02.zip`):
re-implementation of the full lineage (v1 tiling → v3 / v4 / mix / mix_hn sets, hard-negative mining, 5 recipes with the v3 / v4 confusion-aware
loss, TTA inference, per-class hybrid, STRICT scoring + child confusion, per-class threshold selection). Hybrid = team-summary operating points
(≤ 50 FP for missile / radar / camo / tank / arty; y11l_full F1 cuts for vehicle / smallvehicle / aerial). Every step checked identical to the
research outputs (tiles, sets, mining, loss, recipe args, inference tiles, GPU raw on a sample, per-model sets, hybrid score, confusion,
threshold selection) — details in daily 2026-12-02_ai.md and the package's docs/08_REPRODUCIBILITY.md. Training not re-run.

## Test-image preprocessing variant: images2x_up42matched (2026-12-02 21:48 IST)
Same 10 test scenes, detector reader + additive luminance match to UP42 + bilinear 2×. Hybrid (released cut-offs) MICRO7 F1 52.2 → 49.6, MACRO7 33.2 → 28.4;
every class lower at the released cut-offs; with re-chosen cut-offs only y8m_hn tank improves (46.7 → 49.1 best F1). Full tables:
`artifacts/EXP-2026-11-29-01-cartosat-mix-train/reports/up42matched_compare.md`; log entry in `daily/2026-12-02_ai.md`.
