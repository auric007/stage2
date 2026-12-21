# EXP-2026-12-17-02-hybrid-failure-pattern-exclusions — AI-authored

Author: AI agent (Claude). Generated: 2026-12-17T14:42:22+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-17-02-hybrid-failure-pattern-exclusions`

Status: completed 2026-12-17 (analysis of saved predictions, CPU only; no training, no change to the deployed model).

## Request summary and authorization

- 2026-12-17, researcher: for the hybrid at its recall-heavy point, go through every test instance and class, find the failure pattern by attribute, child class, size and image, and say what to exclude per class before deployment.

## Question and design

- Data: `/sfs/data/up42_platform_data_02_11`, 115 test images, 6,771 objects of the 8 trained classes. `labels_simple`, rotated IoU 0.3, Delete dropped, own class, **before** the cross-class merge.
- Model: deployed hybrid, recall-heavy cut-offs: radar 0.05 and missile 0.67 (best F2, EXP-2026-12-17-01); the other six classes keep the deployed cut-offs.
- Every object gets one outcome: found / called another class / score below cut-off / box badly placed / no box. Every wrong box gets what it lies on.
- Checked against all label attributes, child class, size, image geometry, sensor, contrast, neighbours, and image by image.
- Two kinds of exclusion: **scope** (type taken out of the class; "strict" = boxes still drawn on it count as wrong) and **filter** (rule on box size / other boxes, can run at deployment).

## Baseline

| class | GT | P | R | F1 | F2 | TP / FP / FN |
|---|--:|--:|--:|--:|--:|---|
| radar | 274 | 43.5 | 72.3 | 54.3 | 63.8 | 198 / 257 / 76 |
| missile | 413 | 49.5 | 61.0 | 54.7 | 58.3 | 252 / 257 / 161 |
| arty | 249 | 45.1 | 60.6 | 51.7 | 56.7 | 151 / 184 / 98 |
| logistic | 298 | 29.6 | 33.2 | 31.3 | 32.4 | 99 / 235 / 199 |
| camo | 554 | 50.4 | 64.4 | 56.5 | 61.0 | 357 / 352 / 197 |
| tank | 645 | 60.1 | 83.7 | 69.9 | 77.6 | 540 / 359 / 105 |
| smallvehicle | 1,242 | 61.5 | 63.0 | 62.2 | 62.7 | 782 / 490 / 460 |
| vehicle | 3,096 | 60.5 | 84.7 | 70.6 | 78.4 | 2,622 / 1,711 / 474 |

## Failure pattern per class

**Radar** (76 missed: 42 called another class, 31 of them vehicle; 33 no usable box)
- EWS 9 / 28 found (14 called vehicle). 16 of its 19 misses are in two images (1O 0/10, 33 1/6); elsewhere 8 / 12. Train has 36.
- Generic `RadarSystem` 80 / 125 (64 %), all other named types except EWS 109 / 121 (90 %). HT233 19 / 19.
- Small radars (≤ 10 m, without EWS) 23 / 43; larger 166 / 203. Radars with 2 or more other radars within 50 m 19 / 47. Position `Nil` 33 / 69, `Open` 81 %.
- SOC: Pixels 75 %, Site 83 %, Third_Party 52 %. Quality makes no difference (74 / 71 %).
- Wrong boxes 257: 78 on nothing labelled, 55 on missile launchers, 37 on vehicles, 16 camo, 15 arty (13 SPAWheeled in one image, 0F).

**Missile** (161 missed: 129 called another class, 98 of them vehicle)
- MLRS 22 / 82 found, 51 called vehicle; 5 of 6 images below 50 %. 35 of the 82 are one garrison imaged twice (1G, 2J; 8 days apart), 0 / 35.
- HQ6 / HQ6A 1 / 13 (12 in one image, 24), SPADA 0 / 4 (no training example), Dump 0 / 5, Transloader 6 / 14.
- Everything else 229 / 314 = 72.9 %. Of its 85 misses, 31 are in 7 images where no missile is found (11: 10 HQ9; 0H: 6 HQ12; 1P 5, 1B 4, 13 3, 30 2, 38 1).
- Is_Empty `Yes` 59 %, `No` 80 % (without MLRS etc.). Missiles ≤ 10 m 9 / 35.
- Wrong boxes 257: 146 on vehicles (112 TransportVehicle, 26 EngineeringVehicle), 34 on radars, 42 on nothing labelled.

**Arty** (98 missed: 59 no box, 19 called tank)
- SPATracked 4 / 32, K9 0 / 16 (one image, 1W, 39° off-nadir; 5 in train), AAGun 3 / 10.
- ArtillerySystem 46 / 87: in groups 44 / 70, alone (≤ 1 other arty within 50 m) 2 / 17.
- Truck guns work: PCL181 55 / 57, PCL161 24 / 24, SPAWheeled 19 / 23. 84 of those 104 are the same garrison (1G, 2J).
- Wrong boxes 184: 73 on vehicles (47 LTV), 49 on tanks (47 ICV).

**Logistic** (199 missed): no separating attribute; 26 of 53 images find none; 84 called vehicle, 78 no box. Alone (no object within 30 m) 2 / 21; longer than 12 m 5 / 35. Wrong boxes 235: 100 nothing labelled, 93 vehicles.

**Camo** (197 missed: 115 no box)
- Camo Instance `Multiple` 14 / 60 in 12 images. TransportVehicle labelled camo 4 / 30 (24 in one image, 1A). MLRS labelled camo 0 / 7.
- ICV, Tank and SPATracked under camo 145 / 152. Two images (2A, 1A) hold 93 of 197 misses.
- Wrong boxes 352: 128 nothing labelled, 73 on tanks, 44 on vehicles.

**Tank** (105 missed): ABLV 2 / 10. Image 1N alone holds 50 misses (ICV called camo or arty). Wrong boxes 359: 108 on arty, 84 vehicles, 65 camo; 121 of them are in 1G and 2J, on truck guns and LTV.

**Smallvehicle** (460 missed): image 1P alone 115 (13 / 128 found). Without it recall is 69.0 %. Wrong boxes 490: 381 on nothing labelled.

**Vehicle** (474 missed): shorter than 5 m 4 / 33; 5–6 m 64 %; partly cut (P_Cut) 43 %. Wrong boxes 1,711: 696 nothing labelled, 232 on missiles, 199 on tanks, 148 logistic, 144 small vehicles.

## Image-level failures

| image | scene | what fails |
|---|---|---|
| 1P | 23MAY19062258 | 22 % of 190 found; smallvehicle 13/128, missile 0/5, logistic 0/9, radar 3/7. 0.65 m, 34° off-nadir |
| 2X, 39 | 20FEB09030243, 25JAN15024759 | 5/25 and 5/23; vehicles missed, both bicubic images |
| 1B | 20SEP27061806 | radar 0/5, missile 0/4. 0.65 m, 33° off-nadir |
| 1W | 25FEB21020959 | arty 0/16, smallvehicle 7/20. 0.76 m, 39° off-nadir |
| 11 | 24JAN04022720 | missile 0/10, logistic 0/16 (vehicle 31/35 is fine) |
| 16 | 26APR20052910 | radar 0/3, missile 1/3 |
| 2A | 22JUL01052041 | camo 67/128, arty 3/14, vehicle 80/146 |

Off-nadir above 30° recall is 44.7 % over 7 images, but two of the seven (03, 09) are at 82–85 %, so it is not a safe reject rule. GSD, sun, contrast and sharpness do not separate good from bad images for radar and missile.

## Exclusions

| class | take out of scope | deployment filter |
|---|---|---|
| radar | EWS | none |
| missile | MLRS, HQ6 / HQ6A, SPADA | drop boxes shorter than 10 m |
| arty | SPATracked, K9, AAGun | drop if an overlapping vehicle box scores higher |
| camo | Camo Instance Multiple, TransportVehicle under camo, MLRS under camo | drop if shorter than 7 m or an overlapping vehicle box scores higher |
| tank | ABLV, MEV | drop if shorter than 7 m or an overlapping arty box scores higher |
| vehicle | none | drop if shorter than 5 m or an overlapping tank box scores higher |
| logistic | switch the class off | |
| smallvehicle | none | none |

Result with both, strict (boxes still drawn on an excluded type count as wrong):

| class | P | R | F1 | F2 | TP / FP / FN |
|---|--:|--:|--:|--:|---|
| radar | 43.5 → 41.5 | 72.3 → 76.8 | 54.3 → 53.9 | 63.8 → 65.7 | 189 / 266 / 57 |
| missile | 49.5 → 48.8 | 61.0 → 70.7 | 54.7 → 57.7 | 58.3 → 64.9 | 222 / 233 / 92 |
| arty | 45.1 → 54.7 | 60.6 → 73.8 | 51.7 → 62.8 | 56.7 → 69.0 | 141 / 117 / 50 |
| camo | 50.4 → 52.0 | 64.4 → 73.3 | 56.5 → 60.9 | 61.0 → 67.8 | 335 / 309 / 122 |
| tank | 60.1 → 70.7 | 83.7 → 80.6 | 69.9 → 75.3 | 77.6 → 78.4 | 511 / 212 / 123 |
| vehicle | 60.5 → 63.2 | 84.7 → 84.0 | 70.6 → 72.2 | 78.4 → 78.9 | 2,602 / 1,513 / 494 |
| all 8 → 7 without logistic | 56.5 → 60.4 | 73.9 → 77.4 | 64.0 → 67.8 | 69.6 → 73.2 | 4,782 / 3,140 / 1,398 |

Filters alone, all objects still counted, 8 classes: P 56.5 → 59.8, R 73.9 → 72.9, F1 64.0 → 65.7, F2 69.6 → 69.9.
Image bootstrap of the filters (4,000 resamples, 95 %), F1 / F2: missile +1.8 [+0.3, +3.4] / −0.2 [−1.9, +1.2]; arty +6.0 [+2.6, +9.9] / +1.9 [−0.1, +4.3];
camo +2.5 [+0.6, +5.2] / +0.7 [−0.2, +2.0]; vehicle +1.6 [+0.6, +2.8] / +0.4 [−0.0, +1.1]; tank +5.2 [−1.6, +14.5] / +0.2 [−4.9, +6.2].

After the product's cross-class merge (same cut-offs): 8 classes F1 63.5 / F2 65.0 → 7 classes with both 66.9 / 69.0. At these cut-offs the merge takes missile recall from 61.0 to 51.8 (252 → 214 found).

## Reading

- A scope exclusion raises recall because hard objects leave the count. It does not stop the model: MLRS would still be drawn, mostly as vehicle (51 of 82) or as missile (22). The detector does not output child classes, so this is a supported-types list, not a switch.
- Only the filters change what is drawn. They mostly help F1 (precision); F2 hardly moves.
- MLRS is confirmed in several images; HQ6, K9, TransportVehicle-camo and most EWS misses come from one or two images each.

## Execution and evidence

- `code/core.py` (one row per object / wrong box), `explore.py`, `scenes.py`, `excl.py`, `effect.py`, `package.py`, `gallery.py`, `last.py`. Env `/sfs/envs/yolo_models` plus a temporary pandas (`/sfs/envs/tide` has pandas).
- Checks: baseline equals EXP-2026-12-17-01 (radar 198/257/76, missile 252/257/161); the merge code reproduces the deployed counts (185/182/89, 221/205/192).
- First run of `core.py` was slow (over 30 min) and ended without output because the state folder was missing; rewritten, runs in under 1 min.
- `reports/FAILURE_PATTERN.md`, `test_objects_outcome.csv`, `wrong_boxes.csv`, `per_image.csv`; image sheets in `gallery/`.

## Open for the researcher

- Adopt the supported-types list and the filters or not; switch logistic off or not; whether the merge should keep both radar and missile labels.

## Researcher decision, 2026-12-17: MLRS out of missile, logistic off, merge unchanged

115 test images, IoU 0.3, `labels_simple`, after the merge (one label per object), strict (boxes still drawn on MLRS count as wrong). Logistic boxes are removed before the merge.
Cut-offs radar .05, missile .67, others deployed. Nothing has been changed in the deployed model or its config.

| | P | R | F1 | F2 |
|---|--:|--:|--:|--:|
| missile | 50.1 → 45.2 | 51.8 → 58.3 | 51.0 → 50.9 | 51.5 → 55.1 |
| all classes (8 → 7) | 61.3 → 61.8 | 66.0 → 69.3 | 63.5 → 65.3 | 65.0 → 67.6 |

- Radar, arty do not change (radar 43.5 / 72.3 / 54.3 / 63.8). Vehicle F2 72.4 → 73.8 and camo F2 56.6 → 57.9 because logistic boxes no longer suppress theirs.
- On the same 7 classes before and after: F1 65.0 → 65.3, F2 66.5 → 67.6. The rest of the all-class rise is logistic leaving the average.
- Before the merge, missile F2 is 58.3 → 62.7, all classes 69.6 → 71.6.
- With the merge kept, radar cut-off .075 instead of .05 gives radar P 50.4 R 67.5 F1 57.7 F2 63.2 and missile P 46.0 R 61.6 F1 52.7 F2 57.7; all classes F1 65.7 F2 67.9.
- Box filters are not decided. Files: `code/decided.py`, `decided_cut.py`, `decided_075.py`; `reports/decided.txt|json`, `decided_cut.txt`, `decided_075.txt`.

## Radar cut-off .075 chosen by the researcher; merge rule test, 2026-12-17

Researcher: the fixed merge order is not a correct way; use radar .075. 115 images, after the merge, MLRS out (strict), logistic off, missile .67, no box filters:
radar P 50.4 R 67.5 F1 57.7 F2 63.2; missile P 46.0 R 61.6 F1 52.7 F2 57.7; all 7 classes P 62.4 R 69.4 F1 65.7 F2 67.9.

Merge rule variants at the same cut-offs (radar F1 / F2, missile F1 / F2, all F1 / F2):

| rule | radar | missile | all |
|---|--:|--:|--:|
| fixed order (current) | 57.7 / 63.2 | 52.7 / 57.7 | 65.7 / 67.9 |
| higher score wins, radar vs missile only | 56.7 / 58.3 | 54.8 / 62.7 | 65.8 / 68.0 |
| higher score wins, every class | 54.6 / 52.9 | 55.5 / 63.0 | 66.8 / 69.0 |

- Score-based radar vs missile moves points from radar to missile (radar F2 −4.8 [−8.4, −1.6], missile F2 +5.0 [+1.7, +8.8]); all classes +0.1 [−0.2, +0.4].
- Merge rule not changed; deployed config not changed. Files: `code/merge_rule.py`, `shipped.py`; `reports/merge_rule.txt|json`, `shipped.txt`.

## Why the two tables differ in recall, 2026-12-17

Researcher asked why recall is lower in the MLRS-only, after-merge table than in the earlier package table. Recall, one change at a time (strict; `code/gap.py`, `reports/gap.txt`):

| step | radar | missile | arty | camo | all | all F1 / F2 |
|---|--:|--:|--:|--:|--:|--:|
| A all exclusions + filters, radar .05, before merge | 76.8 | 70.7 | 73.8 | 73.3 | 77.4 | 67.8 / 73.2 |
| B radar .075 | 72.8 | 70.7 | 73.8 | 73.3 | 77.2 | 68.1 / 73.3 |
| C after merge | 72.8 | 62.7 | 67.5 | 67.2 | 72.0 | 67.7 / 70.2 |
| D without filters | 72.8 | 65.0 | 68.6 | 67.2 | 71.3 | 66.3 / 69.2 |
| E only MLRS excluded | 67.5 | 61.6 | 55.0 | 58.7 | 69.4 | 65.7 / 67.9 |

## Final scope from the researcher, 2026-12-17

- HQ6 / HQ6A stay in missile (important). SPATracked is ignored for arty, neither FN nor FP ("we will manage this later"). Other listed types excluded: EWS; MLRS, SPADA; K9, AAGun; camo Multiple / TransportVehicle / MLRS; ABLV, MEV; logistic off. Box filters accepted.
- 115 images, IoU 0.3, after the merge, radar .075, missile .67; boxes on excluded types count as wrong (except SPATracked). `code/final_scope.py`, `reports/final_scope.txt|json`.

| class | P | R | F1 | F2 | TP / FP / FN |
|---|--:|--:|--:|--:|---|
| radar | 48.8 | 72.8 | 58.4 | 66.2 | 179 / 188 / 67 |
| missile | 50.1 | 60.2 | 54.7 | 57.9 | 197 / 196 / 130 |
| arty | 54.7 | 67.5 | 60.4 | 64.5 | 129 / 107 / 62 |
| camo | 54.8 | 67.2 | 60.4 | 64.3 | 307 / 253 / 150 |
| tank | 79.1 | 68.1 | 73.2 | 70.1 | 432 / 114 / 202 |
| smallvehicle | 61.5 | 62.7 | 62.1 | 62.5 | 779 / 488 / 463 |
| vehicle | 67.4 | 78.4 | 72.5 | 75.9 | 2427 / 1173 / 669 |
| all 7 | 63.9 | 71.9 | 67.6 | 70.1 | 4450 / 2519 / 1743 |

- HQ6 / HQ6A: 0 of 13 found after the merge (1 before). 15 tank boxes on SPATracked still count as wrong tanks.
- Deployed config not changed.

## What is still missed after the final scope, and why (2026-12-17)

Scope D-20261217-02, after the merge, 115 images, IoU 0.3. 611 missed objects in radar 67, missile 130, arty 62, camo 150, tank 202.
"Single models" = 25 single-weight models (23 YOLO of EXP-2026-10-28-02 / 10-29-01, 2 DINO), each at its own best-F2 cut-off per class, no merge, no filters. Many are fine-tunes of one another.

| | missed | correct box deleted by merge / filter | shown as another class | nothing usable (no box, low score, shifted, shared) | found by 0 / 1–6 / 7+ of 25 models |
|---|--:|--:|--:|--:|--:|
| radar | 67 | 0 / 0 | 31 | 36 | 27 / 34 / 6 |
| missile | 130 | 27 / 7 | 59 | 37 | 41 / 51 / 38 |
| arty | 62 | 12 / 3 | 5 | 42 | 17 / 32 / 13 |
| camo | 150 | 28 / 4 | 14 | 104 | 49 / 58 / 43 |
| tank | 202 | 79 / 27 | 66 | 30 | 23 / 34 / 145 |
| all | 611 | 146 / 41 | 175 | 249 | 157 / 209 / 245 |

- **Radar:** spread over 36 of 85 images. 11 m or shorter 31 / 60 missed, longer 36 / 186. Generic RadarSystem 53 / 125, named types 14 / 121. Small radar with 2+ radars within 50 m 17 / 22. 22 shown as vehicle.
- **Missile:** 10 images where every missile is missed hold 55 of 130 (24, 11, 0H, 1P, 0J, 1B, 27, 2Q, 13, 16). 11.5 m or shorter 40 / 68, longer 90 / 259. Non-launchers (Dump, Transloader, Transporter, Nil) 40 / 51, launchers 90 / 276. 48 shown as vehicle, 39 as radar. The 10 m filter deletes 7, 6 of them found by 19+ models.
- **Arty:** 7 images hold 48 of 62 (0F 13, 0N 10, 1D 8, 2J 5, 06 / 0U / 14 4 each). At most 2 labelled objects within 30 m 44 / 55, others 18 / 136. 0F: 12 found dug-in guns relabelled radar by the merge. 0N hazy, 06 / 14 emplacements in trees, 1D 6–8 m towed guns on grass.
- **Camo:** image 2A 61 of 150; its plain sand-coloured sheets 37 / 43 missed, other camo there 24 / 85. Covered tanks / ICVs shown as tank 18 (15 by the merge).
- **Tank:** 4 images hold 174 of 202 (1N 67, 1H 52, 1D 29, 0S 26); ICV 177. 1N: 36 under pale sheets shown as camo, 29 tightly parked shown as vehicle / arty. 1H: 40 shown as vehicle. 1D: 15 deleted by the 7 m filter (12 ICVs about 6 m long, 3 tanks), 11 faint / partly hidden with no box.
- No clear effect: Quality, off-nadir angle, SR method; contrast only for missile.

Merge / filter tests (tank P / R / F1 / F2; all classes F1 / F2):

| rule | tank | all |
|---|---|---|
| now | 79.1 / 68.1 / 73.2 / 70.1 | 67.6 / 70.1 |
| no tank 7 m rule | 76.7 / 70.5 / 73.5 / 71.7 | 67.7 / 70.3 |
| tank beats vehicle on the same object | 75.7 / 75.6 / 75.6 / 75.6 | 67.8 / 70.2 |
| both | 72.0 / 77.9 / 74.8 / 76.7 | 67.8 / 70.3 |

Cost of "tank beats vehicle": 45 vehicles (vehicle F2 75.9 → 75.1). Not adopted; the researcher decides.
Files: `code/missed.py`, `missed_look.py`, `missed_vis.py`, `missed_gallery.py`, `tank_fix.py`; `state/all_final.csv`; `reports/missed_look.txt`, `model_cut.txt`, `tank_fix.txt`; `gallery/final_missed_*.jpg`.

## Tank beats vehicle in the merge (researcher, 2026-12-17)

Scope and filters of D-20261217-02, radar .075, missile .67, logistic off, 115 images, IoU 0.3, after the merge. A vehicle box is dropped only when an overlapping (IoU ≥ 0.4) tank box is kept. `code/final_tank.py`, `reports/final_tank.txt|json`.

| class | P | R | F1 | F2 | TP / FP / FN |
|---|--:|--:|--:|--:|---|
| radar | 48.8 | 72.8 | 58.4 | 66.2 | 179 / 188 / 67 |
| missile | 50.1 | 60.2 | 54.7 | 57.9 | 197 / 196 / 130 |
| arty | 54.7 | 67.5 | 60.4 | 64.5 | 129 / 107 / 62 |
| camo | 54.8 | 67.2 | 60.4 | 64.3 | 307 / 253 / 150 |
| tank | 75.7 | 75.6 | 75.6 | 75.6 | 479 / 154 / 155 |
| smallvehicle | 61.5 | 62.7 | 62.1 | 62.5 | 779 / 488 / 463 |
| vehicle | 68.5 | 77.7 | 72.8 | 75.7 | 2406 / 1107 / 690 |
| all 7 | 64.2 | 72.3 | 68.0 | 70.5 | 4476 / 2493 / 1717 |

- Against the previous table: tank +47 correct, +40 wrong; vehicle −21 correct, −66 wrong; other classes unchanged. All classes F1 67.6 → 68.0, F2 70.1 → 70.5.
- The earlier quick test (−45 vehicles) also dropped vehicles next to tank boxes that were later removed; this rule does not.
- Without the tank 7 m filter: tank 72.0 / 77.9 / 74.8 / 76.7, all 67.9 / 70.5. Filter kept as accepted.
- Evaluation only; the deployed merge and config are not changed.

## Missile objects with Is_Empty Nil / Yes dropped (researcher request, 2026-12-17)

On top of the tank-beats-vehicle table. 60 of 327 counted missiles: Nil 19 (1 found), Yes 41 (19 found). `code/final_empty.py`, `reports/final_empty.txt|json`. A missile box on a dropped object counts as wrong.

| | missile P / R / F1 / F2 | TP / FP / FN | all 7 F1 / F2 |
|---|---|---|---|
| before | 50.1 / 60.2 / 54.7 / 57.9 | 197 / 196 / 130 | 68.0 / 70.5 |
| Nil + Yes dropped | 45.0 / 66.3 / 53.6 / 60.6 | 177 / 216 / 90 | 68.0 / 70.7 |
| Nil dropped | 49.9 / 63.6 / 55.9 / 60.3 | 196 / 197 / 112 | 68.1 / 70.7 |
| Yes dropped | 45.3 / 62.2 / 52.4 / 57.9 | 178 / 215 / 108 | 67.9 / 70.6 |

- Relabelled vehicle instead of dropped (Nil + Yes): missile the same, vehicle 69.1 / 76.9 / 72.8 / 75.2, all 68.0 / 70.5.
- Evaluation only; export_images2x still has these 60 objects in gt_counted.

## Is the size pattern real? (2026-12-17)

Researcher asked whether the size lines for radar and missile are true. Lengths recomputed from the labels; `code/size_check.py`, `reports/size_check.txt`. Ranges are 95 % image bootstraps.

| | short missed | longer missed | difference, points | same images only, odds ratio |
|---|--:|--:|--:|--:|
| radar, 11 m or shorter | 31 / 60 (52 %) | 36 / 186 (19 %) | 32 [16, 47] | 3.7 (28 images) |
| missile, 11.5 m or shorter | 40 / 68 (59 %) | 90 / 259 (35 %) | 24 [6, 45] | 4.3 (11 images) |

- Radar: misses fall steadily with length (67 % up to 9 m, 48 % 9–10, 41 % 10–11, 16–29 % above).
- Missile: the effect is mostly below 10 m, 20 / 23 missed; 10–11.5 m is 20 / 45 (44 %) against 35 % for longer ones. 6 of the 40 short misses are right boxes deleted by the box filters (missile under 10 m).
- Missile by function: non-launchers 22 / 28 short and 18 / 23 long, no size effect. Launchers 18 / 40 short and 72 / 236 long, +14 points [−10, +41], not established.
