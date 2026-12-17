# EXP-2026-12-14-02-orches-deploy-e2e-timing — AI-authored

Author: AI agent (Claude). Generated: 2026-12-14T22:33:22+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-14-02-orches-deploy-e2e-timing`

Status: completed (2026-12-15 03:50 IST).

## Request summary and authorization

- 2026-12-14 ~22:20 IST, researcher (GPU re-attached): "check running all end to end dummy and tell me the time … which model we can
  parallelize and how to optimize, do that". Scope: time the shipped deploy package `/sfs/stage2/orches_deploy_14_12` end to end on one raw
  CartoSat scene (all classes, F1-heavy + recall-heavy), then an optimized schedule on the same GPU. Inference only; no training; package
  files are not modified (optimizations live in this experiment's `code/`).

## Question and design

- Scene: `Cartosat2_269146541_pansharpened` (cartosat_v7 test, 824 MB, 19,847 x 19,328 px at 0.6 m ≈ 11.9 x 11.6 km), copied to local
  disk `/var/tmp/orch_bench/data`. REPRO=0 (real deployment: whole scene, no Delete areas).
- Baseline `code/bench_seq.sh`: shipped scripts unchanged, stages one after another (as `run_pipeline.sh`): A Ashu → B Sumer→VamC →
  C Harshit e50, e60 (each with its own Sumer) → D fuse. 2 s GPU/RAM sampler (`code/monitor.sh`).
- Optimized `code/bench_par.sh` (same models/settings/batch sizes; scheduling only): lanes A/B/C concurrently; Ashu 7 models as 7
  processes; VamC H+ ∥ ViT-7B; Harshit Sumer once (identical run identity → REUSED by e60), e50 ∥ e60.
- Hardware: 1x A100 80 GB PCIe, 256 CPU, container RAM cap 107 GB (cgroup). Envs: Ashu `/sfs/envs/yolo_models` (torch 2.4.0, ultralytics
  8.4.41); VamC / Harshit built with uv on ephemeral `/var/tmp/orch_bench/envs` per `envs/setup_envs.sh` versions (torch 2.6.0 cu124 /
  2.9.1 cu128 + component requirements).
- Check: optimized outputs vs baseline outputs (per source and final f1/f2).

## Actual setup and changes

- Research code: `/sfs/stage2` HEAD `e5af44c`, dirty (69 paths, pre-existing; this experiment's scripts are under artifacts, not committed).
  Notebook revision `80cdd70` at write time.
- Scripts (sha256 prefix): `code/bench_seq.sh` e3379acd45bc2a02, `code/bench_par.sh` c9aec5131bf7b07f, `code/monitor.sh` 8a98e76b4c94691f.
- Envs (ephemeral, `/var/tmp/orch_bench/envs`): VamC = uv venv over the stage0 python (torch 2.6.0+cu124, torchvision 0.21.0,
  transformers 5.12.1, timm 1.0.26, numpy 2.2.6, **rasterio 1.4.4 override**); Harshit = uv venv Python 3.11.14, torch 2.9.1+cu128 from PyPI,
  ultralytics 8.3.240, transformers 5.26.0. A stray torch 2.15/cu132 that uv pulled into the VamC venv was removed (it shadowed torch 2.6, CUDA False).
- Package change: `chmod 755` on 5 shipped scripts that lacked the exec bit (contents unchanged): `components/vamc/scripts/run_inference.sh`,
  `components/harshit_e5{0,6}0/scripts/run_inference.sh`, `components/harshit_e5{0,6}0/dino_runtime/code/run_parent11_e12_after_e08.sh`.
- `bench_par.sh` VamC lane runs from a shadow root `/var/tmp/orch_bench/vamc_par_root` (symlinks to package code/models; a copied
  `run_inference.sh` patched only to start H+ and ViT-7B in the background and `wait` for both). Package files are not modified.

## Execution

- Baseline (`bench_seq.sh /var/tmp/orch_bench/data /var/tmp/orch_bench/run_seq`): Ashu 17:53:55–18:11:50 UTC; VamC attempt 1 18:11:50–18:47:48
  (Sumer + prepare completed, then failed on the missing exec bit); after chmod, resumed with `SKIP=ashu` 18:49:04 (Sumer REUSED, prepare
  `--resume`) → VamC 19:04:20; Harshit 19:04:20–20:33:03 (e50 ended 19:47:32, e60 20:33:01); fuse 20:33:03–20:34:03.
- Optimized (`bench_par.sh … run_par`): 20:34:11–22:14:34 UTC, exit 0 (`BENCH_PAR_DONE`).

## Results and failures

One scene (Cartosat2_269146541, 19,847 x 19,328 px, 0.6 m), 1x A100 80 GB, wall-clock seconds from `timing.tsv`.

| stage | shipped, sequential | optimized, parallel |
|---|--:|--:|
| A Ashu (7 models x 4 views) | 1,075 s (17.9 min) | 816 s (13.6 min: tile 21 + 7 concurrent raw ≤ 766 + sets 29), overlapped |
| B Sumer Stage-1/1.5 (VamC, batch 4) | 2,081 s (34.7 min) | 4,689 s (78.2 min, ran concurrently with Harshit's Sumer) |
| B prepare | ~77 s incl. start-up | 26 s |
| B H+ then ViT-7B (+ rules, export) | 916 s (15.3 min; 7B 12.3 min) | 1,245 s (20.7 min, H+ ∥ 7B, concurrent with Harshit) |
| C Harshit Sumer | 2 runs inside e50 / e60 | 1 shared run, 4,863 s (81.1 min) |
| C Harshit e50 / e60 | 2,592 s (43.2 min) + 2,729 s (45.5 min) = 5,322 s | 631 s ∥ 892 s after the shared Sumer |
| D fuse | 60 s | 63 s |
| **end to end** | **9,532 s ≈ 158.9 min (2 h 39 min)** | **6,023 s ≈ 100.4 min (1 h 40 min)** |

Speed-up 1.58x (−58.5 min per scene). Critical path of the optimized run: VamC lane (Sumer 78 min → prepare → H+ ∥ 7B 21 min) → fuse.

Resource use (2 s samples, `logs/monitor*.tsv`):

| run / stage | GPU mean util | GPU mem peak | container RAM peak |
|---|--:|--:|--:|
| seq Ashu | 38 % | 5.5 GB | 40.4 GiB |
| seq VamC (Sumer + prepare) | 81 % | 19.8 GB | 70.1 GiB |
| seq VamC (H+, 7B) | 88 % | 15.1 GB | 85.8 GiB |
| seq Harshit | 74 % | 19.6 GB | 67.6 GiB |
| par whole run | 96 % | 47.1 GB | **103.9 GiB** (cap 107 GB) |

RAM figures are cgroup `memory.current` (includes page cache), so they overstate process memory, but the parallel run came within ~3 GB of
the container limit while both Sumers were running.

Output equivalence (observed):
- `sources/{sumer,vamc,vamc_soft,harshit_e50,harshit_e60}/labels_2x` and `final/{f1,f2}/labels_{2x,native}`: **byte-identical** seq vs par.
  Ashu per-model `labels_2x` (14 files) byte-identical. VamC Sumer output seq vs par byte-identical.
- VamC's Sumer (batch 4) vs Harshit's Sumer (batch 2) on the same scene: **not identical** — 2,832 vs 2,834 boxes; 2,776 centres match
  within 1 px, 2,806 within 3 px; scores differ by up to 0.16 on matched boxes. Batch size changes the numerics, so one Sumer run cannot feed
  both lanes without changing someone's output.

Failures / package issues found: (1) `envs/setup_envs.sh` builds Python 3.11 but VamC requirements pin `rasterio==1.5.0` (needs ≥ 3.12) —
VamC env not buildable as shipped; (2) 5 shell scripts shipped without the exec bit → VamC stage fails with PermissionError (fixed by chmod);
(3) download.pytorch.org wheels stalled here, PyPI torch worked.

## Supporting evidence

- `/sfs/stage2/artifacts/EXP-2026-12-14-02-orches-deploy-e2e-timing/reports/timing_seq.tsv`, `timing_par.tsv`; `logs/monitor.tsv`,
  `monitor_2.tsv` (baseline), `monitor_par.tsv`.
- Full run dirs (ephemeral, lost on container restart): `/var/tmp/orch_bench/run_seq`, `/var/tmp/orch_bench/run_par`.

## Conclusions and next steps

- Shipped pipeline: ~2 h 40 min per scene on an A100; the parallel schedule cuts it to ~1 h 40 min with byte-identical f1/f2 outputs.
- Sumer Stage-1/1.5 is the bottleneck: it runs 3x per scene as shipped (~35 min each). Two Sumers on one GPU at the same time give no
  throughput gain (78–81 min concurrently vs ~71 min back to back) and push RAM near the cap. The saving came from running Harshit's Sumer once
  for e50 + e60 and from overlapping Ashu / H+ / 7B / e50 / e60.
- Not measured, estimated from the stage times above: running the two Sumers back to back (VamC then Harshit), overlapping the rest, would be
  ~85–90 min with identical outputs and lower RAM; one Sumer for all three lanes would be ~50–55 min but changes VamC or Harshit outputs (batch-
  size numerics) and needs re-scoring — researcher's decision.

## Correction (2026-12-15)

- The statement above that VamC's and Harshit's Sumer outputs differ because of **batch size (4 vs 2) is wrong**. Direct test (48 tiles, EXP-2026-12-15-01
  `code/vit_bench2.py`): the Stage-1.5 forward is bit-identical at batch 2, 4, 8 and 16 within one environment, and differs between the two
  **torch versions** (VamC env 2.6.0+cu124 vs Harshit env 2.9.1+cu128: max 0.021 in centre probability, mean 0.0046 where p > 0.3). Same size of
  difference as observed in the boxes; batch size has no effect.
- Container CPU quota is 16 cores (`cpu.max` 1600000/100000), not 256 as written under Hardware.
