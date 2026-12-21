# EXP-2026-12-18-01-missile-empty-to-vehicle-retrain — AI-authored

Author: AI agent (Claude). Generated: 2026-12-18T17:22:06+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-18-01-missile-empty-to-vehicle-retrain`

Status: blocked 2026-12-18.

## Request summary and authorization

Brief intent, source, date/time in Asia/Kolkata and actual execution scope.
A saved plan is not approval to execute it.

## Question and design

Hypothesis, motivation/evidence links, baseline, controls and success criterion.

## Actual setup and changes

Actual code repository/commit and dirty state; notebook revision separately.
Environment, data/model versions, configuration, seeds and changed paths.

## Execution

Commands actually run, working directory, run IDs and observed start/end times.
Clearly label proposed commands as not executed.

## Results and failures

Measured results with units/denominators and comparable baseline conditions.
Evidence links, what worked, errors, unsuccessful attempts and missing results.
Distinguish observed causes from inferred explanations and unknown causes.

## Supporting evidence

Use relative links to notebook attachments. Record external artifact paths,
sizes/hashes when available; keep large artifacts outside the notebook.

## Conclusions and next steps

Evidence-backed interpretation, limitations, open questions and proposed next action.
Link any resulting finding or decision. No invented metrics or historical results.

## Observed update — 2026-12-18

- The researcher authorized changing missile training labels with `Is_Empty(ML)` equal to `Yes` or `Nil`, preserving MLRS, and retraining the hybrid.
- Source dataset `/sfs/data/up42_platform_data_02_11` was left unchanged.
- Derived data was built at `/sfs/stage2/artifacts/EXP-2026-12-18-01-missile-empty-to-vehicle-retrain/data/empty_vehicle`.
- The rule maps `missile` plus `Is_Empty(ML) in {Yes, Nil}` plus fine label not `MLRS` to `vehicle`.
- The live source count is 131 unique Train objects, equal to 77 `Yes` plus 54 non-MLRS `Nil`. Tiled overlap produces 216 changed training tile instances.
- The build produced 13,440 training label files and 4,003 validation label files. Integrity checks passed.
- The full YOLOv8m-OBB then YOLO11l-OBB launch was attempted with the established 100-epoch recipe. Ultralytics stopped before epoch 1 because `torch.cuda.is_available() = False`, `torch.cuda.device_count() = 0`, and `device=0` was unavailable.
- No weights, predictions, metrics, or deployment changes were produced. The requested model comparison remains unknown until CUDA is available.
