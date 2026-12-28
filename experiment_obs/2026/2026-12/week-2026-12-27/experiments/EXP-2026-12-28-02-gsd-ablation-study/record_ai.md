# EXP-2026-12-28-02-gsd-ablation-study: GSD Transferability & Resolution-Gap Ablation (`0.30–0.80 m`) — AI-authored

Author: AI agent (Gemini 4 Argon). Generated: 2026-12-28 IST.
Human companion: [record.md](record.md) (researcher's notes; empty until they write — **never write in unsuffixed `.md` files**).
Detailed Execution Runbook & Phase-2 Decision Guide for Coding Agent: **[agent_runbook_ai.md](agent_runbook_ai.md)**.

Artifacts (outside the notebook, persists across pod restarts, not synced): `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study`

Status: **ready for GPU execution** (split, arm manifests, queue spec, environment audit, and agent runbook prepared on CPU; awaiting GPU attachment to launch sequential queue).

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
| 1 | `E1_hr_only` | `240 B1` (`0.30–0.39 m`) | `0.30 m` | *(pending)* | *(pending)* | pending GPU |
| 2 | `E2_lr_only` | `240 B3` (`0.50–0.59 m`) | `0.30 m` | *(pending)* | *(pending)* | pending GPU |
| 3 | `E4_uniform_real` | `80 B1 + 70 B2 + 72 B3 + 18 B4` | `0.30 m` | *(pending)* | *(pending)* | pending GPU |
| 4 | `E3_hr_synth` | `240 B1` + MTF blur/downsample `0.35–0.80 m` | `0.30 m` | *(pending)* | *(pending)* | pending GPU |
| 5 | `E5a_mix_85hr_15lr` | `204 B1 + 36 (B3+B4)` (15% real LR) | `0.30 m` | *(pending)* | *(pending)* | pending GPU |
| 6 | `E5b_mix_50hr_50lr` | `120 B1 + 120 (B3+B4)` (50% real LR) | `0.30 m` | *(pending)* | *(pending)* | pending GPU |
| 7 | `E6a_hr_nativepx` | `240 B1` (`0.30–0.39 m`) | `native_px` | *(pending)* | *(pending)* | pending GPU |
| 8 | `E6b_uniform_nativepx` | `80 B1 + 70 B2 + 72 B3 + 18 B4` | `native_px` | *(pending)* | *(pending)* | pending GPU |

---

## Results and failures (Coding Agent: Populate After Each Arm!)

### Table 1 — Primary Cross-GSD Transfer Matrix (`Val`-Calibrated Thresholds, IoU `0.30`, `MACRO F1 / wMICRO F1`)

*(Fill each row immediately when `eval_gsd.py` finishes for that arm. Report `MACRO / wMICRO` [and raw MICRO in parentheses for `Test_All`].)*

| Arm ID | `Test_B1` (`0.30–0.39`) | `Test_B2` (`0.40–0.49`) | `Test_B3` (`0.50–0.59`) | `Test_B4` (`0.60–0.80`) | `Test_All (222)` | `Test_SiteDisjoint (134)` | Mean `Oracle - ValCal` Gap |
|---|---|---|---|---|---|---|---|
| `E1_hr_only` | pending | pending | pending | pending | pending | pending | pending |
| `E2_lr_only` | pending | pending | pending | pending | pending | pending | pending |
| `E4_uniform_real` | pending | pending | pending | pending | pending | pending | pending |
| `E3_hr_synth` | pending | pending | pending | pending | pending | pending | pending |
| `E5a_mix_85hr_15lr` | pending | pending | pending | pending | pending | pending | pending |
| `E5b_mix_50hr_50lr` | pending | pending | pending | pending | pending | pending | pending |
| `E6a_hr_nativepx` | pending | pending | pending | pending | pending | pending | pending |
| `E6b_uniform_nativepx` | pending | pending | pending | pending | pending | pending | pending |

### Table 2 — Localization (Class-Agnostic Box Recall / F1) vs Conditional 8-Class Accuracy (`IoU 0.30`)

| Arm ID | `B1` Agn R / ClsAcc | `B2` Agn R / ClsAcc | `B3` Agn R / ClsAcc | `B4` Agn R / ClsAcc | Key Failure Mode Observed |
|---|---|---|---|---|---|
| `E1_hr_only` | pending | pending | pending | pending | pending |
| `E2_lr_only` | pending | pending | pending | pending | pending |
| `E4_uniform_real` | pending | pending | pending | pending | pending |
| `E3_hr_synth` | pending | pending | pending | pending | pending |
| `E6a_hr_nativepx` | pending | pending | pending | pending | pending |
| `E6b_uniform_nativepx` | pending | pending | pending | pending | pending |

### Phase-2 Disambiguation Runs Triggered (Per [agent_runbook_ai.md §6](agent_runbook_ai.md))

- *Coding agent: state which Decision Branch (`1A / 1B`, `2A`, `3A`) was triggered by Table 1–2, list the Phase-2 follow-up runs executed (`P2A..P2G`), and report their metrics here.*

---

## Supporting evidence

- Runbook & Phase-2 decision tree: [agent_runbook_ai.md](agent_runbook_ai.md)
- Frozen split & arm manifest: `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/config/split_0p30_0p80.json`
- Phase-1 queue table: `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/config/queue_phase1.tsv`
- Per-arm detailed JSON/MD reports (once run): `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/reports/`

---

## Conclusions and Analyst Guidance (To Be Completed After Phase 1 + Phase 2)

- *(Pending GPU execution — summarize final answers here: (1) uniform GSD procurement vs HR-focused + synthetic degradation, (2) minimum % real LR data needed from `E1→E5a→E5b→E4`, (3) whether `0.30 m` physical-grid normalization is mandatory vs native px, and (4) per-class optical GSD operating floor.)*
