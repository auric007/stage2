# CartoSat test10 — orchestration v2 (our hybrid + our 4 models, Harshit, Soumya, vamc)

Labels v5.1, 10 scenes, STRICT camo, Delete dropped, rotated IoU 0.3. vamc class 00 (= vehicle + smallvehicle in the GT) cannot be scored per class.
"≥ x" = cut-off re-chosen for the objective; "∪" = union, later source adds only boxes not overlapping (IoU ≥ 0.3) a kept box.

## Recall-focused (per class max F2)

| class | GT | pick | TP | FP | FN | P | R | F1 | F2 |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|
| vehicle | 1509 | our y11l_full ≥ 0.5028 ∪ Harshit F1 ≥ 0.2823 | 1084 | 1535 | 425 | 41.4 | 71.8 | 52.5 | 62.6 |
| smallvehicle | 1124 | Harshit F1 ≥ 0.4678 | 797 | 1043 | 327 | 43.3 | 70.9 | 53.8 | 62.9 |
| camo | 124 | Harshit recall ≥ 0.4461 ∪ vamc | 79 | 177 | 45 | 30.9 | 63.7 | 41.6 | 52.5 |
| missile | 30 | vamc ≥ 0.9635 ∪ Soumya PC02 | 21 | 12 | 9 | 63.6 | 70.0 | 66.7 | 68.6 |
| tank | 43 | Harshit F1 ≥ 0.349 ∪ vamc | 31 | 68 | 12 | 31.3 | 72.1 | 43.7 | 57.2 |
| radar | 14 | Harshit F1 | 6 | 2 | 8 | 75.0 | 42.9 | 54.5 | 46.9 |
| arty | 6 | Harshit F1 | 2 | 0 | 4 | 100.0 | 33.3 | 50.0 | 38.5 |
| aerial | 22 | our v4_y11l ≥ 0.9213 ∪ Harshit recall | 22 | 0 | 0 | 100.0 | 100.0 | 100.0 | 100.0 |
| **MICRO(7)** | 2850 | | 2020 | 2837 | 830 | 41.6 | 70.9 | **52.4** | **62.1** |
| MACRO(7) F1 | | | | | | | | 51.8 | |

## F1-focused (per class max F1)

| class | GT | pick | TP | FP | FN | P | R | F1 | F2 |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|
| vehicle | 1509 | our y11l_full ≥ 0.8537 | 737 | 239 | 772 | 75.5 | 48.8 | 59.3 | 52.6 |
| smallvehicle | 1124 | Harshit F1 ≥ 0.6366 | 727 | 737 | 397 | 49.7 | 64.7 | 56.2 | 61.0 |
| camo | 124 | our v4_y11l ≥ 0.9397 ∪ vamc | 73 | 58 | 51 | 55.7 | 58.9 | 57.3 | 58.2 |
| missile | 30 | vamc ≥ 0.9635 ∪ Soumya PC02 | 21 | 12 | 9 | 63.6 | 70.0 | 66.7 | 68.6 |
| tank | 43 | our y8m_hn ≥ 0.4101 ∪ Harshit recall ≥ 0.4973 | 23 | 20 | 20 | 53.5 | 53.5 | 53.5 | 53.5 |
| radar | 14 | Harshit F1 | 6 | 2 | 8 | 75.0 | 42.9 | 54.5 | 46.9 |
| arty | 6 | Harshit F1 | 2 | 0 | 4 | 100.0 | 33.3 | 50.0 | 38.5 |
| aerial | 22 | our v4_y11l ≥ 0.9213 ∪ Harshit recall | 22 | 0 | 0 | 100.0 | 100.0 | 100.0 | 100.0 |
| **MICRO(7)** | 2850 | | 1589 | 1068 | 1261 | 59.8 | 55.8 | **57.7** | **56.5** |
| MACRO(7) F1 | | | | | | | | 56.8 | |

Our released hybrid alone: MICRO(7) P 52.7 / R 51.8 / F1 52.2 / F2 52.0; MACRO(7) F1 33.2.

## Where each source stands on recall (best single candidate per family, per class max F2)

| class | GT | our models (best) | Harshit (best) | vamc | Soumya | best union |
|---|--:|---|---|---|---|---|
| vehicle | 1509 | our y11l_full ≥ 0.5028: R 65.5 / P 47.5 (TP 988, FP 1093) F2 60.9 | Harshit F1 ≥ 0.2823: R 48.5 / P 53.2 (TP 732, FP 644) F2 49.4 | – | – | our y11l_full ≥ 0.5028 ∪ Harshit F1 ≥ 0.2823: R 71.8 / P 41.4 F2 62.6 |
| smallvehicle | 1124 | our v4_y11l ≥ 0.1573: R 66.3 / P 34.5 (TP 745, FP 1417) F2 55.9 | Harshit F1 ≥ 0.4678: R 70.9 / P 43.3 (TP 797, FP 1042) F2 62.9 | – | – | our v4_y11l ≥ 0.1573 ∪ Harshit F1 ≥ 0.4678: R 81.8 / P 31.0 F2 61.6 |
| camo | 124 | our v4_y11l ≥ 0.6411: R 46.0 / P 21.3 (TP 57, FP 210) F2 37.4 | Harshit recall ≥ 0.4461: R 54.8 / P 30.8 (TP 68, FP 153) F2 47.4 | vamc: R 50.0 / P 64.6 (TP 62, FP 34) F2 52.4 | – | Harshit recall ≥ 0.4461 ∪ vamc: R 63.7 / P 30.9 F2 52.5 |
| missile | 30 | our y11l_full ≥ 0.6007: R 26.7 / P 47.1 (TP 8, FP 9) F2 29.2 | Harshit recall ≥ 0.3164: R 36.7 / P 15.1 (TP 11, FP 62) F2 28.5 | vamc ≥ 0.9635: R 40.0 / P 66.7 (TP 12, FP 6) F2 43.5 | Soumya PC02: R 56.7 / P 63.0 (TP 17, FP 10) F2 57.8 | vamc ≥ 0.9635 ∪ Soumya PC02: R 70.0 / P 63.6 F2 68.6 |
| tank | 43 | our hybrid (released cut-offs): R 48.8 / P 31.8 (TP 21, FP 45) F2 44.1 | Harshit F1 ≥ 0.349: R 55.8 / P 46.2 (TP 24, FP 28) F2 53.6 | vamc: R 55.8 / P 35.8 (TP 24, FP 43) F2 50.2 | – | Harshit F1 ≥ 0.349 ∪ vamc: R 72.1 / P 31.3 F2 57.2 |
| radar | 14 | our y8m_hn ≥ 0.8759: R 35.7 / P 71.4 (TP 5, FP 2) F2 39.7 | Harshit F1: R 42.9 / P 75.0 (TP 6, FP 2) F2 46.9 | vamc ≥ 0.9638: R 28.6 / P 50.0 (TP 4, FP 4) F2 31.2 | – | our y8m_hn ≥ 0.8759 ∪ Harshit F1: R 42.9 / P 60.0 F2 45.5 |
| arty | 6 | our hybrid (released cut-offs): R 33.3 / P 4.9 (TP 2, FP 39) F2 15.4 | Harshit F1: R 33.3 / P 100.0 (TP 2, FP 0) F2 38.5 | vamc: R 0.0 / P 0.0 (TP 0, FP 9) F2 0.0 | – | our hybrid (released cut-offs) ∪ Harshit F1: R 66.7 / P 9.3 F2 29.9 |
| aerial | 22 | our v4_y11l ≥ 0.9213: R 63.6 / P 100.0 (TP 14, FP 0) F2 68.6 | Harshit recall: R 95.5 / P 100.0 (TP 21, FP 0) F2 96.3 | vamc: R 59.1 / P 100.0 (TP 13, FP 0) F2 64.4 | – | our v4_y11l ≥ 0.9213 ∪ Harshit recall: R 100.0 / P 100.0 F2 100.0 |
