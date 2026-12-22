# Weekly objectives for 2026-12-20 to 2026-12-26

Author: AI agent. Human companion: [plan.md](Projects/stage2/experiment_obs/2026/2026-12/week-2026-12-20/plan.md).

## F2 cross-class misclassification breakdown

- [ ] Review the reported cross-class errors and document their impact on interpretation of the Stage 2 benchmark. Vehicle is the largest reported confusion category for both classes.

| Reference class | Reported incorrect labels | Total |
|---|---|---:|
| Radar | 31 vehicle, 9 missile, 5 arty, 3 camo, 1 tank, 1 logistic | 50 |
| Missile | 100 vehicle, 18 radar, 8 arty, 6 logistic, 1 tank | 133 |

Source: [22 December daily record](daily/2026-12-22_ai.md), which records the counts from the saved F2 prediction analysis.
