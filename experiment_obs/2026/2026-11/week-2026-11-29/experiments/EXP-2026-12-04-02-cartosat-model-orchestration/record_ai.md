# EXP-2026-12-04-02-cartosat-model-orchestration — AI-authored

Author: AI agent (Claude). Generated: 2026-12-04T15:26:48+05:30, completed 15:29 IST.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-04-02-cartosat-model-orchestration`

Status: done (analysis only, no training, no new inference).

## Request summary and authorization
Researcher (2026-12-04): two colleagues' CartoSat predictions were placed in `/sfs/stage2/all_model_pred` (Harshit: `harshit_preds/`, Soumya:
`soumya_preds.zip`). Make the comparison consistent with our test images and, per class, take the source that performs best; report the final metrics.

## Question and design
- Inputs:
  - **our hybrid** — released per-class hybrid (EXP-2026-11-29-01), predictions `share/_verify/infer/hybrid/labels_2x` with the released cut-offs.
  - **Harshit** — `f1_focused_predictions.npz` and `recall_focused_predictions.npz`: 4,363 Stage-1.5 proposals on 11 scenes (test10 + 261807111), one class each
    (9 incl. background), score = `winning_fused_probability`, native-px quads.
  - **Soumya** — `PC02_BalGeo_r40_v1_bbox_json`: 30 PC02 (= missile: HQ9 / HQ22 / HQ12 / HQ16 / SPADA / MissileSystem / MLRS) boxes on 4 of 16 scenes,
    native-px OBBs; 3 boxes are on our train scene 268895161 and are not scored.
- Frame check (`code/frame_check.py`): both colleagues' boxes are in the old (v5.1) image frames — for CARTOSAT_25493 / 41906 they hit v5.1 GT
  (40 % / 32 % of centres within 6 px) and none of v6 GT (v6 re-made those TIFFs). The 10 scenes of `cartosat_test10.txt` with **labels v5.1** are therefore the common
  test set (all three sources cover them, same frame). 261807111 (Harshit only, no v5.1 labels) is not scored.
- Protocol: package `evaluate.py` (cartosat10 scheme, STRICT camo, Delete dropped, rotated IoU 0.3, greedy per-class matching); MICRO / MACRO over 7 classes (no aerial).
- Candidates per class: each source as delivered; each colleague source at its best-F1 cut-off on its own score; unions of sources (later sources add only boxes
  not overlapping a kept box at IoU ≥ 0.3). Final = highest F1 per class.

## Actual setup and changes
Research code rev `e5af44c` (55 dirty paths in the root repo). Env `/sfs/envs/tide/bin/python3`. Scripts: `code/frame_check.py`, `code/orchestrate.py`, `code/report.py`.
Colleague files read in place; Soumya zip extracted to `/sfs/stage2/all_model_pred/soumya_preds/`.

## Results and failures
Full tables and the final confusion matrix: [orchestration_ai.md](orchestration_ai.md) (copy of `reports/ORCHESTRATION.md`).

| class | GT | best source | TP | FP | P | R | F1 | our hybrid F1 |
|---|--:|---|--:|--:|--:|--:|--:|--:|
| vehicle | 1509 | our hybrid | 774 | 330 | 70.1 | 51.3 | 59.2 | 59.2 |
| smallvehicle | 1124 | Harshit F1 (cut 0.6366) | 727 | 737 | 49.7 | 64.7 | 56.2 | 49.9 |
| camo | 124 | Harshit F1 (cut 0.3488) | 55 | 85 | 39.3 | 44.4 | 41.7 | 31.1 |
| missile | 30 | Soumya PC02 | 17 | 10 | 63.0 | 56.7 | 59.6 | 23.0 |
| tank | 43 | Harshit recall (cut 0.4973) | 21 | 17 | 55.3 | 48.8 | 51.9 | 38.5 |
| radar | 14 | Harshit F1 | 6 | 2 | 75.0 | 42.9 | 54.5 | 21.9 |
| arty | 6 | Harshit F1 | 2 | 0 | 100 | 33.3 | 50.0 | 8.5 |
| aerial | 22 | Harshit recall | 21 | 0 | 100 | 95.5 | 97.7 | 54.5 |

MICRO(7): final P 57.6 / R 56.2 / F1 56.9, MACRO(7) 53.3; same sources with delivered cut-offs 54.6 / 52.2; our hybrid alone 52.2 / 33.2.
No union of sources beat the best single source for any class (vehicle: ours + Harshit F1 = 58.2 vs ours 59.2).
The final files were re-scored from disk and give the same totals (assert in `report.py`).

## Supporting evidence
- `preds/final_best/labels_2x/<stem>.txt` (DOTA, 2× px = scoring space) and `labels_native/` (native px); 11th column = source.
- `preds/final_single_source/` (identical picks here), `preds/{h_f1,h_rec,s_pc02}/` converted colleague files.
- `reports/orchestration.json` (every candidate per class), `reports/ORCHESTRATION.md`, `reports/confusion_final.json`.

## Conclusions and next steps
On test10, the colleagues' sources are better than our hybrid for every class except vehicle. Open questions for the researcher (not answered by the files):
whether any of the 10 test scenes or same-site labels were used to train / adapt Harshit's Stage-1.5 models or as reference locations for Soumya's GeoTrans
association. Extending this to the cartosat_v6 20-scene test needs both colleagues' predictions on the v6 images (25493 / 41906 TIFFs changed; 10 scenes new);
our v6 run is EXP-2026-12-04-01.

## Update 15:38 IST — v2: vamc added, our 4 single models sweepable, recall-focused (F2) selection
Asked: a recall-focused table (where our model is better on recall), and include the new `/sfs/stage2/all_model_pred/vamc_pred`.
- vamc = `final_stage15_stage2_classified_11carto/all_boxes_stage2_classified.csv` (Stage-1.5 proposals + per-parent Stage-2 classifier; 2,504 accepted boxes,
  11 scenes, v5.1 frame — 25493 hits v5.1 GT 0.68, v6 0.00). Parent Class → class: 01 radar, 02/07 missile, 03 tank, 04 arty, 05/10 camo, 08 aerial;
  00 (2,271 boxes) = vehicle + smallvehicle in the GT and 06 (1 box) are not scored (`code/convert_vamc.py`).
- `code/orchestrate_v2.py` + `code/report_v2.py` → `reports/orchestration_v2.json`, [orchestration_v2_ai.md](orchestration_v2_ai.md); final files
  `preds/final_f2/` (recall-focused) and `preds/final_f1/` (labels_2x + labels_native, 11th column = source); table numbers are re-scored from those files.
- Recall-focused (max F2 per class): MICRO7 P 41.6 / R 70.9 / F1 52.4 / F2 62.1 (our hybrid: R 51.8, F2 52.0). Picks: vehicle our y11l_full ≥ 0.5028 ∪ Harshit-F1;
  smallvehicle Harshit-F1 ≥ 0.4678; camo Harshit-recall ∪ vamc; missile vamc ≥ 0.9635 ∪ Soumya; tank Harshit-F1 ∪ vamc; radar / arty Harshit-F1; aerial our v4_y11l ∪ Harshit-recall.
- F1-focused with vamc and our single models: MICRO7 F1 56.9 → 57.7, MACRO7 53.3 → 56.8 (camo our v4_y11l ≥ 0.9397 ∪ vamc 57.3; missile vamc ∪ Soumya 66.7;
  tank our y8m_hn ∪ Harshit-recall 53.5; aerial our v4_y11l ∪ Harshit-recall 22/22, 0 FP).
- Our models on recall: vehicle is ours (y11l_full ≥ 0.5028 R 65.5 / P 47.5 vs Harshit best R 48.5 / P 53.2); every other class has a better single source
  (smallvehicle Harshit R 70.9 vs our v4_y11l 66.3 at lower P; missile Soumya / vamc; tank, radar, aerial Harshit).

## Update 16:03 IST — what Soumya's PC02 method does (inferred from the outputs; no code or training files were provided)
Asked: analyse Soumya's results and say what training / reference-image processing was used. Scripts: `code/soumya_geo.py`, `code/soumya_up42_sites.py`, `code/soumya_check2.py`.
- Declared policy (README / JSON): YOLO11 4-band class-agnostic objectness proposals; `confidence` = "geotrans association score"; PC02 head score NOT used;
  min 3 translation inliers, p90 residual ≤ 2 quarter-pixels, association radius 40 m, ≤ 3 proposals per transferred location.
- The 16 CartoSat scenes are 16 different sites (no footprint overlaps; 8 UTM zones), so references are not other CartoSat scenes.
- Every one of the 30 boxes lies near missiles labelled in **UP42 training scenes of the same site** (`lowres_poc/up42_complete/train`): 24 within 40 m raw georef,
  the other 6 (268895131) at 47–55 m from HQ22 / HQ12 labels of 22APR25040520 / 22MAR11040810 / 18JAN07041506 (consistent with a 15–20 m georef offset that the
  translation step removes). Reference sites: 268895131 ← 5 UP42 train scenes; 268895141 ← 20DEC29040329, 22MAR11040133; 268895161 ← 22APR14045506; 45RYM ← 24MAR27045953.
- Interpretation: proposals + transfer of known missile positions from UP42 train labels (registration by translation, then up to 3 proposals within 40 m);
  class decided by location, not appearance. Scenes with CartoSat missiles but no boxes: 41906 (2, UP42 refs exist), 268895111 (4, refs exist), 50QJL (5, 2 with refs).
- Training technique of the proposal detector: unknown from these files.
