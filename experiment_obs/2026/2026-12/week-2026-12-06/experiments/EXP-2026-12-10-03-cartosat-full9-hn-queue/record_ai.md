# EXP-2026-12-10-03-cartosat-full9-hn-queue — AI-authored

Author: AI agent (Claude). Generated: 2026-12-10T18:41:08+05:30. Redesigned 2026-12-10 19:10 IST (see below).
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-10-03-cartosat-full9-hn-queue`

Status: running (first launch 18:45 IST; relaunched with the redesign at 19:11 IST).

## Request summary and authorization

- **2026-12-10 ~18:40 IST**, researcher, quoting the proposed next step of EXP-2026-12-10-01: "can you queue all this experiment and in the end tell, which one is working or not working and why?" This is the go-ahead for:
  - hard-negative mining on all 9 scenes;
  - the y8m_hn recipe on 9 scenes;
  - full-length YOLO11-L;
  - top-3-epoch scoring plus hybrid3.
- **~18:55 IST**, researcher, on the checkpoint rule: radar/missile should carry a *slightly* higher weight when choosing checkpoints.
- **~19:00 IST**, researcher, on "object tiles repeated ×8", verbatim: "the objective for use to train a better model on up42 that perform well on cartosat, these 9 images just for reference what cartosat looks like because sensor is different. those radar/missile in up42 might not represent all type of radar/missile because the intraclass variance is so much. so just do not overfit on cartosat radar/missile. use up42 radar missile in usable format".
- **~19:10 IST**, answers to three questions: all three recommended options were chosen, plus "use whatever method is best … whatever works".
  - UP42 0.6 m look on 50 % of loads;
  - CartoSat ×1 plus clutter extras;
  - checkpoint weights 0.30 / 0.30 / 0.40.
- The first launch was stopped at 18:59 IST before any training. Tiles and hard-negative mining from it are reused unchanged; the ×8 set `set_hn9` was never built.

## Question and design

**Question:** can a detector trained on UP42 classes work better on the 17 CartoSat test scenes when:
- UP42 imagery is shown in a CartoSat-like look, and
- the 9 CartoSat training scenes act only as a reference for the sensor's appearance (no repeated objects, extra weight only on clutter that fools UP42 models)?

Radar and missile are judged first, at both recall-heavy and F1-heavy points.

| run | recipe it extends | init | batch | epochs (patience) | lr per 16 | warm-up |
|---|---|---|--:|---|--:|--:|
| `y8m_cs9` | `y8m_hn` (EXP-2026-11-29-01 laneB2; the hybrid's radar source) | v4 y8m best.pt (UP42-only) | 16 (12 if the smoke test runs out of memory) | 15 (15 = all kept) | 0.0005 | 1 |
| `y11l_full_cs9` | `y11l_full` (EXP-2026-11-29-01 laneA2; hybrid source for missile, vehicle, smallvehicle, aerial) | DOTA `yolo11l-obb.pt` | 12 | 45 (15) | 0.001 | 3 |

Common to both runs:
- v4 loss (`code/cal_loss.py`), AdamW, imgsz 1024, same augmentation, seed 0; every epoch saved.
- **Checkpoint fitness** = 0.30 R@P30 radar + 0.30 R@P30 missile + 0.40 mAP50, on the tiles of all 17 test scenes. This changes EXP-2026-12-09-02's 0.45 / 0.45 / 0.10.

**Training set `set_cs9`** (`code/build_set.py`): 34,411 entries.
- UP42: 22,414 entries (UP42 train + old UP42 test tiles of EXP-2026-11-29-01 `data/mix`), v7-base labels (= v4 labels).
- CartoSat: every tile of the 9 cartosat_v7 TRAIN scenes **once**. That is 669 object tiles, with no radar/missile floors and no extras.
- Background tiles: 1 + min(3, ⌈2·h_bg⌉) copies, giving 11,328 background entries (8,575 ×1, 854 ×2, 191 ×3, 118 ×4).
  - h_bg = summed confidence of false alarms by the UP42-only v4 y8m/y11l on that tile (`code/mine_hn9.py`).
  - This is the EXP-2026-11-29-01 rule applied to 9 scenes; it teaches the model that CartoSat clutter is not a target.
- CartoSat is 34.9 % of the epoch, almost all background.
- Validation: every tile of the 17 test scenes (18,698).

**UP42 "CartoSat look"** (`code/cs_look.py`):
- Applied at image load time, training only, UP42 tiles only, on 50 % of loads. The other 50 % stay unchanged, so every UP42 object is seen both ways.
- Scenes with native GSD < 0.5 m (11,346 of 22,414 entries): a 0.6 m round trip, i.e. downsample 2× with area averaging, then bilinear back to 0.30 m px. This is the same path a 0.6 m CartoSat scene takes.
- All UP42 tiles: contrast × U(0.65, 0.95) around the tile mean; no-data pixels stay 0. No noise is added.
- The look was measured before use (`code/look_check.py`, `reports/look_check.json`, 300 random tiles per group, medians):

| group | edge strength std(Lap)/std(gray) | contrast (gray std) | noise |
|---|--:|--:|--:|
| CartoSat train tiles | 0.084 | 38.3 | 0.33 |
| UP42 GSD < 0.5 m, as is | 0.142 | 50.3 | 0.49 |
| UP42 GSD < 0.5 m, 0.6 m round trip | **0.085** | 49.8 | 0.33 |
| UP42 GSD ≥ 0.5 m, as is | 0.098 | 51.2 | 0.33 |
| UP42 GSD ≥ 0.5 m, round trip (not used: too blurry) | 0.064 | 50.9 | 0.33 |

**Hard-negative mining on the 9 training scenes:**
- v4_y8m found 5,247 false alarms and v4_y11l 4,403, at confidence ≥ 0.20.
- 1,163 of the 9,738 background tiles have h_bg > 0.
- The worst scene is 268807111, with false alarms on 72 of its 78 tiles.

**Evaluation** (`code/run_eval.sh`, `code/final.py`):
- The top-3 epochs by fitness go through the released package pipeline: 4 TTA views, noisy-or, scene dedup.
- Scoring is on the 16 distinct test scenes with v7 base GT, at IoU 0.3 and 0.5:
  - F1-heavy: per-class F1-optimal cut-off;
  - recall-heavy: per-class F2-optimal cut-off.
- **hybrid3**: per class, the best single model among all candidates.
- **"Why" evidence:**
  - each new run against the recipe it extends (`y8m_hn` / `y11l_full`) and against `y11l_val17_best`;
  - false alarms at the F1-heavy cut split into background / other class / localisation+duplicate;
  - hard-negative counts per training scene.
- **Success criterion:** beat hybrid2 (EXP-2026-12-10-01) on recall-heavy recall at equal or better precision, or on F1-heavy MICRO7/MACRO7. Radar and missile are judged first.

## Actual setup and changes

- Research code e5af44c (dirty, 63 paths, mostly untracked artifacts).
- New scripts in `artifacts/EXP-2026-12-10-03-cartosat-full9-hn-queue/code/`: `build_set.py`, `mine_hn9.py`, `cs_look.py`, `look_check.py`, `train_mix.py`, `cal_loss.py` (copy, fitness changed), `pick_epochs.py`, `run_eval.sh`, `final.py`, `run_queue.sh`.
- Env `/sfs/envs/yolo_models` (ultralytics 8.4.41); GPU Tesla V100-PCIE-32GB; `GDAL_CACHEMAX=512`.
- Local-disk outputs (/sfs had about 22 GB free; rebuildable): tiles in `/tmp/claude-0/s/347556085221/scratchpad/exp1003_tiles`, runs with every epoch in `…/exp1003_runs`, inference work in `…/exp1003_infer`.
- Only the 3 picked epochs per run are copied, optimizer stripped, to `artifacts/…/weights/`.
- Check of `final.py` on the existing models before launch: it reproduces hybrid2 (MICRO7 F1 0.535, MACRO7 0.380; recall-heavy R 0.651 at P 0.398).

## Execution

- 18:45 IST first launch: tiles (train 10,407, val 18,698; done 18:53) → mining (done ~19:00).
- 18:59 IST the queue script was stopped before any training (redesign).
- 19:11 IST relaunch: `setsid nohup bash code/run_queue.sh` in the artifacts folder. It skips the existing tiles, mining and set, then runs smoke + train `y8m_cs9` → eval → interim `final.py` → smoke + train `y11l_full_cs9` → eval → `final.py` → QUEUE END.
- Log: `logs/queue.log`.
- Estimate: `y8m_cs9` ~5 h + eval ~2.5 h; `y11l_full_cs9` ≤ 26 h + eval ~3.5 h. That gives about 1.5 days with a free GPU.

## Results and failures

Pending.

## Supporting evidence

`reports/look_check.json`, `config/set_summary.json`, `state/hardneg_by_scene.json` (artifacts). `reports/final.md` and `reports/final.json` follow after each evaluated run.

## Conclusions and next steps

Pending: which run works and why, written when the queue ends.
