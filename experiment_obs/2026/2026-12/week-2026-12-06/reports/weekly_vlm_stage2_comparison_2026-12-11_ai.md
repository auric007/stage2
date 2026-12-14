# Weekly VLM and stage2 metric comparison — 6–11 December 2026

Author: AI agent (Codex). Human companion:
[weekly_vlm_stage2_comparison_2026-12-11.md](weekly_vlm_stage2_comparison_2026-12-11.md).

Task/correlation ID: RN-20261211-weekly-method-comparison.
Evidence inspected on 11 December 2026, approximately 10:06 UTC.
Scope: retrospective research benchmark and deployment-readiness review.
No training, inference, checkpoint promotion or deployment was performed.

## Main assessment

The completed stage2 results provide the stronger **precision/F1 research baseline**,
particularly for radar. The VLM provides higher missile recall at its normal decoding
point, but with a much larger false-positive burden. It is not established as a
replacement for the multiclass detector. There is no validated production winner
from these repeatedly selected test results alone.

Within the stage2 comparison, **hybrid3_f1 has the highest reported MICRO7 F1
(54.0%)**, narrowly ahead of hybrid2 (53.5%). This gain changes general vehicle
performance; radar and missile results are unchanged. The strongest recorded radar
F1 is 42.4% (7 TP, 4 FP, 15 FN), and the strongest missile F1 is 57.1%
(16 TP, 11 FP, 13 FN), shared by the relevant hybrid variants and their class sources.

Within completed VLM end-to-end runs, D2 has the highest test-tuned radar F1
(14.8%) and missile F1 (56.0%), whereas D4 has the highest *greedy binary*
radar-or-missile F1 (28.0%). These describe different operating points and do
not identify one VLM that is best on everything.

A production choice needs an agreed error/latency budget and independent validation.
For now, retain existing deployment settings while using these as research comparisons.
No checkpoint promotion or rollout was performed.

## 1. What is and is not comparable

| Evidence group | Population and support | Interpretation |
|---|---|---|
| Stage2 main tables | 16 distinct Cartosat v7 scenes; 22 radar, 29 missile; IoU 0.3; own-class matching | Current completed multiclass-detector comparison. MICRO7 support is 4,749 objects; aerial is reported separately. |
| VLM end to end | 17 v7 scenes; 10,141 retained Stage-1.5 proposals; 22 radar, 29 missile; IoU 0.3 | Detector misses count as FN. This is the relevant saved VLM detection benchmark. |
| VLM GT boxes | 17 v7 scenes; 5,287 annotated candidates; 22 radar, 29 missile | Conditional classification with supplied correct boxes; not detector-to-classifier performance. |
| Earlier VLM v6 | 17 scenes; 5,292 candidates; 22 radar, **51 missile** | Different labels/support. Keep separate from v7 rather than ranking it against v7. |
| Earlier raw-XML Parent-Class PDF | Different truth mapping and special retained-box rule | A review artifact, not part of the common v7 leaderboard. |

Stage2 excludes the duplicate acquisition/product `CARTOSAT_46RCT...` in favor of
`CARTOSAT2_2691465201...`; VLM reports retain 17 files. Equal radar/missile GT
counts do not make these identical evaluations: the extra image can add false
positives, and the candidate detectors/matching pipelines also differ. A paired,
same-scene, same-protocol comparison has not been recomputed for this report.

MICRO7 F1, macro-F1, named-class radar/missile F1 and binary radar-or-missile
F1 answer different questions. Binary scoring counts a radar↔missile swap as
target-positive; named-class scoring does not. Do not compare stage2 MICRO7
directly against VLM binary F1.

“Best F1” below means the best threshold found **on these evaluation scenes**.
The recall-heavy stage2 point is F2-selected, not the absolute maximum recall.
An unconstrained maximum recall is not a useful winner without its precision/FP cost.
VLM normal-answer (“greedy”) scores differ from thresholding exact class likelihood.

## 2. Stage2 — completed model comparison at F1-selected points

All values are percentages except counts. The following rows use common v7 base
truth and 16 distinct scenes, IoU 0.3.

| Model | MICRO7 F1 % | MACRO7 F1 % | Radar recall / F1 % | Radar TP / FP / FN | Missile recall / F1 % | Missile TP / FP / FN |
|---|---:|---:|---|---|---|---|
| y11l_full | 51.6 | 34.0 | 22.7 / 32.3 | 5/4/17 | 55.2 / 57.1 | 16/11/13 |
| y8m_hn | 47.3 | 30.8 | 31.8 / 42.4 | 7/4/15 | 44.8 / 40.0 | 13/23/16 |
| v4_y11l | 50.5 | 27.2 | 27.3 / 26.7 | 6/17/16 | 51.7 / 10.9 | 15/231/14 |
| v3_y11l | 49.9 | 26.6 | 18.2 / 26.7 | 4/4/18 | 24.1 / 18.4 | 7/40/22 |
| y11l_val17_best | 52.3 | 32.1 | 22.7 / 30.3 | 5/6/17 | 41.4 / 42.9 | 12/15/17 |
| y8m_cs9_e13 | 50.8 | 31.7 | 27.3 / 35.3 | 6/6/16 | 24.1 / 36.8 | 7/2/22 |
| y8m_cs9_e15 | 51.7 | 32.0 | 36.4 / 35.6 | 8/15/14 | 31.0 / 37.5 | 9/10/20 |
| y8m_cs9_e8 | 50.4 | 31.2 | 36.4 / 38.1 | 8/12/14 | 24.1 / 36.8 | 7/2/22 |
| hybrid | 51.7 | 37.5 | 31.8 / 42.4 | 7/4/15 | 55.2 / 57.1 | 16/11/13 |
| hybrid2 | 53.5 | 38.0 | 31.8 / 42.4 | 7/4/15 | 55.2 / 57.1 | 16/11/13 |
| hybrid3_f1 | 54.0 | 38.2 | 31.8 / 42.4 | 7/4/15 | 55.2 / 57.1 | 16/11/13 |
| hybrid3_f2 | 52.0 | 36.6 | 36.4 / 38.1 | 8/12/14 | 55.2 / 57.1 | 16/11/13 |
| ref_y11l_ft † | 49.9 | 32.3 | 27.3 / 36.4 | 6/5/16 | 24.1 / 34.1 | 7/5/22 |
| y11l_base † | 53.6 | 28.6 | 18.2 / 25.8 | 4/5/18 | 27.6 / 9.7 | 8/128/21 |
| y11l_nilmis † | 51.5 | 27.4 | 18.2 / 28.6 | 4/2/18 | 34.5 / 10.6 | 10/150/19 |
| y11l_pc05fine † | 52.3 | 29.6 | 22.7 / 30.3 | 5/6/17 | 24.1 / 12.8 | 7/73/22 |

Source: [latest partial-queue comparison JSON](/sfs/stage2/artifacts/EXP-2026-12-10-03-cartosat-full9-hn-queue/reports/final.json)
and [readable table](/sfs/stage2/artifacts/EXP-2026-12-10-03-cartosat-full9-hn-queue/reports/final.md).
† Older arms come from the same-16-scene
[S0 comparison](/sfs/stage2/artifacts/EXP-2026-12-09-01-cartosat-reliable-class-list/reports/analysis.json).
They are not the earlier 17-scene, own-variant-label scores.

The hybrid is a **per-class selection of model outputs**, not an independently
trained model or a demonstrated calibrated ensemble. Its chosen class sources and
cut-offs were selected using this benchmark. “Hybrid3” is interim: the full
YOLO11-L cs9 arm is not evaluated in the current final.json.

### Recall-heavy trade-off

These are the same models at F2-selected class operating points. Entries show
**F1**, not F2, in the P/R/F1 columns; the source final.md displays F2 in its
per-class recall-heavy cells, which must not be mislabeled as F1.

| Model | MICRO7 P / R / F1 % | Radar P / R / F1 % (TP/FP) | Missile P / R / F1 % (TP/FP) |
|---|---|---|---|
| y11l_full | 37.2/63.2/46.8 | 55.6/22.7/32.3 (5/4) | 53.1/58.6/55.7 (17/15) |
| y8m_hn | 31.3/61.6/41.6 | 34.8/36.4/35.6 (8/15) | 36.1/44.8/40.0 (13/23) |
| v4_y11l | 35.2/64.2/45.5 | 26.1/27.3/26.7 (6/17) | 6.1/51.7/10.9 (15/231) |
| v3_y11l | 32.8/61.5/42.8 | 12.0/27.3/16.7 (6/44) | 11.1/31.0/16.4 (9/72) |
| y11l_val17_best | 39.0/65.1/48.8 | 45.5/22.7/30.3 (5/6) | 44.4/41.4/42.9 (12/15) |
| y8m_cs9_e13 | 35.3/63.1/45.3 | 50.0/27.3/35.3 (6/6) | 38.1/27.6/32.0 (8/13) |
| y8m_cs9_e15 | 36.5/63.9/46.5 | 20.8/45.5/28.6 (10/38) | 47.4/31.0/37.5 (9/10) |
| y8m_cs9_e8 | 35.1/63.2/45.1 | 40.0/36.4/38.1 (8/12) | 25.5/44.8/32.5 (13/38) |
| hybrid | 48.3/53.8/50.9 | 34.8/36.4/35.6 (8/15) | 53.1/58.6/55.7 (17/15) |
| hybrid2 | 39.8/65.1/49.4 | 34.8/36.4/35.6 (8/15) | 53.1/58.6/55.7 (17/15) |
| hybrid3_f1 | 37.7/66.4/48.1 | 34.8/36.4/35.6 (8/15) | 53.1/58.6/55.7 (17/15) |
| hybrid3_f2 | 39.1/65.4/49.0 | 40.0/36.4/38.1 (8/12) | 53.1/58.6/55.7 (17/15) |

Highest radar recall among these recorded F2 points is 45.5% for y8m_cs9_e15,
but that point has 10 TP and 38 FP (precision 20.8%, F1 27.8%). Highest missile
recall among these recorded F2 points is 58.6% for y11l_full and the hybrids
that use it (17 TP, 15 FP; precision 53.1%, F1 55.7%).

Hybrid3_f1 improves F1-selected MICRO7 only about **0.4 percentage points**
over hybrid2. Its recall-heavy point trades lower precision for more pooled
recall; this is not a uniform improvement. At IoU 0.5, hybrid3_f1 MICRO7 F1
is 51.3%, versus 51.2% for hybrid2. The gain needs validation before promotion.

## 3. VLM — completed end-to-end results

All four models use the same 10,141 saved proposals and V100 float16 scoring.
The detector reaches 17/22 radars and 25/29 missiles at IoU 0.3; those proposal
recalls are upper bounds for this particular candidate stream, not VLM scores.

| Class | Model | Greedy TP / FP / FN | Greedy P / R / F1 % | Test-best P / R / F1 % (TP/FP) | AP |
|---|---|---|---|---|---:|
| radar | V0 | 4/112/18 | 3.4/18.2/5.8 | 14.3/9.1/11.1 (2/12) | 0.029 |
| radar | D1 | 5/109/17 | 4.4/22.7/7.4 | 10.3/18.2/13.1 (4/35) | 0.033 |
| radar | D2 | 8/209/14 | 3.7/36.4/6.7 | 9.3/36.4/14.8 (8/78) | 0.038 |
| radar | D4 | 3/63/19 | 4.5/13.6/6.8 | 7.6/22.7/11.4 (5/61) | 0.031 |
| missile | V0 | 23/178/6 | 11.4/79.3/20.0 | 46.7/48.3/47.5 (14/16) | 0.373 |
| missile | D1 | 24/174/5 | 12.1/82.8/21.1 | 43.5/69.0/53.3 (20/26) | 0.367 |
| missile | D2 | 22/333/7 | 6.2/75.9/11.5 | 66.7/48.3/56.0 (14/7) | 0.430 |
| missile | D4 | 23/96/6 | 19.3/79.3/31.1 | 33.8/75.9/46.8 (22/43) | 0.323 |

Source: [E2E_D4.json](/sfs/vlm_qwen/experiments/2026-12-10/29_cartosat_detector_negatives/reports/E2E_D4.json)
and [original end-to-end report](/sfs/vlm_qwen/experiments/2026-12-10/29_cartosat_detector_negatives/reports/E2E_D4.md).

- **Radar:** D2's best-F1 point reaches 8/22 objects but has 78 FP.
  Stage2's radar F1 point reaches 7/22 with 4 FP. This is strong descriptive
  evidence of a false-positive problem, subject to the population caveats above.
- **Missile:** D1 greedy reaches 24/29 (82.8% recall) with 174 FP. At its test-tuned
  F1 point it reaches 20/29 (69.0%) with 26 FP and F1 53.3%.
  Stage2's y11l_full reaches 16/29 with 11 FP and F1 57.1% at its F1 point.
  This is a recall/precision trade-off, not a universal VLM or detector win.
- **D4:** keeps V0's named-class missile TP count of 23 while reducing missile FP
  178→96. It still has only 3/22 greedy radar hits. Reduced background acceptance
  does not establish better ranking across thresholds: D4 missile AP is .323,
  versus V0 .373 and D2 .430.

### Binary radar-or-missile results

| Model | Greedy TP / FP / FN | Greedy P / R / F1 % | Test-best P / R / F1 % | AP |
|---|---|---|---|---:|
| V0 | 34/283/17 | 10.7/66.7/18.5 | 35.9/54.9/43.4 | 0.253 |
| D1 | 34/278/17 | 10.9/66.7/18.7 | 36.8/49.0/42.0 | 0.256 |
| D2 | 35/537/16 | 6.1/68.6/11.2 | 28.4/60.8/38.8 | 0.228 |
| D4 | 33/152/18 | 17.8/64.7/28.0 | 37.5/41.2/39.3 | 0.264 |

D4 reduces greedy binary FP from 283 to 152, a **46.3% reduction**, but binary
TP also changes 34→33. “Same recall” applies to named-class missile recall,
not the total binary target recall. Named-class radar+missile FP cannot simply
be substituted for binary FP because swaps and assignment differ.

No AP improvement versus V0 is significant in these saved bootstrap comparisons:
all reported 95% difference intervals include zero. Threshold-selected F1 changes
are not evidence of an independently confirmed deployment gain.

## 4. Why the attractive GT-box scores do not carry over

The v7 GT-box likelihood run used an L4, while end-to-end scoring used V100 fp16.
The same-GPU box/neighbour study supports a rendering contribution, but the
cross-run GT/E2E headline differences are not a one-variable causal experiment.

| Model | GT-box radar best F1 % | E2E radar best F1 % | GT-box missile best F1 % | E2E missile best F1 % |
|---|---:|---:|---:|---:|
| V0 | 30.1 | 11.1 | 64.4 | 47.5 |
| D1 | 36.0 | 13.1 | 69.3 | 53.3 |
| D2 | 39.3 | 14.8 | 66.7 | 56.0 |

Source: [v7 GT-box likelihood report](/sfs/vlm_qwen/experiments/2026-12-08/28_v7_class_likelihood/reports/LIKELIHOOD_V7.md).
Both columns use test-selected thresholds, not a transferred frozen threshold.

D3 has no completed comparable v7 end-to-end result. Its completed **v6 GT-box**
result is radar P/R/F1 16.1/40.9/23.1%, missile 23.1/66.7/34.3%, and binary
24.6/68.5/36.2%. In the same v6 study, V0 binary F1 is 46.5%, D1 40.7% and D2
33.4%. Thus dropping high-resolution UP42 did not win that study. These v6
figures are supplementary and are excluded from the v7 main ranking.
[Original v6 comparison](/sfs/vlm_qwen/experiments/2026-12-07/26_cartosat_domain_gap/reports/COMPARISON.md).

## 5. Failure evidence and limits of the explanations

| Issue | Observed evidence | Supported interpretation and limitation |
|---|---|---|
| Candidate misses | Stage-1.5 never supplies 5/22 radar and 4/29 missile GTs at IoU .3 | The downstream classifier cannot recover absent proposals in this frozen pipeline. |
| VLM false positives | V0 binary FP 210/283 and D2 383/537 land on no annotated object | Background proposals dominate much of the false-positive burden; “not annotated” is not proof of empty ground. |
| VLM class confusion | Many detector-box radars are assigned another object class | Radar classification remains weak even where a proposal exists; this is separate from missing detections. |
| Input-box/neighbour effects | Same-GPU experiment 31 finds fewer radar hits on actual detector crops than on its random-box reference; D2 is the clearest case | The real candidate representation matters. Do not describe every loss as random jitter or blame GPU alone. |
| D4 rejection cost | 800 true MSV candidates and 4/17 detected radar candidates are called background in the offline audit | Fewer false alarms can come with rejecting real objects. Annotation incompleteness in sampled negatives is a hypothesis requiring review. |
| Stage2 class reliability | Tank F1 is low, artillery has only 6 GTs and mostly 0–2 hits; camouflage adds substantial FP | Better pooled F1 does not make every reported class reliable. |
| Scene heterogeneity | Saved stage2 merged-vehicle recalls vary roughly .05–.83 by scene | A global average is not a per-image guarantee; the merged-vehicle task is not eight-class detection. |
| Sensor/domain shift | VLM reference performance differs sharply between UP42 GT crops and Cartosat detector crops | Multiple factors change together; resolution, data, proposal population and rendering should not be assigned one causal percentage. |
| Small support and exposure | 22 radar / 29 missile, repeated test-based checkpoint and threshold choices; overlapping source geography is documented | One radar changes recall 4.5 points, one missile 3.4 points. Scores are exploratory/test-selected, not untouched-site guarantees. |

The stage2 note's strong size association is descriptive on this small cohort;
it does not prove that all smaller radars are intrinsically impossible to classify.
Likewise, shared training/test size distributions in the VLM audit do not prove
size is irrelevant. SOC/source-label strata describe how labels were obtained;
zero hits in a tiny stratum does not establish permanent visual impossibility.

The “15/22 radar at UP42 training sites” ledger is a documented exposure warning.
It is not a complete source-scene footprint exclusion audit, so neither project
should claim geographic generalization from these scores.

## 6. Incomplete runs and stale status corrections

- **VLM D5 / experiment 32:** earlier notes say running, but
  [run.log](/sfs/vlm_qwen/experiments/2026-12-11/32_detector_style_boxes/logs/run.log)
  records **training FAILED at 2026-12-10 23:08:29 UTC**.
  [train.log](/sfs/vlm_qwen/experiments/2026-12-11/32_detector_style_boxes/logs/train.log)
  ends with PIL.UnidentifiedImageError on a training context JPEG. No COMPLETE
  marker or E2E_D5.md exists at inspection. The immediate failure is observed;
  why the file became unreadable was not investigated. D5 cannot be ranked.
- **Stage2 full YOLO11-L cs9:** the queue log records a restart after scripts
  reverted during the earlier queue. A training log reaches epoch 25/45, but the
  comparison JSON contains only completed y8m_cs9 epochs 8, 13 and 15.
  No final evaluated full-YOLO11-L cs9 result was available. Current process
  liveness was not established; it is marked incomplete rather than assumed running.
- **Stage2 record consistency:** the queue record's Results still says Pending
  even though the interim final.json exists. Use the completed evaluated rows,
  without declaring the whole queue complete.
- **Old handoff wording:** START_HERE's earlier “current best V0” section describes
  an older ten-scene GT-box benchmark; it is not today's end-to-end ranking.

No failed or incomplete run was restarted during this report task.

## 7. Deployment-readiness decision

**No unconditional production release is justified by this evidence.** These
are small, repeatedly selected research benchmarks, and some source geography is
training-exposed. False-alarm tolerance, required recall, end-user workflow and
latency/hardware limits have not been supplied for a production acceptance test.

For continued research evaluation:
- Use the stage2 family as the stronger current precision/F1 reference.
  Hybrid3_f1 is the highest *retrospective pooled-score candidate*, while hybrid2
  is close and has the same radar/missile counts. This is not a promotion.
- Keep VLM results as a separate recall/false-positive trade-off experiment;
  do not insert a VLM stage based on the GT-box F1 numbers.
- Leave D5 and the full cs9 YOLO11-L arm out of selection until complete reports
  exist. Existing `/sfs/stage2/models/BEST` still points to
  `m0001_sep_w1_ensemble`; this report does not change it and does not establish
  what any external production service currently runs.

Before a production decision can be supported, agree a measurable acceptance
contract, freeze preprocessing/taxonomy/matching, assess genuinely independent
data with thresholds fixed in advance, and measure full-pipeline latency and
review burden. A new model recommendation depends on those results. No current
evidence establishes that adding the VLM improves the saved stage2 pipeline.

## 8. Evidence, provenance and validation

General research follow-up: [what would establish an ensemble benefit?](ensemble_evaluation_methodology_2026-12-11_ai.md).
It explains complementarity, oracle ceilings, prevalence and validation limits
using synthetic examples; no fusion system or new project performance was evaluated.

Both human and AI daily files for 7–11 December were read; no 6 December daily
file was found. The window is the current Sunday week through today, not a
claim that the whole week or every ongoing experiment has finished.

Primary sources:
1. [Stage2 latest evaluated rows, final.json](/sfs/stage2/artifacts/EXP-2026-12-10-03-cartosat-full9-hn-queue/reports/final.json).
2. [Stage2 S0 same-16-scene analysis](/sfs/stage2/artifacts/EXP-2026-12-09-01-cartosat-reliable-class-list/reports/analysis.json).
3. [Stage2 hybrid2 detailed comparison](/sfs/stage2/artifacts/EXP-2026-12-10-01-cartosat-hybrid2-val17-classes/reports/score.md).
4. [VLM E2E_D4.json](/sfs/vlm_qwen/experiments/2026-12-10/29_cartosat_detector_negatives/reports/E2E_D4.json).
5. [VLM GT-box likelihood report](/sfs/vlm_qwen/experiments/2026-12-08/28_v7_class_likelihood/reports/LIKELIHOOD_V7.md).
6. [VLM box/neighbour controlled study](/sfs/vlm_qwen/experiments/2026-12-10/31_box_jitter_stability/reports/JITTER.md).
7. [Stage2 reliable-class notebook record](/sfs/stage2/experiment_obs/2026/2026-12/week-2026-12-06/experiments/EXP-2026-12-09-01-cartosat-reliable-class-list/record_ai.md).
8. [VLM D4 notebook record](/sfs/vlm_qwen/experiment_obs/2026/2026-12/week-2026-12-06/experiments/EXP-2026-12-10-01-d4-detector-negatives/record_ai.md).

Server-absolute evidence links are useful here but require server access from the
Mac; the embedded tables make this report readable independently in Obsidian.
Identical report copies are saved in the two company notebooks. Each project has
its own short daily entry under the common task ID.

Metric extraction validates P = TP/(TP+FP), R = TP/(TP+FN), and
F1 = 2TP/(2TP+FP+FN), using source counts rather than rounded prose.
This is analysis of saved outputs, not new inference or an independent model test.
Research-code HEAD observed for stage2: e5af44c4bcc6763cb5031887bc9c56b071ad4508.
The VLM root has no code Git revision documented in its loader; notebook revisions
are separate from research code. No environment package was changed.

Source SHA-256 at extraction:
- `/sfs/stage2/artifacts/EXP-2026-12-10-03-cartosat-full9-hn-queue/reports/final.json`: `a8b623e50a4b661df249480151583a6d33227c84878ff7ced96d3af3199db11d`
- `/sfs/stage2/artifacts/EXP-2026-12-09-01-cartosat-reliable-class-list/reports/analysis.json`: `69e355280aeda411f50776a6706c86f0ea75231aa21d361f91f2f0d8e92e5c67`
- `/sfs/vlm_qwen/experiments/2026-12-10/29_cartosat_detector_negatives/reports/E2E_D4.json`: `81ddd9d25385c5e1549e70f2c2bdb737fb9e5dcb167f104d3923edcd60cc9baf`
