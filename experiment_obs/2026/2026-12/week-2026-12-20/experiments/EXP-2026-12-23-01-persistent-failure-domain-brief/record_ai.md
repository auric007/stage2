# EXP-2026-12-23-01-persistent-failure-domain-brief — AI-authored

Author: AI agent. Human companion: [record.md](record.md) (researcher’s notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-23-01-persistent-failure-domain-brief`

Status: completed 2026-12-23 (read-only analysis; no training or protocol change).

## Request summary and authorization

The researcher requested a cross-experiment review of continuous failures on the current UP42 Test115 benchmark, including persistent instance failures, training inconsistency, feasible improvements, and questions for a domain expert. Scope was the current `02_11` benchmark and its saved model families; older CartoSat/lowres studies were excluded.

## Question and design

Use the saved 25 single-model prediction sets and final-scope per-instance table to separate: no localization by any model, wrong-class localization, and merge/filter loss. Compare child labels in Train and Test115, and identify repeated image-level clusters. Preserve the exact F2 radar/missile analysis as a separate pre-merge reference.

## Actual setup and changes

Input: `/sfs/stage2/artifacts/EXP-2026-12-17-02-hybrid-failure-pattern-exclusions/state/all_final.csv`, `state/train.csv`, `reports/MISSED_PATTERN.md`, and current `/sfs/data/up42_platform_data_02_11`. Runtime: `/sfs/envs/tide/bin/python3`. No source data, weights, predictions, evaluation protocol, or deployment configuration changed.

## Execution

Ran `code/analyze_persistent.py`. Generated `reports/persistent_never_found.csv`, `persistent_summary.csv`, `persistent_by_scene.csv`, `train_multi_parent_labels.csv`, and `DOMAIN_EXPERT_BRIEF.md`.

## Results

- Final-scope misses across the seven scored classes: 1,743.
- Missed by all 25 models on the correct class: 451.
- No own-class localization by any model: 216.
- 178 objects were localized by at least six models but still missed as the correct class, supporting class-boundary or post-processing explanations.
- Persistent misses by class: radar 27, missile 41, arty 17, camo 49, tank 23, smallvehicle 94, vehicle 200.
- Twenty-five fine labels appear under multiple trained parent classes in Train, involving 16,280 training objects. This may be intentional mapping (Parent Class 05 / Support), but it is a major domain-expert question because the same fine label can have different targets.

## Conclusions and next questions

The highest-value collection is mixed missile-launcher/support-vehicle and radar/missile battery imagery, followed by rare HQ6/HQ6A/SPADA/EWS/K9/AAGun examples and difficult camouflaged hardware. More easy objects will not address the persistent class-boundary failures. Keep Test115 frozen and build a new site-disjoint validation/challenge holdout for new acquisitions. The domain-expert questions are in `reports/DOMAIN_EXPERT_BRIEF.md` §Questions for the domain expert.
