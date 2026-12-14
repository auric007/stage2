# Week of 6 December 2026 — AI state

Author: AI agent (Codex). Human companion: [state.md](state.md).

As of 11 December 2026, task RN-20261211-weekly-method-comparison.

Completed comparison: hybrid3_f1 has the highest retrospective MICRO7 F1 (54.0%) in the current interim report; its radar/missile counts match hybrid2. The full YOLO11-L cs9 run has no completed evaluation in the saved table. No model was promoted.

[Detailed weekly comparison](reports/weekly_vlm_stage2_comparison_2026-12-11_ai.md)
separates v6/v7, GT-box/end-to-end and 16/17-scene evidence; these are selected
research results rather than independent production acceptance scores.
[Today's log](daily/2026-12-11_ai.md) records the review and verification.

Report saved locally. Notebook supervisor was stopped at inspection; GitHub
delivery is not claimed. Original experiment records and researcher notes are retained.

General-methodology follow-up: [ensemble evidence audit](reports/ensemble_evaluation_methodology_2026-12-11_ai.md).
Synthetic examples explain why separate precision/recall scores cannot establish
a combined benefit. Current paired overlap and a realized ensemble result remain
unmeasured in this weekly comparison; no fusion pipeline was built or tuned.

## 2026-12-12 13:40 IST — CNN + VLM fusion for radar/missile (EXP-2026-12-12-01)
- On the 16 v7 test scenes, the missile F1 point goes 16/11/13 → 21/4/8 (F1 .571 → .778; LOSO .552 → .741). Method: hybrid2 missile boxes verified by the VLM band rule (Stage-1.5 spotter box + Qwen p(missile) ≥ .4 for CNN conf .2–.95).
- Radar: no gain; hybrid2 alone stays. Nothing promoted; adoption is the researcher's call. [record](experiments/EXP-2026-12-12-01-cnn-vlm-radar-missile-fusion/record_ai.md)

## 2026-12-12 14:10 IST — team orchestration on cartosat_v7 test (EXP-2026-12-12-02)
- Ashu's 11 sets + VamC + Thomas + Sumer, per-class rules, scored on the 16 v7 test scenes at IoU 0.3:
  - recall-heavy point: P .438 / R .716 (hybrid3_f2 .391 / .654);
  - F1-heavy point: F1 .600, MACRO7 .514 (hybrid3_f1 .541 / .383).
- Predictions for all 17 scenes: artifacts `preds/team_{f1,f2}`.
- Update: Harshit camo ensembles added → camo F1 .511 / F2 .500; team F1 .601, recall-heavy R .719 / P .437.
- Not promoted; adoption is the researcher's call. [record](experiments/EXP-2026-12-12-02-cartosat-v7-team-orchestration/record_ai.md)
