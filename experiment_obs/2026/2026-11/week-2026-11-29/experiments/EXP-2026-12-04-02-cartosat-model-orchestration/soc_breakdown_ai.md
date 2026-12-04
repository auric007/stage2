# Recall-focused set — recall by SOC, per class

CartoSat test10, labels v5.1, STRICT camo, Delete dropped, rotated IoU 0.3. Cell = found / GT (recall %).
Precision is per class (false alarms have no SOC).

| class | source (recall-focused pick) | SOC Pixels | SOC Site | SOC Third_Party | SOC Temporal | all: found / GT (R) | FP | P | our hybrid: found (R) · FP |
|---|---|---|---|---|---|---|--:|--:|---|
| vehicle | our y11l_full + Harshit F1 | 999 / 1388 (72.0) | 82 / 114 (71.9) | 3 / 6 (50.0) | 0 / 1 (0.0) | **1084 / 1509 (71.8)** | 1535 | 41.4 | 774 (51.3) · 330 |
| smallvehicle | Harshit F1 | 774 / 1085 (71.3) | 20 / 33 (60.6) | 3 / 6 (50.0) | · | **797 / 1124 (70.9)** | 1043 | 43.3 | 630 (56.0) · 772 |
| camo | Harshit recall + vamc | 79 / 123 (64.2) | · | · | 0 / 1 (0.0) | **79 / 124 (63.7)** | 177 | 30.9 | 32 (25.8) · 50 |
| missile | vamc + Soumya PC02 | 21 / 23 (91.3) | 0 / 3 (0.0) | 0 / 3 (0.0) | 0 / 1 (0.0) | **21 / 30 (70.0)** | 12 | 63.6 | 10 (33.3) · 47 |
| tank | Harshit F1 + vamc | 31 / 43 (72.1) | · | · | · | **31 / 43 (72.1)** | 68 | 31.3 | 21 (48.8) · 45 |
| radar | Harshit F1 | 6 / 9 (66.7) | · | 0 / 2 (0.0) | 0 / 3 (0.0) | **6 / 14 (42.9)** | 2 | 75.0 | 7 (50.0) · 43 |
| arty | Harshit F1 | 2 / 6 (33.3) | · | · | · | **2 / 6 (33.3)** | 0 | 100.0 | 2 (33.3) · 39 |
| aerial | our v4_y11l + Harshit recall | 22 / 22 (100.0) | · | · | · | **22 / 22 (100.0)** | 0 | 100.0 | 12 (54.5) · 10 |
| **7 classes (no aerial)** | | 1912 / 2677 (71.4) | 102 / 150 (68.0) | 6 / 17 (35.3) | 0 / 6 (0.0) | **2020 / 2850 (70.9)** | 2837 | 41.6 | 1476 (51.8) · 1326 |

## Same breakdown, our released hybrid alone

| class | SOC Pixels | SOC Site | SOC Third_Party | SOC Temporal | all | FP |
|---|---|---|---|---|---|--:|
| vehicle | 706 / 1388 (50.9) | 68 / 114 (59.6) | 0 / 6 (0.0) | 0 / 1 (0.0) | 774 / 1509 (51.3) | 330 |
| smallvehicle | 613 / 1085 (56.5) | 17 / 33 (51.5) | 0 / 6 (0.0) | · | 630 / 1124 (56.0) | 772 |
| camo | 32 / 123 (26.0) | · | · | 0 / 1 (0.0) | 32 / 124 (25.8) | 50 |
| missile | 10 / 23 (43.5) | 0 / 3 (0.0) | 0 / 3 (0.0) | 0 / 1 (0.0) | 10 / 30 (33.3) | 47 |
| tank | 21 / 43 (48.8) | · | · | · | 21 / 43 (48.8) | 45 |
| radar | 7 / 9 (77.8) | · | 0 / 2 (0.0) | 0 / 3 (0.0) | 7 / 14 (50.0) | 43 |
| arty | 2 / 6 (33.3) | · | · | · | 2 / 6 (33.3) | 39 |
| aerial | 12 / 22 (54.5) | · | · | · | 12 / 22 (54.5) | 10 |
