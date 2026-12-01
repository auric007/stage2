# Confusion matrix — 10 CartoSat test scenes

Prepared by an AI agent (Claude) on 2026-12-01 from EXP-2026-11-29-01. Human companion: [confusion_team.md](confusion_team.md).

![confusion matrix](confusion_team_ai.png)

- **Test:** 10 CartoSat scenes, 2,872 objects.
- **Rows:** ground truth by child label, with the child's total in brackets, split by Is_Empty (Yes / No / blank); missile also by Functionality; camo, tank, missile, radar and arty also by SOC.
- **Columns:** predicted class; "missed" = not detected.
- **Bottom rows:** false alarms per predicted class: boxes on nothing, extra boxes on an already-found object, and the column total (which includes the off-diagonal cells of that column).

**Matches the summary table:**

| Class | Found | False alarms | Where to read it |
|---|---:|---:|---|
| Missile | **10 / 12** loaded launchers (10 / 30 overall) | 47 | HQ9 + HQ22 · Launcher · Is_Empty No · SOC Pixels: 6 + 4 |
| Radar | **7 / 9** SOC Pixels (7 / 14 overall) | 43 | radar rows with SOC Pixels |
| Camo | 32 / 123 SOC Pixels (32 / 124 overall) | 50 | camo total |
| Tank | 21 / 43 | 45 | tank total |
| Arty | 2 / 6 | 39 | arty total |

| GT class | GT child (total GT) · [Functionality] · Is_Empty · [SOC] | vehicle | smallvehicle | camo | tank | missile | radar | arty | aerial | missed | row total | recall |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| vehicle | TransportVehicle (1111) · Is_Empty blank | **583** | 56 | 1 | 2 | · | · | · | · | 469 | 1111 | 52 % |
| vehicle | LTV (147) · Is_Empty blank | **128** | · | · | · | · | · | · | · | 19 | 147 | 87 % |
| vehicle | Logistics (134) · Is_Empty blank | **27** | 1 | · | · | 1 | · | · | · | 105 | 134 | 20 % |
| vehicle | EngineeringVehicle (78) · Is_Empty blank | **23** | · | · | · | · | · | · | · | 55 | 78 | 29 % |
| vehicle | ICV (17) · Is_Empty blank | **8** | · | · | 4 | · | · | · | · | 5 | 17 | 47 % |
| vehicle | Trailer (11) · Is_Empty blank | **5** | · | · | · | · | · | · | · | 6 | 11 | 45 % |
| vehicle | TankTPTR (5) · Is_Empty No | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| vehicle | TankTPTR (5) · Is_Empty Yes | · | · | · | · | · | · | · | · | 4 | 4 | 0 % |
| vehicle | HQ9 (2) · Is_Empty blank | · | · | · | · | 1 | · | · | · | 1 | 2 | 0 % |
| vehicle | TWS312 (2) · Is_Empty blank | · | · | · | · | · | · | · | · | 2 | 2 | 0 % |
| vehicle | HT233 (1) · Is_Empty blank | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| vehicle | Type780 (1) · Is_Empty blank | · | · | · | · | 1 | · | · | · | · | 1 | 0 % |
| **vehicle total** | | **774** | **57** | **1** | **6** | **3** | **0** | **0** | **0** | **668** | **1509** | **51.3 %** |
| smallvehicle | SmallVehicle (1124) · Is_Empty blank | 30 | **630** | · | 1 | · | · | · | · | 463 | 1124 | 56 % |
| **smallvehicle total** | | **30** | **630** | **0** | **1** | **0** | **0** | **0** | **0** | **463** | **1124** | **56.0 %** |
| camo | Concealment (68) · Is_Empty blank · SOC Pixels | · | · | **21** | · | · | 1 | · | · | 46 | 68 | 31 % |
| camo | Camo (41) · Is_Empty blank · SOC Pixels | · | · | **11** | · | · | · | · | · | 29 | 40 | 28 % |
| camo | Camo (41) · Is_Empty blank · SOC Temporal | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| camo | Tank (13) · Is_Empty blank · SOC Pixels | 10 | · | · | · | · | · | · | · | 3 | 13 | 0 % |
| camo | ICV (2) · Is_Empty blank · SOC Pixels | 2 | · | · | · | · | · | · | · | · | 2 | 0 % |
| **camo total** | | **12** | **0** | **32** | **0** | **0** | **1** | **0** | **0** | **79** | **124** | **25.8 %** |
| tank | Tank (31) · Is_Empty blank · SOC Pixels | 4 | · | 2 | **16** | · | · | · | · | 9 | 31 | 52 % |
| tank | SPATracked (12) · Is_Empty blank · SOC Pixels | · | · | · | **5** | · | · | · | · | 7 | 12 | 42 % |
| **tank total** | | **4** | **0** | **2** | **21** | **0** | **0** | **0** | **0** | **16** | **43** | **48.8 %** |
| missile | HQ9 (14) · Launcher · Is_Empty No · SOC Pixels | · | · | · | · | **6** | · | · | · | 1 | 7 | 86 % |
| missile | HQ9 (14) · Launcher · Is_Empty blank · SOC Pixels | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| missile | HQ9 (14) · Transloader · Is_Empty blank · SOC Pixels | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| missile | HQ9 (14) · Transporter · Is_Empty blank · SOC Pixels | 5 | · | · | · | · | · | · | · | · | 5 | 0 % |
| missile | HQ22 (9) · Launcher · Is_Empty No · SOC Pixels | · | · | · | · | **4** | · | · | · | 1 | 5 | 80 % |
| missile | HQ22 (9) · Transloader · Is_Empty blank · SOC Pixels | 3 | · | · | · | · | · | · | · | 1 | 4 | 0 % |
| missile | MissileSystem (3) · blank · Is_Empty blank · SOC Site | · | · | · | · | · | · | · | · | 3 | 3 | 0 % |
| missile | HQ16 (2) · Launcher · Is_Empty blank · SOC Third_Party | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| missile | HQ16 (2) · blank · Is_Empty blank · SOC Third_Party | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| missile | SPADA (2) · Launcher · Is_Empty No · SOC Temporal | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| missile | SPADA (2) · Launcher · Is_Empty No · SOC Third_Party | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| **missile total** | | **8** | **0** | **0** | **0** | **10** | **0** | **0** | **0** | **12** | **30** | **33.3 %** |
| radar | RadarSystem (6) · Is_Empty blank · SOC Pixels | · | · | · | · | · | **2** | · | · | · | 2 | 100 % |
| radar | RadarSystem (6) · Is_Empty blank · SOC Temporal | · | · | · | · | · | · | · | · | 2 | 2 | 0 % |
| radar | RadarSystem (6) · Is_Empty blank · SOC Third_Party | · | · | · | · | · | · | · | · | 2 | 2 | 0 % |
| radar | HT233 (2) · Is_Empty blank · SOC Pixels | · | · | · | · | · | **2** | · | · | · | 2 | 100 % |
| radar | FalcoPlus (1) · Is_Empty blank · SOC Temporal | · | · | · | · | · | · | · | · | 1 | 1 | 0 % |
| radar | H200 (1) · Is_Empty blank · SOC Pixels | 1 | · | · | · | · | · | · | · | · | 1 | 0 % |
| radar | JY27WideMat (1) · Is_Empty blank · SOC Pixels | · | · | · | · | · | **1** | · | · | · | 1 | 100 % |
| radar | LX15 (1) · Is_Empty blank · SOC Pixels | · | · | · | · | · | **1** | · | · | · | 1 | 100 % |
| radar | Type305A (1) · Is_Empty blank · SOC Pixels | · | · | · | · | · | **1** | · | · | · | 1 | 100 % |
| radar | Type780 (1) · Is_Empty blank · SOC Pixels | · | · | · | · | 1 | · | · | · | · | 1 | 0 % |
| **radar total** | | **1** | **0** | **0** | **0** | **1** | **7** | **0** | **0** | **5** | **14** | **50.0 %** |
| arty | AAGun (3) · Is_Empty blank · SOC Pixels | · | · | · | · | · | · | · | · | 3 | 3 | 0 % |
| arty | ArtillerySystem (3) · Is_Empty blank · SOC Pixels | · | · | · | · | · | · | **2** | · | 1 | 3 | 67 % |
| **arty total** | | **0** | **0** | **0** | **0** | **0** | **0** | **2** | **0** | **4** | **6** | **33.3 %** |
| aerial | FighterAircraft (17) · Is_Empty blank | · | · | · | · | · | · | · | **10** | 7 | 17 | 59 % |
| aerial | Heptr (5) · Is_Empty blank | · | · | · | · | · | 1 | · | **2** | 2 | 5 | 40 % |
| **aerial total** | | **0** | **0** | **0** | **0** | **0** | **1** | **0** | **12** | **9** | **22** | **54.5 %** |
| — | box on nothing (false alarm) | 250 | 702 | 17 | 18 | 39 | 38 | 34 | 10 | | 1108 | |
| — | extra box on an already-matched object | 25 | 13 | 30 | 20 | 4 | 3 | 5 | 0 | | 100 | |
| — | **total false alarms per predicted class** | **330** | **772** | **50** | **45** | **47** | **43** | **39** | **10** | | **1336** | |
