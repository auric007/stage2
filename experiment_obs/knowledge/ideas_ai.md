# stage2 ideas — AI-authored

Author: AI agent (Claude). Human/legacy companion: [ideas.md](ideas.md).
Moved here on 2026-10-14 from `ideas.md` under the human/AI authorship rule (content unchanged except links).

## I-20261014-01 - Score relabel P4 (arty box with vehicle ≥ 0.90 → vehicle)
Proposed. +28 TP even under P01 (fixes LTV/ICV → arty caused by the arty priority rule). Smallest validation: confirm on a held-out split.

## I-20261014-02 - Second-label ("alternative class") output
Proposed, deferred by the user. Pair-specific 2nd labels (P2f) and vehicle+missile/radar (P3) add recall but put 2 labels on ~26 % of boxes.

## I-20261014-03 - Visual checks before freezing P03
Proposed: 8 P_Camo loaded missiles called vehicle; 31 MLRS accepted via Is_Empty = Nil; 40 missile boxes on large trucks; LTV appearance (user question).

## I-20261014-04 - Radar threshold sweep under the final radar rule
Proposed: radar precision is the bottleneck (66 boxes on no object at threshold 0.39).

## I-20261014-05 - Sensor experiment arm B
Proposed, waiting on re-collected imagery for the 40 selected images (EXP-2026-09-24-01).

## Idea 2026-12-17 - What makes the model say missile: canister, chassis or surroundings (not started)

Counterfactual crops on loaded vs empty launchers and on vehicles called missile: hide the background, hide the object, hide the canister half / cab half, paste launchers into sites without missiles; measure the missile score. Then sliding occlusion maps, a linear probe Is_Empty Yes vs No on box features (split by image), Grad-CAM only as illustration. Final test: retrain with empty launchers labelled vehicle. Evidence so far: daily 2026-12-17.

## I-20261228-01 - GSD transferability & resolution-gap ablation on up42_complete [0.30, 0.80] m (proposed, not started)

Goal (researcher, 2026-12-28): determine how train↔test GSD gap affects detection vs classification across `0.30–0.80 m` (965 labelled scenes, 913 non-empty, 68,876 trained-8 objects in `up42c_remap_v1`) to guide analysts on whether we must collect/annotate uniformly across all GSDs or whether models transfer across GSD (potentially via synthetic degradation / 0.30 m grid normalization).
- **Observed data structure & confounds to control:** bimodal GSD (`B1 0.30–0.39`: 341 non-empty, WV03/Legion; `B2 0.40–0.49`: 113; `B3 0.50–0.59`: 413, 96% WV02; `B4 0.60–0.80`: 46, 38% PHR); **102 of 532 site clusters (327 scenes) span both `<0.40 m` and `≥0.50 m`** (leakage trap if split by image, gold-standard paired-site test set if held out by cluster); severe class skew (`tank` 523 in B1 vs 2,668 in B3; `arty` 278 vs 865; `missile` 1,687 vs 950); **23 `uint16` rasters** (PHR `R,G,B,NIR` vs GE01 `B,G,R,NIR` vs WV/LG 8-band) and 52 rasters with >10% metadata-vs-projected spacing mismatch.
- **Proposed design (ideation only, awaiting researcher review):**
  1. Site-disjoint split holding out a **Two-Part Fixed Test Set**: (a) *Paired-Site Test* (~25–30 multi-GSD site clusters evaluated at both `<0.40 m` and `≥0.50 m` on the same bases) + (b) *Stratified Unpaired Test* across B1/B2/B3/B4 (`0.60–0.80 m` used primarily for evaluation due to 46-scene sample size).
  2. Budget-matched training arms (fixed single architecture, e.g. YOLO11l-OBB or YOLOv8m-OBB, 0.30 m physical grid): **A1 HR-only** (`0.30–0.39`), **A2 LR-only** (`0.50–0.59`), **A3 HR + synthetic MTF blur/downsample to `0.40–0.80`** (tests if physics degradation replaces buying LR annotations), **A4 Uniform/Mixed real** (`0.30–0.80`, matched scene/object budget), **A5 Mixing-ratio curve** (HR + 0% / 15% / 50% / 100% real LR), **A6 Native-px vs 0.30 m-grid ablation** (separates pixel-size shrink from optical blur).
  3. Decompose metrics into **class-agnostic localization recall** vs **conditional classification accuracy** and stratify by `Quality` (`01` vs `02/03`) and `SOC` (`Pixels` vs `Site/Third_Party`).
- Evidence: [2026-12-28_ai.md](../2026/2026-12/week-2026-12-27/daily/2026-12-28_ai.md) (`TASK-20261228-01`).
