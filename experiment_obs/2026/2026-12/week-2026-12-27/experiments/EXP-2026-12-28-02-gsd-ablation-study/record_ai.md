# EXP-2026-12-28-02-gsd-ablation-study: GSD Transferability & Resolution-Gap Ablation (`0.30–0.80 m`) — AI-authored

Author: AI agent (Gemini 4 Argon). Generated: 2026-12-28 IST.
Human companion: [record.md](record.md) (researcher's notes; empty until they write — **never write in unsuffixed `.md` files**).
Detailed Execution Runbook & Phase-2 Decision Guide for Coding Agent: **[agent_runbook_ai.md](agent_runbook_ai.md)**.

Artifacts (outside the notebook, persists across pod restarts, not synced): `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study`

Status: **COMPLETE** — Phase 1 (all 8 arms trained/evaluated) + triggered Phase-2 disambiguation (P2A, P2B, P2F; supplementary P2E/P2G) finished 2026-12-29 16:33 IST.

---

## Request summary and authorization

- **2026-12-28 IST (researcher):**
  1. Restrict UP42 complete dataset (`/sfs/data/up42_complete_prepared_2026-12-28` + remapped labels `data/derived/up42c_remap_v1`, D-20261228-01) to **`0.30 <= GSD <= 0.80 m`** (ignore scenes outside this range).
  2. Split directly by GSD (geographic site overlap allowed per researcher; site-cluster IDs and train-overlap flags are retained in metadata so evaluation reports **both** full test buckets and site-disjoint sub-slices).
  3. Solve the Point-2 reliability issues (metadata-vs-raster pixel-spacing mismatch across 42 scenes, `uint16`/multi-sensor RGB differences across 23 scenes, and severe cross-GSD class-proportion skew).
  4. Prepare detailed execution & Phase-2 disambiguation documentation so a lighter coding agent can execute the queue once a GPU is attached and report clean evaluations back here.

---

## Question and design

- **Core Analyst Question:** Does an OBB detector/classifier transfer across significant train↔test GSD gaps (`0.30–0.39 m` ↔ `0.50–0.80 m`) once physical scale (`0.30 m/px` grid) and synthetic optical blur (`MTF + downsample`) are applied, or must analysts procure and annotate imagery **uniformly across all GSDs** (and if real LR data is required, what minimum % closes the gap)?
- **Locked Dataset & GSD-Stratified Split (`config/split_0p30_0p80.json`):**
  - `965` labelled scenes in `[0.30, 0.80] m` (`13` out-of-range + `5` XML-frame-mismatch excluded).
  - Multi-label class-stratified split per GSD bucket (`703` Train pool / `40` leak-free Val / `222` locked Test):

| GSD Bucket | Total Scenes | Train Pool | Val (Leak-Free) | **Test Scenes** | **Test GT (8 Classes)** | Test Site-Disjoint Slice |Test Rare Counts (`arty / radar / missile / tank`) |
|---|--:|--:|--:|--:|--:|--:|---|
| **`B1_0.30-0.39`** | 343 | 260 | 13 | **70** | **6,491** | 39 / 70 | `64 / 221 / 359 / 183` |
| **`B2_0.40-0.49`** | 118 | 72 | 8 | **38** | **3,527** | 20 / 38 | `33 / 77 / 110 / 110` |
| **`B3_0.50-0.59`** | 448 | 353 | 15 | **80** | **6,202** | 56 / 80 | `175 / 137 / 176 / 612` |
| **`B4_0.60-0.80`** | 56 | 18 | 4 | **34** | **1,885** | 19 / 34 | `43 / 67 / 93 / 82` |
| **ALL `0.30–0.80`** | **965** | **703** | **40** | **222** | **18,105** | **134 / 222** | `315 / 502 / 738 / 987` |

- **Point-2 Reliability Controls Applied:**
  1. **Physical vs Optical Spacing Decoupled:** Every raster is scaled to the `0.30 m/px` physical grid using its projected metric raster spacing `pixel_m = 0.5*(raster_spacing_x + raster_spacing_y)` while optical resolution buckets and synthetic blur use metadata `gsd_m` (eliminates the `1.6×` physical scale distortion on `0.50 m`-resampled Pléiades `0.79 m` optical scenes and retains all `56` `B4` scenes).
  2. **Sensor RGB & `uint16` Normalization:** Channel indices read from `metadata["eo:bands"]` (`R,G,B`) + per-channel 2–98% stretch to `uint8` across all `942 uint8` and `23 uint16` rasters.
  3. **Equal Budget & Class-Imbalance Control:** Every Phase-1 arm trains on **240 scenes** resampled via LVIS repeat-factor weights (`t=0.15`) to **exact `4,500` tiles/epoch × `60` epochs** (identical gradient steps + rare-class boost), and evaluation reports **`MACRO F1`** and **global-prior-normalized `wMICRO F1`** alongside raw MICRO F1.

---

## Actual setup and pre-flight verification (2026-12-28)

- **Code & Config Prepared:**
  - Split generator: `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/code/make_split_and_spec.py`
  - Frozen split & arm manifest: `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/config/split_0p30_0p80.json`
  - Sequential Phase-1 queue table: `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/config/queue_phase1.tsv`
  - Coding-agent execution & Phase-2 playbook: [agent_runbook_ai.md](agent_runbook_ai.md)
- **Environment Verified (pre-GPU pod):**
  - `/sfs/envs/yolo_models/bin/python3`: `torch 2.4.0+cu124`, `ultralytics 8.4.41`, `rasterio 1.4.4`, `cv2`, `shapely`, `numpy`, `scipy` — all verified importable (`cuda: False` on current CPU pod; re-verify once GPU attached).
  - `/sfs/envs/tide/bin/python3`: `pandas`, `matplotlib`, `shapely` — verified.
  - Base weights verified: `/sfs/stage2/models/pretrained/yolov8m-obb.pt` (`53.3 MB`), `yolo11l-obb.pt` (`53.1 MB`).
  - `/sfs` free disk: `531 GB`. Required export: `YOLO_CONFIG_DIR=/sfs/stage2/scratch/ultralytics_cfg`.

---

## Execution Log (Coding Agent: Update Incrementally Per Arm!)

*(Lighter coding agent: record GPU name, batch size, start/end IST timestamps, selected checkpoint `best` vs `last` on 40-scene `Val`, and run status for each arm below as it executes.)*

| Order | Arm ID | Train Composition (240 scenes) | Grid | GPU / Batch | Selected Ckpt (`Val` MACRO) | Status / Timestamps (IST) |
|--:|---|---|---|---|---|---|
| 1 | `E1_hr_only` | `240 B1` (`0.30–0.39 m`) | `0.30 m` | Tesla V100-PCIE-32GB / batch 16 | best (`Val` MACRO 36.6; best 36.6 / last 33.4) | done 2026-12-28 20:45 IST → 2026-12-28 23:21 IST |
| 2 | `E2_lr_only` | `240 B3` (`0.50–0.59 m`) | `0.30 m` | Tesla V100-PCIE-32GB / batch 16 | best (`Val` MACRO 38.8; best 38.8 / last 35.2) | done 2026-12-28 23:37 IST → 2026-12-29 01:46 IST |
| 3 | `E4_uniform_real` | `80 B1 + 70 B2 + 72 B3 + 18 B4` | `0.30 m` | Tesla V100-PCIE-32GB / batch 16 | best (`Val` MACRO 44.7; best 44.7 / last 37.4) | done 2026-12-29 01:46 IST → 2026-12-29 03:55 IST |
| 4 | `E3_hr_synth` | `240 B1` + MTF blur/downsample `0.35–0.80 m` | `0.30 m` | Tesla V100-PCIE-32GB / batch 16 | best (`Val` MACRO 35.0; best 35.0 / last 30.7) | done 2026-12-29 03:55 IST → 2026-12-29 05:45 IST |
| 5 | `E5a_mix_85hr_15lr` | `204 B1 + 36 (B3+B4)` (15% real LR) | `0.30 m` | Tesla V100-PCIE-32GB / batch 16 | best (`Val` MACRO 39.9; best 39.9 / last 35.2) | done 2026-12-29 05:46 IST → 2026-12-29 08:01 IST |
| 6 | `E5b_mix_50hr_50lr` | `120 B1 + 120 (B3+B4)` (50% real LR) | `0.30 m` | Tesla V100-PCIE-32GB / batch 16 | best (`Val` MACRO 40.9; best 40.9 / last 35.9) | done 2026-12-29 08:02 IST → 2026-12-29 10:08 IST |
| 7 | `E6a_hr_nativepx` | `240 B1` (`0.30–0.39 m`) | `native_px` | Tesla V100-PCIE-32GB / batch 16 | best (`Val` MACRO 32.8; best 32.8 / last 31.8) | done 2026-12-29 10:08 IST → 2026-12-29 12:39 IST |
| 8 | `E6b_uniform_nativepx` | `80 B1 + 70 B2 + 72 B3 + 18 B4` | `native_px` | Tesla V100-PCIE-32GB / batch 16 | best (`Val` MACRO 36.6; best 36.6 / last 32.8) | done 2026-12-29 12:39 IST → 2026-12-29 14:44 IST |
| P2B | `P2B_synth_noise` | `240 B1` + E3 views + B3 luminance match + shot noise + JPEG | `0.30 m` | Tesla V100-PCIE-32GB / batch 16 | best (`Val` MACRO 34.7; best 34.7 / last 31.5) | done 2026-12-29 14:45 IST → 2026-12-29 16:33 IST |

---

## Results and failures (Coding Agent: Populate After Each Arm!)

### Table 1 — Primary Cross-GSD Transfer Matrix (`Val`-Calibrated Thresholds, IoU `0.30`, `MACRO F1 / wMICRO F1`)

*(Fill each row immediately when `eval_gsd.py` finishes for that arm. Report `MACRO / wMICRO` [and raw MICRO in parentheses for `Test_All`].)*

| Arm ID | `Test_B1` (`0.30–0.39`) | `Test_B2` (`0.40–0.49`) | `Test_B3` (`0.50–0.59`) | `Test_B4` (`0.60–0.80`) | `Test_All (222)` | `Test_SiteDisjoint (134)` | Mean `Oracle - ValCal` Gap |
|---|---|---|---|---|---|---|---|
| `E1_hr_only` | 36.1 / 57.5 | 30.7 / 46.7 | 28.2 / 49.3 | 24.1 / 41.5 | 31.3 / 52.3 (52.0) | 28.5 / 50.6 | +2.5 |
| `E2_lr_only` | 26.8 / 47.9 | 34.4 / 50.9 | 44.1 / 60.0 | 41.6 / 50.2 | 37.2 / 53.4 (53.2) | 39.8 / 54.2 | +4.3 |
| `E4_uniform_real` | 34.4 / 54.4 | 30.2 / 46.4 | 34.5 / 50.7 | 34.7 / 42.6 | 34.0 / 50.8 (50.4) | 33.3 / 51.1 | +4.3 |
| `E3_hr_synth` | 32.0 / 49.8 | 25.2 / 40.6 | 27.3 / 43.9 | 29.9 / 42.1 | 29.3 / 46.6 (46.4) | 28.4 / 46.2 | +2.3 |
| `E5a_mix_85hr_15lr` | 35.6 / 47.1 | 28.5 / 41.2 | 33.5 / 45.5 | 36.4 / 42.6 | 33.7 / 46.0 (45.7) | 32.4 / 44.8 | +3.0 |
| `E5b_mix_50hr_50lr` | 32.5 / 49.1 | 31.7 / 48.3 | 37.1 / 54.9 | 35.9 / 44.9 | 34.8 / 51.8 (51.5) | 34.7 / 51.4 | +3.2 |
| `E6a_hr_nativepx` | 37.1 / 61.0 | 28.1 / 43.3 | 23.5 / 43.3 | 19.2 / 35.8 | 29.1 / 50.4 (50.1) | 26.6 / 49.9 | +2.2 |
| `E6b_uniform_nativepx` | 30.8 / 55.1 | 28.6 / 47.2 | 31.3 / 49.4 | 31.4 / 39.0 | 30.9 / 50.6 (50.3) | 31.1 / 49.6 | +4.0 |
| `P2B_synth_noise` | 30.9 / 50.7 | 25.1 / 41.8 | 32.6 / 51.4 | 31.4 / 43.6 | 30.9 / 49.4 (49.1) | 30.7 / 48.3 | +1.6 |

### Table 1b — Oracle Per-Class Threshold Sweep (`IoU 0.30`, `MACRO / wMICRO / raw MICRO F1`)

*(Oracle = per-class thresholds swept on Test itself; upper bound / calibration headroom, not a deployable number.)*

| Arm ID | `Test_B1` | `Test_B2` | `Test_B3` | `Test_B4` | `Test_All (222)` | `Test_SiteDisjoint` |
|---|---|---|---|---|---|---|
| `E1_hr_only` | 38.3/59.8/60.6 | 33.9/45.6/43.0 | 29.6/47.6/48.7 | 27.6/46.7/48.4 | 32.5/53.2/53.0 | 29.9/50.8/50.0 |
| `E2_lr_only` | 27.7/47.4/49.2 | 41.7/50.2/46.1 | 48.6/63.2/62.5 | 46.0/54.3/55.7 | 40.3/54.6/54.3 | 43.4/55.4/54.9 |
| `E4_uniform_real` | 36.5/57.1/57.9 | 35.4/47.6/44.1 | 39.0/58.2/56.3 | 40.0/52.7/53.1 | 36.0/54.7/54.5 | 35.1/53.8/53.4 |
| `E3_hr_synth` | 33.4/54.1/54.9 | 26.8/43.3/41.6 | 29.5/49.7/50.1 | 34.0/46.4/48.4 | 30.1/48.9/48.6 | 29.5/47.1/46.6 |
| `E5a_mix_85hr_15lr` | 37.6/55.6/57.4 | 31.4/46.6/44.1 | 36.2/53.7/52.2 | 40.5/48.5/49.4 | 35.3/52.0/51.7 | 33.7/48.9/48.5 |
| `E5b_mix_50hr_50lr` | 33.9/53.8/55.9 | 36.9/50.1/47.3 | 39.9/59.5/58.8 | 39.1/53.4/54.8 | 35.9/55.8/55.5 | 35.8/54.5/54.1 |
| `E6a_hr_nativepx` | 38.8/62.6/63.1 | 30.0/43.7/41.4 | 24.5/45.4/45.8 | 23.0/38.5/41.5 | 30.1/50.6/50.2 | 27.7/50.0/49.2 |
| `E6b_uniform_nativepx` | 32.7/55.9/56.7 | 33.9/48.5/46.1 | 34.9/52.1/50.5 | 36.8/45.2/48.1 | 32.7/50.9/50.7 | 32.7/50.7/50.0 |
| `P2B_synth_noise` | 32.1/51.1/52.8 | 26.8/40.4/39.6 | 33.5/53.0/53.0 | 34.0/47.4/48.7 | 31.3/48.6/48.3 | 31.1/49.4/48.9 |

### Table 1c — Strict-IoU `0.50` Check (`ValCal`, `MACRO / wMICRO / raw MICRO F1`; Oracle MACRO in parentheses)

| Arm ID | `Test_B1` | `Test_B2` | `Test_B3` | `Test_B4` | `Test_All (222)` |
|---|---|---|---|---|---|
| `E1_hr_only` | 33.7/55.8/56.6 (35.7) | 27.6/44.8/43.2 (30.3) | 26.1/47.7/48.1 (27.1) | 22.4/39.6/42.4 (25.9) | 28.9/50.6/50.2 (30.0) |
| `E2_lr_only` | 25.0/46.4/47.5 (25.7) | 31.6/47.5/45.1 (37.9) | 41.4/58.3/57.6 (45.7) | 39.0/48.3/50.5 (43.7) | 34.6/51.4/51.2 (37.3) |
| `E4_uniform_real` | 32.0/52.6/53.6 (34.0) | 27.7/43.9/41.5 (32.1) | 32.8/49.4/48.3 (37.1) | 33.3/41.4/44.7 (38.4) | 32.0/49.1/48.7 (33.9) |
| `E3_hr_synth` | 29.5/47.8/49.1 (31.0) | 22.7/38.6/37.5 (24.4) | 23.6/40.8/42.2 (25.8) | 25.2/38.2/40.2 (27.5) | 26.0/44.0/43.7 (26.7) |
| `E5a_mix_85hr_15lr` | 33.5/45.5/48.3 (35.7) | 26.3/39.4/38.0 (28.5) | 32.2/44.6/42.9 (34.8) | 35.2/41.5/43.7 (39.5) | 32.0/44.6/44.3 (33.6) |
| `E5b_mix_50hr_50lr` | 30.8/47.7/50.3 (32.0) | 28.7/45.5/44.5 (32.9) | 34.9/53.0/52.1 (37.5) | 33.7/43.3/46.8 (36.9) | 32.7/50.0/49.7 (33.8) |
| `E6a_hr_nativepx` | 34.8/59.1/59.7 (36.4) | 24.8/40.8/39.6 (26.6) | 21.3/40.9/41.7 (22.0) | 17.3/33.6/36.2 (20.1) | 26.8/48.2/47.8 (27.5) |
| `E6b_uniform_nativepx` | 29.0/53.4/54.6 (30.6) | 25.5/43.3/41.6 (29.9) | 29.3/47.6/46.5 (32.2) | 28.3/36.8/40.2 (33.3) | 28.7/48.5/48.2 (30.1) |
| `P2B_synth_noise` | 28.8/49.2/50.0 (30.1) | 23.3/40.2/38.3 (24.8) | 29.2/48.3/48.5 (30.2) | 28.3/40.3/43.6 (31.1) | 28.3/47.1/46.8 (28.8) |

### Table 2 — Localization (Class-Agnostic Box Recall / F1) vs Conditional 8-Class Accuracy (`IoU 0.30`)

| Arm ID | `B1` Agn R / ClsAcc | `B2` Agn R / ClsAcc | `B3` Agn R / ClsAcc | `B4` Agn R / ClsAcc | Key Failure Mode Observed (`B1−B4` MACRO drop in pp) |
|---|---|---|---|---|---|
| `E1_hr_only` | 78.9 / 76.5 | 56.0 / 71.5 | 60.3 / 72.3 | 53.4 / 66.4 | B4 MACRO 24.1; B1−B4 +12.0; lowest tank F1 7.5 |
| `E2_lr_only` | 58.7 / 77.1 | 56.7 / 75.6 | 76.7 / 78.2 | 63.2 / 74.1 | B4 MACRO 41.6; B1−B4 −14.9; lowest logistic F1 20.4 |
| `E4_uniform_real` | 72.9 / 77.0 | 56.9 / 73.4 | 72.6 / 73.2 | 61.4 / 71.5 | B4 MACRO 34.7; B1−B4 −0.3; lowest arty F1 9.6 |
| `E3_hr_synth` | 73.2 / 72.8 | 60.0 / 66.5 | 67.6 / 69.4 | 62.4 / 67.9 | B4 MACRO 29.9; B1−B4 +2.1; lowest arty F1 5.1 |
| `E5a_mix_85hr_15lr` | 75.2 / 71.2 | 53.7 / 66.4 | 62.5 / 65.3 | 48.7 / 74.5 | B4 MACRO 36.4; B1−B4 −0.8; lowest arty F1 3.7 |
| `E5b_mix_50hr_50lr` | 73.4 / 72.5 | 63.3 / 72.3 | 76.1 / 74.8 | 66.4 / 69.5 | B4 MACRO 35.9; B1−B4 −3.4; lowest arty F1 7.8 |
| `E6a_hr_nativepx` | 78.9 / 78.8 | 57.7 / 67.1 | 59.0 / 68.3 | 53.3 / 61.6 | B4 MACRO 19.2; B1−B4 +17.9; lowest tank F1 3.1 |
| `E6b_uniform_nativepx` | 72.3 / 77.1 | 57.5 / 71.0 | 63.9 / 71.0 | 54.6 / 65.4 | B4 MACRO 31.4; B1−B4 −0.6; lowest arty F1 4.7 |
| `P2B_synth_noise` | 70.2 / 73.1 | 56.8 / 68.8 | 68.8 / 74.3 | 58.1 / 76.7 | B4 MACRO 31.4; B1−B4 −0.5; lowest arty F1 1.7 |

### Table 3 — Per-Class GSD Sensitivity (`ValCal` F1 @ `IoU 0.30`; transition `B1→B4` unless marked `B3→B4`)

| Class | Test GT (`B1/B3/B4`) | `E1` HR-only `B1→B4` | `E4` Uniform `B1→B4` | `E2` LR-only `B3→B4` | `E5b` 50% mix `B1→B4` | Best `Test_All` F1 (arm) | Transfer / optical-floor reading |
|---|---|---:|---:|---:|---:|---|---|
| **vehicle** | 2757 / 2843 / 955 | 73.0→57.1 | 71.3→58.0 | 73.4→60.7 | 69.1→63.3 | 69.7 (`E5b`) | **Robust to 0.80 m**; still strongest large-object class at B4. |
| **camo** | 903 / 503 / 205 | 41.1→43.2 | 32.9→63.8 | 50.7→55.2 | 29.8→59.6 | 37.7 (`E5a`) | **Transfers well** to 0.60–0.80 m when train has real LR texture/context. |
| **smallvehicle** | 1599 / 1236 / 367 | 77.4→35.2 | 73.4→46.2 | 67.8→51.8 | 75.4→53.2 | 68.3 (`E5b`) | Good to ~0.55–0.60 m; **clear drop at B4** (-20–40 pts from B1), best preserved by LR/mix training. |
| **tank** | 183 / 612 / 82 | 5.5→0.0 | 3.5→51.0 | 40.7→39.4 | 17.8→29.3 | 36.3 (`E2`) | **Needs real LR examples**; HR-only/synthetic fails at B4; B2/B4 values unstable (few unique LR tank scenes). |
| **artillery** | 64 / 175 / 43 | 19.2→0.0 | 29.6→3.4 | 40.2→59.3 | 7.1→20.1 | 30.3 (`E2`) | **Needs LR real data**, tiny n; unreliable above ~0.50 m for generalist models. |
| **missile** | 359 / 176 / 93 | 26.3→40.0 | 29.3→19.1 | 15.4→30.6 | 24.5→31.7 | 30.3 (`E5a`) | High GSD/arm variance (small n); LR-mixed models better at B4. |
| **radar** | 221 / 137 / 67 | 30.9→11.0 | 16.5→23.7 | 36.6→20.5 | 20.6→21.7 | 30.9 (`E1`) | Weak everywhere (~20–31 F1); **B4 drop / optical cliff** for small radar objects. |
| **logistic** | 402 / 518 / 73 | 15.8→6.5 | 18.9→12.3 | 28.1→15.6 | 15.6→8.4 | 20.4 (`E2`) | Weakest consistent class at all GSDs, worst at B4; needs contextual cues + LR data. |

- Per-arm per-class matrices (all 8 Phase-1 arms + `P2B_synth_noise` × 6 slices) are in [per_class_transfer_ai.md](per_class_transfer_ai.md) and compact JSON `summary_metrics_ai.json`.
- Rare-class singletons make B4 `arty`/`missile`/`radar` arm rankings noisy; treat absolute B4 F1 for classes with <100 GT as ±10 pts uncertainty.

### Phase-2 Disambiguation Runs Triggered (Per [agent_runbook_ai.md §6](agent_runbook_ai.md))

**Branch diagnosis from Tables 1–2 (all numbers are `IoU 0.30 ValCal`):**

- **Case 1A TRIGGERED** — `E3_hr_synth` trails `E4_uniform_real` by **7.2 MACRO / 6.8 wMICRO** on `B3` and **4.8 / 0.5** on `B4`; it also trails on `B1` (−2.4 / −4.6) and `B2` (−5.0 / −5.8). `E3` is not within `<2.0` of `E4`, so Case 1B is **not** triggered.
- **Case 2A TRIGGERED** — `E4_uniform_real` loses **9.6 MACRO** to `E2_lr_only` on `B3` (and loses 1.7 MACRO to `E1_hr_only` on `B1`, just under the 2.0 cut).
- **Case 3A NOT triggered** — no arm has agnostic recall drop `<6` pts together with 8-class MACRO drop `>12` pts (`E4` recall 72.9→61.4 = −11.5, MACRO 34.4→34.7 ≈ flat; `E6b` −17.7 / −0.6; `E1` −25.6 / −12.0). **P2G was still run as a zero-training supplementary check** because the analyst question asks for GSD operating cutoffs.
- **P2C condition NOT met** — `(E4 − E3)` summed per-class F1 gain on `B3+B4` is **18.0%** driven by `tank+arty` (B3 12.3%, B4 26.6%), far below the 60% trigger; `camo` (+25.1 B3, +41.7 B4), `logistic` (+15.8/+4.4), and `radar` (+6.3/+3.9) dominate the gap. **P2C was not run.**
- **Executed:** `P2A` (E1/E3), `P2B` (synthetic noise/radiometry-matched HR, 1 training run), `P2F` (metadata-GSD specialist router), plus zero-training supplementary `P2E` (physics/quality ceiling) and `P2G` (fine-GSD coarse-taxonomy). `P2D` (Case 1B) not triggered.

#### P2A — GSD-conditioned 2-bin threshold calibration (zero-training; `E1`, `E3`)

| Arm | Slice | Baseline ValCal (`MACRO / wMICRO`) | 2-bin GSD thresholds (`HR <0.45` / `LR ≥0.45`) | ΔMACRO | ΔwMICRO |
|---|---|---|---:|---:|
| `E1` | `Test_All` | 31.3 / 52.3 | 30.9 / 51.8 | −0.4 | −0.5 |
| `E1` | `Test_B3` | 28.2 / 49.3 | 28.1 / 49.5 | −0.1 | +0.2 |
| `E1` | `Test_B4` | 24.1 / 41.5 | 25.7 / 41.6 | +1.5 | +0.1 |
| `E3` | `Test_All` | 29.3 / 46.6 | 29.4 / 47.3 | +0.1 | +0.7 |
| `E3` | `Test_B3` | 27.3 / 43.9 | 27.6 / 46.6 | +0.3 | +2.6 |
| `E3` | `Test_B4` | 29.9 / 42.1 | 30.5 / 43.7 | +0.5 | +1.5 |

- Oracle−ValCal gaps on B4 were 3.5 (`E1`) and 4.1 (`E3`) F1, and 2.2 on B3 for `E3`, so calibration headroom exists. But fitting two GSD bins on the 40-scene Val split recovers **≤1.5 MACRO on B4** and **≤0.1 on Test_All**; on B3 `E3` it gains +0.3 MACRO/+2.6 wMICRO.
- **Conclusion:** lower confidence scores on blurry objects are **not** the main cause of the E3–E4 gap. A single global ValCal threshold per class is sufficient; GSD-binned thresholds are not worth the extra complexity. Reports: `reports/P2A_{E1_hr_only,E3_hr_synth}_threshold_calib.{json,md}`.

#### P2B — Synthetic radiometry/noise-matched HR training (`P2B_synth_noise`)

- Rebuilt the 240 `E1` scenes × 3 E3 optical views (720 entries, 18,330 tiles) with B3-train luminance P10/P50/P90 matching (`p10=0`, `p50=76`, `p90=173`), Gaussian shot noise `σ~U(2,6)` uint8, and JPEG `Q∈[75,90]`, then trained one equal-budget `yolov8m-obb.pt` arm (60 epochs, 4,500 tiles/epoch, `0.30 m` grid; best checkpoint Val MACRO 34.7 vs last 31.5; train 14:45→16:16 IST, eval done 16:33 IST).
- **Results (IoU 0.30 ValCal MACRO / wMICRO; E4=uniform real, E3=unmatched synthetic):**

| Slice | `E3` | `P2B` | Δ `P2B−E3` | `E4` | Δ `P2B−E4` | % of E3→E4 MACRO gap closed |
|---|---|---|---|---|---|---|
| `Test_B1` | 32.0 / 49.8 | 30.9 / 50.7 | −1.1 / +0.9 | 34.4 / 54.4 | −3.5 / −3.7 | −46% |
| `Test_B2` | 25.2 / 40.6 | 25.1 / 41.8 | −0.1 / +1.2 | 30.2 / 46.4 | −5.1 / −4.6 | −2% |
| `Test_B3` | 27.3 / 43.9 | 32.6 / 51.4 | **+5.3 / +7.5** | 34.5 / 50.7 | −1.9 / **+0.7** | **73%** |
| `Test_B4` | 29.9 / 42.1 | 31.4 / 43.6 | +1.5 / +1.5 | 34.7 / 42.6 | −3.3 / **+1.0** | 32% |
| `Test_All` | 29.3 / 46.6 | 30.9 / 49.4 | **+1.6 / +2.8** | 34.0 / 50.8 | −3.1 / −1.4 | 35% |
| `Test_SiteDisjoint` | 28.4 / 46.2 | 30.7 / 48.3 | +2.3 / +2.1 | 33.3 / 51.1 | −2.6 / −2.8 | 47% |

- `P2B` raw MICRO F1: B1 51.7, B2 39.9, B3 51.6, B4 47.1, All 49.1; B4 agnostic recall 58.1% / cond class acc 76.7% (vs E4 61.4 / 71.5). On B4, camo rises 22.1→50.2 and missile 36.7→45.3, while tank 34.4→24.9 and smallvehicle 47.6→40.7; E4 still has B4 camo 63.8 and tank 51.0.
- **Interpretation:** sensor radiometry/noise/JPEG matching explains a **substantial part** of the synthetic→real gap on LR (`B3` MACRO gap closed 73%, `P2B` wMICRO now exceeds `E4` on B3/B4), but **`P2B ≠ E4`**: `P2B` still trails `E4` by 3.1 MACRO on `Test_All`, 3.3 on `B4`, and degrades `B1` slightly (30.9 vs 32.0) because B3 radiometry matching hurts clean HR. Real LR annotations contribute additional scene/class diversity and fine-class calibration that synthetic augmentation does not replace.
- Reports: `reports/P2B_synth_noise_eval.json`, `reports/P2B_synth_noise_detailed.md`, `reports/P2B_synth_noise_thr.json`, `reports/P2B_synth_noise_train_dist.json`.

#### P2F — Metadata-GSD routed specialists (`E1` for `gsd < cutoff`, `E2` for `gsd ≥ cutoff`; zero-training)

| Cutoff (m) | `Test_All` MACRO / wMICRO / MICRO | `Test_B2` MACRO / wMICRO | `Test_SiteDisjoint` MACRO / wMICRO |
|---|---|---|---|
| 0.40 | 41.2 / 56.9 / 56.6 | 34.4 / 50.9 | 42.6 / 57.1 |
| **0.45** | **41.3 / 57.0 / 56.7** | **35.2 / 51.4** | **42.8 / 57.2** |
| 0.50 | 40.7 / 56.4 / 56.1 | 30.7 / 46.7 | 41.5 / 56.1 |
| 0.55 | 35.9 / 55.0 / 54.7 | 30.7 / 46.7 | 35.5 / 54.4 |

- At the best cutoff `0.45 m`: `B1` uses `E1` (36.1/57.5), `B2` is split (35.2/51.4, better than either arm alone), `B3`/`B4` use `E2` (44.1/60.0, 41.6/50.2).
- **Conclusion:** metadata GSD routing adds **+7.3 MACRO over `E4`** (34.0), **+6.5 over `E5b`** (34.8), and **+4.1 over `E2`** (37.2) at **1× inference cost** (one specialist model per scene, selected by the always-known `gsd` metadata). Reports: `reports/P2F_routed.{json,md}`.

#### P2E — Physics / quality ceiling audit (zero-training supplementary)

| Arm | Bucket | Quality 01 recall | Quality 02/03 recall | Short-side `<2.2 m` recall | Overall agnostic recall |
|---|---|---:|---:|---:|---:|
| `E4_uniform_real` | `Test_B3` | 60.7% | 26.6% | 41.2% | 72.6% |
| `E4_uniform_real` | `Test_B4` | 51.7% | 29.0% | 31.3% | 61.4% |
| `E5b_mix_50hr_50lr` | `Test_B3` | 64.0% | 32.1% | 53.1% | 76.1% |
| `E5b_mix_50hr_50lr` | `Test_B4` | 54.1% | 38.5% | 51.3% | 66.4% |
| `E2_lr_only` | `Test_B4` | 53.9% | 35.3% | 40.0% | 63.2% |
| `E3_hr_synth` | `Test_B4` | 49.5% | 35.3% | 31.3% | 62.4% |

- Quality-01 scenes have **1.8–2.3×** higher recall than Quality 02/03 scenes at B3/B4 for uniform/mixed arms. Objects with short side `<2.2 m` lose ~20–30 recall points at B4; at 0.70 m optical GSD a 2.2 m short side is only ~3 optical pixels.
- **Conclusion:** the B4 ceiling is physical/radiometric, not only model capacity or threshold calibration. Quality-02/03 and small-short-side objects should be flagged/queued for human review. Full strata: `reports/P2E_physics_ceiling.{json,md}`.

#### P2G — Fine-GSD coarse taxonomy & Top-2 class recall (zero-training supplementary)

| Fine GSD bin | Scenes / GT | `E4` 8-cls MACRO | `E4` Collapsed MACRO | `E4` Top-1 / Top-2 recall | `E2` 8-cls MACRO | `E2` Collapsed MACRO | `E5b` 8-cls MACRO |
|---|---:|---:|---:|---|---:|---:|---:|
| 0.30–0.35 | 28 / 3576 | 37.7 | 53.3 | 61.9 / 63.8 | 28.4 | 41.6 | 34.9 |
| 0.50–0.55 | 34 / 3808 | 30.8 | 42.5 | 50.3 / 53.8 | 41.5 | 48.9 | 34.4 |
| 0.55–0.60 | 46 / 2392 | 37.1 | 51.6 | 58.2 / 61.2 | 42.6 | 57.0 | 39.0 |
| 0.60–0.65 | 15 / 817 | 28.5 | 47.5 | 40.8 / 43.9 | 35.6 | 54.7 | 32.2 |
| 0.65–0.70 | 2 / 190 | 42.7 | 52.0 | 42.6 / 42.6 | 29.3 | 40.6 | 32.7 |
| 0.70–0.75 | 8 / 550 | 38.5 | 38.7 | 50.9 / 53.5 | 34.4 | 41.5 | 38.5 |
| 0.75–0.80 | 9 / 328 | 22.1 | 31.1 | 41.5 / 43.0 | 29.0 | 35.3 | 28.0 |

- High-GSD bins contain only 2–15 scenes each, so no sharp single cutoff `g*` is statistically identifiable; B4 performance is noisy by scene composition.
- Collapsing to 4 coarse groups lifts MACRO most at 0.60–0.65 m (`E4` 28.5→47.5, `E5b` 32.2→53.0); Top-2 recall only adds 1–5 pts over Top-1, i.e. raw second-class candidates rarely rescue a wrong label unless boxes are re-thresholded differently.
- **Recommendation:** above roughly **0.60 m optical GSD**, do not trust hard 8-class single-label decisions; use coarse groups (`vehicle/tank/logistic/arty`, `radar/missile`, `smallvehicle`, `camo`) plus human/top-2 review. Reports: `reports/P2G_<arm>_coarse.{json,md}`.

---

## Supporting evidence

- Runbook & Phase-2 decision tree: [agent_runbook_ai.md](agent_runbook_ai.md)
- Frozen split & arm manifest: `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/config/split_0p30_0p80.json`
- Phase-1 queue table: `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/config/queue_phase1.tsv`
- Per-arm detailed JSON/MD reports: `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/reports/`
- Phase-2 reports: `reports/P2A_{E1_hr_only,E3_hr_synth}_threshold_calib.{json,md}`, `reports/P2B_synth_noise_eval.json`, `reports/P2F_routed.{json,md}`, `reports/P2E_physics_ceiling.{json,md}`, `reports/P2G_<arm>_coarse.{json,md}`
- Pipeline & Phase-2 code: `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/code/` (commits `fb9ee36`, `485da3b`, `6b198f4`, final commit for `update_record.py`/Phase-2 write-back)
- Compact per-arm JSON: [summary_metrics_ai.json](summary_metrics_ai.json); per-class matrices: [per_class_transfer_ai.md](per_class_transfer_ai.md)
- Daily log: [2026-12-29_ai.md](../../daily/2026-12-29_ai.md)

---

## Conclusions and Analyst Guidance

### Headline answers

1. **Uniform GSD procurement vs HR-focused + synthetic degradation.**
   - **Neither extreme is sufficient alone.** HR-only (`E1`, 240 B1 scenes) is best on HR `B1` (36.1 MACRO / 57.5 wMICRO) but degrades sharply to `B3` 28.2/49.3 and `B4` 24.1/41.5 (B1→B4 MACRO −12.0, agnostic recall −25.6 pts). Uniform real (`E4`, 80 B1+70 B2+72 B3+18 B4) removes the GSD cliff (B1→B4 MACRO drop only 0.3: 34.4→34.7; wMICRO still falls 54.4→42.6) and gets `Test_All` 34.0/50.8, but is not best in any single bucket where a specialist exists (`E2` LR-only gets B3 44.1/60.0 and B4 41.6/50.2).
   - **Pure synthetic HR degradation is not equivalent to real LR.** `E3` (MTF blur/downsample only) reaches `Test_All` 29.3/46.6, trailing `E4` by 4.7/4.2 and by 7.2/6.8 on `B3`. Adding B3 luminance matching + Gaussian shot noise + JPEG (`P2B`) raises it to 30.9/49.4 — closing 73% of the B3 MACRO gap and beating `E4` wMICRO on B3 (+0.7) and B4 (+1.0) — but it still trails `E4` by 3.1 MACRO overall and 3.3 on B4. Radiometry/noise is a **partial** cause, not the whole gap; real LR annotations still add diversity and fine-class calibration.
   - **Best single generalist:** `E5b` (50% real LR mix: 120 B1 + 120 B3/B4) is the best balanced single model: `Test_All` 34.8/51.8 (raw 51.5), `B1` 32.5/49.1, `B3` 37.1/54.9, `B4` 35.9/44.9; vs uniform `E4` it gains +0.8 MACRO/+1.0 wMICRO overall, +2.6/+4.2 on B3, +1.2/+2.3 on B4, losing 1.9/5.3 on B1. `E5b` also has the best SiteDisjoint single-model result (34.7/51.4; `E4` 33.3/51.1).
   - **Best deployment accuracy — metadata GSD router:** `P2F` routes `<0.45 m → E1`, `≥0.45 m → E2` using metadata `gsd` (zero extra training/inference cost): `Test_All` **41.3/57.0** (raw 56.7), SiteDisjoint **42.8/57.2**, +7.3 MACRO over `E4` and +4.1 over `E2`. Cutoff 0.45 m is best (0.40→41.2, 0.50→40.7, 0.55→35.9).

2. **Minimum real-LR quota (equal 240-scene budget, `E1→E5a→E5b→E4`):**
   - 0% real LR + synthetic (`E3`): `Test_All` 29.3/46.6; B4 29.9/42.1.
   - **15% real LR** (`E5a`, 36/240 scenes from B3/B4): `Test_All` 33.7/46.0; B3 33.5/45.5, **B4 36.4** (already above `E4` B4 34.7) — but weak wMICRO/precision (46.0 vs 50.8) and agnostic recall at B3/B4 (62.5/48.7).
   - **50% real LR** (`E5b`, 120/240): `Test_All` **34.8/51.8**; B3 37.1/54.9, B4 35.9/44.9.
   - Uniform real (`E4`, 37.5% of scenes at B3/B4 plus 29% B2, 33% B1): `Test_All` 34.0/50.8.
   - **Recommendation:** treat **50% real-LR scenes as the robust minimum for a single all-GSD model** (or ≥15–25% only if B4 coverage is the sole priority and thresholds/recall are re-tuned). Pure HR + synthetic without real LR target data is not recommended for 0.50–0.80 m deployment.

3. **Physical `0.30 m/px` grid normalization vs native pixels.**
   - **Use the `0.30 m` grid for multi-GSD training/inference.** Uniform grid `E4` beats uniform native-px `E6b` on every bucket and overall MACRO: `Test_All` 34.0/50.8 vs 30.9/50.6; B1 34.4/54.4 vs 30.8/55.1; B3 34.5/50.7 vs 31.3/49.4; B4 34.7/42.6 vs 31.4/39.0.
   - Native px gives a small same-GSD HR gain (`E6a` B1 37.1/61.0 vs `E1` 36.1/57.5) but much worse cross-GSD transfer (`E6a` B3 23.5/43.3, B4 19.2/35.8 vs `E1` 28.2/49.3, 24.1/41.5). Native px is only defensible for a dedicated single-GSD model; it is not a substitute for grid normalization in a shared-GSD service.

4. **Per-class optical GSD operating floor (ValCal IoU 0.30, with real LR in training; see Table 3):**

| Class | Recommended operating guidance |
|---|---|
| `vehicle` | **Safe through 0.60–0.80 m** (B4 F1 58–63 with `E4`/`E2`/`E5b`/`P2B`). |
| `camo` | **Safe through 0.60–0.80 m** *if real LR texture is in training* (B4 50–66); HR-only drops to ~22–43. |
| `smallvehicle` | Good to **~0.55–0.60 m** (B1 73–77 → B4 30–53); flag/review above ~0.60 m. |
| `tank` | **Requires real LR examples** (HR-only/synthetic B4 0–34; `E4`/`E2` B4 39–51). Unstable across buckets; specialist/real-LR only. |
| `artillery` | Tiny n; **requires real LR** (`E2` B4 59.3, B3 40.2) but unreliable for generalist HR models (B4 3–20). Needs human check. |
| `missile` | Variable (B4 19–45); use real LR/mix + review; do not rely on HR-only at >0.55 m. |
| `radar` | Weak overall (All F1 23–31); **sharp drop by B4 (18–24 F1 / ~11 in HR-only)** → treat as unreliable above ~0.50 m. |
| `logistic` | Weak at all GSDs (All 15–20), **worst above 0.50 m (B4 7–16)** → optical cliff; review needed. |

- **Physics/quality guardrails (`P2E`/`P2G`):** Quality 02/03 scenes have 1.8–2.3× lower recall than Quality 01 at B3/B4 (e.g. `E4` B4 29.0% vs 51.7%); objects with short side `<2.2 m` lose ~20–30 recall pts at B4 (~3 optical pixels at 0.70 m). Above **~0.60 m optical GSD**, do not trust hard 8-class single-label output: collapse to coarse groups (`{vehicle,tank,logistic,arty}`, `{radar,missile}`, `{smallvehicle}`, `{camo}`) and route to human/top-2 review. GSD-binned confidence thresholds (`P2A`) are not worthwhile (≤1.5 MACRO gain on B4).
- **Detection vs classification:** at B4 `E4` still localizes 61.4% agnostically (conditional class acc 71.5%, 8-class MACRO 34.7); errors above 0.50 m are increasingly **classification** failures among rare/small classes, not only missed boxes.

### Executive Guidance Box for Analysts

- **Procurement:** Do **not** rely on a uniform-HR collection alone for a service spanning 0.30–0.80 m. Either collect real LR scenes across the served GSD range (minimum **~50% real-LR training mix** for a balanced single model; ≥15–25% if only B4 recall matters and you accept lower precision/wMICRO) or maintain **two metadata-GSD-gated checkpoints** (split at **0.45 m**: HR model for `<0.45`, LR model for `≥0.45`), which gives the best accuracy (`Test_All` 41.3 MACRO / 57.0 wMICRO).
- **Synthetic augmentation:** MTF/downsample simulation is useful only as a **complement**; add luminance/contrast matching + shot noise + JPEG matching (`P2B`) and still keep real LR examples. Never rely on HR-only synthetic data for 0.50–0.80 m deployment.
- **Preprocessing:** Train/deploy on the **0.30 m/px physical grid** for multi-GSD service. Use native pixels only for a single-GSD model.
- **Operating floor:** `vehicle`/`camo` up to **0.60–0.80 m** with real LR training; `smallvehicle` **≤~0.60 m**; `radar`/`logistic`/`artillery` **≤~0.50–0.55 m** and/or human review; `tank`/`missile`/`arty` need real LR examples and review. Above **~0.60 m GSD**, route to coarse taxonomy/top-2 + human QA; flag Quality 02/03 scenes and objects with short side `<2.2 m`.
- **Caveats:** equal-budget 240-scene arms with 4,500 tiles/epoch deliberately cap absolute metrics (not comparable to the large-data reference). `B4` has only 34 test scenes (1,885 GT) and rare classes have 43–93 GT; B4 arm differences for `arty`/`missile`/`radar` carry ±10 F1 uncertainty. Site overlap was allowed by design; `Test_SiteDisjoint` (134 scenes) closely tracks `Test_All` for every arm, so conclusions are not driven by site leakage.
