# EXP-2026-12-10-02-val17-camo-tp-fp-fn-pdf — AI-authored

Author: AI agent (Claude). Generated: 2026-12-10T18:01:15+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-10-02-val17-camo-tp-fp-fn-pdf`

Status: done (analysis / visual review; no metrics changed).

## Request summary and authorization

2026-12-10 ~17:50 IST, researcher: "for all camo and concealment indices give me a pdf with 3 columns: object with 10 m context without bbox, with bbox,
and top 5 preds; go for TP, FP then FN; very large font; use the model where we got 75/174, 404 false (`y11l_val17_best`), only camo class, use the score
that gave that number." Scope: render only (no training, no inference; existing predictions).

## Question and design

Visual review of every camo decision of `y11l_val17_best` at its camo F1-heavy operating point, to see what the model calls camo and what it misses.
Operating point = EXP-2026-12-10-01 `reports/score.json` rows/y11l_val17_best/0.3|f1/per_class/camo: **conf ≥ 0.585, IoU 0.3 → TP 75 / FP 404 / FN 99 of 174**
(P 0.157, R 0.431, F1 0.230). Re-derived by the script and asserted (75/404/99).

## Actual setup and changes

- Research code e5af44c (dirty, many untracked artifact paths); script `artifacts/EXP-2026-12-10-02-val17-camo-tp-fp-fn-pdf/code/camo_pdf.py` (new).
- Env `/sfs/envs/yolo_models` (rasterio, cv2, shapely, PIL). `GDAL_CACHEMAX=512` per process (see failures).
- Test: 16 distinct `cartosat_v7` test scenes (46RCT duplicate left out). Truth: EXP-2026-12-07-02 `data/gt_base` (v7 base GT), Delete dropped;
  fine labels / P_Camo / SOC from `/sfs/data/lowres_poc/cartosat_v7/test/labels_detailed`.
- camo truth = v7 class camo = Parent Class 05 (every fine label) + Camo + Concealment.
- Predictions: EXP-2026-12-09-02 `preds/sets/y11l_val17_best/labels_2x` (conf ≥ 0.05, Delete dropped, `evaluate.load_preds`), own-class greedy match (`evaluate.match_class`).
- Coordinates: labels/preds in 2x px (0.30 m); crops read in native 0.6 m px (÷2), bicubic upscaling for display only; per-scene 2–98 % stretch, R,G,B = bands 1,2,3.

## Execution

`cd artifacts/EXP-2026-12-10-02-val17-camo-tp-fp-fn-pdf && /sfs/envs/yolo_models/bin/python3 code/camo_pdf.py --workers 8` (QA run first with `--only-first`), 2026-12-10 ~18:05–18:15 IST.

Page layout (2 cases per page, 290 pages): row header (kind k/N, scene, camo score; truth fine label, P_Camo, SOC, size; IoU or best camo score on a missed object),
then 3 columns: [no box, object + 10 m context, 10 m scale bar] [boxes: truth cyan, TP green, FP red, missed truth orange, other truth thin cyan]
[top-5 detections of ANY class (score ≥ 0.05, rotated IoU ≥ 0.1 with the object/box), numbered, listed below with class, score, IoU; ◀ = the case's own box].
Order: TP (by score) → FP (by score) → FN (by best camo score on the object).

## Results and failures

- Output: `reports/y11l_val17_best_camo_conf0.585_TP75_FP404_FN99_10m_top5.pdf` (290 pages, 126 MB), `reports/cases.tsv|json` (one row per case), page JPEGs in `runs/pages/`.
- Truth fine labels of the 174 camo objects: TP = Concealment 41, Camo 28, Tank 6; FN = Camo 35, Concealment 34, TransportVehicle 18, Tank 7, ICV 2, RadarSystem 1, Logistics 1, HT233 1
  (non-Camo/Concealment fine labels are Parent Class 05 objects that v7 maps to camo).
- Failure: first full run killed (exit 137): GDAL block cache default (5 % of host RAM) per worker × 16 workers exceeded the 120 GB container cap. Fixed with `GDAL_CACHEMAX=512`.

## Supporting evidence

Artifacts only (PDF too large for the notebook): paths above.

## Conclusions and next steps

Visual-review artifact for the researcher; no conclusions drawn yet. Seen on QA pages: some FN have a camo box at score ~1.0 that overlaps the truth only at IoU 0.2–0.25
(box shape/extent mismatch, not a missed detection); many high-score FP sit on labelled vehicles (e.g. TransportVehicle rows). Not quantified.

## Follow-up 2026-12-11 17:25 IST: prediction export for all 17 test scenes
- Asked: share the `y11l_val17_best` predictions for all 17 CartoSat test scenes (the model behind the camo PDF).
- Done: `code/export_preds.py` → `share/y11l_val17_best_cartosat_test17_predictions/` and `.zip` (3.2 MB).
  - `raw/`: score ≥ 0.05, 50,664 boxes, hard links to EXP-2026-12-09-02 `preds/sets/y11l_val17_best`.
  - `operating_point/`: per-class F1-optimal cut-offs from EXP-2026-12-10-01 `score.json` (camo 0.585), Delete regions dropped, 5,385 boxes.
  - Both in `labels_native` (TIFF px, 0.6 m) and `labels_2x` (0.30 m), plus `cutoffs.json` and `README.md`.
- Check: re-scoring `operating_point/` on the 16 distinct scenes (IoU 0.3, v7 base GT) reproduces `score.json` for all 8 classes (camo TP 75 / FP 404 / FN 99).
