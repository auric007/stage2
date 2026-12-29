# stage2 findings — AI-authored

Author: AI agent (Claude). Human/legacy companion: [findings.md](findings.md).
Moved here on 2026-10-14 from `findings.md` under the human/AI authorship rule (content unchanged except links).

## F-20261002-01 - Stage-2 errors are mostly classification, not detection

Status: current. On test_80 (m0001, IoU 0.3) 93.4 % of objects get a box; the true class is in the box's top-3 for 87.1 % vs top-1 69.8 %.
At deploy thresholds 1,123 of 2,041 misses got a box of the wrong class, usually `vehicle`.
Evidence: [EXP-2026-09-01-01](../2026/2026-08/week-2026-08-30/experiments/EXP-2026-09-01-01-final-ensemble-train/record_ai.md),
[EXP-2026-10-08-01](../2026/2026-10/week-2026-10-04/experiments/EXP-2026-10-08-01-imagewise-deploy/record_ai.md).

## F-20261013-01 - Missile false positives sit on large trucks inside missile sites

Status: current, pending visual check. 39 of 62 wrong missile boxes are on TransportVehicle/EngineeringVehicle labels; they are 10–18 m long,
22 of 40 within 50 m of a labelled missile, and the model scores them ≥ 0.9 vehicle as well. Likely a labelling boundary for battery support
trucks. Evidence: EXP-2026-10-12-01 attachment `missile_fp_on_vehicles.tsv`.

## F-20261014-01 - Radar's weak side is precision

Status: current. Under P03-style rules radar precision is 50.0 % (112/224); 66 radar boxes sit on no object. Named radar types are ~88 % correct,
generic `RadarSystem` 44/90, `EWS` 5/19 (10 called vehicle), rare older types ~0/18. Evidence: EXP-2026-10-12-01 record.

## F-20261016-01 - Fine-tuning m0001's members for 10 epochs costs overall F1 and radar, even on unchanged labels

Status: current. y8m: deploy F1 57.1 → 55.0, missile precision 78.2 → 65.1 (EXP-2026-10-14-05 → -04). y11l: 57.8 → 57.2, radar F1 55.9 → 50.9
(EXP-2026-10-14-17 → -18). Lower LR (5e-5) reduces the drift (EXP-2026-10-15-02). Conditions: V100, 10 epochs, AdamW, m0001 thresholds, test_80.

## F-20261016-02 - Missile (D) and radar (R) relabels raise precision relative to their controls

Status: current. D: missile precision +12.1 (y8m, EXP-03 vs -04), +10.5 (y11l, EXP-13 vs -18). R: radar precision +4.7 (y8m, EXP-12 vs -04),
+8.1 (y11l D+R, EXP-19 vs -18). Recall gains are small or negative; combining D+R in one y11l lost missile recall (F1 66.8).

## F-20261016-03 - The original YOLO11l alone beats the m0001 ensemble at m0001's thresholds

Status: current, threshold caveat. Deploy F1 57.8 vs 56.6, radar F1 55.9/59.8 vs 53.2/56.1, missile F1 70.1 vs 69.5 (EXP-2026-10-14-17 vs -10).
Every new ensemble lost precision at these thresholds. Caveat: thresholds were tuned for the m0001 ensemble on test_80 itself; a fair model
choice needs per-model thresholds on a separate validation split.

## F-20261217-01 - Hybrid misses on UP42 115 concentrate in a few child types and a few images

Status: current. Recall-heavy cut-offs, IoU 0.3, before merge: MLRS 22/82, EWS 9/28, SPATracked 4/32, K9 0/16, Camo Instance Multiple 14/60; named radar types other than EWS
109/121. 98 of 161 missed missiles are called vehicle. Smallvehicle: one image holds 115 of 460 misses. Taking weak types out raises recall, not precision.
Evidence: [EXP-2026-12-17-02](../2026/2026-12/week-2026-12-13/experiments/EXP-2026-12-17-02-hybrid-failure-pattern-exclusions/record_ai.md).

## F-20261217-02 - What the UP42 hybrid still misses: 31 % is our own merge / filters

Final scope D-20261217-02, 115 scenes, IoU 0.3, 611 missed radar / missile / arty / camo / tank objects. 187 had a correct box that the merge or a filter deleted (tank 106 of 202). 157 are found by none of 25 single models.
Tank, arty and camo misses concentrate in a few images; radar misses are small (≤ 11 m: 31 / 60) generic radars. Evidence: EXP-2026-12-17-02 `record_ai.md`.

## F-20261229-01 - GSD gap is real for small/rare classes; real LR data or GSD-routed specialists are required

Status: current; equal-budget 240-scene arms, `EXP-2026-12-28-02` (`record_ai.md`). Scope `0.30–0.80 m` optical GSD, 8 trained classes, IoU 0.30 ValCal.
- Uniform real (`E4`) keeps MACRO flat B1→B4 (34.4→34.7) but wMICRO drops 54.4→42.6 and it still trails LR-only specialist `E2` by 9.6 MACRO on B3.
- Best single generalist = 50% real-LR mix `E5b` (All 34.8 / 51.8; B4 35.9 / 44.9); 15% LR `E5a` (36.4 B4 MACRO) loses wMICRO/precision overall (46.0).
- Metadata-GSD routing at 0.45 m (`E1` `<0.45`, `E2` `≥0.45`) gives All 41.3 / 57.0, SD 42.8 / 57.2 at 1× inference.
- Pure HR MTF/downsample synthetic (`E3`) trails `E4` by 7.2 MACRO on B3; radiometry/noise/JPEG matching (`P2B`) closes 73% of the B3 gap and beats E4 wMICRO on B3/B4, but still trails E4 by 3.1 MACRO on All. Synthetic is a complement, not a replacement for real LR scenes.
- Use the 0.30 m physical grid for multi-GSD: uniform grid `E4` beats uniform native-px `E6b` on every bucket (All 34.0 vs 30.9 MACRO). Native px only helps a same-GSD HR specialist (`E6a` B1 37.1).
- Threshold/calibration and collapsed taxonomy do not explain the gap: 2-bin GSD thresholds gain ≤1.5 F1 on B4 (`P2A`); coarse taxonomy lifts high-GSD MACRO by ~10–19 pts (`P2G`), so above ~0.60 m route to coarse classes/top-2 + human QA.
- Physics ceiling (`P2E`): Quality 02/03 scenes have 1.8–2.3× lower recall than Quality 01; short side `<2.2 m` drops ~20–30 recall pts at B4. Per-class floors: vehicle/camo safe to 0.60–0.80 m with real LR data; smallvehicle ~0.55–0.60 m; radar/logistic/artillery ≤~0.50–0.55 m; tank/missile/arty need real LR examples and review.
- Site-disjoint slice closely tracks All for every arm; conclusions are not driven by site overlap.

## F-20261229-02 - Stage-2 GSD-ablation class sensitivity: what survives LR and what needs special handling

Status: current, equal-budget arms (`EXP-2026-12-28-02` Table 3).
- **vehicle, camo** transfer to 0.60–0.80 m when training has real LR data (B4 F1 ~58–64; camo HR-only ~43).
- **smallvehicle** degrades stepwise (B1 73–77 → B4 30–53); real-LR mix (`E5b` 53.2) and `E2` (51.8) best preserved.
- **tank, artillery, missile, radar, logistic** are the GSD-cliff classes (B4 F1 3–45, mostly <25); rare classes have small B4 n (43–93) and ±10 pt uncertainty. `tank`/`arty` need real LR examples; `radar`/`logistic` remain the weakest classes at all GSDs.
