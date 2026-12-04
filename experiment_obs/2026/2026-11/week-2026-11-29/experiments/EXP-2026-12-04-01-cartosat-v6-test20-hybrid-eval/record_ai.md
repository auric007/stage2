# EXP-2026-12-04-01-cartosat-v6-test20-hybrid-eval — AI-authored

Author: AI agent (Claude). Generated: 2026-12-04T14:41:47+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-04-01-cartosat-v6-test20-hybrid-eval`

Status: completed (2026-12-04 17:44 IST).

## Request summary and authorization

2026-12-04 14:3x IST, researcher: "this is new dataset, i added more test images. can you run inference and tell me metrics on these test from our best model".
Scope: inference + scoring only (no training). Model = the released CartoSat per-class hybrid (EXP-2026-11-29-01 `share/cartosat_hybrid_pipeline`,
`config/hybrid.yaml`: vehicle / smallvehicle / missile / aerial ← y11l_full, radar ← y8m_hn, camo / arty ← v4_y11l, tank ← v3_y11l; released cut-offs unchanged).

## Question and design

Test set: `/sfs/data/lowres_poc/cartosat_v6/test` (20 scenes; README there): 9 scenes of the old test10, 2691465201 (same image as the old 46RCT,
re-annotated, 1,015 vs 501 objects), 10 new scenes (incl. 261807111 now complete, the MLRS scene 2691465111, and 2691465121 / 2691465131 which overlap
training scene 268895161's site). Baseline for reference: the same hybrid on cartosat_test v5.1 test10 (MICRO7 F1 52.2, MACRO7 33.2).

## Actual setup and changes

Code: package `src/infer.py` + `src/evaluate.py` (verified identical to the research pipeline, EXP-2026-11-29-01 record §Release package).
Env `/sfs/envs/yolo_models` (ultralytics 8.4.41, torch 2.4.0), L40S shared with another job. Labels: cartosat_v6 labels_simple / labels_detailed /
labels_delete (2x px), scheme cartosat10 (military-support-vehicle / logistic / ICV → vehicle), STRICT camo, Delete-centred objects and boxes dropped.

## Execution

`artifacts/.../code/run_infer.sh` (started 2026-12-04 ~14:42 IST, log `logs/infer.log`): `infer.py all --skip-delete --workers 8`
(20 scenes → 28,487 tiles) then `evaluate.py` → `reports/eval_hybrid_test20.md`, `reports/confusion_hybrid_test20.md`;
`code/breakdown.py` → `reports/breakdown_test20.{md,json}` (IoU 0.3 / 0.5, scene groups, per scene, class-agnostic).

## Results and failures

Released hybrid, cartosat_v6 test20, STRICT camo, Delete dropped, released cut-offs (`reports/breakdown_test20.md`, `eval_hybrid_test20.md`,
`confusion_hybrid_test20.md`). IoU 0.3:

| class | GT | TP | FP | P | R | F1 | old test10 (v5.1) F1 |
|---|--:|--:|--:|--:|--:|--:|--:|
| vehicle | 3,259 | 1,823 | 1,284 | 58.7 | 55.9 | 57.3 | 59.2 |
| smallvehicle | 2,066 | 1,229 | 1,868 | 39.7 | 59.5 | 47.6 | 49.9 |
| camo | 199 | 47 | 125 | 27.3 | 23.6 | 25.3 | 31.1 |
| missile | 73 | 21 | 115 | 15.4 | 28.8 | 20.1 | 23.0 |
| tank | 187 | 22 | 163 | 11.9 | 11.8 | 11.8 | 38.5 |
| radar | 25 | 10 | 103 | 8.8 | 40.0 | 14.5 | 21.9 |
| arty | 6 | 2 | 117 | 1.7 | 33.3 | 3.2 | 8.5 |
| aerial | 37 | 23 | 32 | 41.8 | 62.2 | 50.0 | 54.5 |
| MICRO (7) | 5,815 | 3,154 | 3,775 | 45.5 | 54.2 | 49.5 | 52.2 |
| MACRO (7) | | | | | | 25.7 | 33.2 |
| class-agnostic (8) | 5,852 | 3,536 | 3,448 | 50.6 | 60.4 | 55.1 | |

IoU 0.5: MICRO 47.1, MACRO 23.5, class-agnostic F1 52.2. Groups (IoU 0.3, MICRO / MACRO): old 9 scenes 50.1 / 33.6 (per class ≈ old test10:
radar 7 TP / 43 FP identical, missile 10 / 49 vs 10 / 47, tank 21 / 32, camo 33 / 48); 2691465201 (= old 46RCT, re-annotated) 65.9 / 22.2;
10 new scenes 43.6 / 20.0 (smallvehicle FP 977 on 781 GT, radar 3 / 11 with 53 FP, arty 76 FP with 0 GT, tank 1 / 144).

Tank on the new scenes (observed): 269146561 — 104 Tanks (median 12 native px long, 71 native px²; old 269146581 tanks 103 px²): 91 get no box
of any class at IoU ≥ 0.1, 13 a vehicle box; v3_y11l (tank source) has 0 tank boxes at IoU ≥ 0.3 even at score ≥ 0.05. 261807111 — 40 (21 Tank,
19 SPATracked): 22 vehicle, 6 camo, 1 tank, 11 none. Cause not established (smaller objects / dense parks are candidates, untested).
Partial results while models ran: `reports/partial5_test20.md` (incl. y11l_full / y8m_hn per-class best F1 re-chosen on test20).

## Supporting evidence

Use relative links to notebook attachments. Record external artifact paths,
sizes/hashes when available; keep large artifacts outside the notebook.

## Conclusions and next steps

Evidence-backed interpretation, limitations, open questions and proposed next action.
Link any resulting finding or decision. No invented metrics or historical results.
