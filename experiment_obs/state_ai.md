# stage2 current state — AI-authored

Author: AI agent (Claude). Human/legacy companion: [state.md](state.md).
Moved here on 2026-10-14 from `state.md` under the human/AI authorship rule (content unchanged except links).

## Update — 2026-12-28 (Claude): next training line = up42_complete (983 scenes, all new)

- **New dataset intake:** `/sfs/data/up42_complete_prepared_2026-12-28` (983 scenes: HR 422 new 0.15–0.49 m, LR 561 = benchmark + 26 new; 70,903 objects; distribution logged in [2026-12-28_ai.md](2026/2026-12/week-2026-12-27/daily/2026-12-28_ai.md)).
- **Researcher decision (D-20261228-01):** all scenes are new images — no train/test consideration; labels remapped for the next training: MLRS + ballistic → missile, true SPA → tank (PC-11 structures → untrained `structure`); **Parent Class 05 objects stay camo irrespective of fine label** (same-day correction).
- **Ready:** `data/derived/up42c_remap_v1/` (978 labelled scenes, 8 trained classes + 4 untrained, native px). Counts: vehicle 30,950 · smallvehicle 15,415 · camo 8,403 · logistic 4,684 · tank 3,614 · missile 3,145 · radar 1,831 · arty 1,278 (+ untrained aerial 695, concealment 483, radome 264, structure 141). [EXP-2026-12-28-01](2026/2026-12/week-2026-12-27/experiments/EXP-2026-12-28-01-up42c-label-remap/record_ai.md).
- **Queued (awaiting GPU attachment):** [EXP-2026-12-28-02-gsd-ablation-study](2026/2026-12/week-2026-12-27/experiments/EXP-2026-12-28-02-gsd-ablation-study/record_ai.md) — 8-arm Phase-1 GSD transferability & resolution-gap ablation across `0.30–0.80 m` (`965` scenes: `703` Train pool / `40` leak-free Val / `222` locked Test across `B1..B4`; D-20261228-02). Environment verified; split (`config/split_0p30_0p80.json`), queue table (`config/queue_phase1.tsv`), and coding-agent execution & Phase-2 playbook ([agent_runbook_ai.md](2026/2026-12/week-2026-12-27/experiments/EXP-2026-12-28-02-gsd-ablation-study/agent_runbook_ai.md)) ready on `/sfs`.
- Deployed line unchanged (HYBRID v2, Test116, 02_11 labels). Note the MLRS scope tension with D-20261217-01.

## Update — 2026-11-23 19:25 IST (Claude)

- **New data split for the next stage-2 training:** `/sfs/data/lowres_poc` (train 420 LR + 416 new HR, test 136 LR at 0.58–0.80 m; not comparable with Test116).
- Labels rebuilt and cleaned per the researcher's rules ([D-20261123-01](knowledge/decisions_ai.md)); 9 trained classes incl. spa.
  Record: [2026-11-23_ai.md](2026/2026-11/week-2026-11-22/daily/2026-11-23_ai.md). No training started yet.

## Update — 2026-11-02 20:59 IST (Claude)

- **Active:** [EXP-2026-11-02-01-dino-arch](2026/2026-11/week-2026-11-01/experiments/EXP-2026-11-02-01-dino-arch/record_ai.md). It tests DINOv3 OBB ("DINO8") as a new architecture, by three routes against the deployed HYBRID.
- **M1** (retrain on official labels) is training on the V100, ETA about 23–24 h.
- **With the shipped DINO,** the per-class ensemble (DINO boxes + HYBRID) reaches MICRO 66.5 / MACRO 59.6 (P 65.4 / R 67.6) on 115 scenes. The HYBRID gets 64.0 / 56.8 on the same scenes.

## Update — 2026-10-26 16:36 IST (Claude)

- **P04 v2 (draft):** P04 plus camouflaged radar → radar (D-20261026-01). Best per class MICRO 63.6 / MACRO 55.0; m0001 alone 63.0 / 54.0.
- **Camouflaged missiles:** better under missile than under camo, by a wide margin.
- Source: [EXP-2026-10-26-01](2026/2026-10/week-2026-10-25/experiments/EXP-2026-10-26-01-pcamo-missile-radar-mapping/record_ai.md).

## Research position — 2026-10-23 19:25 IST (Claude; supersedes the 2026-10-14 block below)

- **Best single model:** still m0001. Of the week's fine-tunes, the original YOLO11l alone is the best all-round ([week review](2026/2026-10/week-2026-10-11/review_ai.md)).
- **Reporting protocol:** P03 is retired for reporting (D-20261023-01). The draft **P04** gives each object one class via 14 attribute rules.
- **Metrics on test_80 (IoU 0.3, under P04):**
  - best per class: MICRO F1 63.5, MACRO 54.4, R@P≥0.30 79.2 / 64.9;
  - m0001 alone: 63.0 / 53.8;
  - official P01, best per class, for comparison: 60.2 / 49.6.
  - Source: [EXP-2026-10-23-02](2026/2026-10/week-2026-10-18/experiments/EXP-2026-10-23-02-single-class-attr-remap/record_ai.md).
  - These are upper bounds: the rules and picks were made on test_80.
- **Open:**
  - the researcher's review of the 14 rules;
  - a held-out split to confirm them;
  - assigning the 15_10 data.

## Research position — 2026-10-14 ~01:34 IST (Claude; supersedes "no research results recorded" above)

- **Best model:** m0001 = sep_w1 ensemble (YOLOv8m-OBB + YOLO11l-OBB, TTA), weights `/sfs/stage2/models/BEST`
  ([EXP-2026-09-01-01](2026/2026-08/week-2026-08-30/experiments/EXP-2026-09-01-01-final-ensemble-train/record_ai.md)).
- **Metrics on test_80 (IoU 0.3):** P01 deploy P 53.6 / R 60.0 · P01 recall-first MICRO 74.4 / MACRO 58.0 · P02 P 57.6 / R 64.4 ·
  P03 missile row R 67.1 / P 72.1 (radar row pending).
- **Active:** [EXP-2026-10-12-01](2026/2026-10/week-2026-10-11/experiments/EXP-2026-10-12-01-attr-pattern-merge/record_ai.md) — user rule set;
  next decision: radar (EWS → vehicle? stowed Closed/Nil → vehicle? helicopter boxes neutral?).
- **Where things are:** this notebook = all records/analysis; `/sfs/stage2/artifacts/<EXP-ID>/` = code and large outputs;
  `/sfs/stage2/models`, `/sfs/stage2/data/derived`, `/sfs/stage2/eval` (test_80 + protocol definitions).
- Decisions: [knowledge/decisions.md](knowledge/decisions_ai.md); findings: [knowledge/findings.md](knowledge/findings_ai.md); open ideas/checks: [knowledge/ideas.md](knowledge/ideas_ai.md).

## Update — 2026-11-25 12:35 IST (Claude): lowres_poc training line
- New split `/sfs/data/lowres_poc` (136 LR test scenes): v1 [EXP-2026-11-23-01](2026/2026-11/week-2026-11-22/experiments/EXP-2026-11-23-01-lowres-poc-train/record_ai.md) ensemble MICRO 59.7 / MACRO 45.1 → v2 [EXP-2026-11-24-01](2026/2026-11/week-2026-11-22/experiments/EXP-2026-11-24-01-lowres-poc-v2/record_ai.md) (confusion-aware loss, radar/missile oversampling) 60.9 / 45.1; radar 58.9, missile 48.4. Not comparable with test_80; deployment (HYBRID v2) unchanged.

## Update — 2026-12-29 17:00 IST (Claude): GSD transferability study complete

- **Exp [EXP-2026-12-28-02](../2026/2026-12/week-2026-12-27/experiments/EXP-2026-12-28-02-gsd-ablation-study/record_ai.md)** complete: all 8 Phase-1 arms + Phase-2 (P2A/P2B/P2F, supplementary P2E/P2G). Scope `0.30–0.80 m` GSD, 8 classes, `up42c_remap_v1`.
- **Answers for analysts:** uniform-GSD collection is not required for `vehicle`/`camo` (safe to 0.60–0.80 m with real LR training); `smallvehicle` good to ~0.55–0.60 m; `radar`/`logistic`/`artillery`/`tank`/`missile` have an optical/real-LR cliff and need human review/coarse taxonomy above ~0.60 m. Use 0.30 m grid for multi-GSD models; metadata-GSD routing at 0.45 m (HR `<0.45`, LR `≥0.45`) is the strongest deployable option (All 41.3 MACRO / 57.0 wMICRO); best single generalist is 50% real-LR mix (`E5b` 34.8/51.8). Synthetic-only HR (`E3`/P2B) is not a substitute for real LR scenes.
- Evidence: [findings_ai.md](knowledge/findings_ai.md) F-20261229-01/02; artifacts `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/`.
