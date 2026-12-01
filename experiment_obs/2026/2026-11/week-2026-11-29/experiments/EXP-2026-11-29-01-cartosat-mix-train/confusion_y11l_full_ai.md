# Confusion matrix — y11l_full on the 10 CartoSat test scenes

Prepared by an AI agent (Claude) on 2026-12-01 from EXP-2026-11-29-01. Human companion: [confusion_y11l_full.md](confusion_y11l_full.md).

![confusion matrix](confusion_y11l_full_ai.png)

- **Model:** y11l_full (YOLO11-L from DOTA weights, trained on UP42 + 5 CartoSat scenes).
- **Test:** 10 CartoSat scenes, labels `cartosat_test` v5.1, objects in Delete areas excluded, 2,872 objects.
- **Rows:** ground truth by child (fine) label, with the child's total GT in brackets, split by Is_Empty (Yes / No / blank) and, for missile, also by Functionality; grouped under the class each object is scored as. CartoSat fills Is_Empty on only 24 of 4,700 objects, so most rows are "blank".
- **Columns:** class predicted by the model; "missed" = no box of any class.
- **Boxes kept:** per-class F1-optimal confidence cut-offs: vehicle 0.805, smallvehicle 0.495, camo 0.595, tank 0.185, missile 0.60, radar 0.835, arty 0.53, aerial 0.695.
- **Matching:** rotated IoU ≥ 0.3, at most one box per object. A box of the correct class is matched first (so the diagonal equals the scored true positives); remaining objects then take the highest-scoring remaining box of any class.
- The last two rows are the false alarms that do not land on another class's object.

| GT class | GT child (total GT) · [Functionality] · Is_Empty | vehicle | smallvehicle | camo | tank | missile | radar | arty | aerial | missed | row total | recall |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| vehicle | TransportVehicle (1111) · Is_Empty blank | **583** | 56 | 1 | 2 | · | · | · | · | 469 | 1111 | 52 % |
| vehicle | LTV (147) · Is_Empty blank | **128** | · | · | · | · | · | · | · | 19 | 147 | 87 % |
| vehicle | Logistics (134) · Is_Empty blank | **27** | 1 | 3 | · | · | · | · | · | 103 | 134 | 20 % |
| vehicle | EngineeringVehicle (78) · Is_Empty blank | **23** | · | · | · | · | · | · | · | 55 | 78 | 29 % |
| vehicle | ICV (17) · Is_Empty blank | **8** | · | · | · | · | · | · | · | 9 | 17 | 47 % |
| vehicle | Trailer (11) · Is_Empty blank | **5** | · | · | · | · | · | · | · | 6 | 11 | 45 % |
| vehicle | TankTPTR (5) · Is_Empty No | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| vehicle | TankTPTR (5) · Is_Empty Yes | · | · | · | · | · | · | · | · | 4 | 4 | 0 % |
| vehicle | HQ9 (2) · Is_Empty blank | · | · | · | · | · | · | · | · | 2 | 2 | 0 % |
| vehicle | TWS312 (2) · Is_Empty blank | · | · | · | · | · | · | · | · | 2 | 2 | 0 % |
| vehicle | HT233 (1) · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| vehicle | Type780 (1) · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| **vehicle total** | | **774** | **57** | **4** | **2** | **0** | **0** | **0** | **0** | **672** | **1509** | **51.3 %** |
| smallvehicle | SmallVehicle (1124) · Is_Empty blank | 30 | **630** | · | · | · | · | · | · | 464 | 1124 | 56 % |
| **smallvehicle total** | | **30** | **630** | **0** | **0** | **0** | **0** | **0** | **0** | **464** | **1124** | **56.0 %** |
| camo | Concealment (68) · Is_Empty blank | · | · | **19** | · | · | · | · | · | 49 | 68 | 28 % |
| camo | Camo (41) · Is_Empty blank | · | · | **14** | 1 | · | · | · | · | 26 | 41 | 34 % |
| camo | Tank (13) · Is_Empty blank | 10 | · | **1** | 1 | · | · | · | · | 1 | 13 | 8 % |
| camo | ICV (2) · Is_Empty blank | 2 | · | · | · | · | · | · | · | · | 2 | 0 % |
| **camo total** | | **12** | **0** | **34** | **2** | **0** | **0** | **0** | **0** | **76** | **124** | **27.4 %** |
| tank | Tank (31) · Is_Empty blank | 5 | · | 6 | **9** | · | · | · | · | 11 | 31 | 29 % |
| tank | SPATracked (12) · Is_Empty blank | · | · | · | **4** | · | · | · | · | 8 | 12 | 33 % |
| **tank total** | | **5** | **0** | **6** | **13** | **0** | **0** | **0** | **0** | **19** | **43** | **30.2 %** |
| missile | HQ9 (14) · Launcher · Is_Empty No | 1 | · | · | · | **5** | · | · | · | 1 | 7 | 71 % |
| missile | HQ9 (14) · Transporter · Is_Empty blank | 5 | · | · | · | · | · | · | · | · | 5 | 0 % |
| missile | HQ9 (14) · Launcher · Is_Empty blank | · | · | 1 | · | · | · | · | · | · | 1 | 0 % |
| missile | HQ9 (14) · Transloader · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| missile | HQ22 (9) · Launcher · Is_Empty No | · | · | · | · | **3** | · | · | · | 2 | 5 | 60 % |
| missile | HQ22 (9) · Transloader · Is_Empty blank | 3 | · | · | · | · | · | · | · | 1 | 4 | 0 % |
| missile | MissileSystem (3) · blank · Is_Empty blank | · | · | · | · | · | · | · | · | 3 | 3 | 0 % |
| missile | HQ16 (2) · Launcher · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| missile | HQ16 (2) · blank · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| missile | SPADA (2) · Launcher · Is_Empty No | · | · | · | · | · | · | · | · | 2 | 2 | 0 % |
| **missile total** | | **9** | **0** | **1** | **0** | **8** | **0** | **0** | **0** | **12** | **30** | **26.7 %** |
| radar | RadarSystem (6) · Is_Empty blank | · | · | · | · | · | **1** | · | · | 5 | 6 | 17 % |
| radar | HT233 (2) · Is_Empty blank | · | · | · | · | · | **2** | · | · | · | 2 | 100 % |
| radar | FalcoPlus (1) · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| radar | H200 (1) · Is_Empty blank | 1 | · | · | · | · | · | · | · | · | 1 | 0 % |
| radar | JY27WideMat (1) · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| radar | LX15 (1) · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| radar | Type305A (1) · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| radar | Type780 (1) · Is_Empty blank | · | · | · | · | 1 | · | · | · | · | 1 | 0 % |
| **radar total** | | **1** | **0** | **0** | **0** | **1** | **3** | **0** | **0** | **9** | **14** | **21.4 %** |
| arty | AAGun (3) · Is_Empty blank | · | · | · | · | · | · | · | · | 3 | 3 | 0 % |
| arty | ArtillerySystem (3) · Is_Empty blank | 2 | · | · | · | · | · | · | · | 1 | 3 | 0 % |
| **arty total** | | **2** | **0** | **0** | **0** | **0** | **0** | **0** | **0** | **4** | **6** | **0.0 %** |
| aerial | FighterAircraft (17) · Is_Empty blank | · | · | · | · | · | · | · | **10** | 7 | 17 | 59 % |
| aerial | Heptr (5) · Is_Empty blank | · | · | · | · | · | · | · | **2** | 3 | 5 | 40 % |
| **aerial total** | | **0** | **0** | **0** | **0** | **0** | **0** | **0** | **12** | **10** | **22** | **54.5 %** |
| — | box on nothing (false alarm) | 250 | 702 | 63 | 17 | 8 | 1 | 0 | 10 | | 1051 | |
| — | extra box on an already-matched object | 21 | 13 | 13 | 1 | 0 | 0 | 0 | 0 | | 48 | |
