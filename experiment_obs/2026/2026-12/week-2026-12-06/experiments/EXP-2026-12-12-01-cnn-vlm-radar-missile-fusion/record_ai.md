# EXP-2026-12-12-01-cnn-vlm-radar-missile-fusion — AI-authored

Author: AI agent (Claude). Generated: 2026-12-12T13:14:40+05:30; completed 2026-12-12 ~13:35 IST.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-12-01-cnn-vlm-radar-missile-fusion`

Status: **complete** (offline analysis of saved predictions; no training, no GPU).

Correlation: CORR-20261212-cnn-vlm-fusion (twin note in vlm_qwen `2026-12-12_ai.md`). Task: TASK-20261212-cnn-vlm-rm-fusion.

## Request summary and authorization

The researcher asked for a deep analysis of how to combine the CNN detector and the VLM detector for **radar and missile**, and confirmed the inputs and scope on 2026-12-12:
- CNN = hybrid2 (EXP-2026-12-10-01).
- VLM = vlm_qwen exp 27 (spotter boxes scored end to end) and exp 28 (GT-box class likelihood).
- Data = cartosat_v7 test.
- Scope: failure overlap and ceiling; five fusion families (VLM re-score, weighted mix, veto, uncertain-band check, VLM recall add); F1- and F2-optimal points; IoU 0.3; per-scene breakdown; caveats.

Authorized: computation from saved predictions only. The GPU was in use by vlm_qwen D6 (tmux `vlm_exp34_d6`, launched 13:05 IST) and was not touched.

## Question and design

**Question:** does any combination of hybrid2 and the VLM detector beat hybrid2 alone on radar and missile on the cartosat_v7 test? Which combination, and how robust is it?

**What "VLM detector" means here:** the SHIP_LOWRES_PILOT Stage-1.5 class-agnostic spotter (score ≥ 0.38, boxes centred in Delete removed), with each spotter box scored by Qwen3-VL-8B LoRA exact class probabilities (exp 28 scorer). Five models were available: V0, D1, D2 (exp 27), D4 (exp 29) and D5 (exp 32). All were scored in fp16 on the V100. `ens3` = the mean of V0/D1/D2.

**Protocol (same as EXP-2026-12-10-01):**
- `evaluate.py` of the CartoSat release (`EXP-2026-11-29-01 share/cartosat_hybrid_pipeline/src`).
- v7 base GT (`EXP-2026-12-07-02 data/gt_base`), objects and boxes centred in Delete dropped.
- Own-class greedy matching by score, rotated IoU 0.3 (0.5 secondary).
- 16 distinct test scenes: 46RCT, a duplicate of 2691465201 with no radar or missile, left out.
- Radar GT 22, missile GT 29.

**Box link:** the VLM never scored the CNN boxes. A CNN box inherits the VLM probabilities of the spotter box it overlaps most, if that IoU is ≥ 0.3 ("linked").

**Families** (`code/step2_fusion.py`), about 156k configurations per class:

| Family | Rule |
|---|---|
| `cnn` | hybrid2 alone, threshold on CNN confidence |
| `spotgate` | CNN boxes that overlap a spotter box only (agreement control, no VLM) |
| `vlm` | VLM detector alone |
| `rescore` | CNN boxes scored by the VLM's probability alone |
| `mix` | w·cnn + (1−w)·vlm |
| `geo` | cnn^w · vlm^(1−w) |
| `union` | CNN boxes plus uncovered spotter boxes, one fused score |
| `veto` | CNN confidence ≥ t1, and the VLM probability ≥ τ |
| `band` | keep CNN confidence ≥ hi; keep lo ≤ confidence < hi only if linked and VLM probability ≥ τ |
| `add` | CNN confidence ≥ t1, plus spotter boxes with VLM probability ≥ τ that no kept CNN box covers |

The VLM signal is p(class) or p(radar) + p(missile).

**Robustness:**
- **In-sample:** parameters chosen on all 16 scenes, the same way the hybrid2 cut-offs were chosen.
- **LOSO (leave one scene out):** for each scene, parameters are chosen on the other 15 and applied to it; counts are summed. CNN-alone gets the same treatment, so the comparison is like for like.
- **Paired scene bootstrap:** 4,000 resamples of LOSO fusion minus LOSO CNN.

**Success criterion:** a fusion gain that holds under LOSO with a bootstrap interval above 0.

## Actual setup and changes

- Research code repo `/sfs/stage2` HEAD `e5af44c`. The tree was already dirty (`AGENTS.md`, `code/engine_v1/common.py`, `eval/protocols/README.md` modified; untracked files) by work outside this experiment. This experiment added files only under the artifacts folder, which is not committed.
- Envs: `/sfs/envs/yolo_models` (numpy 2.2.6, shapely 2.1.2) for the analysis; `/sfs/envs/tide` (matplotlib 3.10.8) for the figure.
- Inputs, all read only:
  - `EXP-2026-12-10-01 preds/hybrid2_all/labels_2x` (all hybrid2 boxes, conf ≥ 0.05)
  - `/sfs/vlm_qwen/experiments/2026-12-08/27_cartosat_detector_boxes/data/detector_boxes_v7.jsonl`
  - `eval/{V0,D1,D2}_det_scores.jsonl` (exp 27), `29_.../eval/D4_det_scores.jsonl`, `32_.../eval/D5_det_scores.jsonl`
- Deterministic: no seeds involved (bootstrap seed 0).

## Execution

Run in `/sfs/stage2/artifacts/EXP-2026-12-12-01-cnn-vlm-radar-missile-fusion`, about 13:15 to 13:35 IST:

| Script | What it does |
|---|---|
| `code/fusion_core.py` | candidates + box links → `reports/cand_cache.pkl` |
| `code/step1_verify_coverage.py` | protocol check + link coverage |
| `code/step2_fusion.py` | all families, in-sample/LOSO/bootstrap → `reports/fusion_results.json`, `fusion_raw.pkl`, `logs/step2_fusion.log` |
| `code/step3_instances.py` | per-GT reach + CNN false-alarm anatomy → `reports/instances.{tsv,json}`, `reports/cnn_fp.tsv` |
| `code/step4_recommended.py` | recommended rule in detail → `reports/recommended.json` |
| `code/step5_curves.py` + `code/step6_figure.py` | P/R curves → `figs/pr_fusion_ai.png` (copied here as [pr_fusion_ai.png](pr_fusion_ai.png)) |

One failed launch (a dict-merge TypeError in step 2) was fixed and re-run; no partial output was used.

## Results and failures

All numbers below: cartosat_v7 test, 16 distinct scenes, v7 base GT, Delete dropped, own-class greedy matching. IoU 0.3 unless stated.

### 1. Protocol check

The analysis code reproduces the EXP-2026-12-10-01 hybrid2 counts exactly:

| Class | F1 cut | TP/FP/FN | F2 cut | TP/FP/FN |
|---|---:|---|---:|---|
| radar | 0.915 | 7/4/15 | 0.835 | 8/15/14 |
| missile | 0.66 | 16/11/13 | 0.60 | 17/15/12 |

### 2. Who can find what (ceiling)

| | radar (22) | missile (29) |
|---|---:|---:|
| CNN has a box at any confidence ≥ .05 | 12 | 22 |
| CNN at the F1 / F2 cut | 7 / 8 | 16 / 17 |
| Spotter has a box (IoU ≥ .3) | 17 | 25 |
| Reachable by either | 18 | 26 |
| Reachable by neither | 4 | 3 |
| Spotter only, no CNN box at all | 6 | 4 |

VLM ranking of the true object among the 9,468 spotter boxes (median rank):

| Model | radar | missile |
|---|---:|---:|
| V0 | 290 | 28 |
| D1 | 429 | 29 |
| D2 | 213 | 20 |
| D4 | 152 | 42 |
| D5 | 146 | 36 |
| ens3 | 157 | 22 |

VLM argmax on spotter-boxed objects:
- Radar: argmax = radar for only 2–8 of 17; 3–8 are called missile.
- Missile: argmax = missile for 22–25 of 25.

### 3. Box-link coverage

- Linked CNN boxes: radar 140/1,244, missile 118/515.
- CNN boxes that hit a GT are almost all linked: radar 11/13, missile 22/23.
- Unlinked CNN boxes are almost all false alarms. Radar has 1,104 unlinked boxes with 2 GT hits. This is why the agreement control (`spotgate`) has to be separated from the VLM's own contribution.

### 4. Fusion families, F1-optimal objective

TP/FP and F1 shown as in-sample → LOSO. The LOSO bootstrap Δ is against LOSO CNN.

| Family | radar in-sample | radar LOSO | missile in-sample | missile LOSO | missile LOSO ΔF1 [95% CI] |
|---|---|---|---|---|---|
| cnn (hybrid2) | 7/4 .424 | 6/6 .353 | 16/11 .571 | 16/13 .552 | — |
| spotgate (no VLM) | 7/4 .424 | 6/5 .364 | 16/8 .604 | 15/9 .566 | [−.054, +.076] |
| vlm alone | 8/77 .149 | 2/56 .050 | 14/7 .560 | 10/13 .385 | [−.395, +.011] |
| rescore | 9/17 .375 | 7/17 .304 | 18/11 .621 | 14/13 .500 | [−.231, +.102] |
| mix | 8/4 .471 | 6/11 .308 | 20/7 .714 | 17/10 .607 | [−.082, +.191] |
| geo | 7/2 .452 | 6/12 .300 | 20/5 .741 | 18/8 .654 | [−.079, +.230] |
| union | 8/5 .457 | 6/8 .333 | 17/2 .708 | 16/8 .604 | [−.057, +.141] |
| veto | 7/2 .452 | 5/9 .278 | 21/5 .764 | 19/5 .717 | **[+.072, +.269]** |
| **band** | 9/9 .450 | 6/12 .300 | **21/4 .778** | **20/5 .741** | **[+.076, +.283]** |
| add | 7/4 .424 | 6/9 .324 | 20/15 .625 | 15/14 .517 | [−.261, +.048] |

- **Radar:** no family beats CNN-alone under LOSO, at the F1 or the F2 objective. In-sample radar gains (best F1 .471, F2 .462 vs .424/.360) do not survive.
- **Missile:** veto and band are the two families whose gain holds under LOSO. They are almost the same rule.
- The full F2-objective table is in `reports/fusion_results.json` and `logs/step2_fusion.log`. The F2-optimal missile choice is the same band rule.

### 5. Recommended combination

- **radar = hybrid2 alone** (y8m_hn; cut 0.915 for F1, 0.835 for F2).
- **missile = hybrid2 boxes verified by the VLM:**
  - keep a box if conf ≥ 0.95;
  - keep a box with 0.2 ≤ conf < 0.95 only if a spotter box overlaps it (IoU ≥ .3) and the VLM's p(missile) ≥ 0.4 (ens3);
  - drop everything else.

| Operating point | Class | CNN alone TP/FP/FN, P/R/F1 | Combined TP/FP/FN, P/R/F1 | ΔF1 scene-bootstrap 95% CI |
|---|---|---|---|---|
| IoU .3, F1 | missile | 16/11/13, .59/.55/.571 | **21/4/8, .84/.72/.778** | [+.125, +.340] |
| IoU .3, F1 | radar + missile | 23/15/28, .60/.45/.517 | **28/8/23, .78/.55/.644** | [+.066, +.186] |
| IoU .3, F2 | missile | 17/15/12, .53/.59/F2 .574 | **21/4/8, .84/.72/F2 .745** | [+.092, +.229] (ΔF2) |
| IoU .3, F2 | radar + missile | 25/30/26, .46/.49/F2 .483 | **29/19/22, .60/.57/F2 .575** | [+.033, +.133] (ΔF2) |
| IoU .5, F1 | missile | 14/13/15, .52/.48/.500 | **19/6/10, .76/.66/.704** | [+.125, +.335] |
| IoU .5, F1 | radar + missile | 20/18/31, .53/.39/.449 | **25/11/26, .69/.49/.575** | [+.063, +.183] |

The radar part is unchanged CNN in every row. The fixed-rule bootstrap intervals above are in-sample. The LOSO estimate for missile F1 is .741 (20/5).

**Ablation (missile, IoU .3):**

| Variant | TP/FP/FN | F1 |
|---|---|---:|
| CNN cut 0.66 | 16/11/13 | .571 |
| CNN lowered to 0.2, no gate | 22/141/7 | .229 |
| + spotter agreement only (τ = 0) | 21/40/8 | .467 |
| VLM gate without lowering the CNN cut (lo = .66) | 15/2/14 | .652 |
| **lo .2 + spotter + VLM p ≥ .4** | **21/4/8** | **.778** |

The VLM class probability removes 36 of the 40 false alarms left by spotter agreement and loses no TP. The gain comes from both parts together: the lowered CNN cut supplies recall, and the VLM restores precision.

**Same rule with each single VLM model (p(missile), missile F1):**

| ens3 | V0 | D1 | D5 | D2 | D4 |
|---:|---:|---:|---:|---:|---:|
| .778 | .755 | .755 | .741 | .717 | .706 |

- Every single model beats CNN .571, so the 3-model ensemble is not required.
- p(radar) + p(missile) is worse than p(missile) for every model except D5, where the two are nearly equal (F1 .737 vs .741).

**Sensitivity** (hi = .95, missile F1 by lo × τ, from `reports/recommended.json`):
- lo .15–.30 with τ .2–.5: F1 .65–.78 throughout. τ ≥ .8 or lo ≤ .05 drops it to .4–.6.
- hi .8 / .9 / .95 / none: .712 / .750 / .778 / .755.

**What changed in missile (F1 point):**
- **Gained 6 TPs.** CNN confidence .26–.60, VLM p .53–.94:
  - 268895131 line 1186
  - 268895141 lines 224, 225
  - 269146521 lines 333, 346
  - 269146571 line 391
- **Lost 1 TP:** 268895131 line 1149 (CNN .699). No spotter box overlaps it, so it was gated out.
- **False alarms:** 9 removed, 2 added (268895111 conf .573 p .886; 269146521 conf .611 p .645). 4 remain, all with VLM p ≥ .645.
- **Still missed: 8.**
  - 7 have no CNN box at all.
  - 4 of those have a spotter box the VLM rates p .85–.97 (268895111 l103, 268895141 l222, 269146521 l330, l345).
  - 3 have neither detector (269146571 l359, CARTOSAT_41906 l10, l15).
  - The 8th is the lost line 1149.

Radar evidence for "no fusion":
- At the F1 cut the CNN has only 4 false alarms: 2 unlinked, 2 linked with VLM p(radar) .95 and .82, so a veto cannot remove them.
- Of the 6 radars the spotter boxes but the CNN does not, 4 get p(radar) < .07 (VLM says tank / vehicle / background; 2691465111 ×2, CARTOSAT_41906 ×2). The other 2 (269146521 l317, 269146571 l393) get .40–.82 but rank 14–84 behind VLM false alarms.
- One CNN radar false alarm (269146521, conf .996) sits partly on radar l317 with IoU < .3: a box-geometry miss, not a classification miss.

### 6. Per scene (IoU .3, F1 point; radar = CNN for both columns)

| Scene | radar GT / TP / FP | missile GT | missile CNN TP/FP | missile combined TP/FP |
|---|---|---:|---|---|
| 268895111 | 2 / 1 / 0 | 3 | 2/1 | 2/1 |
| 268895131 | 2 / 1 / 0 | 4 | 3/3 | 3/0 |
| 268895141 | 3 / 1 / 0 | 5 | 2/0 | 4/0 |
| 2691465111 | 2 / 0 / 0 | 0 | 0/0 | 0/0 |
| 2691465141 | 1 / 1 / 2 | 0 | 0/1 | 0/0 |
| 2691465201 | 0 / 0 / 0 | 0 | 0/2 | 0/0 |
| 269146521 | 3 / 1 / 1 | 9 | 5/2 | 7/2 |
| 269146541 | 0 / 0 / 1 | 0 | 0/0 | 0/0 |
| 269146571 | 2 / 0 / 0 | 6 | 4/1 | 5/1 |
| CARTOSAT_41906 | 5 / 0 / 0 | 2 | 0/0 | 0/0 |
| CARTOSAT_45RYM | 2 / 2 / 0 | 0 | 0/1 | 0/0 |
| 6 other scenes | 0 | 0 | 0/0 | 0/0 |

The missile gain is spread over 7 scenes: TPs are gained in 3 scenes (268895141, 269146521, 269146571) and false alarms are dropped in 4 others (268895131, 2691465141, 2691465201, 45RYM). No single scene carries it.

![P/R curves](pr_fusion_ai.png)

### 7. Caveats

- **Small counts.** 22 radar and 29 missile. One missile = 3.4 points of recall. The missile gain survives LOSO and the bootstrap. The radar in-sample gains (1–3 objects) do not.
- **Different boxes.** The VLM judged spotter-box crops, not CNN boxes. The rule therefore needs the spotter at deployment, or a new VLM run on the CNN boxes. exp 31 found the VLM's answer moves with box geometry, so a re-run on CNN boxes is not guaranteed to match.
- **GPU.** All VLM scores come from one fp16 V100 run. exp 31 found that the same crop files scored on the L4 (bf16, exp 28) and on the V100 (fp16) give the same answer for 50/51 GT radar/missile objects (V0). CNN predictions are fixed files.
- **Parameter search.** About 156k configurations were tried per class. The in-sample numbers of the multi-parameter families are optimistic. LOSO (missile band .741 vs CNN .552) is the robustness reference. The recommended rule sits on a broad plateau (section 5), not on an isolated peak.

## Supporting evidence

- [pr_fusion_ai.png](pr_fusion_ai.png): P/R curves, CNN vs VLM alone vs band fusion (τ sweep), with F1 points marked.
- External (not synced), under `/sfs/stage2/artifacts/EXP-2026-12-12-01-cnn-vlm-radar-missile-fusion/`:

| File | Size |
|---|---|
| `reports/fusion_results.json` | 80 KB |
| `reports/recommended.json` | 54 KB |
| `reports/instances.tsv` | 11 KB |
| `reports/cnn_fp.tsv` | 7 KB |
| `reports/curves.json` | 50 KB |
| `reports/fusion_raw.pkl` | 119 MB (every configuration's per-scene tallies) |
| `reports/cand_cache.pkl` | 9 MB |
| `logs/step2_fusion.log` | — |
| `code/*.py` | — |

Hashes were not computed.

## Conclusions and next steps

1. **Missile:** use the VLM as a verifier of hybrid2 boxes (band rule). The F1-optimal point goes from 16/11/13 (F1 .571) to 21/4/8 (F1 .778). Under LOSO it goes from .552 to .741, with a bootstrap interval above 0. One rule serves both the F1-heavy and the recall-heavy point (R .72 vs .55/.59). A single VLM (V0 or D1, F1 .755) is enough.
2. **Radar:** keep hybrid2 alone. The VLM's radar ranking is too weak (median rank 146–429, frequent radar→missile answers) to verify or add radar boxes. Radar recall has to come from a better radar classifier or detector, not from fusion.
3. **Recall-add from the VLM** (spotter boxes with no CNN box) does not hold up. Above p(missile) .85 there are 13 such boxes and 4 are real missiles. Adding them helps F2 in-sample but fails LOSO.

Proposed, **not executed**:
- (a) Score the VLM directly on the 162 hybrid2 missile boxes with 0.2 ≤ conf < 0.95, a few minutes on the V100 once D6 frees it. This removes the dependence on the spotter (and the lost l1149 case). Then check that the band rule still gives about 21/4.
- (b) Package the combination as a stage-2 post-processing step, if the researcher wants it.
- (c) Radar: any next VLM arm should be judged on radar median rank and argmax on the 17 spotter-boxed radars reported here.

Findings/decisions: none promoted. Whether to adopt the combination is the researcher's decision.
