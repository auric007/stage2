# stage2 decisions — AI-authored

Author: AI agent (Claude). Human/legacy companion: [decisions.md](decisions.md).
Moved here on 2026-10-14 from `decisions.md` under the human/AI authorship rule (content unchanged except links).

## D-20260902-01 - Deployment operating point for m0001

Date: 2026-09-02 (recorded 2026-10-14). Decision: per-class deploy thresholds radar 0.39, missile 0.85, arty 0.86, logistic 0.77,
camo 0.42, smallvehicle 0.24, tank 0.54, vehicle 0.84; cross-class dedup IoU 0.4 with priority radar, missile, arty, logistic.
Result P 53.6 / R 60.0 on test_80 (protocol P01). Evidence: [EXP-2026-09-01-01](../2026/2026-08/week-2026-08-30/experiments/EXP-2026-09-01-01-final-ensemble-train/record_ai.md).
Revisit if a new model or rule set changes per-class precision.

## D-20261009-01 - Protocol P02 (camo credit)

Date: 2026-10-09. A camouflaged object (labels_detailed `camo` with hardware fine label, or P_Camo = Yes) counts as correct if predicted
`camo` or its hardware class, in the hardware row. Evidence: [EXP-2026-10-09-01](../2026/2026-10/week-2026-10-04/experiments/EXP-2026-10-09-01-detailed-camo-credit/record_ai.md).
Partly superseded for missile by D-20261013-02.

## D-20261013-02 - Protocol P03 missile row (user rule set, first label only)

Superseded for reporting by D-20261023-01 (2026-10-23).

Date: 2026-10-13. Missile GT = labels_detailed missile + camo-parent missile hardware (319). Correct if: `missile`; P_Camo → also `camo`;
camo-parent missile hardware → also `camo`; Is_Empty(ML) Yes or Nil (canisters not loaded) → also `vehicle`; loaded (No) → `vehicle` NOT accepted.
Rejected: P_Camo-loaded → vehicle (flagged for visual check), Transporter/Transloader → vehicle (model only partly consistent), radar ↔ missile
(distinct classes). Second labels and score relabel deferred. Result recall 67.1 % (214/319), precision 72.1 % (160/222).
Evidence: [EXP-2026-10-12-01](../2026/2026-10/week-2026-10-11/experiments/EXP-2026-10-12-01-attr-pattern-merge/record_ai.md) and the user's
[Missiles Rules](../2026/2026-10/week-2026-10-11/Missiles%20Rules.md). Revisit after the visual checks.

## D-20261014-01 - Notebook is the single tracking location for stage2

Date: 2026-10-14. All writing, tracking and result analysis goes into experiment_obs (synced). Research code, weights, predictions and other
large outputs stay outside in `/sfs/stage2/artifacts/<EXP-ID>/`, `models/`, `data/`; the user moves any script into the notebook if it should be
published. The earlier `/sfs/stage2/experiments`, `journal/` and `registry/` were migrated here and removed; earlier IDs e0001–e0007 are kept as
cross-references in each record. Evidence: [daily 2026-10-14](../2026/2026-10/week-2026-10-11/daily/2026-10-14_ai.md).

## D-20261014-02 - Protocol P03 radar row (partial, researcher decisions 2026-10-14 16:10 IST)

Superseded for reporting by D-20261023-01 (2026-10-23).

- **EWS → vehicle: rejected.** EWS stays radar-only (10 of 19 EWS currently predicted vehicle remain errors).
- **Radar boxes on helicopters (aerial GT): not neutral** — they stay false positives.
- **Stowed radar (Position Closed/Nil) → vehicle:** undecided — researcher asked for one experiment with the rule on and one with it off.
- Base row (unchanged): radar GT = labels_detailed radar + camo-parent radar hardware (208); accept radar, + camo if P_Camo / camo parent; first label only.
- Reference (m0001 deploy, Sept pipeline): rule off R 56.7 / P 50.0 (F1 53.2); stowed→vehicle on R 63.9 / P 50.0 (F1 56.1).
Evidence: EXP-2026-10-12-01 radar_rule_v1.py; [daily 2026-10-14 AI log](../2026/2026-10/week-2026-10-11/daily/2026-10-14_ai.md).

## D-20261023-01 - P03 dropped from reporting; P04 single-class attribute remap (draft)

Date: 2026-10-23 19:05 IST. Researcher: "remove P03 and tell me best metrics; you can map any attribute to any class if it is boosting
the recall, but only one class". P03 (several accepted classes per object, D-20261013-02 / D-20261014-02) is no longer used for reported
numbers; those entries stay as history. New draft **P04**: official P01 scoring with each object remapped to exactly one class by 14
attribute rules (camouflaged HQ9/S300/HQ12/MissileSystem → missile; MLRS, plain HQ9, plain MissileSystem, camouflaged HQ16, EWS, camo-parent
LTV, ABLV → vehicle; SPATracked and camouflaged tanks → tank). Rules were chosen on test_80 m0001 evidence (optimistic) and await
the researcher's review. Best-per-class MICRO F1 63.5 / MACRO 54.4 (P01: 60.2 / 49.6); m0001 alone 63.0 / 53.8.
Evidence: [EXP-2026-10-23-02](../2026/2026-10/week-2026-10-18/experiments/EXP-2026-10-23-02-single-class-attr-remap/record_ai.md).

## D-20261026-01 - Camouflaged missiles and radars go to their hardware class; P04 v2 (draft)

Date: 2026-10-26 16:35 IST. One-class-per-object comparison on 21 models (EXP-2026-10-26-01).
- **Camouflaged missiles (157) → missile.** The official "→ camo" is the worst option for missile (F1 36.4 vs 59.4–62.1) and for camo (46.5 vs 49.5).
  Best overall: the P04 fine-type split (HQ9/S300/HQ12/MissileSystem → missile, MLRS/HQ16 → vehicle).
- **Camouflaged radars (30, P_Camo) → radar.** Added to P04 as rule 15 (radar F1 53.3 → 58.8 best per class, MACRO +0.6, recall +0.3).
- **Why it works:** every model was trained with these objects as their hardware class (labels_detailed), so the official camo mapping penalized correct predictions.
- **P04 v2 result:** best per class MICRO 63.6 / MACRO 55.0; m0001 alone 63.0 / 54.0. Chosen on test_80 (upper bound); pending the researcher's review.
- Evidence: [EXP-2026-10-26-01](../2026/2026-10/week-2026-10-25/experiments/EXP-2026-10-26-01-pcamo-missile-radar-mapping/record_ai.md).

## D-20261102-01 - Deploy the HYBRID recall-leaning selection (stage-2 tool model v2)

Date: 2026-11-02. Researcher: "update the deployment tool — yes, recall leaning hybrid selection".
- Deployment selection changes from the 2026-10-29 selection (merged MICRO 65.0 / MACRO 57.3, P 67.2 / R 63.0) to HYBRID
  (merged 63.9 / 56.7, **P 61.8 / R 66.1**): recall-leaning, accepted trade of ~5 precision points for ~3 recall points.
- Per class: radar, arty, logistic, vehicle from big6_ft; camo, tank from big6_best; missile old_exp15 @0.7 and smallvehicle old_exp18 @0.4 unchanged.
- Known trade-offs: arty P 44.5 after the merge (floor 45); tank R −1.1, missile R −2.7 vs the previous selection.
- Deployed: `/sfs/end_to_end/oct_w1/stage_2` model v2 (config.yaml groups/classes, 15 weight files); previous package kept in `legacy_v1_sep_w1/`.
- Evidence: [EXP-2026-10-29-01](../2026/2026-10/week-2026-10-25/experiments/EXP-2026-10-29-01-boost-deploy-selection/record_ai.md), `reports/FINAL_MERGED.md`; [best_combination_ai.md §2](best_combination_ai.md).
- Revisit: if merge-aware selection or a later experiment beats HYBRID's recall at the same precision.

## D-20261103-01 - Adopt the recall-leaning HYBRID + DINO ensemble style

Date: 2026-11-03 00:50 IST. Researcher: "cool note it, we are going to use it". This was the reply to the recall-leaning ensemble's radar P 50.3 / R 69.7 (191 / 189 / 83), which beats their 10-29 radar row (P 51.9 / R 63.6).
- **Recall-leaning ENS:** per class, max R at P ≥ floor (logistic best F1), from HYBRID / M2 / M3, then the cross-class merge.
- **Measured with the shipped DINO** (115 scenes): P 57.9 / R 70.1, MICRO 63.5 / MACRO 56.4. The HYBRID gets P 61.9 / R 66.2 on the same scenes.
- **Not final.** It will be re-picked with M1 (DINO retrained on the official labels) on Test116, together with the radar-vs-missile rule (B dual-label vs threshold 0.25).
- **Nothing deployed.** The stage-2 tool stays on model v2 (D-20261102-01) until the researcher asks.
- Evidence: [EXP-2026-11-02-01](../2026/2026-11/week-2026-11-01/experiments/EXP-2026-11-02-01-dino-arch/record_ai.md) and its [ENS2 study](../2026/2026-11/week-2026-11-01/experiments/EXP-2026-11-02-01-dino-arch/ENS2_radar_missile_shipped115_ai.md).
- Revisit: after M1, or if a downstream consumer can't use recall-leaning precision (about 58% overall).

## D-20261123-01 - lowres_poc (new HR + LR train/test split): label policy

Date: 2026-11-23 (16:03–19:07 IST). Researcher decisions, given step by step; applied to `/sfs/data/lowres_poc/up42_complete` labels.
- **labels_simple = labels_detailed col 8**: no P_Camo → camo merge; **spa is its own trained class** (9 trained classes).
- **HR Parent Class 11 = structures, not SPA** → untrained `structure` (135).
- **Dropped (HR):** Segment, Shadow (no Parent Class), CamoShed, InflatableTent. CamoDugout stays camo.
- **Re-class rules, both domains, train and test:** engineering/recovery vehicles, ABLV, WZ551 → vehicle; SP howitzers (PLZ07, PLZ05, ZBL08, PCL181, PCL161, M109A5, K9) → spa;
  LD2000, PZH10 → missile; FB10A → camo; CTL181AMS → vehicle. Camo (PC 05) copies stay camo.
- **ballistic → missile in labels_simple only** (detailed keeps `ballistic`).
- **Camo boxes grouped (CVAT group_id) with a non-camo primary are removed** (all 67, including 5 that don't overlap the primary).
- Evidence and counts: [2026-11-23_ai.md](../2026/2026-11/week-2026-11-22/daily/2026-11-23_ai.md); `/sfs/data/lowres_poc/analysis/SPLIT_ANALYSIS.md` §7–§10.
- Scope: lowres_poc only. Not applied to `up42_platform_data_02_11` / Test116, whose 2026-10-27 label policy is unchanged.
- Revisit: if training shows spa/arty confusion, or the 4 grouped CamoDugouts matter.

## D-20261127-01 - lowres_poc radar / missile reference = v2 ensemble at P ≥ 30 / 35 / 40

Date: 2026-11-27 (~15:50 IST). Researcher: "this is method, i go with" after the v1–v4 comparison (EXP-2026-11-26-02 `reports/radar_missile_recall_all.md`).
- Reference: EXP-2026-11-24-01 `preds/ens_y8m_y11l` (v2 YOLOv8m + YOLO11l, TTA, noisy-OR). 121 scenes, Parent-11 STRICT, IoU 0.3.
- Locked numbers: missile recall 64.3 / 59.4 / 55.7 (P 30.4 / 35.5 / 40.0), radar 63.5 / 63.5 / 62.1 (P 37.6 / 37.6 / 40.5) at P ≥ 30 / 35 / 40.
- No training for the next few days; work = failure analysis + post-processing ([EXP-2026-11-27-01](../2026/2026-11/week-2026-11-22/experiments/EXP-2026-11-27-01-v2ens-failure-analysis/record_ai.md)).
- Scope: lowres_poc stage-2 research only; the stage-2 tool's deployed model is unchanged.

## D-20261127-02 - lowres_poc radar / missile analysis reference = v2 ensemble + v3 YOLO11l

Date: 2026-11-27 (~17:30 IST). Researcher: "yes use this for analysis" for the v2 + v3 YOLO11l fusion found in EXP-2026-11-27-01.
- Set: EXP-2026-11-27-01 `preds/v2ens_v3rm` — v2 ensemble boxes for every class; radar / missile = noisy-OR fusion of v2 y8m + v2 y11l + v3 y11l (12 TTA views, same cluster rule).
- Numbers (official strict, 121 scenes, IoU 0.3): radar 66.5 / 65.0 / 63.1 (P 30.5 / 37.0 / 40.8), missile 64.8 / 61.1 / 59.4 (P 30.1 / 35.2 / 40.4) at P ≥ 30 / 35 / 40.
- D-20261127-01 numbers stay as the v2-ensemble baseline. Analysis only; the stage-2 tool's deployed model is unchanged.

## D-20261127-03 - Is_Empty `Nil` missile / ballistic objects stay vehicle

Date: 2026-11-27 (~17:45 IST). Researcher: "Nil we should keep in vehicle". Parent-11 rule R5 stays as written: a PC02 / PC07 object becomes missile only with
Functionality Launcher / Transporter / Transloader **and** Is_Empty = No; Is_Empty `Nil` → vehicle (29 objects on the 121-scene test). No scoring change; the
D-20261127-02 numbers stand. Evidence: EXP-2026-11-27-01 `tables/r5_missile_parent_moved_to_vehicle.tsv`.
- Addendum (17:48 IST): researcher also confirmed every Is_Empty = Yes object (incl. launchers) is vehicle — already the case under R5 (32 missile-parent + 4 others on
  the 121-scene test are vehicle GT); no scoring change.

## D-20261207-01 - CartoSat labels v7: Parent-11 R5 + ICV → vehicle + camo nets removed; Concealment = camo

Date: 2026-12-07 (~19:30 IST). Researcher: "apply this rule" for the three rules missing from cartosat_v6 labels_simple, and "concealment and camo merge as camo".
- **A** missile only if Functionality Launcher / Transporter / Transloader AND Is_Empty = No, else military-support-vehicle (Parent-11 R4 / R5, as D-20261127-03).
- **B** ICV → military-support-vehicle (Parent-11 R3; Parent Class 05 ICV stays camo).
- **C** a fine-label Camo box in a CVAT group with a non-Camo object, or covering ≥ 50 % of one, is removed (D-20261123-01 rule, extended to geometry).
- Concealment stays merged into camo; Support → 00 stays ahead of Parent Class 05 → camo.
- Data: `/sfs/data/lowres_poc/cartosat_v7` (same split and images as v6; scored train 2,109 / test 5,287; test missile 29, tank 83, camo 173). v6 kept for results already reported on it.
- Evidence: [2026-12-07_ai.md](../2026/2026-12/week-2026-12-06/daily/2026-12-07_ai.md) 19:20 and 19:40.

## D-20261217-01 - UP42 hybrid release scope: MLRS out of missile, logistic off, merge unchanged

Date: 2026-12-17. Researcher: "drop MLRS from missile and switch off logistic"; the merge keeps one label when radar and missile boxes overlap.
- MLRS is an unsupported missile type: not counted as a missile object; a missile box drawn on it counts as wrong. The model can still draw it.
- Logistic boxes are removed before the merge. Other proposed exclusions and box filters: not decided.
- Evidence: EXP-2026-12-17-02-hybrid-failure-pattern-exclusions `record_ai.md`.
- Addendum 2026-12-17: radar cut-off .075 (researcher). The researcher does not consider the fixed radar-over-missile order correct; replacement rule not decided (tested in the same record).

## D-20261217-02 - UP42 hybrid release scope: excluded types and box filters

Date: 2026-12-17. Researcher's list after the failure-pattern study.
- Excluded: radar EWS; missile MLRS, SPADA; arty K9, AAGun; camo Camo Instance Multiple, TransportVehicle, MLRS; tank ABLV, MEV; logistic off.
- Kept: HQ6 / HQ6A in missile (important classes). SPATracked: ignored for arty, neither FN nor FP, to be handled later.
- Box filters accepted: missile < 10 m; arty if overlapping vehicle scores higher; camo < 7 m or overlapping vehicle higher; tank < 7 m or overlapping arty higher; vehicle < 5 m or overlapping tank higher.
- Evidence: EXP-2026-12-17-02-hybrid-failure-pattern-exclusions `record_ai.md`. Deployed config not changed yet.
- Addendum to D-20261217-02, 2026-12-17: in the merge, tank beats vehicle on the same object (researcher). Radar > missile > arty > logistic order otherwise unchanged; the rest still by score.

## D-20261228-01 - next training line: up42_complete labels remapped (MLRS+ballistic→missile, SPA→tank); all 983 scenes new, no split

Date: 2026-12-28. Researcher, after the distribution check of `/sfs/data/up42_complete_prepared_2026-12-28`:
"do not consider any images for train and test. as of now everything is a new image." and "for the next training, put mlrs and ballistic under missile in label_simple and spa under tank."
- **All-new stance:** prior benchmark membership (Train 359 / Test1 44 / Test2 72 / held-out) is ignored for this line; no train/test split exists; scene placement is a later researcher decision (incl. the 2 new MLRS-bearing HR scenes and the 141 new scenes overlapping benchmark footprints).
- **Label rules (labels_simple, source = up42_complete_prepared_2026-12-28):** fine label MLRS → missile (any Parent Class); class ballistic → missile; fine labels SPATracked/SPAWheeled/PLC → tank (true SPA only — confirmed via question tool; the 141 PC-11 structures → untrained `structure`, consistent with D-20261123-01); untrained aerial/radome/concealment stay in the files.
- Fine-label priority over camo state: camo-netted SPA (235) → tank and camo-netted MLRS (7) → missile, like MLRS under any parent class.
- **Addendum 2026-12-28 (correction, supersedes the previous line):** "all the instances which are marked under pc05 irrespective of their fine/class name should be under camo only" — no remap rule touches a camo object (R0). Camo-netted SPA (235) and camo-netted MLRS (7) STAY camo. Final counts: camo 8,403 (unchanged from source), tank 3,614 (+522 spa-class SPA), missile 3,145 (+426 ballistic +5 PC-00 MLRS). The earlier fine-label-priority reading is obsolete.
- **Scope note / open tension:** D-20261217-01 keeps MLRS out of missile for the deployed hybrid's release scoring ("a missile box drawn on it counts as wrong"). Today's rule folds MLRS into missile for the NEXT TRAINING's labels. Training labels and release-scope GT now differ on MLRS; reconcile before the new line is evaluated against release criteria.
- Built: `data/derived/up42c_remap_v1/` (978 scenes, 70,903 objects, 8 trained + 4 untrained classes) by EXP-2026-12-28-01-up42c-label-remap.
- Evidence: [EXP-2026-12-28-01 record_ai.md](../2026/2026-12/week-2026-12-27/experiments/EXP-2026-12-28-01-up42c-label-remap/record_ai.md), [2026-12-28_ai.md](../2026/2026-12/week-2026-12-27/daily/2026-12-28_ai.md).

## D-20261228-02 - GSD resolution-gap ablation (`0.30–0.80 m`): split by GSD (overlap allowed), Point-2 reliability controls locked

Date: 2026-12-28. Researcher, reviewing the GSD ablation proposal (`I-20261228-01`):
- **GSD range:** `0.30 <= gsd_m <= 0.80 m` (`965` labelled scenes; ignore `<0.30` and `>0.80`).
- **Split rule:** split directly by GSD buckets (`B1 0.30–0.39`, `B2 0.40–0.49`, `B3 0.50–0.59`, `B4 0.60–0.80`) — geographic site overlap is allowed ("even there is overlap its fine. split by gsd"); `overlaps_any_train_pool_site` is tagged in `split_0p30_0p80.json` so evaluation reports both full Test (`222` scenes) and the site-disjoint sub-slice (`134` scenes).
- **Point-2 reliability controls:** (1) physical canvas scaling uses projected metric `pixel_m = 0.5*(raster_spacing_x + raster_spacing_y)` while optical GSD bucketing and MTF blur use metadata `gsd_m` (fixes 42 spacing-mismatch scenes incl. 0.50 m-resampled Pléiades `0.79 m` optical scenes without dropping `B4`); (2) sensor-aware `eo:bands` RGB + 2–98% stretch to `uint8` across all `942 uint8` + `23 uint16` rasters; (3) multi-label class-stratified `Test (222)` and leak-free `Val (40)`, equal `240`-scene / `4,500`-tile RFS epoch budget across all 8 Phase-1 arms (`E1..E6b`), and `MACRO F1` + global-prior-normalized `wMICRO F1` reporting.
- **Execution plan:** frozen split, queue table, and lighter-agent runbook + Phase-2 conditional follow-up decision tree prepared under [EXP-2026-12-28-02-gsd-ablation-study](../2026/2026-12/week-2026-12-27/experiments/EXP-2026-12-28-02-gsd-ablation-study/agent_runbook_ai.md); awaiting GPU attachment to start the queue.
