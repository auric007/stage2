# EXP-2026-12-28-02-gsd-ablation-study — Execution Runbook & Phase-2 Decision Guide for Coding Agent — AI-authored

Author: AI agent (Gemini 4 Argon). Generated: 2026-12-28 IST.
Human companion: [agent_runbook.md](agent_runbook.md) (empty researcher slot — **never write in unsuffixed `.md` files**).
Master experiment record (write your eval results here): [record_ai.md](record_ai.md).

---

## 0. Mission & Ground Rules (Read Before Running Anything)

1. **Research Goal:** Quantify how Ground Sample Distance (**GSD `0.30–0.80 m`**) affects stage-2 OBB detection & 8-class classification when train and test GSDs differ vs match, so we can give analysts clear guidance: **Do we need annotated imagery uniformly across all GSDs, or do models transfer across GSD (via `0.30 m` physical grid normalization + synthetic optical degradation)?**
2. **Scope & Locked Split (Already Built on `/sfs`):**
   - Images, metadata, `labels_delete`: `/sfs/data/up42_complete_prepared_2026-12-28/{high_res,low_res}/` (**READ-ONLY hard-linked bytes — NEVER edit any source file in place**).
   - Remapped `labels_simple` (D-20261228-01: MLRS+ballistic→`missile`, true SPA→`tank`, PC-05 stays `camo`, PC-11 structures→`structure` untrained): `/sfs/stage2/data/derived/up42c_remap_v1/{high_res,low_res}/labels_simple/`.
   - **8 Trained Classes (`nc=8`, alphabetical index order):**
     `0: arty, 1: camo, 2: logistic, 3: missile, 4: radar, 5: smallvehicle, 6: tank, 7: vehicle`
     *(Drop untrained `aerial`, `concealment`, `radome`, `structure` when building YOLO labels).*
   - **Locked GSD Split & Arm Manifest:** `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/config/split_0p30_0p80.json`
     - `965` labelled scenes in `[0.30, 0.80] m` (`13` out-of-range `<0.30` or `>0.80` + `5` XML-frame-mismatch scenes excluded).
     - Split directly by GSD buckets (geographic overlap allowed per researcher instruction; `overlaps_any_train_pool_site` is tagged on every scene so the scorer reports **both** `All Test (222)` and `Site-Disjoint Test (134)`):
       - `B1_0.30-0.39`: Train pool `260` · Val `13` · **Test `70`** (`6,491` GT objs)
       - `B2_0.40-0.49`: Train pool `72` · Val `8` · **Test `38`** (`3,527` GT objs)
       - `B3_0.50-0.59`: Train pool `353` · Val `15` · **Test `80`** (`6,202` GT objs)
       - `B4_0.60-0.80`: Train pool `18` · Val `4` · **Test `34`** (`1,885` GT objs)
       - Totals: **Train pool `703`** · **Val `40`** (leak-free checkpoint & threshold selection) · **Test `222`** (untouched evaluation).
   - **Queue Table:** `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/config/queue_phase1.tsv`.

---

## 1. Environment Check & Hardware Adaptation (Verified 2026-12-28)

### 1.1 Verified Environments on `/sfs`
- **Training, Tiling, Inference & Geometry Scoring:** `/sfs/envs/yolo_models/bin/python3`
  - Verified packages: `torch 2.4.0+cu124`, `ultralytics 8.4.41`, `rasterio 1.4.4`, `opencv-python (cv2)`, `shapely`, `numpy`, `scipy`, `PIL`. *(Note: **no `pandas`** in `yolo_models` — use stdlib `csv`/`json`)*.
- **Optional Plotting / DataFrame Aggregation:** `/sfs/envs/tide/bin/python3` (`pandas`, `matplotlib`, `shapely`).
- **Pretrained Base Weights (verified on disk):**
  - Phase-1 backbone: `/sfs/stage2/models/pretrained/yolov8m-obb.pt` (`53.3 MB`)
  - Phase-2 confirmation backbone: `/sfs/stage2/models/pretrained/yolo11l-obb.pt` (`53.1 MB`)
- **Disk:** `/sfs` has `~531 GB` free. **CRITICAL PERSISTENCE RULE:** Store **all** tiles, symlinks, logs, weights, and predictions under `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/`. **Never** store caches or weights in `/tmp` (container restarts wipe `/tmp`).

### 1.2 Mandatory Startup Check (Run Immediately After GPU Is Attached)
Export these environment variables in every shell / runner script (fixes the non-writable `/sfs/cache/ultralytics` warning):
```bash
export YOLO_CONFIG_DIR=/sfs/stage2/scratch/ultralytics_cfg
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
mkdir -p "$YOLO_CONFIG_DIR"
```
Then verify GPU, VRAM, RAM, and CPU cores:
```bash
nvidia-smi --query-gpu=name,memory.total --format=csv
/sfs/envs/yolo_models/bin/python3 -c "import torch; assert torch.cuda.is_available(), 'NO GPU!'; print(torch.cuda.get_device_name(0), torch.cuda.get_device_properties(0).total_memory//1024**2, 'MB')"
free -g
nproc
```
**Dynamic Hardware Parameters:**
- **`BATCH` & `LR0`:**
  - VRAM `>= 22000 MB` (V100-32GB / L4-24GB / A100): `BATCH=16`, `LR0=0.001`
  - VRAM `14000–21999 MB` (T4-16GB / V100-16GB): `BATCH=8`, `LR0=0.0005` (`lr0 = 0.001 * BATCH / 16`)
- **`CACHE`:** If `free -g` available RAM `>= 48 GB`, pass `cache="ram"` to Ultralytics (`4,500` tiles ≈ `14 GB` RAM, speeds epochs ~2.5×); otherwise pass `cache=False`.
- **`WORKERS`:** `min(12, max(4, nproc // 2))`.
- **V100 FP16 Rule:** Ultralytics default `amp=True` / `half=True` (fp16) works cleanly on V100/L4/A100. **Never** force `bf16` (V100 lacks native bf16 hardware kernels).

---

## 2. Mandatory Data-Hygiene & Point-2 Controls (Do Not Deviate)

Reference implementation for tiling/inference/scoring: `/sfs/stage2/artifacts/EXP-2026-11-23-01-lowres-poc-train/code/{prep.py, train_one.py, infer_test.py, score.py, score_agnostic.py}` — **adapt with the 4 critical corrections below**:

### Control 2A — Sensor-Aware RGB & `uint16` Normalization (`23` scenes are `uint16`!)
- `up42_complete` contains `8-band` (WV02/03/Legion), `4-band` (`PHR-1A/1B` order `R,G,B,NIR` vs `GE01` order `B,G,R,NIR`), `3-band`, and **`23 uint16` rasters** (heavily concentrated in `B4_0.60-0.80`).
- Always select `[R, G, B]` band indices from `metadata/<stem>.json` (`eo:bands` `common_name`/`name` matching `"red"`, `"green"`, `"blue"`, fallback `{8:[5,3,2], 4:[3,2,1], 3:[1,2,3]}`), then apply **per-channel 2–98% percentile linear stretch over valid (`max_band > 0`) pixels → `uint8`** identically for train, val, and test (`EXP-2026-11-23-01/code/prep.py::read_rgb`).

### Control 2B — Decouple Physical Pixel Spacing (`pixel_m`) from Optical GSD (`gsd_m`)
- **Why this matters:** `42` scenes in `[0.30, 0.80]` (`31` of them in `B4`, notably Pléiades `gsd_m = 0.78–0.80 m` delivered on an orthorectified `pixel_m = 0.50 m` grid) have `pixel_m != gsd_m`. Scaling by `gsd_m / 0.30` would blow up objects by `1.6×`!
- **Exact Rule (read `pixel_m` and `gsd_m` from `config/split_0p30_0p80.json`):**
  1. **`0.30 m` physical-grid arms (`E1..E5`) & `0.30 m` Val/Test tiles:**
     - Target physical dimensions: `W = round(W0 * pixel_m / 0.30)`, `H = round(H0 * pixel_m / 0.30)`.
     - **Label coordinate scale factor:** `f = W / W0` *(WARNING: `up42c_remap_v1` labels are all **1× native TIFF pixels** — **DO NOT** divide by `lab_scale = 2.0` as `lowres_poc` did!)*.
  2. **Synthetic Multi-GSD arm (`E3_hr_synth`):**
     - For each `E1` HR scene, generate **3 deterministic optical-GSD views** (`g_deg` drawn deterministically per scene from `0.35 m`, `U(0.45, 0.60) m`, and `U(0.60, 0.80) m`, clamped `>= gsd_m`):
       - Apply Gaussian MTF blur on the native uint8 image with `sigma_native_px = 0.42 * sqrt(max(0.0, (g_deg / pixel_m)**2 - 1.0))` (when `sigma > 0.25`),
       - Downsample with `cv2.INTER_AREA` to optical grid `(max(1, round(W0 * pixel_m / g_deg)), max(1, round(H0 * pixel_m / g_deg)))`,
       - Upsample with `cv2.INTER_LINEAR` to `(W, H)` (`0.30 m/px` grid).
     - Then sample the **exact same `4,500` tiles/epoch** from this 3-view tile pool (Control 2D) so `E3` takes the exact same number of gradient steps as `E1/E2/E4`!
  3. **Native-pixel arms (`E6a_hr_nativepx`, `E6b_uniform_nativepx`) & Native-px Val/Test tiles:**
     - No `0.30 m` resize (`W = W0, H = H0, f = 1.0`). Tile directly at `1024×1024` (stride `819`) in native TIFF pixels.

### Control 2C — Delete Regions & Shared Tile Caching
- **Train & Val tiles:** Black out `labels_delete/<stem>.txt` polygons (`im[mask > 0] = 0`) and drop GT objects whose polygon centroid falls inside any `Delete` polygon. Tile `1024×1024`, stride `819`, keep GT box if `intersection_area / box_area >= 0.40`. Keep background tiles (`valid_px >= 0.50`) up to `35%` of an arm's base tile pool.
- **Test tiles:** Build **once** and reuse across arms (`data/test_tiles_0p30m/` for `E1..E5` and `data/test_tiles_nativepx/` for `E6a..E6b`). Do **not** black out `Delete` regions in test images; drop predicted and GT boxes whose centroid falls inside `labels_delete` at scoring time (standard stage-2 protocol).
- **Build base train tiles once per representation:**
  - `data/pool_tiles_0p30m/` (all `703 train_pool + 40 val` scenes at `0.30 m/px` — ~9,500 JPEGs, ~2.5 GB),
  - `data/pool_tiles_e3_synth/` (the degraded views of the `240` `E1` scenes),
  - `data/pool_tiles_nativepx/` (`E6a ∪ E6b + 40 val` scenes in native px).
  Each arm `E*` simply creates its `data/<arm_id>/` folder via **symlinks** into the shared tile pool!

### Control 2D — Class-Imbalance & Gradient-Step Equalization Across Arms
- `B1` (`0.30–0.39 m`) has `5×` fewer tanks and `3×` fewer arty than `B3` (`0.50–0.59 m`), while `B3` has `2.2×` fewer missiles.
- **Training Fix (Matched `4,500`-Tile RFS Epoch Quota):**
  1. For a given arm's base tile set `T_arm = T_obj + T_bg` (with `|T_bg| = round(|T_obj| * 0.35 / 0.65)`), compute tile-level class frequency `f_c = (# tiles in T_arm containing class c) / |T_arm|`.
  2. Compute repeat weight `r_c = max(1.0, sqrt(0.15 / max(f_c, 1e-4)))`; each tile gets weight `w_t = max_{c in t} r_c` (`1.0` for background tiles).
  3. Normalize `w_t` so `sum_t w_t = 4500`, and assign integer symlink counts `k_t >= 0` via deterministic low-variance rounding (`seed=0`) so **every arm `E1..E6` has `4,500 ± 5` training tiles per epoch**!
  4. Record each arm's per-class effective instance exposure per epoch in `artifacts/EXP-2026-12-28-02-gsd-ablation-study/reports/<arm_id>_train_dist.json`.
- **Evaluation Fix (Prior-Normalized `wMICRO` + `MACRO`):**
  - Always report **`MACRO F1`** (equal `1/8` weight per class) and **`wMICRO F1`** (prior-normalized MICRO using `global_class_prior` from `config/split_0p30_0p80.json`: for each bucket `Bk` and class `c` with `N_{Bk,c} > 0`, weight `alpha_{Bk,c} = (global_prior[c] * N_Bk_total) / N_{Bk,c}`, then compute precision/recall/F1 from `sum_c alpha_{Bk,c} * TP_c`, `sum_c alpha_{Bk,c} * FP_c`, `sum_c alpha_{Bk,c} * FN_c`). This removes cross-bucket class-proportion skew completely!

---

## 3. Phase-1 Experiment Queue (`config/queue_phase1.tsv`), Fixed Recipe & Expectations

### 3.1 Fixed Training & Inference Recipe (Identical Across All 8 Arms)
- **Backbone:** `/sfs/stage2/models/pretrained/yolov8m-obb.pt`
- **Hyper-parameters (`train_one.py`):** `epochs=60, patience=25, imgsz=1024, batch=BATCH, lr0=0.001*BATCH/16, lrf=0.01, optimizer="AdamW", momentum=0.937, weight_decay=0.0005, warmup_epochs=3.0, degrees=180, scale=0.3, flipud=0.5, fliplr=0.5, mosaic=1.0, mixup=0.1, copy_paste=0.1, cls=0.5, hsv_h=0.015, hsv_s=0.7, hsv_v=0.4, seed=0, val=True, save=True, plots=False`.
- **`val` split in `data.yaml`:** Always the **same 40-scene `Val` tile set** (`0.30 m` val tiles for `E1..E5`; native-px val tiles for `E6a..E6b`).
- **Checkpoint Selection Guard (Prevents Early-Epoch Val Bug):**
  - Ultralytics selects `best.pt` via internal mAP50-95 approximation. After training finishes, run fast single-scale (`1024, flip=none`) inference on the **40 `Val` scenes** for **BOTH `best.pt` and `last.pt`**, score both with exact rotated-OBB `MACRO F1 @ IoU 0.30`, and designate the winner on `Val` as `selected.pt` (recording which checkpoint won!).
- **Test Inference (`selected.pt`):**
  - Standard 4-view TTA: `imgsz in {1024, 1536} × flip in {none, h}`, `conf=0.05, max_det=400, half=True`, per-tile per-class rotated-IoU `0.4` `noisyor` consensus, scene-level rotated-IoU `0.4` `max` dedup → save native-TIFF-pixel predictions to `preds/<arm_id>/labels_native/<stem>.txt` (`x1 y1 x2 y2 x3 y3 x4 y4 class score`).
  - Also run the same 4-view TTA on the **40 `Val` scenes** (`preds/<arm_id>_val/labels_native/`) so leak-free per-class thresholds `thr_val[c]` are calibrated under identical TTA!

### 3.2 Sequential Queue Order, Hypotheses & Sanity Gates

Run sequentially via a crash-resilient queue script (`artifacts/EXP-2026-12-28-02-gsd-ablation-study/code/run_queue.sh`, started with `setsid nohup bash .../run_queue.sh > .../logs/queue_runner.log 2>&1 &`, tracking `logs/{current,done,failed}.txt` and honoring `logs/STOP`):

| Order | Arm ID | Train Scenes (240) | Grid / Transform | Expected Outcome & Hypothesis | Mandatory Sanity Gate (Check After Run!) |
|--:|---|---|---|---|---|
| **1** | `E1_hr_only` | `240` `B1` (`0.30–0.39 m`) | `0.30 m/px`, no deg | Strong on `Test_B1`; quantifiable F1 drop across `B2 → B3 → B4` (especially on `tank/arty` and `0.60–0.80 m`). | **`Test_B1` MACRO F1 `≥ 45` (raw MICRO `≥ 56`)**. **IF `< 35`: STOP QUEUE IMMEDIATELY** — debug coordinate scaling `f = W/W0` or RGB channels before wasting GPU! |
| **2** | `E2_lr_only` | `240` `B3` (`0.50–0.59 m`) | `0.30 m/px`, no deg | Beats `E1` on `Test_B3` & `Test_B4`; tests upward transfer (`0.55 m → 0.35 m` on `Test_B1`). | `Test_B3` MACRO F1 `≥ 45`; `tank` & `arty` on `B3` substantially higher than `E1`. |
| **3** | `E4_uniform_real` | `80 B1 + 70 B2 + 72 B3 + 18 B4 = 240` | `0.30 m/px`, no deg | **Equal-budget Real Multi-GSD Oracle.** Should achieve best or near-best average MACRO/`wMICRO` across `B1..B4`. | No bucket `B1..B3` collapses (`> 3` pts worse than *both* `E1` and `E2` would indicate optimization issue). |
| **4** | `E3_hr_synth` | Same `240` `B1` as `E1` | `0.30 m/px` + MTF blur & area-downsample (`0.35–0.80 m`) | **Key Procurement Test:** Lifts `Test_B3` & `Test_B4` strongly over `E1`. Gap `(E4 - E3)` on `B3/B4` measures non-blur domain gap. | Must beat `E1` on `Test_B3` & `Test_B4` (if worse than `E1` even on `B3/B4`, verify `sigma_native_px` wasn't applied twice or over-blurred!). |
| **5** | `E5a_mix_85hr_15lr` | `204 B1 + 36 (B3+B4) = 240` | `0.30 m/px`, no deg | Tests whether **15% real LR** closes most of the `(E4 - E1)` LR deficit while keeping peak `B1` accuracy. | Smoothly interpolates between `E1` and `E4` on `Test_B3/B4`. |
| **6** | `E5b_mix_50hr_50lr` | `120 B1 + 120 (B3+B4) = 240` | `0.30 m/px`, no deg | Completes the `0% → 15% → 50% → Uniform → 100% LR` data-collection Pareto curve. | Monotonic or saturating LR gain vs `E1 → E5a → E5b`. |
| **7** | `E6a_hr_nativepx` | Same `240` `B1` as `E1` | **Native TIFF px** (`f=1.0`) | Drops **much faster** on `B3/B4` than `E1` because objects shrink `2×` in pixel width *in addition* to optical blur. | `Test_B1` close to `E1` (since `0.33 m ≈ 0.30 m`), `Test_B3/B4` noticeably below `E1`. |
| **8** | `E6b_uniform_nativepx` | Same `240` Uniform as `E4` | **Native TIFF px** (`f=1.0`) | Tests if multi-GSD training in native px learns scale invariance or still trails `0.30 m`-normalized `E4`. | Compare `(E4 - E6b)` per bucket to prove whether `0.30 m` physical-grid normalization is mandatory. |

---

## 4. How to Evaluate & Write Results Back (Documentation Contract)

### 4.1 Required Metrics Per Arm (`code/eval_gsd.py`)
Score `preds/<arm_id>/labels_native/` against `up42c_remap_v1` GT in native TIFF pixels (dropping GT and predicted boxes whose centroid is inside `labels_delete`) across **6 evaluation slices**:
- `Test_All (222)`, `Test_B1 (70, 0.30–0.39)`, `Test_B2 (38, 0.40–0.49)`, `Test_B3 (80, 0.50–0.59)`, `Test_B4 (34, 0.60–0.80)`, and `Test_SiteDisjoint (134, overlaps_any_train_pool_site == False)` (+ per-bucket site-disjoint sub-slices in JSON).

For every slice, compute at **IoU `0.30` (primary)** and **IoU `0.50`**:
1. **Leak-Free Val-Calibrated Operating Point (Primary):** Apply the 8 per-class confidence thresholds `thr_val[c]` that maximized per-class F1 on the **40 `Val` scenes**, then compute:
   - **`MACRO F1`**, **`wMICRO F1`** (global-prior normalized), **`raw MICRO P / R / F1`**, and per-class `P / R / F1 / TP / FP / FN`.
   - **Cross-Class Merged Product Output** (IoU `0.40`, priority `radar > missile > arty > logistic`, then score margin `score / thr_val[c]`).
2. **Oracle Per-Bucket Best-F1 Sweep (`0.05 → 0.95`):**
   - Best-F1 per class inside each bucket `Bk`, plus `Calibration Gap = Oracle_MACRO(Bk) - ValCal_MACRO(Bk)` (tells us immediately if GSD gap is just confidence-score drift!).
3. **Localization vs Classification Decomposition:**
   - **Class-Agnostic Box P / R / F1** (cross-class NMS `0.5`, any pred ↔ any trained-8 GT at IoU `0.30`).
   - **Conditional Classification Accuracy:** among GT boxes localized by a prediction (`IoU >= 0.30`), fraction assigned the true class (`TP_class / TP_matched_box`), plus an `8×8 + missed + bg_fp` confusion matrix per bucket!
4. **Human/Physics Ceiling Slice (on `B3` & `B4` using `labels_detailed`):**
   - Recall stratified by `Quality` (`01` clear vs `02/03` degraded) and `SOC` (`Pixels` vs `Site / Third_Party` for `radar/missile`).

### 4.2 Where to Save Artifacts vs Where to Write Notebook Docs
1. **Large / Machine Outputs → Stay in `/sfs/stage2/artifacts/EXP-2026-12-28-02-gsd-ablation-study/` (NOT synced to GitHub):**
   - `runs/<arm_id>/weights/{best.pt, last.pt}` + `results.csv`
   - `preds/<arm_id>/labels_native/*.txt` and `preds/raw/*.npz`
   - `reports/<arm_id>_eval.json` and `reports/<arm_id>_detailed.md`
   - `logs/<arm_id>_{train,infer,eval}.log`
2. **Notebook Results & Narrative → Write ONLY to `_ai` files in `experiment_obs/` (Synced to GitHub every 30 s):**
   - **Master Experiment Record:** `experiment_obs/2026/2026-12/week-2026-12-27/experiments/EXP-2026-12-28-02-gsd-ablation-study/record_ai.md`
     - **Update incrementally after EACH arm completes!** Fill in that arm's row in the Master Summary Tables in `record_ai.md`, record start/end IST timestamps, GPU model, `selected.pt` (`best` vs `last`), and 2–3 concise observed findings.
   - **Small Structured Summary Evidence (beside `record_ai.md`):**
     - Write `summary_metrics_ai.json` (`< 200 KB`, headline cross-arm × bucket table) and `per_class_transfer_ai.md` (8-class × 4-bucket F1 matrix across arms). **Rule:** Whenever creating a new `foo_ai.ext` file inside `experiment_obs/`, also `touch foo.ext` (empty 0-byte human slot) if absent!
   - **Daily Progress Log:**
     - Append start, milestones (e.g. `E1–E4` done), any failures, and final completion to `experiment_obs/2026/2026-12/week-2026-12-27/daily/YYYY-MM-DD_ai.md` (using the actual Asia/Kolkata date; if a new date/week starts, create the empty `YYYY-MM-DD.md` companion first and reuse task ID `TASK-20261228-02-gsd-ablation`).
   - **Git & Sync Verification:**
     - Commit your code scripts in `/sfs/stage2` root repo with explicit paths only:
       `git -C /sfs/stage2 add artifacts/EXP-2026-12-28-02-gsd-ablation-study/code/*.py artifacts/EXP-2026-12-28-02-gsd-ablation-study/code/*.sh artifacts/EXP-2026-12-28-02-gsd-ablation-study/config/*.tsv && git -C /sfs/stage2 commit -m "EXP-2026-12-28-02: ..."`
       *(Never stage `experiment_obs/`, `.pt`, `preds/`, `runs/`, or unrelated dirty files in the root repo!)*
     - Verify notebook GitHub sync with: `bash /sfs/stage2/scripts/experiment_sync_service.sh status`.

---

## 5. Runtime Troubleshooting ("If Something Fails or Looks Wrong")

- **Problem A — `E1_hr_only` Sanity Gate Fails (`Test_B1` MACRO F1 `< 35`):**
  1. Check `reports/E1_hr_only_train_dist.json`: are all 8 classes non-zero?
  2. Plot 5 train tiles with YOLO OBB polygons overlaid (`code/qa_overlay.py` → save to `artifacts/.../reports/qa_e1.jpg`): verify boxes sit tightly on vehicles (not shifted/scaled by `2×` and not inverted by RGB/BGR or `x/y` swap).
  3. Check `train.log` for NaN box/cls loss: if NaN occurred in fp16, rerun with `LR0` halved (`0.0005`).
- **Problem B — CUDA Out of Memory (during `train` or `1536` TTA `infer`):**
  - Training: halve `BATCH` (`16 → 8`) and halve `LR0` (`0.001 → 0.0005`); keep `imgsz=1024`.
  - Inference at `1536`: reduce predict minibatch slice from `16` tiles to `4` tiles (`infer_test.py` line 64).
- **Problem C — Pod Restart / Preemption Mid-Queue:**
  - If `runs/<arm_id>/weights/last.pt` exists and `runs/<arm_id>/DONE` does NOT exist, resume cleanly via `YOLO(last_pt).train(resume=True)`, then touch `DONE` and proceed to `Val` selection + `Test` TTA.
- **Problem D — `Val` Thresholds Give Zero Predictions for a Rare Class (`arty` or `radar`):**
  - Because `Val` has 40 scenes, a rare class could peak at an extreme confidence (e.g. `0.92`). Clamp `thr_val[c]` to `[0.10, 0.85]` when transferring thresholds from `Val` to `Test`, and always inspect `Calibration Gap = Oracle_MACRO - ValCal_MACRO`!

---

## 6. Phase-2 Decision Tree: What Experiments to Run NEXT After Phase 1 Finishes

Once all 8 Phase-1 arms (`E1..E6b`) are scored and tabulated in `record_ai.md`, **do NOT stop at raw numbers** — diagnose which regime the results landed in and run the matching **Phase-2 Disambiguation Experiment(s)** below to clear any remaining ambiguity for the researcher:

### Decision Check 1 — Compare `E3_hr_synth` vs `E4_uniform_real` on `Test_B3 (0.50–0.59)` & `Test_B4 (0.60–0.80)`

- **CASE 1A: `E3_hr_synth` trails `E4_uniform_real` by `≥ 2.5` MACRO (or `wMICRO`) F1 on `B3/B4`**
  *(Meaning: blurring & downsampling HR images did NOT fully reproduce real LR performance. Why? Three competing causes must be separated!)*
  1. **Run `P2A_gsd_threshold_calib` (Zero-training, ~5 min):**
     - Check `Oracle_MACRO - ValCal_MACRO` on `B3` and `B4` for `E1` and `E3`. If `≥ 2.0` F1 points, fit **2-bin GSD-conditioned thresholds** on `Val` (`thr_HR` on `Val < 0.45 m`, `thr_LR` on `Val ≥ 0.45 m`) and re-score `Test`. *Clears confusion:* Was the drop merely lower confidence scores on blurry objects rather than missed features?
  2. **Run `P2B_synth_radiometry_noise` (1 training run, `240` `E1` scenes, ~2 h):**
     - Real LR (`WV02 / PHR`) differs from HR (`WV03`) not just in optical blur, but in **contrast compression, sensor shot noise, and JPEG/wavelet artifacts**. Add luminance P10/P50/P90 matching to the `Train_B3` distribution + mild Gaussian shot noise (`sigma ~ U(2, 6)` uint8) + JPEG Q75–90 compression *after* MTF area-downsampling in `E3`.
     - *Clears confusion:* If `P2B ≈ E4`, synthetic augmentation just needed sensor-noise/contrast matching (analysts still don't need heavy LR annotation!).
  3. **Run `P2C_targeted_rare_lr_boost` (1 training run, ~2 h — run if `(E4 - E3)` on `B3/B4` is `>60%` driven by `tank` + `arty`):**
     - Remember `E1/E3` only had `245` unique HR tanks and `180` HR arty (repeated via RFS), whereas `Train_B3` has rich unique tank/arty variety! Replace `36` vehicle-only HR scenes in `E3` with the **`36` most `tank/arty`-rich real LR scenes** (keeping total `240` scenes).
     - *Clears confusion:* Distinguishes *"we need real LR pixels everywhere"* from *"HR merely lacked tank/arty object diversity — targeted rare-class LR collection is enough"*.

- **CASE 1B: `E3_hr_synth ≈ E4_uniform_real` (within `< 2.0` MACRO & `wMICRO` F1 across `B1..B4`)**
  *(Meaning: optical MTF blur + `0.30 m` physical-grid normalization makes HR data transfer cleanly across `0.30–0.80 m`!)*
  1. **Run `P2D_arch_and_fullscale_confirm` (2 training runs with `yolo11l-obb.pt`, ~5 h total):**
     - Train `yolo11l-obb.pt` on `E3_hr_synth` (240 scenes) vs `E4_uniform_real` (240 scenes), plus one **Full-Pool `703`-scene model (`E_full_703`)** to verify the transfer conclusion holds on a larger capacity backbone and quantify how much total data volume (`703` vs `240`) lifts the `B4 (0.60–0.80 m)` ceiling.
  2. **Run `P2E_physics_ceiling_audit` (Zero-training analysis, ~10 min):**
     - Break down `E4` and `E_full_703` false negatives in `Test_B3` and `Test_B4` by `Quality (01 vs 02/03)`, `SOC (Pixels vs Site/Third_Party)`, and object short side in metres (`< 2.2 m`, `2.2–3.5 m`, `> 3.5 m`) to establish the hard physical resolution floor where pixels simply lack class information.

### Decision Check 2 — Compare Specialists (`E1` on `B1`, `E2` on `B3`) vs Generalist (`E4` on `B1` & `B3`)

- **CASE 2A: Generalist `E4` loses `≥ 2.0` MACRO F1 to `E1` on `Test_B1` OR loses `≥ 2.0` MACRO F1 to `E2` on `Test_B3` ("GSD Interference")**
  1. **Run `P2F_metadata_gsd_router` (Zero-training routing eval + 1 split-specialist test, ~15 min):**
     - In production UP42 imagery, **metadata `gsd` is always known at inference time**. Evaluate a zero-overhead **GSD-Routed System**: route scenes with `gsd < 0.45 m → E1_hr_only` (or an `<0.48 m` specialist) and scenes with `gsd ≥ 0.45 m → E2_lr_only` (or a `≥0.45 m` specialist).
     - *Clears confusion:* Proves whether analysts/deployment should maintain **two GSD-gated models (`HR < 0.45 m` and `LR ≥ 0.45 m`)** at `1×` inference cost instead of forcing one shared model across `0.30–0.80 m`.

### Decision Check 3 — Compare Class-Agnostic Box Recall vs 8-Class MACRO F1 Across `0.30 → 0.80 m`

- **CASE 3A: Agnostic Box Recall drops `< 6` pts from `B1` to `B4`, while 8-Class MACRO F1 drops `> 12` pts**
  1. **Run `P2G_coarse_taxonomy_cutoff` (Zero-training analysis, ~15 min):**
     - Re-score `Test` in fine `0.05 m` GSD bins (`0.30–0.35, ..., 0.70–0.80`) under a **3-tier super-class collapse** (`{smallvehicle}`, `{heavy_combat_or_support: vehicle+tank+logistic+arty}`, `{high_value_system: radar+missile}` + `{camo}`) and compute **Top-2 class recall** from raw pre-dedup class boxes.
     - *Clears confusion:* Identifies the exact GSD cutoff `g*` (e.g., `> 0.58 m`) above which analysts/downstream VLM stage should receive **coarse / top-2 candidate boxes** rather than hard single-class decisions.

---

## 7. Final Deliverables Checklist Before Concluding Your Session

Before declaring the study finished, verify every item below:
- [ ] All 8 Phase-1 arms (`E1..E6b`) + triggered Phase-2 follow-up runs completed and scored at IoU `0.30` & `0.50`.
- [ ] `record_ai.md` contains:
  1. **Master Cross-GSD Transfer Table** (`Arm × {Test_B1, Test_B2, Test_B3, Test_B4, Test_All, Test_SiteDisjoint}` for both `Val-Calibrated` and `Oracle` MACRO / `wMICRO` / raw MICRO F1),
  2. **Localization (Agnostic F1/Recall) vs Conditional Classification Accuracy Table** across `B1..B4`,
  3. **Per-Class GSD Sensitivity Table** (which classes transfer to `0.60–0.80 m` vs which hit an optical cliff),
  4. **Phase-2 Disambiguation Findings**, and
  5. **Executive Guidance Box for Analysts** (clear bulleted answer: uniform collection vs HR-focused + % minimum real-LR quota + GSD operating floor per class).
- [ ] Daily note `daily/YYYY-MM-DD_ai.md` updated; `experiment_obs/knowledge/findings_ai.md` updated with evidence-linked findings (if confirmed); code committed in `/sfs/stage2` root repo; `experiment_sync_service.sh status` confirmed `ok: true`.
