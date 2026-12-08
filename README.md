# AI-Based Semantic Segmentation for Autonomous Mobile Robot Navigation

**Course:** AAI-501: Introduction to Artificial Intelligence and Machine Learning  
**Institution:** Shiley-Marcos School of Engineering, University of San Diego  
**Team:** AAI-501 Group 5  
**Authors (Equal Presentation & Collaborative Delivery):**
- **Manuel Amadeo Villarreal** (Project Lead & Core Modeling Architect)
- **Anthony S. Candelas** (Validation, Supervised Modeling & Documentation Lead)
- **Kara Coursey** (Literature Synthesis, Narrative Drafting & Systems Review Lead)

**Branch:** `feature/validation-and-deliverables` *(separate review branch leaving `main` untouched until team sign-off)*  

---

## Branch Contents & Deliverables Quick-Start Guide

This branch packages the synchronized Group 5 Final Project deliverables produced from a single deterministic execution (`SEED = 42`) of `AAI501_Final_Project.ipynb`, keeping `main` intact for team review prior to merge:

| Deliverable | Repository Path | How to View / Use |
| :--- | :--- | :--- |
| **Canonical APA 7th Edition Final Report (PDF)** | [`docs/Final-Project-Report-Team-5.pdf`](docs/Final-Project-Report-Team-5.pdf) | **Renders inline on GitHub** (canonical merged report: 10 pages excluding Appendix A; 11 pages total, incorporating all three teammates' framing and synchronized to the executed 5-paradigm notebook) |
| **Presentation Slides (GitHub-Readable PDF)** | [`docs/Final-Project-Presentation-Team-5.pdf`](docs/Final-Project-Presentation-Team-5.pdf) | **Renders inline on GitHub** (15 widescreen slides, equal 5/5/5 presenter split across Manuel, Kara, and Anthony; no PowerPoint install needed) |
| **Presentation Slides (Editable PowerPoint)** | [`docs/Final-Project-Presentation-Team-5.pptx`](docs/Final-Project-Presentation-Team-5.pptx) | Download to paste final YouTube/Vimeo video URL on Slide 1 and present live |
| **Timed 3-Way Speaking Script (~22 Min)** | [`docs/Final_Project_Presentation_Script_Team_5.md`](docs/Final_Project_Presentation_Script_Team_5.md) | **Renders inline on GitHub** (equal 1/3 split: 5 slides / ~7.3 min each for Manuel, Kara, and Anthony with only 5 handoffs; cleanly inside the 20-30 min rubric) |
| **Executed Master Notebook** | [`AAI501_Final_Project.ipynb`](AAI501_Final_Project.ipynb) | 26 cells, 0 errors, PEP 8 / IEEE 754 compliant, official area-based ground-truth evaluation |
| **Notebook HTML Snapshot** | [`results/AAI501_Final_Project.html`](results/AAI501_Final_Project.html) | Self-contained HTML render of all executed cells and plots |
| **Verified Metrics & 300-DPI Figures** | [`results/`](results/) & [`results/figures/`](results/figures/) | All CSV tables (`unified_benchmark_summary.csv`, `rf_tuning_results.csv`, `rf_feature_ablation.csv`, `segformer_threshold_sweep.csv`) and `fig1`-`fig6` |
| **Earlier Working Narrative Draft (Archived Reference)** | [`docs/final project draft.pdf`](docs/final%20project%20draft.pdf) | Retained untouched for team visibility; its conceptual framing is merged into the canonical report (`Final-Project-Report-Team-5.pdf`) with updated verified 5-paradigm metrics |

> **Pre-Merge / Pre-Submission Notes for Group 5 Review:**
> 1. Record the ~21-22 minute 3-person presentation following [`docs/Final_Project_Presentation_Script_Team_5.md`](docs/Final_Project_Presentation_Script_Team_5.md), upload to YouTube (Unlisted) or Vimeo, and paste the live URL into the gold banner on **Slide 1** of `Final-Project-Presentation-Team-5.pptx` (then re-export the companion PDF).
> 2. Use [`docs/Final-Project-Report-Team-5.pdf`](docs/Final-Project-Report-Team-5.pdf) as the canonical submission report (do not confuse with the earlier working draft `docs/final project draft.pdf`, retained untouched for team history).
> 3. Reconcile any final local checks before merging into `main` so the code, report, slides, and recorded video share one unified dataset of verified numbers.

---

## 1. Project Overview and Objective

Autonomous sidewalk delivery robots operate in unstructured urban corridors characterized by changing sunlight, dappled tree shadows, pedestrians, parked vehicles, bollards, and mixed pavement surfaces. Safe autonomous navigation requires pixel-level scene understanding that reliably separates traversable surfaces from hazards within real-time edge compute budgets.

This project investigates and benchmarks **five distinct AI and machine learning paradigms** on the real-world **Mobile Robot Segmentation Dataset** (`9,795` frames at `1280 x 480` resolution):

1. **K-Means Pixel Clustering** (`rgb`, `rgb_xy`, and 3x3 `pooled` features)
2. **DBSCAN Density-Based Clustering** (`rgb`, `rgb_xy`, and 3x3 `pooled` features)
3. **MobileNetV2 + PCA + K-Means** (ImageNet CNN feature extraction at `block_3_expand_relu`, 16-component PCA, and K-Means with/without spatial coordinates)
4. **In-Domain Supervised Random Forest** (12-feature RGB/HSV/spatial/texture/Sobel ensemble with disjoint validation hyperparameter tuning and Top-5 / Top-3 feature-selection ablation trained strictly on official training masks)
5. **Pretrained SegFormer-B0 (Cityscapes) + Confidence-Gated Navigation Safety Mapper** (3.72M-parameter hierarchical vision transformer mapped to four operational safety zones with softmax uncertainty abstention at `tau = 0.60`)

---

## 2. Dataset and Official Split Structure

- **Source:** [Mobile Robot Segmentation Dataset (Kaggle)](https://www.kaggle.com/datasets/berkanhoke/mobile-robot-segmentation-dataset) collected at Istanbul Technical University (ITU).
- **Resolution:** `1280 x 480` RGB frames (original `1280 x 720` with `top_pixel_cut = 240` sky crop).
- **Official Geographically Separated Splits (Zero Sequence Leakage):**
  - `train` (`ITU-V7-DEV-V2`): **8,539** RGB images + pixel masks
  - `test` (`ITU-AREA-BASED-TEST-DATASET V2`): **687** RGB images + pixel masks
  - `supplementary` (`ITU-WAYPOINT-UNIFORM-SAMPLED-TEST-DATASET-V2`): **569** RGB images + pixel masks
- **Ground-Truth Semantic Classes (Test Split Pixel Share):**
  - `0` **Other (Obstacles & Background):** 15.49%
  - `1` **Road:** 18.07%
  - `2` **Sidewalk:** 56.90%
  - `3` **Cycle_Path:** 9.54%

---

## 3. Verified Cross-Model Benchmark (40 Official Area-Based Test Frames)

All five model families were executed deterministically (`SEED = 42`) on the same 40 geographically separated held-out test frames. Unsupervised clusterers are evaluated using per-image majority-vote oracle alignment (upper bound), while Random Forest and SegFormer-B0 produce true out-of-sample predictions with zero oracle peeking.

| Model | Paradigm | Pixel Acc | Nav IoU | Obs IoU | Macro mIoU | Obs Recall | Obs F1 | CPU Latency (FPS) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| K-Means (rgb_xy) | Unsupervised (Oracle Align) | 93.63% | 0.925 | 0.558 | 0.742 | 0.654 | 0.656 | 94.0 ms (10.6 FPS) |
| DBSCAN (pooled) | Unsupervised (Oracle Align) | 85.72% | 0.856 | 0.108 | 0.482 | 0.109 | 0.137 | 162.2 ms (6.2 FPS) |
| MobileNetV2 + PCA + K-Means | CNN+Unsupervised (Oracle Align) | 85.88% | 0.847 | 0.117 | 0.482 | 0.151 | 0.175 | 516.2 ms (1.9 FPS) |
| MobileNetV2_XY + PCA + K-Means | CNN+Unsupervised (Oracle Align) | 85.97% | 0.848 | 0.122 | 0.485 | 0.156 | 0.182 | 498.2 ms (2.0 FPS) |
| Random Forest (Tuned 12-Feat) | In-Domain Supervised | 89.78% | 0.884 | 0.516 | 0.700 | 0.756 | 0.653 | 55.8 ms (17.9 FPS) |
| Random Forest (Top-5 Feat) | In-Domain Supervised (Pruned) | 89.35% | 0.879 | 0.502 | 0.690 | 0.750 | 0.642 | 56.5 ms (17.7 FPS) |
| SegFormer-B0 (Raw Zero-Shot) | Zero-Shot Pretrained ViT | 95.77% | 0.950 | 0.727 | 0.839 | 0.805 | 0.826 | 85.8 ms (11.7 FPS) |
| SegFormer-B0 + Safety Gate (0.60) | Zero-Shot ViT + Safety Gate | 95.27% | 0.944 | 0.711 | 0.827 | 0.870 | 0.812 | 97.3 ms (10.3 FPS) |

### Random Forest Hyperparameter Tuning & Feature-Selection Ablation
- **Validation-Selected Config (25 Disjoint `train` Frames):** `n_estimators=150`, `max_depth=None`, `min_samples_leaf=4` (best validation Macro mIoU `0.646`, trained on 150,000 official pixels in `3.59 s`).
- **Top-5 Feature Pruning (`Hue, Y_pos, B, Local_Std, Saturation`):** Drops 58% of input features (eliminating Sobel gradients and 3x3 max filters) and cuts training time by 31% (`3.59 s -> 2.48 s`) while retaining **98.7%** of full Macro mIoU (`0.700 -> 0.690`). Pruning further to Top-3 (`Hue, Y_pos, B`) loses texture (`Local_Std`) and `Saturation`, dropping Macro mIoU to `0.642` and Obstacle F1 to `0.580`.

### Key Experimental Findings
- **SegFormer-B0 Leads Overall Perception Quality:** Pretrained `SegFormer-B0` achieves **95.77%** pixel accuracy and **0.839** Macro mIoU zero-shot on CPU (11.7 FPS).
- **Confidence Gating Improves Collision Safety:** Applying Manuel's four-category safety gate (`tau = 0.60`) routes **5.33%** of ambiguous pixels into a conservative `Unknown` zone (leaving **83.73%** navigable, **8.67%** obstacle, **2.27%** conditional), boosting **Obstacle Recall from 80.49% to 87.02%** (reaching **93.62%** at `tau = 0.90`).
- **In-Domain Supervised Random Forest Excels in Speed and Local Taxonomy:** Tuned Random Forest reaches **17.9 FPS** on CPU with **75.60%** true out-of-sample Obstacle Recall, **0.700** Macro mIoU, and native 4-class separation (Sidewalk F1 **0.806**, Other F1 **0.682**).
- **Why Classical & Frozen-CNN Clustering Fall Short:** `DBSCAN` collapses over 98% of pixels into a single dominant cluster (Obstacle F1 **0.137**), `K-Means` fractures uniform pavement under tree shadows, and frozen `MobileNetV2 + PCA + K-Means` produces noisy texture clusters (Obstacle F1 **0.175-0.182**).

---

## 4. Repository Structure

```text
FinalProject_AAI-501/
├── AAI501_Final_Project.ipynb              # Clean, fully executed end-to-end PEP 8 notebook
├── README.md                               # Project documentation and benchmark summary
├── requirements.txt                        # Reproducible Python dependency list
├── .gitignore                              # Excludes .venv, data, cached weights, temp files
├── docs/
│   ├── Final-Project-Report-Team-5.pdf          # Canonical APA 7th Edition Technical Report (10 pages + Appendix A; renders inline on GitHub)
│   ├── Final-Project-Report-Team-5.html         # Source HTML for canonical report compilation
│   ├── Final-Project-Presentation-Team-5.pdf    # 15-slide presentation deck PDF (renders inline on GitHub)
│   ├── Final-Project-Presentation-Team-5.pptx   # Editable 15-slide team presentation deck (5/5/5 split)
│   ├── Final_Project_Presentation_Script_Team_5.md  # Timed ~22-min 3-way speaking script (20-30 min rubric)
│   └── final project draft.pdf                  # Earlier 3-page working narrative draft (retained untouched for history)
└── results/
    ├── AAI501_Final_Project.html           # Rendered HTML export of executed notebook
    ├── experiment_summary.json             # Complete verified metrics artifact
    ├── unified_benchmark_summary.csv       # Cross-model comparison metrics table
    ├── classical_dev_tuning.csv            # Classical clustering dev-set tuning results
    ├── classical_test_eval.csv             # Held-out K-Means & DBSCAN metrics
    ├── mobilenet_kmeans_test_eval.csv      # Held-out MobileNetV2 + K-Means metrics
    ├── rf_tuning_results.csv               # Random Forest 6-config validation sweep
    ├── rf_feature_ablation.csv             # Full-12 vs Top-5 vs Top-3 feature ablation
    ├── rf_test_eval.csv                    # Held-out Tuned Random Forest (12-Feat) metrics
    ├── rf_top5_test_eval.csv               # Held-out Compact Random Forest (Top-5) metrics
    ├── rf_4class_metrics.csv               # Random Forest 4-class IoU & F1
    ├── rf_feature_importance.csv           # Random Forest Gini feature importances
    ├── segformer_test_eval.csv             # Held-out SegFormer-B0 safety-gated metrics
    ├── segformer_threshold_sweep.csv       # Confidence threshold sensitivity (0.50-0.90)
    ├── test_class_distribution.csv         # Full 687-mask test split class balance
    └── figures/                            # Six 300-DPI publication figures (fig1 - fig6)
```

---

## 5. Setup and Reproduction Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mvillarreal-usd/FinalProject_AAI-501.git
   cd FinalProject_AAI-501
   ```
2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate

   pip install --upgrade pip
   pip install -r requirements.txt
   ```
3. **Run the notebook end-to-end:**
   ```bash
   jupyter nbconvert --to notebook --execute --inplace AAI501_Final_Project.ipynb
   ```
   The notebook automatically downloads the Kaggle dataset via `kagglehub` into `data/mobile_robot/` (gitignored) and caches pretrained `nvidia/segformer-b0-finetuned-cityscapes-1024-1024` weights locally in `models/` (gitignored).

---

## 6. Recommended Next Steps

1. **In-Domain Fine-Tuning:** Fine-tune `SegFormer-B0` directly on all 8,539 `train/labels` masks to adapt the decoder head to the four native robot classes (`Other`, `Road`, `Sidewalk`, `Cycle_Path`) and eliminate Cityscapes car-dashcam domain shift.
2. **Edge GPU Acceleration:** Export fine-tuned weights to ONNX and FP16/INT8 TensorRT on embedded hardware (such as NVIDIA Jetson Orin Nano) to push throughput past 30 FPS.
3. **Sensor Fusion & Safe Control:** Combine visual confidence-gated masks with 2D LiDAR or stereo depth and action-shielded reinforcement learning policies so low-confidence zones automatically trigger conservative speed reduction.

---

## 7. Academic Disclosure and References

In accordance with University of San Diego AAI-501 guidelines, Google Gemini was used to assist with code refactoring suggestions, PEP 8 formatting checks, and documentation editing. Problem formulation, literature synthesis, modeling architecture, experimental execution, and verification were completed collaboratively by Manuel Amadeo Villarreal, Anthony S. Candelas, and Kara Coursey.

- Berkanhoke. (2025). *Mobile robot segmentation dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/berkanhoke/mobile-robot-segmentation-dataset
- Breiman, L. (2001). Random forests. *Machine Learning*, 45(1), 5-32.
- Cordts, M., et al. (2016). The Cityscapes dataset for semantic urban scene understanding. *CVPR*, 3213-3223.
- Davies, D. L., & Bouldin, D. W. (1979). A cluster separation measure. *IEEE TPAMI*, PAMI-1(2), 224-227.
- Ester, M., Kriegel, H.-P., Sander, J., & Xu, X. (1996). A density-based algorithm for discovering clusters in large spatial databases with noise. *KDD*, 226-231.
- Google. (2026). *Gemini* [Large language model]. https://gemini.google.com/
- Lloyd, S. P. (1982). Least squares quantization in PCM. *IEEE Transactions on Information Theory*, 28(2), 129-137.
- MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations. *Fifth Berkeley Symposium*, 1, 281-297.
- Poole, D. L., & Mackworth, A. K. (2023). *Artificial intelligence: Foundations of computational agents* (3rd ed.). Cambridge University Press.
- Rousseeuw, P. J. (1987). Silhouettes: A graphical aid to the interpretation and validation of cluster analysis. *JCAM*, 20, 53-65.
- Sandler, M., Howard, A., Zhu, M., Zhmoginov, A., & Chen, L.-C. (2018). MobileNetV2: Inverted residuals and linear bottlenecks. *CVPR*, 4510-4520.
- Xie, E., Wang, W., Yu, Z., Anandkumar, A., Alvarez, J. M., & Luo, P. (2021). SegFormer: Simple and efficient design for semantic segmentation with transformers. *NeurIPS*, 34, 12077-12090.
