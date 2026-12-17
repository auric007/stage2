# EXP-2026-12-14-01-cartosat-v8-new11-ashu-infer — AI-authored

Author: AI agent (Claude). Generated: 2026-12-14T14:32:22+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-14-01-cartosat-v8-new11-ashu-infer`

Status: inference completed 2026-12-14; scored on v8 (Ashu only) 2026-12-15, see last section.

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

## Execution log, continued (2026-12-14)

- **Attempt 1** (~09:00 UTC): stopped at pass 19/28 when the previous session ended. Its scratch work dir was deleted. Log: `logs/run_ashu.attempt1_killed.log`.
- **Attempt 2** (12:50 UTC): detached, work dir `/var/tmp/...`. Stopped at pass 2/28 by a container restart at 13:04:51 UTC, which wipes the local disk (/var/tmp included). No OOM recorded. Log: `logs/run_ashu.attempt2_killed.log`.
- **Attempt 3** (~13:15 UTC): `code/resume_ashu.sh`. It makes the same infer.py calls with the same settings, but:
  - its work dir is on the persistent home disk (`/home/jovyan/ashu_v8_work_EXP-2026-12-14-01`, about 4.1 GB);
  - tiling is skipped when `tiles.json` exists;
  - each raw model/view pass is skipped when its `.npz` exists (infer.py behaviour).

  After a restart, run again: `setsid nohup bash code/resume_ashu.sh >> logs/run_ashu.log 2>&1 < /dev/null &`

## Completion — 2026-12-14 23:25 IST (17:55 UTC)
- Attempt 3 (V100, sequential) stopped by the container restart at 15:44:46 UTC after 15/28 raw passes; the container came back without a GPU.
- After the GPU was re-attached (now 1x A100 80 GB), resumed at 16:55 UTC; at 17:00:44 switched to `code/resume_ashu_par.sh`: the remaining
  models as 4 concurrent `infer.py raw` processes (same calls/settings; each process keeps its own batch make-up), GPU 60 % → 100 %.
  Raw done 17:52:45, sets + copy → `ASHU_DONE 2026-12-14 17:55:35 UTC`. Logs: `logs/run_ashu.log`, `logs/raw_<model>.log`, `logs/run_ashu.attempt3_killed.log`.
- Output `preds/ashu/sets/<model>/labels_2x/<stem>.txt` (DOTA, native px x 2, score ≥ 0.05): 7 models x 11 files, stems = `config/new11_stems.txt`.
  Boxes: y11l_full 77,390 · v4_y11l 63,442 · y11l_val17_best 44,249 · y8m_cs9_e15 41,340 · y8m_cs9_e8 45,403 · y11l_full_cs9_e27 28,456 · y11l_full_cs9_e31 27,616.
- Not scored (other members' predictions for these scenes pending). Status: completed.

## Scoring of Ashu's predictions on the 28 v8 test scenes — 2026-12-15
- Trigger: researcher, "my model pred is ready for all 28 new test images". Scoring is CPU only; no new inference.
- `code/score28.py` → `reports/score28.md/.json`; `preds/ashu28/sets/<model>/labels_2x` (symlinks, 7 models) and `preds/ashu28/hybrid_{f1,f2}/labels_2x`.
- Coverage: 5 models have 28/28 files; `y11l_full` and `v4_y11l` have 27/28 (46RCT, the duplicate image of 2691465201, absent; not scored anyway).
- Recipe = hybrid3 (EXP-2026-12-10-03), sources and cut-offs frozen. Three slots have sources not run on the new scenes and use the best of the 7 models,
  picked on the 16 old scenes only: radar f1 y8m_cs9_e8 ≥ .87 (was y8m_hn), tank f2 y11l_full_cs9_e31 ≥ .21 (was v3_y11l), aerial f2 y8m_cs9_e15 ≥ .39 (was y8m_cs9_e13).
- GT v8, cartosat10, STRICT camo, own class, all SOC, Delete dropped, OPS1/OPS2 not scored and ignored (earlier rescore_v8 tables counted OPS as camo GT), 27 distinct scenes. MICRO7/MACRO7, IoU 0.3:

| set | scenes | P | R | F1 | F2 | MACRO7 F1 |
|---|---|--:|--:|--:|--:|--:|
| f1 | all 27 | .439 | .536 | .483 | .513 | .337 |
| f1 | old 16 | .647 | .522 | .578 | .543 | .404 |
| f1 | new 11 | .308 | .556 | .397 | .479 | .210 |
| f1 | new 10 (without 269526191) | .474 | .559 | .513 | .540 | .256 |
| f2 | all 27 | .314 | .655 | .424 | .538 | .314 |
| f2 | old 16 | .480 | .637 | .548 | .598 | .394 |
| f2 | new 11 | .215 | .679 | .326 | .474 | .181 |
| f2 | new 10 (without 269526191) | .334 | .681 | .448 | .564 | .233 |

- 269526191: 2,230 of the 4,205 f1 false alarms on the new 11 (smallvehicle 1,961). In the 4 densest 1,200 px crops viewed, most boxes are on visible
  cars/trucks in car parks and on town roads with no label and outside Delete (`reports/fp_269526191_{overview,crops}.png`). Labels/Delete not changed; researcher's decision.
- Missile f1 false alarms on the new 11: 37 of 40 are in 2691465151, none of them on a labelled object, OPS included (`code/fp_missile_151.py`).
