# EXP-2026-12-17-01-up42-radar-missile-f1-f2-baseline — AI-authored

Author: AI agent (Claude). Generated: 2026-12-17T14:00:45+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-17-01-up42-radar-missile-f1-f2-baseline`

Status: completed 2026-12-17 (scoring of saved predictions, CPU only; no training).

## Request summary and authorization

- 2026-12-17, researcher: work only with the UP42 359-train / 115-test set from now on, leave the other work, start improving from here. First question:
  which of the five reported models is best for radar and missile, F1-heavy and F2-heavy.

## Question and design

- Data: `/sfs/data/up42_platform_data_02_11` (same files as 27_10/prepared). 115 test scenes = Test1 + Test2 without 23JAN27044234. GT radar 274, missile 413.
- Scoring = EXP-2026-10-28-02 `score_set.py`: labels_simple, rotated IoU 0.3, Delete dropped, 0.30 m grid, own class, all SOC.
- Every saved YOLO set (EXP-2026-10-28-02, EXP-2026-10-29-01), the HYBRID, DINO alone, and two HYBRID + DINO rules are swept for the best-F1 and best-F2 cut-off:
  M2 = DINO boxes with the hybrid's class; M3 = hybrid boxes >= h plus DINO boxes >= t that overlap no hybrid box. DINO = shipped or ep13 (retrained on official labels).

## Execution

- `code/rm_f1_f2.py` → `reports/rm_f1_f2.md|json`, `state/rm_scene.json`; `code/finalists.py` → `reports/finalists.json`, `logs/finalists.log`. Env `/sfs/envs/yolo_models`.
- Checks: reproduces the published counts (hybrid radar 185/182/89, missile 221/205/192; M2 shipped radar 161/89/113; exp15 missile 247/239/166).

## Results

Original cut-offs (after the cross-class merge; DINO alone has none), F1 / F2:

| system | scenes | radar | missile |
|---|--:|--:|--:|
| Hybrid + DINO, best F1 | 115 | 61.5 / 59.8 | 52.8 / 53.5 |
| Hybrid + DINO, recall-heavy | 115 | 58.4 / 64.7 | 52.3 / 53.7 |
| Deployed hybrid | 115 | 57.7 / 63.2 | 52.7 / 53.2 |
| 29 Oct selection | 116 | 57.2 / 60.9 | 54.5 / 55.5 |
| DINO alone, ep13 | 116 | 58.8 / 52.1 | 56.2 / 51.0 |

Cut-offs re-tuned for radar / missile, before the merge:

| goal | best set | P | R | F1 | F2 | TP / FP / FN | hybrid tuned the same way |
|---|---|--:|--:|--:|--:|---|--:|
| radar F1 | M3 ep13, hybrid ≥ .25, DINO ≥ .83 | 73.8 | 57.7 | **64.8** | 60.3 | 158 / 56 / 116 | 61.8 |
| radar F2 | M3 ep13, hybrid ≥ .075, DINO ≥ .65 | 48.9 | 71.9 | 58.2 | **65.7** | 197 / 206 / 77 | 63.8 |
| missile F1 | fz_newlast_m0001 ≥ .83 (4 YOLO weights) | 69.2 | 53.3 | **60.2** | 55.8 | 220 / 98 / 193 | 58.2 |
| missile F2 | M3 ep13, hybrid ≥ .70, DINO ≥ .41 | 50.4 | 62.7 | 55.9 | **59.8** | 259 / 255 / 154 | 58.3 |

- M3 ep13 for missile F1 is close to the winner: 59.4 (hybrid ≥ .95, DINO ≥ .45; 230 / 131 / 183).
- Radar-over-missile merge: at the F2 cut-offs it removes 26 correct missile boxes (missile R 62.7 → 56.4, F2 59.8 → 55.3). At the F1 cut-offs it changes missile F1 by +0.2 (60.2 → 60.4).
- Scene bootstrap (4,000) vs the hybrid at its own best cut-off: radar F1 +2.9 [−0.2, +6.4], radar F2 +1.9 [−0.9, +5.0], missile F1 +2.0 [−0.2, +4.0], missile F2 +1.5 [−0.9, +4.4].

## Conclusions and next steps

- Hybrid + retrained DINO is the best base for radar (both goals) and missile F2; a 4-weight YOLO fusion is best for missile F1. The leads over the hybrid are 1.5–3 points and every 95 % range includes 0.
- The merge rule costs more missile recall than any model choice gains at the F2 point; letting an object keep both labels recovers it. Researcher's decision.
