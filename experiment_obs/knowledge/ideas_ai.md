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
