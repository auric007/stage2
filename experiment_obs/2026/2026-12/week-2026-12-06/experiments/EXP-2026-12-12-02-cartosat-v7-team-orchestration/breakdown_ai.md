# Breakdowns — team vs hybrid3 (gt_base, own class, IoU 0.3, MICRO7 = 7 classes w/o aerial)

## per scene: MICRO7 P / R (N objects)

| scene | N | team_f2 | hybrid3_f2 | team_f1 | hybrid3_f1 |
|---|--:|---|---|---|---|
| Cartosat2_261807111 | 371 | 0.49 / 0.69 | 0.45 / 0.65 | 0.67 / 0.53 | 0.61 / 0.51 |
| Cartosat2_268895111 | 116 | 0.31 / 0.59 | 0.20 / 0.48 | 0.58 / 0.44 | 0.37 / 0.38 |
| Cartosat2_268895131 | 797 | 0.44 / 0.83 | 0.40 / 0.75 | 0.63 / 0.63 | 0.53 / 0.62 |
| Cartosat2_268895141 | 320 | 0.48 / 0.45 | 0.40 / 0.51 | 0.65 / 0.34 | 0.47 / 0.38 |
| Cartosat2_268895151 | 452 | 0.69 / 0.83 | 0.56 / 0.83 | 0.81 / 0.73 | 0.76 / 0.67 |
| CARTOSAT2_2691465111 | 64 | 0.39 / 0.58 | 0.34 / 0.58 | 0.65 / 0.53 | 0.67 / 0.48 |
| CARTOSAT2_2691465141 | 92 | 0.32 / 0.51 | 0.25 / 0.51 | 0.54 / 0.40 | 0.34 / 0.39 |
| CARTOSAT2_2691465201 | 981 | 0.57 / 0.81 | 0.57 / 0.74 | 0.73 / 0.69 | 0.72 / 0.68 |
| Cartosat2_269146521 | 409 | 0.31 / 0.81 | 0.28 / 0.72 | 0.50 / 0.75 | 0.45 / 0.62 |
| Cartosat2_269146541 | 91 | 0.09 / 0.46 | 0.08 / 0.42 | 0.16 / 0.43 | 0.10 / 0.30 |
| Cartosat2_269146571 | 395 | 0.46 / 0.71 | 0.40 / 0.57 | 0.61 / 0.57 | 0.51 / 0.41 |
| Cartosat2_269146581 | 171 | 0.45 / 0.66 | 0.31 / 0.54 | 0.61 / 0.39 | 0.44 / 0.36 |
| CARTOSAT_25493 | 50 | 0.40 / 0.42 | 0.32 / 0.24 | 0.59 / 0.26 | 0.50 / 0.20 |
| CARTOSAT_41906 | 21 | 0.17 / 0.29 | 0.09 / 0.14 | 0.11 / 0.05 | 0.08 / 0.05 |
| CARTOSAT_45RYM4607398702 | 233 | 0.44 / 0.55 | 0.42 / 0.51 | 0.69 / 0.42 | 0.58 / 0.40 |
| CARTOSAT_46RCT1117971995 (dup of 2691465201) | 496 | 0.64 / 0.77 | 0.00 / 0.00 | 0.80 / 0.64 | 0.00 / 0.00 |
| CARTOSAT_50QJL9586171595 | 186 | 0.37 / 0.52 | 0.40 / 0.42 | 0.55 / 0.39 | 0.59 / 0.26 |
| **16 distinct** | 4749 | 0.438 / 0.716 | 0.391 / 0.654 | 0.621 / 0.581 | 0.547 / 0.535 |
| **all 17 (46RCT incl.)** | 5245 | 0.453 / 0.721 | 0.391 / 0.592 | 0.636 / 0.587 | 0.547 / 0.485 |
| **Cartosat2_* / CARTOSAT2_* (11 scenes)** | 4259 | 0.442 / 0.739 | 0.392 / 0.680 | 0.622 / 0.605 | 0.546 / 0.561 |
| **CARTOSAT_* (5 distinct)** | 490 | 0.394 / 0.514 | 0.386 / 0.431 | 0.603 / 0.376 | 0.552 / 0.312 |

## recall per class x SOC (16 distinct scenes; found / N)

| class | SOC | team_f2 | hybrid3_f2 | team_f1 | hybrid3_f1 |
|---|---|---|---|---|---|
| vehicle | Nil | 1812/2548 | 1651/2548 | 1544/2548 | 1365/2548 |
| smallvehicle | Nil | 1434/1887 | 1324/1887 | 1089/1887 | 1099/1887 |
| camo | Nil | 77/174 | 83/174 | 71/174 | 35/174 |
| missile | Nil | 21/29 | 17/29 | 21/29 | 16/29 |
| tank | Nil | 42/83 | 21/83 | 20/83 | 18/83 |
| radar | Nil | 12/22 | 8/22 | 12/22 | 7/22 |
| arty | Nil | 2/6 | 2/6 | 2/6 | 2/6 |

## false alarms by what they sit on (16 distinct scenes)

| class | set | background | another class's object | duplicate on own-class object |
|---|---|--:|---|--:|
| vehicle | team_f2 | 1577 | smallvehicle 187, tank 56, camo 24, missile 11, radar 7, arty 3 | 10 |
| vehicle | hybrid3_f2 | 1487 | smallvehicle 233, tank 56, camo 21, missile 14, radar 6, arty 3 | 25 |
| vehicle | team_f1 | 702 | smallvehicle 97, tank 30, camo 17, missile 5, radar 5, arty 2 | 4 |
| vehicle | hybrid3_f1 | 580 | smallvehicle 87, tank 32, camo 16, radar 6, missile 6, arty 3 | 10 |
| smallvehicle | team_f2 | 2012 | vehicle 187 | 3 |
| smallvehicle | hybrid3_f2 | 2058 | vehicle 232, tank 1 | 17 |
| smallvehicle | team_f1 | 607 | vehicle 126, arty 1 | 0 |
| smallvehicle | hybrid3_f1 | 1030 | vehicle 150 | 7 |
| camo | team_f2 | 47 | vehicle 14, tank 6, aerial 3, missile 1, radar 1 | 0 |
| camo | hybrid3_f2 | 264 | vehicle 186, tank 28, missile 2, radar 1 | 6 |
| camo | team_f1 | 28 | vehicle 12, tank 4, aerial 2, missile 1, radar 1 | 0 |
| camo | hybrid3_f1 | 9 | vehicle 20, tank 5 | 1 |
| missile | team_f2 | 0 | vehicle 2 | 0 |
| missile | hybrid3_f2 | 12 | vehicle 2, radar 1 | 0 |
| missile | team_f1 | 0 | vehicle 2 | 0 |
| missile | hybrid3_f1 | 9 | radar 1, vehicle 1 | 0 |
| tank | team_f2 | 56 | vehicle 115, camo 12, smallvehicle 1 | 0 |
| tank | hybrid3_f2 | 17 | vehicle 48, camo 10, smallvehicle 1 | 0 |
| tank | team_f1 | 3 | vehicle 16 | 0 |
| tank | hybrid3_f1 | 24 | vehicle 22 | 0 |
| radar | team_f2 | 5 | camo 2, aerial 1, vehicle 1 | 0 |
| radar | hybrid3_f2 | 10 | vehicle 2 | 0 |
| radar | team_f1 | 5 | camo 2, aerial 1, vehicle 1 | 0 |
| radar | hybrid3_f1 | 3 | camo 1 | 0 |
| arty | team_f2 | 1 | vehicle 10 | 0 |
| arty | hybrid3_f2 | 76 | vehicle 10 | 0 |
| arty | team_f1 | 1 | vehicle 10 | 0 |
| arty | hybrid3_f1 | 76 | vehicle 10 | 0 |
