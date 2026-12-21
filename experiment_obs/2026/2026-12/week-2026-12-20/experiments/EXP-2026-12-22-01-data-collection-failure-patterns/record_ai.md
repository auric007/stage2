# EXP-2026-12-22-01-data-collection-failure-patterns — AI-authored

Author: AI agent (Claude). Generated: 2026-12-22T00:53:52+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-22-01-data-collection-failure-patterns`

Status: completed 2026-12-22 (analysis only; no training or protocol change).

## Request summary and authorization

Brief intent, source, date/time in Asia/Kolkata and actual execution scope.
A saved plan is not approval to execute it.

The researcher asked for a detailed train/test failure analysis to define which new image types an analyst should collect, with special attention to rare classes and radar/missile cross-class confusion.

## Question and design

Hypothesis, motivation/evidence links, baseline, controls and success criterion.

The analysis separates class, child-label, instance-attribute, scene-level, neighborhood, and train-transfer effects. Radar and missile use the exact F2 points from EXP-2026-12-17-01: radar hybrid 0.075 / DINO 0.65 and missile hybrid 0.70 / DINO 0.41. The effective Test115 benchmark remains frozen.

## Actual setup and changes

Actual code repository/commit and dirty state; notebook revision separately.
Environment, data/model versions, configuration, seeds and changed paths.

Read-only analysis of `/sfs/data/up42_platform_data_02_11`, saved per-instance outcomes from EXP-2026-12-17-02, exact F2 JSON from EXP-2026-12-17-01, and the returned FN annotation JSON where available. Runtime for data summaries: `/sfs/envs/tide/bin/python3`. No source data, model, prediction, deployment, or evaluation protocol was changed.

## Execution

Commands actually run, working directory, run IDs and observed start/end times.
Clearly label proposed commands as not executed.

Executed read-only table summaries for child labels, detailed attributes, train/test transfer, scene concentration, same-class neighborhoods, and exact F2 cross-class overlap. Wrote `artifacts/EXP-2026-12-22-01-data-collection-failure-patterns/reports/DATA_COLLECTION_PLAN.md`.

## Results and failures

Measured results with units/denominators and comparable baseline conditions.
Evidence links, what worked, errors, unsuccessful attempts and missing results.
Distinguish observed causes from inferred explanations and unknown causes.

Exact F2 cross-class counts: radar 50/274 GT (18.2%; 64.9% of 77 radar FNs), comprising vehicle 31, missile 9, arty 5, camo 3, tank 1, logistic 1; missile 133/413 GT (32.2%; 86.4% of 154 missile FNs), comprising vehicle 100, radar 18, arty 8, logistic 6, tank 1. The dominant collection target is mixed missile-launcher/support-vehicle imagery. Rare true-scarcity targets are SPADA (0 train, 4/4 FN), K9 (5 train, 16/16 FN), HQ6/HQ6A (41 train combined, 12/13 FN), EWS (36 train, 19/28 FN), and AAGun (61 train, 7/10 FN). Several high-volume failures are contextual rather than pure scarcity: RadarSystem 45/125 FN, MLRS 60/82 FN, ArtillerySystem 41/87 FN, and camouflaged TransportVehicle 26/30 FN.

The full ranked collection plan is in `reports/DATA_COLLECTION_PLAN.md`. Causes are classified there as observed correlations or supported collection hypotheses; no causal claim is made from this test-only analysis.

## Supporting evidence

Use relative links to notebook attachments. Record external artifact paths,
sizes/hashes when available; keep large artifacts outside the notebook.

- [Data collection plan](../../../../../artifacts/EXP-2026-12-22-01-data-collection-failure-patterns/reports/DATA_COLLECTION_PLAN.md) (external artifact path is the authoritative copy).
- Existing failure evidence: `/sfs/stage2/artifacts/EXP-2026-12-17-02-hybrid-failure-pattern-exclusions/reports/FAILURE_PATTERN.md`.
- Exact F2 evidence: `/sfs/stage2/artifacts/EXP-2026-12-17-01-up42-radar-missile-f1-f2-baseline/reports/rm_f1_f2.json`.

## Conclusions and next steps

Evidence-backed interpretation, limitations, open questions and proposed next action.
Link any resulting finding or decision. No invented metrics or historical results.

Collect new, site-disjoint images in this order: (1) missile launchers with support vehicles and loaded/empty/Nil states; (2) EWS and generic radar in clustered mixed sites; (3) HQ6/HQ6A, HQ12, HQ9, MissileSystem and SPADA; (4) ArtillerySystem plus K9/AAGun/SPATracked if retained; (5) grouped camouflage over hardware; (6) hard ICV/tank/vehicle mixed scenes; (7) difficult smallvehicle-heavy images. Keep logistic off the first collection budget unless it will be reinstated. Before retraining, make a new site-disjoint validation/challenge holdout from the new collection; do not alter Test115.
