# EXP-2026-12-14-01-cartosat-v8-new11-ashu-infer — AI-authored

Author: AI agent (Claude). Generated: 2026-12-14T14:32:22+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-14-01-cartosat-v8-new11-ashu-infer`

Status: running (inference only, no scoring yet).

## Request summary and authorization

2026-12-14 (Asia/Kolkata), researcher: the new set `/sfs/data/lowres_poc/cartosat_v8` has new test scenes beyond the 16/17 we
already have predictions for. Run all of Ashu's orchestration models on the new test files and save the predictions. The
researcher will collect the other orchestration members' predictions on these scenes afterwards.
Scope: inference only. Scoring and fusion on v8 are not part of this task.

## Question and design

No hypothesis. This produces the Ashu inputs of the team orchestration (EXP-2026-12-12-02, deploy package
`/sfs/stage2/orches_deploy_14_12`) for the cartosat_v8 test scenes that are not in the old 17.

- cartosat_v8 test = 28 scenes = the old 17 (cartosat_v7 test) + 11 new: 6 former hold scenes, now completed
  (`2691465101`, `2691465151`, `2691465171`, `2691465191`, `269146531`, `269146551`) + 5 new scenes (`269387711`,
  `269513811`, `2695261101`, `269526191`, `CARTOSAT3_269526171`). List: `config/new11_stems.txt`.
- The old 17 need no rerun: v8 README says all 32 earlier TIFFs are byte-identical to `cartosat_04_12` (the v7 source), so the
  existing Ashu sets for those scenes stay valid; only their labels changed in v8.

## Actual setup and changes

- Code: deploy package `orches_deploy_14_12/scripts/run_ashu.sh` → `components/ashu/infer.py` (tile → raw → sets), unchanged.
  Research repo `/sfs/stage2` HEAD `e5af44c` (dirty: untracked/modified files outside this task).
- Config: `config/ashu_models.yaml` (copy of the package's): 7 models, conf 0.05, max_det 400, 4 TTA views (1024/1536 × no-flip/h-flip),
  tile noisy-or IoU 0.4, scene dedup IoU 0.4 max; same settings as the sets used for the old 17.
- Weights: `orches_deploy_14_12/checkpoints/ashu/*.pt` (hard links of the released weights; SHA256SUMS in the package).
- Data: `/sfs/data/lowres_poc/cartosat_v8/test` (images, metadata, labels_delete). `--skip-delete` is on (default when
  labels_delete exists): tiles fully inside a Delete polygon are skipped; no box outside Delete changes.
- Env: `/sfs/envs/yolo_models/bin/python3` (ultralytics 8.4.41, torch 2.4.0+cu124), V100-32GB, DEVICE 0, 4 tiling workers.
- Tile work dir on local disk (session scratch), because /sfs had 5.9 GB free.

## Execution

```
cd $ART && PY=/sfs/envs/yolo_models/bin/python3 DEVICE=0 WORKERS=4 WORK=<scratch>/ashu_v8_work \
  bash /sfs/stage2/orches_deploy_14_12/scripts/run_ashu.sh /sfs/data/lowres_poc/cartosat_v8/test $ART/preds $ART/config/new11_stems.txt
```
Started 2026-12-14 ~14:35 IST. Log: `logs/run_ashu.log`.

## Results and failures

Pending.

## Supporting evidence

Output: `preds/ashu/sets/<model>/labels_2x/<stem>.txt` (DOTA, 0.30 m px = native × 2, score ≥ 0.05).

## Conclusions and next steps

Pending. Next: the researcher collects VamC / Sumer / Harshit predictions for the 11 scenes; then fuse with the deploy recipe and
score on v8.
