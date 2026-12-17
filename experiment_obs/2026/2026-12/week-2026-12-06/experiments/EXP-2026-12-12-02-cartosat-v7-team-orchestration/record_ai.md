# EXP-2026-12-12-02-cartosat-v7-team-orchestration — AI-authored

Author: AI agent (Claude). Generated: 2026-12-12T13:17:40+05:30, completed 2026-12-12T14:10+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-12-02-cartosat-v7-team-orchestration`

Status: complete (offline analysis of saved predictions; nothing trained, nothing promoted).

## Request summary and authorization

2026-12-12, researcher: pull this week's colleague deliveries with `mc` into the week folder and orchestrate them with Ashu's best stage-2
models — "push the recall for all 17 test cartosat images with best precision", find hidden patterns, strengths/weaknesses, and how
to combine complementary strengths. Scope executed: download (large Docker/weight files skipped for disk), format conversion, scoring,
rule search, robustness checks. No inference was run (no colleague model executed; Soumya's V2 delivered code+weights only).

## Question and design

- Test: cartosat_v7 `split_test.txt` (17 scenes); scored on the 16 distinct scenes (46RCT = duplicate of 2691465201) plus a 17-scene figure.
  GT = EXP-2026-12-07-02 `data/gt_base`; package `evaluate.py` (STRICT camo, own-class greedy matching, rotated IoU 0.3 and 0.5, Delete dropped).
- Baseline: Ashu hybrid3 (EXP-2026-12-10-03) F1-heavy and F2-heavy sets.
- Sources: Ashu's 11 per-model sets (conf ≥ 0.05; EXP-12-04-01, 12-09-02, 12-10-03), Thomas QWENV5.4 (accepted + all 8,910 rows), VamC
  Synth_stg2 (delivered accepted rows + mean H+/7B class probability per proposal), Sumer STG115 (class-agnostic objectness).
  Not used as inputs: VamC manifest `parent` and Thomas manifest GT-match fields (ground-truth leakage).
- Fusion families: per class (a) best single source, (b) union of two sources with dedup, (c) agreement filter (source A box kept only if
  source B — or Sumer objectness — overlaps it at IoU ≥ 0.3), (d) learned cluster scorer (logreg / GBM, leave-one-scene-out).
  Per class the best rule for F1 and for F2 is selected.

## Actual setup and changes

- Research code: `/sfs/stage2` HEAD e5af44c (dirty: 66 paths, pre-existing; nothing committed). Notebook revision b53bbec.
- Env `/sfs/envs/yolo_models/bin/python3` (sklearn 1.7.2, shapely, rasterio). Sequential CPU jobs only (container 32 GB).
- Downloads: `/sfs/stage2/all_model_pred/week-2026-12-06/{thomas,soumya,sumer,vamc}` (~4.7 GB). Skipped for disk (/sfs 100 %, 11 GB free):
  VamC Docker image (39 GB), Sumer Docker tar (7.1 GB) and weights (3.7 GB), Thomas model tar (35 GB) and Qwen base model.
- VamC parent class 00 mixes vehicle and smallvehicle → split by box long side < 7.0 m = smallvehicle (threshold from cartosat_v7 TRAIN
  labels, balanced accuracy 0.86; `config/pc00_split.json`). Classes 05 and 10 → camo, 07 → missile; 06 unmapped (28 rows).
- Frame check: all sources align with v7 GT on every scene (IoU hits ≈ centre hits; Thomas angle convention correct). Thomas has no 268895141.

## Execution (artifacts `code/`)

`convert_sources.py` → `preds/{vamc,vamc_soft,thomas,thomas_all,sumer}`; `frame_check.py`; `per_source.py` → `reports/per_source.{md,json}`;
`fuse.py` (learned) → `reports/fuse.json`; `rules.py <class>` → `reports/rules_<class>.json`; `assemble.py` → `preds/team_{f1,f2}/labels_2x`
(17 scenes, DOTA 2x) + `reports/assemble.md` + `config/team_recipe.json`; `loso.py`; `breakdown.py`; `run_ablate.sh` + `ablate_summary.py`.

## Results (16 distinct scenes, IoU 0.3, official package scorer)

| set | MICRO7 P | R | F1 | F2 | MACRO7 F1 | MACRO7 F2 |
|---|--:|--:|--:|--:|--:|--:|
| **team_f2** (recall-heavy) | 0.438 | **0.716** | 0.544 | **0.635** | 0.489 | **0.529** |
| hybrid3_f2 | 0.391 | 0.654 | 0.490 | 0.577 | 0.352 | 0.400 |
| **team_f1** | **0.621** | 0.581 | **0.600** | 0.589 | **0.514** | 0.496 |
| hybrid3_f1 | 0.547 | 0.535 | 0.541 | 0.537 | 0.383 | 0.367 |

All 17 scenes: team_f2 P 0.453 / R 0.721; team_f1 0.636 / 0.587 (hybrid3 sets carry no 46RCT boxes). IoU 0.5 table: [assemble_ai.md](assemble_ai.md).

Recipe ([team_recipe_ai.json](team_recipe_ai.json)):

| class | F1-heavy | P / R | recall-heavy | P / R | hybrid3 F2 P / R |
|---|---|---|---|---|---|
| vehicle | vamc ≥.435 ∪ y8m_cs9_e15 ≥.93 | .64/.61 | vamc ≥.308 ∪ y11l_full_cs9_e27 ≥.37 | .49/.71 | .47/.65 |
| smallvehicle | vamc ≥.308 AND y11l_val17_best ≥.05 | .60/.58 | thomas_all ≥.343 ∪ y11l_val17_best ≥.39 | .39/.76 | .36/.70 |
| camo | thomas_all ≥.601 AND y11l_val17_best ≥.292 | .60/.41 | same, Ashu ≥.092 | .52/.44 | .15/.48 |
| missile | vamc_soft ≥.329 AND y11l_full ≥.252 | .91/.72 | same | .91/.72 | .53/.59 |
| tank | y11l_full_cs9_e31 ≥.077 AND vamc_soft ≥.081 | .51/.24 | vamc_soft ≥.148 AND sumer ≥.58 | .19/.51 | .22/.25 |
| radar | vamc_soft (any) AND y8m_cs9_e8 ≥.557 | .57/.55 | same | .57/.55 | .40/.36 |
| arty | v4_y11l ≥.371 AND sumer ≥.516 | .15/.33 | same | .15/.33 | .02/.33 |
| aerial | vamc_soft ≥.021 AND sumer ≥.638 | .97/.86 | vamc_soft ≥.091 ∪ y8m_cs9_e15 ≥.811 | .85/.92 | .71/.78 |

Robustness — thresholds re-chosen leave-one-scene-out, rule form fixed ([loso_ai.md](loso_ai.md)): vehicle, smallvehicle, radar unchanged;
missile F1 .808 → .778, camo .485 → .448, tank .328 → .290 (F2 .376 → .327), aerial .914 → .841.
Learned cluster scorers (LOSO) were close to rules for vehicle/smallvehicle (+~0.01 F2) and worse for radar/tank (tank GT sits in 2 scenes,
40 + 35 of 83); rules kept for all classes.

Leave-one-person-out ([ablate_ai.md](ablate_ai.md)), MICRO7 F1 / MACRO7 F1 at the F1 point: full .600 / .514; without Ashu .533 / .434;
without VamC .580 / .476; without Thomas .598 / .509; without Sumer .601 / .513. F2 point MICRO7 F2: .635 / .601 / .621 / .635 / .635.

## Patterns (observed)

- **Ashu = localisation backbone.** Class-agnostic recall of Ashu's 11-set union 0.93–1.00 per class vs 0.75–0.80 for any colleague source;
  404 vehicles / 272 smallvehicles / 29 camo found only by Ashu. Weakness = class labels on rare classes: tanks labelled vehicle (36) or camo (21);
  camo boxes on vehicles (186 false camo in hybrid3_f2).
- **VamC = rare-class classifier.** Delivered missile 23/29 correct; soft probabilities rank 71 % of tanks as tank but the accept rule rejects
  39/83 tanks; 19 tanks correctly labelled only by VamC. Weak on 41906 (5 % class-agnostic recall).
- **Thomas = camo.** 89/174 camo correctly labelled (best of all); missiles called vehicle/camo (2/29 correct). Adds little once VamC+Ashu are in.
- **Sumer = objectness gate.** Cheap false-alarm filter for arty, tank (F2) and aerial; no class information.
- **Agreement > union for rare classes.** Two independent pipelines voting the same class removes most false alarms (F2 point vs hybrid3_f2: missile FP 15 → 2, camo FP
  on vehicles 186 → 14, arty FP 86 → 11).
- **Hard scenes**: CARTOSAT_* family recall 0.51 vs 0.74 on Cartosat2 scenes; 41906 (5 radars missed by every source); 269146541 precision ≤ 0.16 for all.
- SOC is `Nil` for every object in gt_base, so no SOC breakdown is possible on this test set.
- Consistent with EXP-2026-12-12-01: VLM verification of CNN missile boxes also lifts missile F1 to ~.78.

## Supporting evidence

[per_source_ai.md](per_source_ai.md) · [assemble_ai.md](assemble_ai.md) · [loso_ai.md](loso_ai.md) · [ablate_ai.md](ablate_ai.md) ·
[breakdown_ai.md](breakdown_ai.md) · [team_recipe_ai.json](team_recipe_ai.json). Predictions: artifacts `preds/team_{f1,f2}/labels_2x` (2x label space).

## Conclusions and next steps

The team recipe beats hybrid3 at both points (recall-heavy R .654 → .716 with P .391 → .438; F1 .541 → .600, MACRO7 .383 → .514). Ashu and
VamC carry most of the gain; Thomas and Sumer add small class-specific pieces. Not promoted (`models/BEST` unchanged).
Open: Soumya V2 has no predictions (needs GPU run with B,G,R,NIR band order or her outputs); the recipe needs colleague outputs on any new scene.

## Update 03:05 IST — Harshit camo ensembles added (researcher request)

- Pulled `HarshitK/Dec12/Stage15_Camo_Ensembles` → `/sfs/stage2/all_model_pred/week-2026-12-06/harshit/` (427 MB; skipped 3 × 11 GB container tars,
  DINOv3 backbone cache, Stage-1/1.5 weights, overlays). Three camo-only sets over Sumer's Stage-1.5 proposals, 17 scenes, 2x frame, cut at
  Harshit's own thresholds: e50 noisy-OR (235 boxes), e55 vote (339), e60 vote (588). Linked as artifacts `preds/harshit_e{50,55,60}`.
- Delivered, on our gt_base camo (174, STRICT): e50 85/146/89 P .368 R .489 F1 .420; e55 94/237/80 .284/.540/.372; e60 106/468/68 .185/.609/.283
  (Harshit's own 170-GT figures: 85/149, 94/245, 102/484). Best single camo source of the team (F2 .461 vs Thomas .417).
- Camo rule re-searched with Harshit included: F1 point **e50 ≥.995 AND e60 ≥.657 → P .566 / R .466 / F1 .511** (was .485);
  recall-heavy **e60 ≥.653 AND vamc_soft ≥.230 → P .425 / R .523 / F2 .500** (was .456). LOSO: F1 .490 (was .448), F2 .462 (was .428).
- Team totals (16 scenes, IoU 0.3): team_f1 P .620 / R .583 / F1 .601, MACRO7 F1 .518; team_f2 P .437 / R .719 / F2 .637, MACRO7 F2 .535.
  Full per-class N/TP/FP/FN/P/R/F1/F2 at IoU 0.3 and 0.5 and each person's best single source per class: [per_class_ai.md](per_class_ai.md).
  v1 (without Harshit) kept: [assemble_v1_noharshit_ai.md](assemble_v1_noharshit_ai.md), artifacts `preds/team_{f1,f2}_v1_noharshit`, `config/team_recipe_v1_noharshit.json`.

## Update 2026-12-14 — Soumya PC02 V2 added (researcher request)

- Delivery: `/sfs/stage2/all_model_pred/soumya_preds/PC02_28images_bbox_json_14122026.zip`, extracted next to it (`PC02_V2_14122026_unzip/`).
  - SHA256SUMS OK. The manifest covers the 28 cartosat_v8 test scenes, with 46 boxes; scenes with 0 boxes have no JSON file.
  - Format: oriented 4-corner box in native TIFF px plus confidence, no class field (PC02 = missile detector).
  - Converted by `code/convert_soumya.py` → `preds/soumya_v2/labels_2x` (×2, class missile). 45 boxes fall on the 17 v7 test scenes; the remaining 1 is on 2691465101 (v8 only).
- Frame check: 18 boxes have their centre inside a GT missile, 17 have IoU ≥ 0.3 → aligned.
- Soumya alone, missile (16 scenes, IoU 0.3), `code/soumya_alone.py`: TP 17 / FP 28 / FN 12, P .378 R .586 F1 .459 (IoU 0.5: 13/32/16).
  - FPs: 12 on GT vehicles, 8 on background, the rest near other objects.
  - Best single-threshold F1: .476 (≥ .350).
- Pairwise rule search with her as a source (`EXTRA_SRC=soumya_v2 OUTTAG=_soumya rules.py missile` → `reports/rules_missile_soumya.json`): unchanged winner for F1 and F2 (vamc_soft ≥ .329 AND y11l_full ≥ .252, 21/2). Her best pairwise rule is y11l_full ≥ .203 AND soumya ≥ .262: 15/3, F1 .638.
- She finds 3 of the 8 missiles the team rule misses. Add-on test, `code/soumya_addon.py`: team rule + Soumya boxes ≥ t with no team box, optionally gated.
  - F1: no add-on helps.
  - F2: + Soumya ≥ .357 AND vamc_soft ≥ .859 → 7 added boxes, missile 23/7/6, P .767 R .793 F1 .780 F2 .788 (was .755).
  - LOSO of the add-on thresholds (base rule fixed, `code/soumya_addon_loso.py`): 23/11, F2 .767.
- New set `preds/team_f2_soumya/labels_2x` (`code/assemble_soumya.py`). Recall-heavy MICRO7 P .436 R .719 F2 .637 (unchanged at 3 decimals); MACRO7 F1 .484 / F2 .540 (was .488 / .535). Missile at IoU 0.5: 20/10/9 (was 18/5/11).
- team_f1 unchanged. Full tables: [soumya_per_class_ai.md](soumya_per_class_ai.md). `rules.py` gained the env options `EXTRA_SRC` / `OUTTAG` (backup `rules.py.bak_20261214`). Deploy package not changed.

## Update 2026-12-14 — re-scored on corrected labels (cartosat_v8), 16 distinct old test scenes

Rules and thresholds were not changed (they were picked on v7). Script: `code/rescore_v8.py`. Package scorer as before. Full tables: [rescore_v8_ai.md](rescore_v8_ai.md).

GT on the 16 scenes, v7 → v8:
- camo 174 → 606 (393 OPS1/OPS2 dugouts; 386 of them are in 269146581 and 25493)
- tank 83 → 50
- smallvehicle 1887 → 1754
- vehicle 2548 → 2681
- radar 22 → 20
- aerial 37 → 36
- missile 29 and arty 6 unchanged

Scores (IoU 0.3), v8 (v7 in brackets):

| set | P | R | F1 | F2 | MACRO7 F1 | MACRO7 F2 |
|---|---|---|---|---|---|---|
| team_f1 | .728 (.620) | .528 (.583) | .612 (.601) | .559 (.590) | .518 (.518) | .494 (.503) |
| team_f2 | .550 (.437) | .653 (.719) | .597 (.543) | .629 (.637) | .487 (.488) | .515 (.535) |

- Camo recall collapses: OPS dugouts are found 1/393 (f1) and 2/393 (f2). Other camo: 84/213 (.394) and 109/213 (.512).
- Precision gains for vehicle and smallvehicle: many former FPs now match corrected labels.
- Tank recall rises because N fell from 83 to 50 with the same TP count.

Data issue: in v8, `CARTOSAT_41906`'s 9 Delete shapes were shifted (≈ +860 px x, −1,000…−3,000 px y), but its 22 objects stayed at the v6/v7 positions. 21/22 objects now fall inside Delete (v7: 0/22). Excluding 41906 changes MICRO7 by ≤ .002. Reported to the researcher; data not changed.

## Update 2026-12-14 — v8 labels without OPS (researcher: OPS1/OPS2 are a new parent class, not camo)

- OPS objects removed from the GT, 406 in total: 393 that v8 mapped to camo and 13 mapped to vehicle. They are treated like radome: not scored, and predictions on them count as FP in their own class.
- Script `code/rescore_v8_noops.py`. Full tables: [rescore_v8_noops_ai.md](rescore_v8_noops_ai.md).
- Results (16 distinct old test scenes, IoU 0.3, rules unchanged; v7 in brackets):

  | set | P | R | F1 | F2 | MACRO7 F1 | MACRO7 F2 |
  |---|---|---|---|---|---|---|
  | team_f1 | .728 (.620) | .573 (.583) | .641 (.601) | | .554 (.518) | |
  | team_f2 | .550 (.437) | .708 (.719) | | .669 (.637) | | .559 (.535) |

- Camo N 213: F1-heavy 84/51/129, recall-heavy 109/85/104.
- **This supersedes the "with OPS as camo" v8 numbers above for reporting.**

## Update 2026-12-14 — radar / missile review viewer

- Artifacts `code/team_viewer/` (server.py + index.html), adapted from EXP-2026-12-09-01 `fp_viewer_v7` (left unchanged). Runs on port 8781; log `logs/team_viewer.log`.
- Shows the TP / FP / FN of radar and missile for team_f1, team_f2 and team_f2_soumya:
  - labels: v8, OPS not scored (drawn as "OPS (not scored)"), v8 Delete; 16 distinct scenes
  - for each item: crop with scene context and overlays, the full labels_detailed attributes and size, the rule check of the set, and every source's score at that spot
- The viewer's counts equal `rescore_v8_noops`: radar 13/8/7, missile 21/2/8, team_f2_soumya missile 23/7/6. Review tags are saved to `reports/team_review/`.

## Update 2026-12-14 (after 12:46 UTC) — CARTOSAT_41906 replaced by the researcher in cartosat_v8

- 41906 now scores all 22 objects (13 vehicle, 5 radar, 2 missile, 1 camo, 1 aerial).
- Re-ran `code/rescore_v8_noops.py`: 16 distinct scenes, v8 labels, OPS not scored, IoU 0.3, rules unchanged. The previous output is kept as `reports/rescore_v8_noops_before41906fix.*`.

  | set | P | R | F1 | F2 | MACRO7 F1 | MACRO7 F2 |
  |---|---|---|---|---|---|---|
  | team_f1 | .728 | .570 | .640 | .596 | .539 | .510 |
  | team_f2 | .549 | .706 | .618 | .668 | .510 | .538 |

- Radar N 25: 13/8/12. Missile N 31: 21/2/10. The 5 radars and 2 missiles of 41906 are all missed, as on v7.
- [rescore_v8_noops_ai.md](rescore_v8_noops_ai.md) is updated. The viewer was restarted on port 8781 and now reads the new labels.

## Update 2026-12-14 — deploy reference predictions scored on the new labels (researcher: keep the previous ensemble)

- Predictions: `/sfs/stage2/orches_deploy_14_12/reference/expected_final/{f1,f2}`, unchanged (f2 = deploy recipe without Thomas). Labels: v8 with the fixed 41906, OPS not scored, 16 scenes, IoU 0.3.
  - f1: P .728 / R .570 / F1 .640, MACRO7 .539
  - f2: P .536 / R .701 / F2 .660, MACRO7 F2 .535
- Full tables: [expected_final_v8_ai.md](expected_final_v8_ai.md).
- Observed: the colleague deliveries have 0 boxes inside v7 Delete regions. v8 scores 112 objects whose centre lies in a v7 Delete region (77 vehicle, 30 smallvehicle, 3 camo, 2 radar; scenes 268895141, 269146541, 269146571, 25493, 268895131). The fused sets cannot find them.
- A rebuild of the reference predictions was started and then stopped at the researcher's request. Package files unchanged; temporary outputs deleted.
