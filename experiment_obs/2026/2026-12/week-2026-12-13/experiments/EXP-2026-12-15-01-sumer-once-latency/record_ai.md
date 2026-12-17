# EXP-2026-12-15-01-sumer-once-latency — AI-authored

Author: AI agent (Claude). Generated: 2026-12-15T13:08:40+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-15-01-sumer-once-latency`

Status: completed for one scene (2026-12-15); 16-scene re-score of the optimized pipeline not run.

## Request summary and authorization

- 2026-12-15 (Asia/Kolkata), researcher: run Sumer once for every later stage that needs it, compare what changed, and find other latency optimizations; then: test view
  skipping, larger ViT-7B batches, and the largest useful batch for every model. Inference only; package `/sfs/stage2/orches_deploy_14_12` not modified.

## Question and design

- Baseline: EXP-2026-12-14-02 (same scene, same A100): shipped sequential 158.9 min, parallel schedule 100.4 min.
- Scene `Cartosat2_269146541_pansharpened` (19,847 x 19,328 px, 0.6 m). One scene only, except the 7B gate (16 test scenes, stored predictions).

## Actual setup and changes

- Research code `/sfs/stage2` HEAD `e5af44c` + uncommitted; scripts in artifacts `code/`. Envs as in EXP-2026-12-14-02. Container CPU quota 16 cores.
- `run_fast.sh` (orchestrator), `fast_sumer.py`, `fast_vamc_cls.py`, `fast_harshit.py`, `fast_ashu.py` + `ashu_need.py`. Same weights, tiles, thresholds, fusion rules.
- Run settings: Sumer view skipping `1:.3,2:.32,4:.34` (a tile stops after n views if the mean of its best score per view is below the value), ViT blocks compiled,
  batch 64 (Stage-1) / 16 (Stage-1.5); H+ batch 128; 7B batch 64 compiled, only on boxes with H+ max probability < 0.98; Ashu batch 64 / 32; Harshit YOLO 8, DINO 64.

## Results and failures

**Sumer once (shipped Sumer output of VamC fed to Harshit e50 + e60 via `--stage15-batch 4`, REUSED):** final f1 and f2 keep the same boxes; a few camo boxes move < 1 px,
score <= 0.002. Harshit then takes 431 s (e50) / 570 s (e60) side by side.

**Cause of VamC / Harshit Sumer differences:** torch version (2.6.0 vs 2.9.1), not batch size (forward bit-identical at batch 2, 4, 8, 16).

**Full optimized pipeline, measured: 1,954.9 s = 32.6 min** (4.9x vs 158.9, 3.1x vs 100.4). GPU mean 91 %, GPU peak 67 GB, container RAM at its 107 GiB cap (incl. file cache).

| stage | start s | end s |
|---|--:|--:|
| Sumer (once) | 0 | 1,441 |
| Harshit YOLO components (during Sumer) | 6 | 618 |
| Ashu 3 models on all tiles (during Sumer) | 0 | 760 |
| VamC crops | 1,441 | 1,461 |
| Harshit DINO e50, e60 + fusion | 1,441 | 1,531 |
| VamC H+ (177 s), 7B on 1,205 of 2,811 boxes (230 s) | 1,461 | 1,869 |
| Ashu missile / radar / tank models on 11 / 127 / 46 tiles | - | 1,881 |
| Ashu sets, fuse | 1,885 | 1,955 |

Final boxes vs shipped on this scene (same class, IoU >= 0.5):

| option | shipped | optimized | lost | added |
|---|--:|--:|--:|--:|
| f1 | 1,430 | 1,438 | 12 | 20 |
| f2 | 2,756 | 2,750 | 26 | 20 |

f1 changes are vehicle / smallvehicle only; f2 also swaps 1 tank. Sumer boxes: 2,832 -> 2,811, lost 53 / added 32 (for scale, Harshit's shipped Sumer vs VamC's: 29 / 31).

**Tests**

| test | result |
|---|---|
| Stage-1.5 batch 2 -> 24 | 13.9 -> 15.2 tiles/s; compiled blocks 20.0 |
| view skipping, offline (one scene) | 67 % of passes; 14 lost, 9 added of 2,818, none >= 0.5. Floor: 60-67 % of tiles contain a final box |
| 4 of 8 views | 50 % of passes; 134 lost, 280 added -> not used |
| H+ batch 64 -> 512 | no gain (~22.5 boxes/s) |
| 7B batch 8 / 16 / 32 / 64 | 4.21 / 4.26 / 4.34 / 4.42 boxes/s; compiled batch 64: 5.63; argmax changes 0 of 512. Batches 128 and 256 not measured (stopped) |
| 7B only where H+ max < tau, package scorer, 16 scenes, IoU 0.3, MICRO 7 classes F1 (f1 / f2) | all 60.1 / 54.2; tau .99 (68 % of 7B work) 60.1 / 54.2; .98 (57 %) 60.0 / 54.2; .95 (42 %) 59.9 / 54.2; .9 (31 %) 60.0 / 54.3 |

**Failures and fixes**
- First launch: GPU out of memory (Harshit YOLO at batch 32 used up to 35 GB in one process) -> batch 8, two lanes.
- `fast_sumer.py` without skipping / compile was close but not identical (2,829 vs 2,832 boxes). Input image verified pixel-identical; cause = memory layout (NCHW instead of the
  shipped channels-last selects other GPU kernels). Fixed after the timed run; with it the model output at batch 16 is bit-identical to shipped batch 4 (48 tiles). Full scene not
  re-run; order of tied scores may still differ. The 32.6 min run used the old layout.

## Supporting evidence

- Artifacts `reports/timing_fast.tsv`, `reports/fast_runner.json`, `logs/monitor_fast.tsv`, `logs/run_fast1/`, `logs/tests/`; test scripts in `code/`.
- Run folders are in `/var/tmp/orch_bench` (lost on container restart).

## Conclusions and next steps

- One scene: 158.9 -> 32.6 min with small box changes. Accuracy of the complete optimized pipeline on the 16 test scenes is **unknown** (only the 7B gate was scored there).
- Sumer is still 74 % of the wall time. Proposed: run the optimized pipeline on the 16 test scenes and score it (about 9 h at 33 min per scene) before adopting it.

## Update: 7B gate dropped (researcher, 2026-12-15)

- H+ and ViT-7B both always run on every box. The 32.6 min result above used the gate, so it is not the configuration to adopt. Timed runs without the gate, with view skipping on and
  off (both with the memory-layout fix), started; results to be added.

## Result of the chosen configuration (clean run, 2026-12-15 10:04-10:48 UTC)

Researcher's choice: all 8 Sumer views on every tile, H+ and ViT-7B on every box. One scene (`Cartosat2_269146541`), one A100 80 GB, 16 CPU cores, nothing else on the GPU.
`run_fast.sh` defaults (`SKIP=""`, `GATE=2`, `--compile`, channels-last fix).

| stage | start-end (s) | duration |
|---|---|--:|
| **Total** | 0-2,632 | **43.9 min** (shipped 158.9 min, 3.6x faster) |
| Sumer, once | 0-1,825 | 30.4 min |
| Ashu, 3 models on all 1,796 tiles | 0-779 | 13.0 min (beside Sumer) |
| Harshit detectors, 2 lanes | 3-639 | 10.6 min (beside Sumer) |
| Harshit e50 + e60 finish | 1,826-1,915 | 1.5 min |
| H+ then 7B, all 2,821 boxes | 1,844-2,553 | 11.8 min (H+ 183 s, 7B 524 s) |
| Ashu agreement models (697 / 11 / 129 / 51 tiles) | done 2,554 | 80 s of GPU work |
| rules, sets, fuse | 2,553-2,632 | 1.3 min |

GPU (2 s samples, n = 1,187): mean 94 %, max 100 %, peak 67.2 GiB. Container RAM peak 107.1 GiB (at the cap; includes file cache).

Change vs shipped (same class, IoU >= .5):

| | shipped | new | lost | added |
|---|--:|--:|--:|--:|
| Sumer boxes | 2,832 | 2,821 | 49 | 38 |
| f1 | 1,430 | 1,437 | 13 | 20 |
| f2 | 2,756 | 2,754 | 21 | 19 |

- Lost Sumer boxes score at most .565, added at most .526; largest score change .183. This is a larger difference than the uncompiled run without skipping (8 lost / 5 added).
  Likely cause: `--compile` (the only other intended change is the channels-last fix, which was bit-identical on 48 tiles). Not tested in isolation.
- Accuracy on the 16 test scenes: still **unknown**.
- Evidence: artifacts `reports/timing_final.tsv`, `reports/fast_runner_final.json`, `logs/monitor_final.tsv`, `logs/run_final/`.

## Deployable package `orches_deploy_fast_15_12` (researcher request, 2026-12-15)

Path `/sfs/stage2/orches_deploy_fast_15_12`; the shipped package is unchanged and the component code is identical. Launcher `scripts/run_pipeline_fast.sh`, settings `config/run.yaml`.

Full scene `Cartosat2_269146541`, one A100, default settings (`--compile`):

| run | total | f1 / f2 boxes | pipeline GPU memory |
|---|--:|--:|--:|
| whole 80 GB | 44.1 min | 1,441 / 2,755 | 63.0 GiB |
| about 44.5 GiB free (48 GB card simulated) | 44.8 min | 1,441 / 2,755, files identical to the 80 GB run | about 35 GiB |

- No out-of-memory event in either run. First memory estimate for the object detector (18 GiB) was too low for a full scene (measured 24.3); corrected before the second run.
- Shipped run on this scene: 1,430 / 2,756. Only counts compared: its boxes were lost with `/var/tmp`.
- 4096 px crop, boxes lost / added vs the shipped package (f1 of 132, f2 of 242): default 3/0, 1/2; `--no-compile` 0/0, 1/0; 24 GB 1/0, 0/0; 16 GB 1/0, 0/0.
- Same pixels as R,G,B,NIR and B,G,R,NIR: identical files. Forced out-of-memory, stop + resume, two simulated GPUs: passed.
- Checkpoint checksums and `verify_fusion.sh`: OK. New `envs/setup_envs.sh`: builds and works.
- Not tested: a real multi-GPU machine, a full scene on a 24 GB card (researcher: users have 48 GB or more), accuracy on the 16 test scenes.
- Evidence: artifacts `logs/package_tests/`, `code/package_tests/`.

## Finding: camouflage detectors get red and blue swapped (shipped and fast package)

- First scored scene (`CARTOSAT2_2691465111`): all classes match the shipped reference except camo (f1 12 reference, 2 new). The reference camo boxes are Harshit's delivered predictions.
- `components/harshit_e50|e60/app/yolo_tiled.py` passes R,G,B arrays to ultralytics `predict`, which expects B,G,R. Same delivered code in both packages. On `Cartosat2_269146541` the new run
  reproduces 1 of 14 e50 and 3 of 12 e60 reference boxes (IoU >= .5). The earlier "camo unchanged" compared fast with shipped code, which share the fault.
- Check on one scene against the delivered raw component scores, B,G,R input: `allpc_rgb` .5770 -> .5780 (IoU .98), .3867 -> .3855; `r1536` .7824 -> .7735, .5482 -> .5305, .4503 -> .4442;
  with the code as delivered these boxes are missing or score far lower. `new_y11l`: much closer (166 instead of 41 boxes, top scores .94 / .91), but not all delivered boxes return
  (.5762 -> .1130, .5002 -> none), so it has a second, unidentified difference.
- No component code changed; fix awaits the researcher. The 16-scene run continues: its camo rows are not valid, the other classes are unaffected.
- Evidence: artifacts `logs/camo_rgb/check.txt`, `code/package_tests/camo_direct.py`, `camo_direct_bgr.py`, `camo_vs_delivered.py`.

## 16-scene accuracy check (finished 2026-12-15 23:55 UTC)

Fast package, defaults (`--compile`), `--use-delete`, package scorer, 16 distinct cartosat_v7 test scenes. Shipped = delivered reference outputs fused (`reference/expected_final`).
All 16 scenes done, no failure, no out-of-memory; 497.8 min in total, 31 min per scene on average (16.8-46.8).

IoU 0.3, F1 (P / R):

| set | classes | option | shipped | fast |
|---|---|---|--:|--:|
| 16 scenes | 7 (no aerial) | f1 | 60.1 (62.0 / 58.3) | 59.0 (60.2 / 57.9) |
| 16 scenes | 7 (no aerial) | f2 | 54.2 (43.5 / 72.0) | 53.0 (42.3 / 71.2) |
| 16 scenes | 6 (no aerial, no camo) | f1 | 60.4 (62.2 / 58.8) | 60.0 (60.5 / 59.6) |
| 16 scenes | 6 (no aerial, no camo) | f2 | 54.4 (43.5 / 72.7) | 53.8 (42.5 / 73.1) |
| 12 scenes | 6 (no aerial, no camo) | f1 | 61.3 (64.3 / 58.6) | 61.4 (64.3 / 58.7) |
| 12 scenes | 6 (no aerial, no camo) | f2 | 55.7 (45.5 / 71.8) | 55.7 (45.5 / 71.9) |
| 16 scenes | camo only | f1 / f2 | 51.1 / 46.9 | 20.9 / 21.5 |

- Camo: red / blue swap in the delivered camo code (section above).
- Other classes: the difference comes from 4 scenes (268895131, 268895141, 269146521, CARTOSAT_41906). In 3 of them the reference excluded 131 / 151 / 17 objects as Delete
  (class 999, score 0.0) that the current cartosat_v7 Delete annotations do not cover; in 268895141 115 accepted objects have no reference box at all. Likely another version of the Delete
  annotations was used for the reference (v7 and v8 XML of 268895131 hold 139 and 172 Delete areas); not proven. The other 12 scenes agree within 0.1 F1 at IoU 0.3, 0.2 at IoU 0.5.
- Evidence: artifacts `runs/score16/{shipped,new,t12}`, `runs/score16/scenes/<scene>/`.
