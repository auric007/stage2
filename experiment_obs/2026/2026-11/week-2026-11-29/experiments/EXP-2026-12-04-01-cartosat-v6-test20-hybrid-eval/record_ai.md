# EXP-2026-12-04-01-cartosat-v6-test20-hybrid-eval — AI-authored

Author: AI agent (Claude). Generated: 2026-12-04T14:41:47+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-04-01-cartosat-v6-test20-hybrid-eval`

Status: running.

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

Measured results with units/denominators and comparable baseline conditions.
Evidence links, what worked, errors, unsuccessful attempts and missing results.
Distinguish observed causes from inferred explanations and unknown causes.

## Supporting evidence

Use relative links to notebook attachments. Record external artifact paths,
sizes/hashes when available; keep large artifacts outside the notebook.

## Conclusions and next steps

Evidence-backed interpretation, limitations, open questions and proposed next action.
Link any resulting finding or decision. No invented metrics or historical results.
