# AI-Based Semantic Segmentation for Autonomous Mobile Robot Navigation

**Course:** AAI-501: Introduction to Artificial Intelligence and Machine Learning  
**Institution:** Shiley-Marcos School of Engineering, University of San Diego  
**Team:** AAI-501 Group 5  
**Project Lead / Repository Originator:** Manuel Amadeo Villarreal  
**Co-Author (Validation, Supervised Baseline & Documentation):** Anthony S. Candelas  
**Additional Assigned Member:** Kara Coursey *(contribution record finalized prior to submission)*  

---

## 1. Project Overview and Objective

Autonomous sidewalk delivery robots operate in unstructured urban corridors characterized by changing sunlight, dappled tree shadows, pedestrians, parked vehicles, bollards, and mixed pavement surfaces. Safe autonomous navigation requires pixel-level scene understanding that reliably separates traversable surfaces from hazards within real-time edge compute budgets.

This project investigates and benchmarks **five distinct AI and machine learning paradigms** on the real-world **Mobile Robot Segmentation Dataset** (`9,795` frames at `1280 x 480` resolution):

1. **K-Means Pixel Clustering** (`rgb`, `rgb_xy`, and 3x3 `pooled` features)
2. **DBSCAN Density-Based Clustering** (`rgb`, `rgb_xy`, and 3x3 `pooled` features)
3. **MobileNetV2 + PCA + K-Means** (ImageNet CNN feature extraction at `block_3_expand_relu`, 16-component PCA, and K-Means with/without spatial coordinates)
4. **In-Domain Supervised Random Forest** (12-feature RGB/HSV/spatial/texture/Sobel ensemble trained strictly on official training masks)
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
| K-Means (rgb_xy) | Unsupervised (Oracle Align) | 93.63% | 0.925 | 0.558 | 0.742 | 0.654 | 0.656 | 82.5 ms (12.1 FPS) |
| DBSCAN (pooled) | Unsupervised (Oracle Align) | 85.72% | 0.856 | 0.108 | 0.482 | 0.109 | 0.137 | 159.3 ms (6.3 FPS) |
| MobileNetV2 + PCA + K-Means | CNN+Unsupervised (Oracle Align) | 85.88% | 0.847 | 0.117 | 0.482 | 0.151 | 0.175 | 430.6 ms (2.3 FPS) |
| MobileNetV2_XY + PCA + K-Means | CNN+Unsupervised (Oracle Align) | 85.97% | 0.848 | 0.122 | 0.485 | 0.156 | 0.182 | 428.6 ms (2.3 FPS) |
| Random Forest (12-Feat In-Domain) | In-Domain Supervised | 88.60% | 0.869 | 0.512 | 0.691 | 0.796 | 0.647 | 44.8 ms (22.3 FPS) |
| SegFormer-B0 (Raw Zero-Shot) | Zero-Shot Pretrained ViT | 95.77% | 0.950 | 0.727 | 0.839 | 0.805 | 0.826 | 76.4 ms (13.1 FPS) |
| SegFormer-B0 + Safety Gate (0.60) | Zero-Shot ViT + Safety Gate | 95.27% | 0.944 | 0.711 | 0.827 | 0.870 | 0.812 | 86.1 ms (11.6 FPS) |

### Key Experimental Findings
- **SegFormer-B0 Leads Overall Perception Quality:** Pretrained `SegFormer-B0` achieves **95.77%** pixel accuracy and **0.839** Macro mIoU zero-shot on CPU (13.1 FPS).
- **Confidence Gating Improves Collision Safety:** Applying Manuel's four-category safety gate (`tau = 0.60`) routes **5.33%** of ambiguous pixels into a conservative `Unknown` zone (leaving **83.73%** navigable, **8.67%** obstacle, **2.27%** conditional), boosting **Obstacle Recall from 80.49% to 87.02%** (reaching **93.62%** at `tau = 0.90`).
- **In-Domain Supervised Random Forest Excels in Speed and Local Taxonomy:** Trained in 2.51 s on 150,000 official training pixels, Random Forest reaches **22.3 FPS** on CPU with **79.62%** true out-of-sample Obstacle Recall and native 4-class separation (Sidewalk F1 **0.773**, Other F1 **0.668**).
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
│   ├── Final-Project-Report-Team-5.pdf     # APA 7th Edition Technical Report (~10 body pages + Appendix)
│   ├── Final-Project-Report-Team-5.html    # Source HTML for report compilation
│   ├── Final-Project-Presentation-Team-5.pptx  # Editable 18-slide team presentation deck
│   └── Final_Project_Presentation_Script_Team_5.md  # Timed 20-30 min speaking script
└── results/
    ├── AAI501_Final_Project.html           # Rendered HTML export of executed notebook
    ├── experiment_summary.json             # Complete verified metrics artifact
    ├── unified_benchmark_summary.csv       # Cross-model comparison metrics table
    ├── classical_dev_tuning.csv            # Dev-set hyperparameter sweep results
    ├── classical_test_eval.csv             # Held-out K-Means & DBSCAN metrics
    ├── mobilenet_kmeans_test_eval.csv      # Held-out MobileNetV2 + K-Means metrics
    ├── rf_test_eval.csv                    # Held-out Random Forest binary metrics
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

In accordance with University of San Diego AAI-501 guidelines, Google Gemini was used to assist with code refactoring suggestions, PEP 8 formatting checks, and documentation editing. Problem formulation, modeling architecture, experimental execution, and verification were led and reviewed by Manuel Amadeo Villarreal and Anthony S. Candelas.

- Berkanhoke. (2025). *Mobile robot segmentation dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/berkanhoke/mobile-robot-segmentation-dataset
- Breiman, L. (2001). Random forests. *Machine Learning*, 45(1), 5-32.
- Cordts, M., et al. (2016). The Cityscapes dataset for semantic urban scene understanding. *CVPR*, 3213-3223.
- Ester, M., Kriegel, H.-P., Sander, J., & Xu, X. (1996). A density-based algorithm for discovering clusters in large spatial databases with noise. *KDD*, 226-231.
- MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations. *Fifth Berkeley Symposium*, 1, 281-297.
- Sandler, M., Howard, A., Zhu, M., Zhmoginov, A., & Chen, L.-C. (2018). MobileNetV2: Inverted residuals and linear bottlenecks. *CVPR*, 4510-4520.
- Xie, E., Wang, W., Yu, Z., Anandkumar, A., Alvarez, J. M., & Luo, P. (2021). SegFormer: Simple and efficient design for semantic segmentation with transformers. *NeurIPS*, 34, 12077-12090.
