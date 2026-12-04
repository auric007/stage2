# CartoSat test10 — per-class orchestration of three prediction sources

Labels v5.1, 10 scenes (`cartosat_test10.txt`), STRICT camo, Delete dropped, rotated IoU 0.3, greedy per-class matching (package `evaluate.py`).

## Final set (per class the best source)

| class | GT | source | cut-off | TP | FP | FN | P | R | F1 | our hybrid F1 |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|
| vehicle | 1509 | our hybrid | as delivered | 774 | 330 | 735 | 70.1 | 51.3 | **59.2** | 59.2 |
| smallvehicle | 1124 | Harshit F1-focused (cut-off re-chosen) | 0.6366 | 727 | 737 | 397 | 49.7 | 64.7 | **56.2** | 49.9 |
| camo | 124 | Harshit F1-focused (cut-off re-chosen) | 0.3488 | 55 | 85 | 69 | 39.3 | 44.4 | **41.7** | 31.1 |
| missile | 30 | Soumya PC02 (missile) | as delivered | 17 | 10 | 13 | 63.0 | 56.7 | **59.6** | 23.0 |
| tank | 43 | Harshit recall-focused (cut-off re-chosen) | 0.4973 | 21 | 17 | 22 | 55.3 | 48.8 | **51.9** | 38.5 |
| radar | 14 | Harshit F1-focused | as delivered | 6 | 2 | 8 | 75.0 | 42.9 | **54.5** | 21.9 |
| arty | 6 | Harshit F1-focused | as delivered | 2 | 0 | 4 | 100.0 | 33.3 | **50.0** | 8.5 |
| aerial | 22 | Harshit recall-focused | as delivered | 21 | 0 | 1 | 100.0 | 95.5 | **97.7** | 54.5 |
| **MICRO(7) final set** | | | | 1602 | 1181 | | 57.6 | 56.2 | **56.9** | MACRO(7) **53.3** |
| **MICRO(7) same sources, as delivered (no re-chosen cut-off)** | | | | 1688 | 1641 | | 50.7 | 59.2 | **54.6** | MACRO(7) **52.2** |
| **MICRO(7) our hybrid alone** | | | | 1476 | 1326 | | 52.7 | 51.8 | **52.2** | MACRO(7) **33.2** |

MICRO / MACRO over the 7 classes without aerial (same convention as our earlier numbers).

## Every candidate per class

Unions: boxes of the first source, then boxes of the next source that do not overlap (IoU ≥ 0.3) a kept box.

### vehicle (GT 1509)

| candidate | cut-off | TP | FP | P | R | F1 |
|---|--:|--:|--:|--:|--:|--:|
| our hybrid | – | 774 | 330 | 70.1 | 51.3 | 59.2 |
| Harshit F1-focused + our hybrid | – | 977 | 870 | 52.9 | 64.7 | 58.2 |
| our hybrid + Harshit recall-focused | – | 951 | 924 | 50.7 | 63.0 | 56.2 |
| Harshit F1-focused (cut-off re-chosen) | 0.2823 | 732 | 644 | 53.2 | 48.5 | 50.7 |
| Harshit F1-focused | – | 732 | 645 | 53.2 | 48.5 | 50.7 |
| Harshit recall-focused (cut-off re-chosen) | 0.3095 | 657 | 692 | 48.7 | 43.5 | 46.0 |
| Harshit recall-focused | – | 657 | 695 | 48.6 | 43.5 | 45.9 |

### smallvehicle (GT 1124)

| candidate | cut-off | TP | FP | P | R | F1 |
|---|--:|--:|--:|--:|--:|--:|
| Harshit F1-focused (cut-off re-chosen) | 0.6366 | 727 | 737 | 49.7 | 64.7 | 56.2 |
| Harshit F1-focused | – | 810 | 1180 | 40.7 | 72.1 | 52.0 |
| Harshit recall-focused (cut-off re-chosen) | 0.5177 | 714 | 992 | 41.9 | 63.5 | 50.5 |
| our hybrid | – | 630 | 772 | 44.9 | 56.0 | 49.9 |
| Harshit F1-focused + our hybrid | – | 870 | 1612 | 35.1 | 77.4 | 48.3 |
| Harshit recall-focused | – | 767 | 1303 | 37.1 | 68.2 | 48.0 |
| Harshit recall-focused + our hybrid | – | 849 | 1738 | 32.8 | 75.5 | 45.8 |

### camo (GT 124)

| candidate | cut-off | TP | FP | P | R | F1 |
|---|--:|--:|--:|--:|--:|--:|
| Harshit F1-focused (cut-off re-chosen) | 0.3488 | 55 | 85 | 39.3 | 44.4 | 41.7 |
| Harshit F1-focused | – | 55 | 88 | 38.5 | 44.4 | 41.2 |
| our hybrid + Harshit F1-focused | – | 65 | 136 | 32.3 | 52.4 | 40.0 |
| Harshit recall-focused (cut-off re-chosen) | 0.5578 | 58 | 111 | 34.3 | 46.8 | 39.6 |
| our hybrid + Harshit recall-focused | – | 79 | 244 | 24.5 | 63.7 | 35.3 |
| Harshit recall-focused | – | 69 | 204 | 25.3 | 55.6 | 34.8 |
| our hybrid | – | 32 | 50 | 39.0 | 25.8 | 31.1 |

### missile (GT 30)

| candidate | cut-off | TP | FP | P | R | F1 |
|---|--:|--:|--:|--:|--:|--:|
| Soumya PC02 (missile) | – | 17 | 10 | 63.0 | 56.7 | 59.6 |
| Soumya PC02 (missile) (cut-off re-chosen) | 0.4958 | 17 | 10 | 63.0 | 56.7 | 59.6 |
| Harshit F1-focused + Soumya PC02 (missile) | – | 17 | 14 | 54.8 | 56.7 | 55.7 |
| our hybrid + Soumya PC02 (missile) | – | 19 | 57 | 25.0 | 63.3 | 35.8 |
| our hybrid + Harshit F1-focused + Soumya PC02 (missile) | – | 19 | 61 | 23.8 | 63.3 | 34.5 |
| Harshit recall-focused + Soumya PC02 (missile) | – | 21 | 72 | 22.6 | 70.0 | 34.1 |
| our hybrid + Harshit recall-focused + Soumya PC02 (missile) | – | 22 | 119 | 15.6 | 73.3 | 25.7 |
| our hybrid + Harshit F1-focused | – | 11 | 51 | 17.7 | 36.7 | 23.9 |
| our hybrid | – | 10 | 47 | 17.5 | 33.3 | 23.0 |
| Harshit recall-focused (cut-off re-chosen) | 0.3164 | 11 | 62 | 15.1 | 36.7 | 21.4 |
| Harshit recall-focused | – | 11 | 63 | 14.9 | 36.7 | 21.2 |
| Harshit F1-focused | – | 4 | 4 | 50.0 | 13.3 | 21.1 |
| Harshit F1-focused (cut-off re-chosen) | 0.3375 | 4 | 4 | 50.0 | 13.3 | 21.1 |
| our hybrid + Harshit recall-focused | – | 15 | 110 | 12.0 | 50.0 | 19.4 |

### tank (GT 43)

| candidate | cut-off | TP | FP | P | R | F1 |
|---|--:|--:|--:|--:|--:|--:|
| Harshit recall-focused (cut-off re-chosen) | 0.4973 | 21 | 17 | 55.3 | 48.8 | 51.9 |
| Harshit F1-focused (cut-off re-chosen) | 0.349 | 24 | 28 | 46.2 | 55.8 | 50.5 |
| Harshit F1-focused | – | 24 | 31 | 43.6 | 55.8 | 49.0 |
| Harshit recall-focused | – | 22 | 25 | 46.8 | 51.2 | 48.9 |
| our hybrid + Harshit recall-focused | – | 28 | 66 | 29.8 | 65.1 | 40.9 |
| our hybrid + Harshit F1-focused | – | 29 | 70 | 29.3 | 67.4 | 40.8 |
| our hybrid | – | 21 | 45 | 31.8 | 48.8 | 38.5 |

### radar (GT 14)

| candidate | cut-off | TP | FP | P | R | F1 |
|---|--:|--:|--:|--:|--:|--:|
| Harshit F1-focused | – | 6 | 2 | 75.0 | 42.9 | 54.5 |
| Harshit F1-focused (cut-off re-chosen) | 0.2626 | 6 | 2 | 75.0 | 42.9 | 54.5 |
| Harshit recall-focused (cut-off re-chosen) | 0.501 | 5 | 3 | 62.5 | 35.7 | 45.5 |
| Harshit recall-focused | – | 6 | 12 | 33.3 | 42.9 | 37.5 |
| our hybrid + Harshit F1-focused | – | 8 | 45 | 15.1 | 57.1 | 23.9 |
| our hybrid | – | 7 | 43 | 14.0 | 50.0 | 21.9 |
| our hybrid + Harshit recall-focused | – | 8 | 54 | 12.9 | 57.1 | 21.1 |

### arty (GT 6)

| candidate | cut-off | TP | FP | P | R | F1 |
|---|--:|--:|--:|--:|--:|--:|
| Harshit F1-focused | – | 2 | 0 | 100.0 | 33.3 | 50.0 |
| Harshit F1-focused (cut-off re-chosen) | 0.2934 | 2 | 0 | 100.0 | 33.3 | 50.0 |
| Harshit recall-focused | – | 2 | 0 | 100.0 | 33.3 | 50.0 |
| Harshit recall-focused (cut-off re-chosen) | 0.3077 | 2 | 0 | 100.0 | 33.3 | 50.0 |
| our hybrid + Harshit F1-focused | – | 4 | 39 | 9.3 | 66.7 | 16.3 |
| our hybrid + Harshit recall-focused | – | 4 | 39 | 9.3 | 66.7 | 16.3 |
| our hybrid | – | 2 | 39 | 4.9 | 33.3 | 8.5 |

### aerial (GT 22)

| candidate | cut-off | TP | FP | P | R | F1 |
|---|--:|--:|--:|--:|--:|--:|
| Harshit recall-focused | – | 21 | 0 | 100.0 | 95.5 | 97.7 |
| Harshit recall-focused (cut-off re-chosen) | 0.3266 | 21 | 0 | 100.0 | 95.5 | 97.7 |
| Harshit F1-focused | – | 20 | 1 | 95.2 | 90.9 | 93.0 |
| Harshit F1-focused (cut-off re-chosen) | 0.3749 | 20 | 1 | 95.2 | 90.9 | 93.0 |
| our hybrid + Harshit recall-focused | – | 22 | 10 | 68.8 | 100.0 | 81.5 |
| our hybrid + Harshit F1-focused | – | 21 | 11 | 65.6 | 95.5 | 77.8 |
| our hybrid | – | 12 | 10 | 54.5 | 54.5 | 54.5 |

## Confusion matrix of the final set

Rows = GT child label, columns = predicted class (correct-class box matched first).

| GT class | GT child (total) · [Functionality] · Is_Empty · [SOC] | vehicle | smallvehicle | camo | missile | tank | radar | arty | aerial | missed | row total |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| vehicle | TransportVehicle (1111) · Is_Empty blank | **583** | 60 | 7 | · | · | · | · | · | 461 | 1111 |
| vehicle | LTV (147) · Is_Empty blank | **128** | · | · | · | · | · | · | · | 19 | 147 |
| vehicle | Logistics (134) · Is_Empty blank | **27** | · | 2 | · | · | · | · | · | 105 | 134 |
| vehicle | EngineeringVehicle (78) · Is_Empty blank | **23** | · | · | · | 1 | · | · | · | 54 | 78 |
| vehicle | ICV (17) · Is_Empty blank | **8** | · | · | · | 3 | · | · | · | 6 | 17 |
| vehicle | Trailer (11) · Is_Empty blank | **5** | · | · | · | · | · | · | · | 6 | 11 |
| vehicle | TankTPTR (5) · Is_Empty No | · | · | · | · | · | · | · | · | 1 | 1 |
| vehicle | TankTPTR (5) · Is_Empty Yes | · | · | · | · | · | · | · | · | 4 | 4 |
| vehicle | HQ9 (2) · Is_Empty blank | · | · | · | · | · | · | · | · | 2 | 2 |
| vehicle | TWS312 (2) · Is_Empty blank | · | · | · | · | · | · | · | · | 2 | 2 |
| vehicle | HT233 (1) · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 |
| vehicle | Type780 (1) · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 |
| smallvehicle | SmallVehicle (1124) · Is_Empty blank | 23 | **727** | · | · | · | · | · | · | 374 | 1124 |
| camo | Concealment (68) · Is_Empty blank · SOC Pixels | · | · | **31** | · | · | 1 | · | · | 36 | 68 |
| camo | Camo (41) · Is_Empty blank · SOC Pixels | · | · | **14** | 1 | 1 | · | · | · | 24 | 40 |
| camo | Camo (41) · Is_Empty blank · SOC Temporal | · | · | · | · | · | · | · | · | 1 | 1 |
| camo | Tank (13) · Is_Empty blank · SOC Pixels | 4 | · | **8** | · | · | · | · | · | 1 | 13 |
| camo | ICV (2) · Is_Empty blank · SOC Pixels | · | · | **2** | · | · | · | · | · | · | 2 |
| missile | HQ9 (14) · Launcher · Is_Empty No · SOC Pixels | · | · | · | **4** | · | · | · | · | 3 | 7 |
| missile | HQ9 (14) · Launcher · Is_Empty blank · SOC Pixels | · | · | · | · | · | · | · | · | 1 | 1 |
| missile | HQ9 (14) · Transloader · Is_Empty blank · SOC Pixels | · | · | · | **1** | · | · | · | · | · | 1 |
| missile | HQ9 (14) · Transporter · Is_Empty blank · SOC Pixels | 1 | · | · | **4** | · | · | · | · | · | 5 |
| missile | HQ22 (9) · Launcher · Is_Empty No · SOC Pixels | · | · | · | **5** | · | · | · | · | · | 5 |
| missile | HQ22 (9) · Transloader · Is_Empty blank · SOC Pixels | 1 | · | · | **3** | · | · | · | · | · | 4 |
| missile | MissileSystem (3) · blank · Is_Empty blank · SOC Site | · | · | · | · | · | · | · | · | 3 | 3 |
| missile | HQ16 (2) · Launcher · Is_Empty blank · SOC Third_Party | · | · | · | · | · | · | · | · | 1 | 1 |
| missile | HQ16 (2) · blank · Is_Empty blank · SOC Third_Party | · | · | · | · | · | · | · | · | 1 | 1 |
| missile | SPADA (2) · Launcher · Is_Empty No · SOC Temporal | · | · | · | · | · | · | · | · | 1 | 1 |
| missile | SPADA (2) · Launcher · Is_Empty No · SOC Third_Party | · | · | · | · | · | · | · | · | 1 | 1 |
| tank | Tank (31) · Is_Empty blank · SOC Pixels | 4 | · | 5 | · | **17** | · | · | · | 5 | 31 |
| tank | SPATracked (12) · Is_Empty blank · SOC Pixels | · | · | · | · | **4** | · | · | · | 8 | 12 |
| radar | RadarSystem (6) · Is_Empty blank · SOC Pixels | · | · | · | · | · | **2** | · | · | · | 2 |
| radar | RadarSystem (6) · Is_Empty blank · SOC Temporal | · | · | · | · | · | · | · | · | 2 | 2 |
| radar | RadarSystem (6) · Is_Empty blank · SOC Third_Party | · | · | · | · | · | · | · | · | 2 | 2 |
| radar | HT233 (2) · Is_Empty blank · SOC Pixels | · | · | · | · | · | **2** | · | · | · | 2 |
| radar | FalcoPlus (1) · Is_Empty blank · SOC Temporal | · | · | · | · | · | · | · | · | 1 | 1 |
| radar | H200 (1) · Is_Empty blank · SOC Pixels | 1 | · | · | · | · | · | · | · | · | 1 |
| radar | JY27WideMat (1) · Is_Empty blank · SOC Pixels | · | · | · | · | · | **1** | · | · | · | 1 |
| radar | LX15 (1) · Is_Empty blank · SOC Pixels | · | · | · | · | · | · | · | · | 1 | 1 |
| radar | Type305A (1) · Is_Empty blank · SOC Pixels | · | · | 1 | · | · | · | · | · | · | 1 |
| radar | Type780 (1) · Is_Empty blank · SOC Pixels | · | · | · | · | · | **1** | · | · | · | 1 |
| arty | AAGun (3) · Is_Empty blank · SOC Pixels | · | · | · | · | · | · | **2** | · | 1 | 3 |
| arty | ArtillerySystem (3) · Is_Empty blank · SOC Pixels | 2 | 1 | · | · | · | · | · | · | · | 3 |
| aerial | FighterAircraft (17) · Is_Empty blank | · | · | · | · | · | · | · | **17** | · | 17 |
| aerial | Heptr (5) · Is_Empty blank | · | · | · | · | · | · | · | **4** | 1 | 5 |
| — | box on nothing | 250 | 657 | 35 | 8 | 3 | 1 | 0 | 0 | | |
| — | extra box on an already-matched object | 44 | 19 | 35 | 1 | 9 | 0 | 0 | 0 | | |
| — | **total false alarms per predicted class** | **330** | **737** | **85** | **10** | **17** | **2** | **0** | **0** | | |

