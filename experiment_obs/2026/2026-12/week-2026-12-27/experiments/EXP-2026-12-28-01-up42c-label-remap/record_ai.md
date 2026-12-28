# EXP-2026-12-28-01-up42c-label-remap — AI-authored

Author: AI agent (Claude, GLM-5.3). Generated: 2026-12-28 (updated same day).
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-28-01-up42c-label-remap`
Derived data (on disk, not in git): `/sfs/stage2/data/derived/up42c_remap_v1/`

Status: **completed** (label build only — no training started).

## Request summary and authorization

- **2026-12-28, chat.** After the distribution check of
  `/sfs/data/up42_complete_prepared_2026-12-28` (TASK-20261228-01,
  [daily](../../daily/2026-12-28_ai.md)), the researcher instructed:
  1. "do not consider any images for train and test. as of now everything is a new image"
     — prior benchmark membership (Train/Test1/Test2/…) is ignored for this line; no
     split is created; all 983 scenes are unassigned new images.
  2. "for the next training, put mlrs and ballistic under missile in label_simple and
     spa under tank" — explicit authorization to build the remapped labels.
- Two scope questions asked and answered via the question tool (2026-12-28):
  - spa scope: **only true SPA** (fine labels SPATracked/SPAWheeled/PLC) → tank; the
    141 PC-11 structures (AircraftHangar, HardenedAircraftShelter,
    RetractableSAMShelter, ECM, SupplyDepot) stay out of training → `structure`,
    matching D-20261123-01 on the lowres_poc HR labels.
  - untrained classes: **kept in labels_simple** (aerial, radome, concealment — and now
    structure); the training builder filters when creating the YOLO data set.

## Question and design

- Build the `labels_simple` training label set for the next stage-2 training line from
  the complete 983-scene UP42 delivery, with the researcher's class folding.
- Remap rules (applied per object; fine label from `labels_detailed` col 10, which is
  line-aligned with `labels_simple` — verified 0 mismatches):
  - **R1** fine label `MLRS` → `missile` (any Parent Class — fixes 8 ballistic, 7 camo,
    5 vehicle strays);
  - **R2** simple class `ballistic` → `missile` (426 objects: DF*/YJ*/PHL*/BallisticMissile
    family);
  - **R3** fine label `SPATracked`/`SPAWheeled`/`PLC(181)` → `tank` (757 objects);
  - **R4** fine label in the PC-11 structure set → `structure` (141, untrained);
  - everything else unchanged.
- Coordinates, line order, line count and the trailing column are untouched; only the
  9th field (class) changes. `labels_delete` is referenced from the source dataset,
  not copied.

## Actual setup and changes

- Code: `artifacts/EXP-2026-12-28-01-up42c-label-remap/code/build_remap.py`
  (idempotent re-run overwrites the output).
- Research code revision at build time: root repo dirty (pre-existing modifications to
  `AGENTS.md`, `code/engine_v1/common.py`, `eval/protocols/README.md` from earlier
  sessions — not from this task); this task added only the script above and the derived
  data folder. Committed separately at the end (see git log).
- Environment: `/sfs/envs/tide/bin/python3` (plain stdlib; no special deps).
- Output: `/sfs/stage2/data/derived/up42c_remap_v1/` —
  `high_res/labels_simple/` (419 files), `low_res/labels_simple/` (559 files),
  `remap_stats.txt`, `scenes_touched.txt` (100 scenes), `README.md`.
  5.1 MB on disk. `data/derived/` is gitignored by policy (labels stay on disk).

## Execution

- `/sfs/envs/tide/bin/python3 artifacts/EXP-2026-12-28-01-up42c-label-remap/code/build_remap.py`
  — 2026-12-28 ~17:10 IST, ran in seconds, no errors.
- Verification (same session): file counts 419/559, row counts 35,279/35,624 (match the
  source exactly), all rows 10 fields, spot checks:
  - `21AUG20052915-S3DS-200013105773_01_P001` (HR): ballistic 6 + missile 5 → missile 11;
    spa 1 → tank (tank 32 → 33).
  - `24APR01051503-S3DS-200012288324_01_P001` (LR): 26 MLRS rows now all missile (was
    17 missile / 7 camo / 1 vehicle / 1... i.e. strays folded).

## Results and failures

Class counts before → after (all 978 labelled scenes, 70,903 objects):

| class | before | after | change |
|---|--:|--:|---|
| vehicle | 30,955 | 30,950 | −5 (MLRS strays) |
| smallvehicle | 15,415 | 15,415 | — |
| camo | 8,403 | 8,161 | −242 (226 SPATracked + 9 SPAWheeled + 7 MLRS, all camo-netted PC-05 objects) |
| logistic | 4,684 | 4,684 | — |
| tank | 3,092 | 3,849 | +757 (522 spa + 235 camo-classed SPA) |
| missile | 2,714 | 3,152 | +438 (426 ballistic + 12 MLRS strays) |
| radar | 1,831 | 1,831 | — |
| arty | 1,278 | 1,278 | — |
| aerial | 695 | 695 | untrained, kept |
| concealment | 483 | 483 | untrained, kept |
| radome | 264 | 264 | untrained, kept |
| spa | 663 | 0 | → tank (522) / structure (141) |
| ballistic | 426 | 0 | → missile |
| structure | 0 | 141 | new untrained class |

- **Side effect to be aware of:** 235 camo-netted SPA guns (Parent Class 05 → currently
  `camo`) become `tank`, and 7 camo-netted MLRS become `missile`. This follows the
  researcher's fine-label-priority rule (weapon identity over camo state), the same way
  MLRS-under-camo → missile. If camo should win for SPA, R3 must be restricted to
  currently-`spa` rows only — one-line change, say the word.
- 100 of 978 scenes touched by at least one rule.
- No failures. The two `structure` scope questions were resolved before the build.

## Supporting evidence

- Stats + touched-scene list: `/sfs/stage2/data/derived/up42c_remap_v1/{remap_stats.txt,scenes_touched.txt}`
- Source: `/sfs/data/up42_complete_prepared_2026-12-28` (README, AUDIT, scene_manifest).
- Distribution analysis that motivated this: [daily 2026-12-28_ai.md](../../daily/2026-12-28_ai.md).

## Conclusions and next steps

- The next training line has a ready label set: **978 scenes, 8 trained classes**
  (vehicle, smallvehicle, camo, logistic, tank, missile, arty, radar) + 4 untrained
  (aerial, radome, concealment, structure), everything in native TIFF px.
- **No train/test split exists** — by instruction all scenes are new images; placement
  (including the 2 new MLRS-bearing HR scenes and the 141 benchmark-overlapping new
  scenes) is the researcher's decision. Nothing was placed.
- Not started (proposals only): split design, YOLO data build (filter untrained
  classes, tile, delete-region masking), training run. The benchmark Test116 protocols
  and 02_11 labels are untouched and remain the reference for the deployed line.
- Decision recorded: [knowledge/decisions_ai.md](../../../knowledge/decisions_ai.md)
  D-20261228-01.
