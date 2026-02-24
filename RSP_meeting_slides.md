# PhD RSP Meeting Update
## Efficient and Scalable 3D Glacier Reconstruction

- Candidate: **Sicheng Zhao**
- Role: **PhD researcher (first author on listed works)**
- Affiliation: **University College Dublin / ADAPT Centre**
- Supervisory team: **To verify with official RSP record**
- Research area: **Computer vision for glacier-focused 3D reconstruction**

---

# 1) Title & Context

- PhD direction: efficient, robust, and scalable reconstruction of glacier surfaces from UAV imagery
- Academic context:
  - Classical SfM/MVS methods are accurate but can be computationally expensive
  - Glacier imagery is challenging (low texture, reflections, dynamic scene elements)
  - Learning-based and hybrid pipelines can improve robustness and efficiency
- Evidence base for this update:
  - CISP-BMEI (Accepted)
  - AICS (Accepted)
  - IEMSS (Accepted)
  - Elsevier manuscript (Ongoing)

---

# 2) Research Background & Motivation

- Why this problem matters:
  - Glacier 3D models support climate monitoring, glacier change analysis, and environmental decision-making
- Why it is hard:
  - Low-texture ice surfaces and strong specular reflections reduce feature reliability
  - Large UAV collections create heavy redundancy and high compute cost
  - Irrelevant regions (sky, moving objects, distant background) destabilize matching and pose estimation
- Practical need:
  - Methods that keep geometric quality while reducing runtime and memory

---

# 3) Research Focus / Questions

- Main direction: combine geometry-based reconstruction with deep learning components to improve efficiency and robustness
- Central research questions:
  - Which SfM paradigm is the best quality/efficiency trade-off for glacier scenes?
  - Can learned feature pipelines outperform SIFT baselines under glacial conditions?
  - Can semantic masking improve geometric and perceptual reconstruction quality?
  - How far can image subset selection reduce redundancy before quality degrades?
- Scope:
  - UAV glacier datasets, SfM-based calibration, and downstream 3D reconstruction / rendering quality

---

# 4) Overall Research Approach

- Program-level methodology:
  - Baseline benchmarking of classical and deep/hybrid SfM pipelines
  - Front-end optimization (learned keypoints/matching + optimized inference)
  - Data-centric robustness (semantic masking before reconstruction)
  - Redundancy reduction (VPR-guided subset selection for large-scale 3DGS)
- Core system ingredients used across studies:
  - COLMAP / OpenMVG / ACE0
  - SuperPoint + LightGlue + ONNX Runtime FP16
  - SAM2-based semi-automatic masking
  - PairVPR + streaming farthest-first image selection

---

# 5) Work Completed

- Completed study A (CISP-BMEI): comparative evaluation of COLMAP, OpenMVG, and ACE0
- Completed study B (AICS): optimized deep-learning SfM front-end and acceleration analysis
- Completed study C (IEMSS): semi-automatic semantic masking before SfM + Gaussian Splatting
- Ongoing study D (Elsevier): PairVPR-guided subset selection for efficient 3DGS
- Milestone summary:
  - Built and evaluated multiple end-to-end glacier reconstruction pipelines
  - Reported repeated-run quantitative evidence (typically 10 runs in completed studies)
  - Released/linked code for reproducibility in multiple papers

---

# 6) Key Results / Findings (Comparative SfM: CISP-BMEI)

- Dataset context: 591 UAV glacier images (4000x3000), challenging Antarctic scenes
- Reconstruction fidelity (Table I):
  - **COLMAP:** 520,723 points, RMSE **1.01 ± 0.007 px**, Chamfer **28.39 ± 0.200 px**
  - **OpenMVG:** 1,476,958 points, RMSE **0.68 ± 0.005 px**, Chamfer **429.25 ± 10.000 px**
  - **ACE0:** 99,918 points, RMSE **3.58 ± 0.010 px**, Chamfer **37.02 ± 1.500 px**
- Efficiency (Table II):
  - **ACE0:** fastest (**3,015 s**)
  - **COLMAP:** **11,508 s**
  - **OpenMVG:** **25,964 s**
- Main interpretation:
  - COLMAP provided the best global-shape accuracy (lowest Chamfer)
  - OpenMVG gave dense and low-RMSE local consistency but poor global-shape alignment
  - ACE0 provided speed advantages with lower geometric quality

---

# 7) Key Results / Findings (Optimized Pipeline: AICS)

- Traditional SIFT vs optimized learned front-end (10-run averages):
  - RMSE: **0.5939 ± 0.018 px** → **0.4936 ± 0.015 px**
  - 3D points: **482,213 ± 187** → **530,434 ± 243**
- Ablation (PyTorch FP32 vs ONNX Runtime FP16 for feature extraction/matching):
  - Runtime: **5.86 ± 0.47 min** → **4.19 ± 0.33 min**
  - Peak GPU memory: **19.1 ± 0.5 GB** → **15.5 ± 0.4 GB**
- Main interpretation:
  - Learned features + optimized inference improved both quality and computational efficiency in glacier scenes

---

# 8) Key Results / Findings (Masking + 3DGS: IEMSS)

- Problem addressed: irrelevant image regions (sky/moving/background) hurt geometric recovery
- Method: minimal manual prompts + SAM2 propagation to mask full dataset
- Quantitative outcomes (10 runs):
  - PSNR: **22.30 ± 0.18** → **23.52 ± 0.21**
  - SSIM: **0.723 ± 0.006** → **0.788 ± 0.004**
  - LPIPS: **0.408 ± 0.014** → **0.312 ± 0.015**
  - Reprojection error: **0.556 ± 0.012 px** → **0.506 ± 0.010 px**
- Main interpretation:
  - Semantic masking consistently improved both perceptual and geometric reconstruction quality

---

# 9) Key Results / Findings (Subset Selection for 3DGS: Elsevier Ongoing)

- Dataset: 584 UAV images
- Core result:
  - Using **200-230 images** retained practical reconstruction quality while reducing total runtime by >50%
- Evidence examples:
  - Full set (584): PSNR 24.94, SSIM 0.81, LPIPS 0.30, total runtime ≈ **97.7 min** (SfM 61.1 + 3DGS 36.6)
  - 200 images: PSNR 20.62, SSIM 0.66, LPIPS 0.39, total runtime ≈ **39.7 min** (SfM 7.1 + 3DGS 32.6)
  - 230 images: PSNR 21.38, SSIM 0.69, LPIPS 0.38, total runtime ≈ **42.7 min** (SfM 8.1 + 3DGS 34.6)
- Main interpretation:
  - Mid-budget subsets are near the quality-efficiency Pareto frontier for this pipeline

---

# 10) Publications & Outputs

| Output | Status | Evidence File |
|---|---|---|
| CISP-BMEI 2025 | Accepted | `assets/CISP_BMEI_2025_Sicheng.pdf` |
| AICS 2025 | Accepted | `assets/AICS2025_Sicheng.pdf` |
| IEMSS 2026 | Accepted | `assets/iemss2026_Glacier_3D_Sicheng.pdf` |
| Elsevier 2026 manuscript | Ongoing | `assets/2026Elsevier_Sicheng.pdf` |

- Reproducibility outputs referenced in papers:
  - `https://github.com/AppleJack9050/glacier-reconstruction`
  - `https://github.com/AppleJack9050/glacier_pipeline`
  - `https://github.com/AppleJack9050/automask`

---

# 11) Current Work

- Finalizing and extending PairVPR-based subset selection experiments (Elsevier manuscript)
- Integrating efficiency-oriented components across the pipeline:
  - data filtering / masking
  - learned matching front-end
  - scalable selection for 3DGS
- Consolidating cross-paper insights into a coherent thesis narrative:
  - quality-efficiency trade-offs
  - robustness under glacier-specific visual challenges

---

# 12) Next Research Steps

- Immediate:
  - complete ongoing Elsevier manuscript experiments and submission workflow
  - strengthen cross-dataset validation beyond current glacier collections
- Planned methodological extensions (aligned with research goal):
  - tighter coupling of selection + masking + reconstruction stages
  - further reductions in memory/runtime without unacceptable quality loss
  - systematic sensitivity analysis for hardware and parameter settings
- Output preparation:
  - publication submissions and thesis chapter drafting from integrated findings

---

# 13) Summary & Direction

- Progress to date shows a coherent trajectory:
  - baseline comparison established method trade-offs
  - learned and optimized front-end improved reconstruction quality/cost balance
  - semantic masking improved robustness and quality
  - subset selection demonstrated major scalability gains
- Overall direction remains consistent with PhD goal:
  - **efficient, scalable, and robust glacier 3D reconstruction from large UAV imagery collections**
- Items marked for confirmation at panel:
  - official supervisory/panel listing and any administrative metadata
