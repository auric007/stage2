# EXP-2026-12-10-03-cartosat-full9-hn-queue — AI-authored

Author: AI agent (Claude). Generated: 2026-12-10T18:41:08+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-10-03-cartosat-full9-hn-queue`

Status: running (queue launched 2026-12-10 18:45 IST).

## Request summary and authorization

2026-12-10 ~18:40 IST, researcher, quoting the proposed next step of EXP-2026-12-10-01:
"can you queue all this experiment and in the end tell, which one is working or not working and why?"
This is the go-ahead for all four proposed items, including the optional y8m run: hard-negative mining on all 9 scenes, full-length YOLO11-L, y8m_hn on 9 scenes, and top-3-epoch scoring plus hybrid3.
Objective (researcher, 2026-12-10): the 17 cartosat_v7 test scenes are the target, at both recall-heavy and F1-heavy operating points. All 9 CartoSat train scenes are used as distribution data, UP42 for class knowledge, with full-length training.

## Question and design

**Question:** do the two recipes behind the current hybrid get better on the 17 test scenes when trained with all 9 CartoSat training scenes plus hard-negative weighting? The released `y11l_full` and `y8m_hn` saw only 5 CartoSat scenes, and `y8m_hn` alone had hard negatives.

| run | recipe it extends | init | batch | epochs (patience) | lr per 16 | warm-up |
|---|---|---|--:|---|--:|--:|
| `y8m_hn9` | `y8m_hn` (EXP-2026-11-29-01 laneB2; the hybrid's radar source) | v4 y8m best.pt (UP42-only) | 16 (12 if the smoke test runs out of memory) | 15 (15 = all kept) | 0.0005 | 1 |
| `y11l_full9hn` | `y11l_full` (EXP-2026-11-29-01 laneA2; hybrid source for missile, vehicle, smallvehicle, aerial) | DOTA `yolo11l-obb.pt` | 12 | 45 (15) | 0.001 | 3 |

What is common to both runs:
- v4 loss: confusion-weighted BCE (`code/cal_loss.py`, copied unchanged from EXP-2026-12-09-02).
- AdamW, imgsz 1024, same augmentation, seed 0.
- Every epoch is saved.
- **Checkpoint fitness** = 0.45 R@P30 radar + 0.45 R@P30 missile + 0.10 mAP50, measured on the tiles of all 17 test scenes.

**Training data** (`data/set_hn9`):
- UP42 part: the 22,414 UP42 entries of EXP-2026-11-29-01 `data/mix` (UP42 train + old UP42 test tiles), with v7-base labels. These equal the v4 labels.
- CartoSat part: all 9 cartosat_v7 TRAIN scenes, with v7 base labels. Tiling follows EXP-2026-12-07-02.
- Repeat rule: the EXP-2026-11-29-01 mix_hn rule (`build_variant.py`, TAG=hn).
  - Object tile: max(8, radar 3 / missile 2.5) + min(3, ⌊h_bg + h_cls⌋) copies.
  - Background tile: 1 + min(3, ⌈2·h_bg⌉) copies.
- Validation: every tile of the 17 test scenes.

**Hard negatives** (`code/mine_hn9.py`): the same rule as EXP-2026-11-29-01 `mine_hn.py`.
- The UP42-only v4 y8m and y11l models run on every CartoSat training tile.
- h_bg = summed confidence (≥ 0.20) of false alarms on unlabelled ground.
- h_cls = summed confidence of boxes on an object of another class.
- I kept the original miners (v4, never saw CartoSat), not the y11l_full + y11l_val17_best named in the 15:40 proposal. Models that already trained on these scenes would hide their own false alarms.

**Evaluation** (`code/run_eval.sh`, `code/final.py`):
- The top-3 epochs by fitness run through the released package pipeline (4 TTA views, noisy-or, scene dedup).
- Scoring is on the 16 distinct test scenes (46RCT duplicate left out) with v7 base GT, at IoU 0.3 and 0.5, and at two operating points:
  - F1-heavy: per-class F1-optimal cut-off.
  - Recall-heavy: per-class F2-optimal cut-off.
- **hybrid3**: per class (and per operating point), the best single model among all candidates.
- **"Why" evidence:**
  - Each new run is compared with the recipe it extends and with `y11l_val17_best`.
  - False alarms at the F1-heavy cut are split into background / other class / localisation+duplicate.
  - Hard-negative counts are reported per training scene.

**Success criterion:** a new run, or hybrid3, beats hybrid2 (EXP-2026-12-10-01) on recall-heavy recall at equal or better precision, or on F1-heavy MICRO7/MACRO7. Radar and missile are judged first.

## Actual setup and changes

- Research code e5af44c (dirty, 63 paths, mostly untracked artifacts). New scripts in `artifacts/EXP-2026-12-10-03-cartosat-full9-hn-queue/code/`:
  - `build_set.py`, `mine_hn9.py`, `train_mix.py`, `cal_loss.py` (copy), `pick_epochs.py`, `run_eval.sh`, `final.py`, `run_queue.sh`.
- Env `/sfs/envs/yolo_models` (ultralytics 8.4.41); GPU Tesla V100-PCIE-32GB; `GDAL_CACHEMAX=512`.
- Local-disk outputs (/sfs had about 22 GB free; rebuildable):
  - tiles: `/tmp/claude-0/s/347556085221/scratchpad/exp1003_tiles`;
  - runs, with every epoch (~210 MB each): `…/exp1003_runs`;
  - inference work: `…/exp1003_infer`.
  - Only the 3 picked epochs per run are copied (optimizer stripped) to `artifacts/…/weights/`.
- Check of `final.py` on the existing models before launch: it reproduces hybrid2 exactly.
  - F1-heavy MICRO7 F1 0.535, MACRO7 0.380.
  - Recall-heavy R 0.651 at P 0.398.

## Execution

`setsid nohup bash code/run_queue.sh` in the artifacts folder, started 2026-12-10 18:45 IST (pid 34389). The log is `logs/queue.log`.
Steps: tiles → mine → set → smoke + train `y8m_hn9` → eval → interim `final.py` → smoke + train `y11l_full9hn` → eval → `final.py` → QUEUE END.
Estimate: tiles + mining + set ~1–1.5 h, `y8m_hn9` ~5 h + eval ~2.5 h, `y11l_full9hn` ≤ 26 h (45 × ~35 min, less with early stop) + eval ~3.5 h.
That gives about 1.5–1.8 days if the GPU stays free. The queue waits whenever another job holds the GPU memory.

## Results and failures

Pending.

## Supporting evidence

Pending (`reports/final.md` and `reports/final.json` are written after each evaluated run).

## Conclusions and next steps

Pending: which run works and why, written when the queue ends.
