# LOSO threshold check — rule form fixed, thresholds chosen on the other 15 scenes (16 distinct cartosat_v7 test scenes, IoU 0.3)

| class | objective | rule form | in-sample P / R / score | LOSO P / R / score |
|---|---|---|---|---|
| vehicle | f1 | vamc + y8m_cs9_e15 | 0.64 / 0.61 / 0.623 | 0.64 / 0.60 / 0.622 |
| smallvehicle | f1 | vamc AND y11l_val17_best | 0.60 / 0.58 / 0.587 | 0.60 / 0.57 / 0.586 |
| camo | f1 | harshit_e50 AND harshit_e60 | 0.57 / 0.47 / 0.511 | 0.57 / 0.43 / 0.490 |
| missile | f1 | vamc_soft AND y11l_full | 0.91 / 0.72 / 0.808 | 0.84 / 0.72 / 0.778 |
| tank | f1 | y11l_full_cs9_e31 AND vamc_soft | 0.51 / 0.24 / 0.328 | 0.44 / 0.22 / 0.290 |
| radar | f1 | vamc_soft AND y8m_cs9_e8 | 0.57 / 0.55 / 0.558 | 0.57 / 0.55 / 0.558 |
| arty | f1 | v4_y11l AND sumer | 0.15 / 0.33 / 0.211 | 0.15 / 0.50 / 0.231 |
| aerial | f1 | vamc_soft AND sumer | 0.97 / 0.86 / 0.914 | 0.91 / 0.78 / 0.841 |
| vehicle | f2 | vamc + y11l_full_cs9_e27 | 0.49 / 0.71 / 0.653 | 0.48 / 0.72 / 0.651 |
| smallvehicle | f2 | thomas_all + y11l_val17_best | 0.39 / 0.76 / 0.641 | 0.40 / 0.76 / 0.643 |
| camo | f2 | harshit_e60 AND vamc_soft | 0.43 / 0.52 / 0.500 | 0.35 / 0.50 / 0.462 |
| missile | f2 | vamc_soft AND y11l_full | 0.91 / 0.72 / 0.755 | 0.84 / 0.72 / 0.745 |
| tank | f2 | vamc_soft AND sumer | 0.19 / 0.51 / 0.376 | 0.16 / 0.43 / 0.327 |
| radar | f2 | vamc_soft AND y8m_cs9_e8 | 0.57 / 0.55 / 0.550 | 0.57 / 0.55 / 0.550 |
| arty | f2 | v4_y11l AND sumer | 0.15 / 0.33 / 0.270 | 0.10 / 0.50 / 0.283 |
| aerial | f2 | vamc_soft + y8m_cs9_e15 | 0.85 / 0.92 / 0.904 | 0.84 / 0.84 / 0.838 |
