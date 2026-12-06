# AAI-501 Final Team Project Presentation Script (Group 5)
## AI-Based Semantic Segmentation for Autonomous Mobile Robot Navigation

**Target Duration:** ~21 minutes (hits your 20-minute goal cleanly without over-explaining, with a ~1-minute safety buffer above Assignment 7.2's **20 to 30 minute** floor)  
**Speaking Pace Calibration:** ~130 words per minute (natural executive + technical walk-through)  
**Presenters (Balanced 50/50 Split):** Manuel Amadeo Villarreal (Project Lead, 8 slides, ~10:30) & Anthony S. Candelas (7 slides, ~10:30)  
**Deck File:** `docs/Final-Project-Presentation-Team-5.pptx` (15 slides)

---

### Quick Recording Checklist (For Tonight's Session)
1. **Audio & Screen Check:** Record via Zoom or OBS at 1920x1080; do a 10-second mic check so Manuel and Anthony match volume levels cleanly.
2. **Midpoint Pacing Marker:** Aim to finish **Slide 8 around 11:00** so you land cleanly between **20:30 and 22:30** (never under 20:00).
3. **Post-Recording Upload:** Upload the MP4 to YouTube (Unlisted) or Vimeo, paste the live link into the gold box on **Slide 1**, finalize **Slide 15** and **Report Appendix A**, and have one teammate submit on Canvas before **Monday, December 7 at 11:59 PM PT**.

---

## Slide-by-Slide Speaking Script (15 Slides)

### Slide 1: Title Slide (~0:55) - MANUEL (Project Lead)
> Good evening Dr. Van Benschoten and classmates. Welcome to Group 5's final project presentation for AAI-501: **AI-Based Semantic Segmentation for Autonomous Mobile Robot Navigation**. My name is Manuel Amadeo Villarreal, and I am presenting alongside my teammate Anthony Candelas.
>
> In this capstone, we investigated how autonomous sidewalk delivery robots can visually distinguish traversable walkways from static and dynamic obstacles using only a standard front-facing RGB camera. Over the next twenty-one minutes, we will walk through the business problem, our dataset of nearly ten thousand real robot camera frames, a fair head-to-head benchmark spanning five unsupervised and supervised AI paradigms, our confidence-gated safety design, and a practical deployment roadmap. Every line of executed code, CSV benchmark table, and figure is publicly archived in the GitHub repository linked right here on Slide 1. Let's get started.

---

### Slide 2: Problem Definition & Five-Paradigm Architecture (~1:35) - MANUEL
> When most people picture autonomous robots, they imagine clean indoor warehouses with painted lines and uniform overhead lighting. Last-mile sidewalk delivery robots operate in a much harder environment. From a camera mounted just 0.4 to 0.6 meters above the pavement, they navigate dappled tree shadows, cracked bricks, tactile warning strips, parked scooters, narrow metal bollards, pedestrians, and red bike lanes.
>
> From a business standpoint, perception drives both unit economics and fleet liability. Multi-beam 3D LiDAR suites add substantial hardware cost and power draw on compact delivery platforms, which creates strong commercial value in getting reliable scene understanding out of low-cost RGB cameras. Equally critical is the asymmetric cost of errors: conservatively marking an empty sidewalk tile as caution slows delivery by a fraction of a second, whereas missing a curb edge or bollard risks a collision and public liability.
>
> To answer the four core engineering questions on the top right, we built a five-stage experimental progression across the bottom: Stage 1 K-Means and Stage 2 DBSCAN for classical unsupervised clustering; Stage 3 frozen MobileNetV2 convolutional features with PCA and K-Means; Stage 4 an in-domain supervised Random Forest with leak-free hyperparameter tuning and feature selection; and Stage 5 pretrained SegFormer-B0 paired with a four-zone confidence safety mapper.

---

### Slide 3: Dataset Characterization & Leakage-Free Splits (~1:25) - MANUEL
> To evaluate these methods on authentic operational footage rather than synthetic toys, we used the Mobile Robot Segmentation Dataset on Kaggle, recorded by an autonomous campus delivery robot at Istanbul Technical University.
>
> The dataset contains 9,795 real outdoor RGB frames. Originally captured at 1280 by 720, the top 240 rows of irrelevant sky are cropped off, leaving wide 1280 by 480 navigation views. Every image is paired one-to-one with a pixel-level ground-truth semantic mask across four official classes: Other for obstacles, pedestrians, bollards, buildings, and vegetation; Road; Sidewalk; and Cycle Path.
>
> Rather than shuffling sequential video frames randomly, which leaks near-identical walkways from training into testing, we enforced the dataset's official geographically separated partitions: 8,539 training frames for development tuning and supervised fitting, 687 area-based test frames captured in separate campus zones strictly for evaluation, and 569 supplementary waypoint frames. Looking at Figure 1 on the right, you can see how demanding real scenes are, from heavy tree shadows and parked scooters in Test #0 to tactile paving in Test #263 and red bike lanes in Test #404. Anthony will now walk through our exploratory analysis and evaluation protocol.

---

### Slide 4: EDA: Imbalance, Stressors & Evaluation Protocol (~1:50) - ANTHONY
> Thanks Manuel. Aggregating all 687 official held-out test masks, totaling over 422 million labeled pixels in Figure 2, surfaced two findings that shaped our entire evaluation design.
>
> First, look at Panel A: this is a heavily imbalanced segmentation task. Navigable surfaces make up 84.5% of all pixels, led by Sidewalk at 56.9%, Road at 18.1%, and Cycle Path at 9.5%. Meanwhile, the Other class containing physical obstacles accounts for just 15.5% of pixels, yet obstacles appear in 99.7% of all test frames. That creates a classic accuracy trap: a naive model predicting every pixel as navigable scores 84.5% accuracy while crashing into every obstacle. That is why Obstacle IoU, Obstacle Recall, and Obstacle F1 anchor our safety evaluation.
>
> Second, Panels B and C confirm harsh outdoor stressors from the official metadata tags: 442 Sunny frames with dappled shadows, 151 Cloudy, 50 Sunburst lens glare, 42 Rainy, 21 Crowd, and 13 Motion Blur, producing overlapping mid-tone RGB histograms plus a bright specular glare spike right at 1.0.
>
> On engineering discipline, we anchored global randomness at `SEED = 42`, verified clean sequential notebook execution in `float64` with `1e-12` guards, and evaluated every paradigm on the same 40 area-based test frames. Because unsupervised clusterers output arbitrary IDs, K-Means, DBSCAN, and MobileNetV2 receive a generous per-image oracle alignment upper bound, whereas Random Forest and SegFormer-B0 receive zero oracle peeking and are scored purely out-of-sample. Back to Manuel for classical clustering.

---

### Slide 5: Classical Unsupervised Clustering: K-Means & DBSCAN (~1:50) - MANUEL
> Thanks Anthony. In Stages 1 and 2, we evaluated K-Means and DBSCAN on a tractable 128 by 96 grid across three pixel feature sets: raw normalized RGB, RGB plus spatial XY coordinates weighted at `alpha = 0.5` so nearby pixels stay grouped, and 3 by 3 max-pooled RGB to damp fine noise. We swept `k` across 3, 5, and 8 for K-Means and radius `eps` across 0.03, 0.06, and 0.10 for DBSCAN strictly on 8 official training dev frames, picking the top Silhouette setting retaining at least 80% non-noise coverage before running on the 40 test frames.
>
> The table and top KPI cards expose one of our most important methodological findings: internal cluster metrics alone can mask complete operational failure. On RGB and RGB+XY, DBSCAN produced positive Silhouette scores around 0.11 to 0.12 and Davies-Bouldin scores near 1.0. Yet inspecting Largest Cluster Share shows that continuous brightness gradients across pavement chain 98.2% to 98.8% of all pixels into one single monolithic cluster. Against ground truth, DBSCAN's Obstacle F1 plunges to 0.098 to 0.137, missing almost every real hazard.
>
> Adding spatial coordinates to K-Means (`rgb_xy`, `k = 8`) raised Silhouette to 0.371, balanced cluster sizes below 20%, and reached an oracle upper-bound Obstacle F1 of 0.656. Still, K-Means fractures sunlit and shaded portions of the same sidewalk into disjoint clusters, and because cluster IDs shift unpredictably frame to frame, a robot cannot use it directly without external semantic labels.

---

### Slide 6: Deep Feature Hybrid: MobileNetV2 + PCA + K-Means (~1:25) - MANUEL
> Stage 3 tested our second engineering question: if raw RGB pixels get fooled by outdoor shadows, can frozen ImageNet convolutional features give K-Means cleaner object boundaries?
>
> We resized frames to 512 by 192 preserving the native 8:3 aspect ratio, extracted intermediate activations from frozen MobileNetV2 at `block_3_expand_relu` yielding 144 channels across a 48 by 128 grid, standardized and compressed them with 16-component PCA retaining 77.74% of variance, and clustered with K-Means (`k = 5`), both without spatial cues (`CNN`) and with spatial weighting 2.0 (`CNN_XY`).
>
> The empirical outcome cleanly disproved that hypothesis. Oracle Obstacle F1 fell to just 0.175 without spatial cues and 0.182 with spatial cues, while CPU latency became the slowest in our entire study at 498 milliseconds per frame, or roughly 2.0 FPS. Why? Because mid-level convolutional filters respond strongly to high-frequency brick seams, scattered leaves, and tactile paving bumps rather than whole semantic objects. Without a trained segmentation decoder head, clustering deep textures adds speckle instead of clarity, pointing us directly toward supervised learning next. Anthony, over to you for Random Forest.

---

### Slide 7: In-Domain Supervised Random Forest: Tuning & Ablation (~1:50) - ANTHONY
> Thanks Manuel. Because our dataset supplies 8,539 labeled training masks, Stage 4 asked how well an interpretable, CPU-friendly supervised Random Forest performs when trained directly in-domain on the robot's own low camera perspective.
>
> We engineered 12 pixel features at 128 by 96 resolution: normalized RGB, HSV hue, saturation, and value to isolate colored bike lanes and foliage under shadows, normalized X and Y perspective coordinates encoding ground-plane horizon geometry, plus 5 by 5 luminance mean, local texture standard deviation, Sobel edge magnitude, and 3 by 3 local maximum.
>
> To tune hyperparameters rigorously with zero test leakage, we sampled 150,000 labeled pixels across 250 official training frames and swept six ensemble configurations across 25 disjoint validation frames from `train`. Validation Macro mIoU climbed monotonically from 0.617 at 50 trees and depth 10 up to 0.646 at 150 trees, unrestricted depth, and `min_samples_leaf = 4`, training in 3.59 seconds. On the 40 held-out test frames, this tuned Random Forest led every model in CPU throughput at 17.9 FPS (55.8 ms), delivering 89.8% accuracy, 0.700 Macro mIoU, and 75.6% true out-of-sample Obstacle Recall.
>
> We then ran the variable-importance feature-selection ablation in the table. Pruning 58% of input features down to just the Top-5 (Hue, Y_pos, B, Local_Std, Saturation) dropped Sobel gradients and max filters and cut training time by 31% while retaining 98.7% of full Macro mIoU (0.690). Dropping further to Top-3 removes texture (`Local_Std`) and `Saturation`, triggering a sharp -0.049 Macro mIoU drop and confirming those five cues form the minimal viable feature core.

---

### Slide 8: Random Forest Diagnostics: Importance & 4-Class Results (~1:25) - ANTHONY
> Figure 5 lets us inspect what that tuned Random Forest actually learned. In Panel B in the middle, the Top-5 selected features are highlighted in teal against the seven pruned channels in slate: Hue leads Gini importance at 0.141, followed by vertical perspective coordinate `Y_pos` at 0.119, Blue at 0.095, local texture standard deviation at 0.094, and Saturation at 0.093. That matches physical geometry: chromatic hue and saturation distinguish red cycle paths and green foliage from grey concrete, while vertical frame height cleanly anchors foreground walkways versus upper-frame walls and distant hazards.
>
> Panel C on the right shows our normalized four-class confusion matrix on held-out test scenes. Random Forest excels on native Sidewalk (F1 0.806, 81% recall) and Other obstacles (F1 0.682, 70% recall). Where single-pixel ensembles hit a ceiling is Road (F1 0.454) and Cycle Path (F1 0.370), because classifying pixels independently lacks broad scene context. That sets up why a hierarchical Vision Transformer is such a major leap. Manuel, back to you for Stage 5.

---

### Slide 9: SegFormer-B0 & Confidence Safety Mapper (~1:35) - MANUEL
> Thanks Anthony. In Stage 5, we moved to modern deep semantic segmentation using pretrained `SegFormer-B0` fine-tuned on the 19-class Cityscapes urban driving benchmark. SegFormer fits mobile robotics well: its hierarchical Mix Transformer encoder captures both fine local boundaries and wide global walkway context without rigid positional encodings, while its lightweight All-MLP decoder holds total model size to just 3.72 million parameters. Running at 512 by 192 with bilinear upsampling back to 1280 by 480 on desktop CPU, it delivers 11.7 FPS raw and 10.3 FPS with safety mapping, averaging 94.03% softmax confidence.
>
> Rather than driving a sidewalk robot directly off 19 automotive labels, our core system-level contribution is the four-category robotic safety mapper on the right. Cityscapes road and sidewalk map to **Potentially Navigable**; pedestrians, vehicles, poles, walls, buildings, and vegetation map to **Potential Obstacle**; unpaved terrain maps to **Conditional Navigation**; and sky maps to **Unknown**.
>
> Crucially, our softmax confidence safety gate routes any pixel with top probability below `tau = 0.60` directly into **Unknown**. Across our 40 test frames, scenes distribute cleanly into 83.7% Navigable, 8.7% Obstacle, 2.3% Conditional, and 5.3% Unknown, building fail-closed caution directly into perception. Anthony will walk through our full cross-model leaderboard next.

---

### Slide 10: Unified Five-Paradigm Quantitative Benchmark (~1:40) - ANTHONY
> Slide 10 brings all five paradigms together on the same 40 geographically separated test frames. Across Panels A and B, zero-shot SegFormer-B0 decisively leads overall segmentation quality, achieving 95.8% pixel accuracy, 0.950 Navigable IoU, 0.727 Obstacle IoU, 0.839 Macro mIoU, and 0.826 Obstacle F1. Look how large the gap is compared to both DBSCAN at 0.137 Obstacle F1 and frozen MobileNetV2 plus K-Means at 0.182.
>
> Panel C on the right plots the operational engineering frontier: CPU throughput in frames per second horizontally against Macro mIoU vertically. Both DBSCAN and MobileNetV2 plus K-Means sit in the dominated lower-left quadrant, slow and inaccurate. Two clear Pareto-optimal options emerge depending on onboard compute: our tuned Random Forests on the far right at 17.7 to 17.9 FPS and 0.69 to 0.70 Macro mIoU for ultra-constrained CPU loops, and SegFormer-B0 at the top with a +0.14 Macro mIoU leap running at 10.3 to 11.7 FPS on CPU. Manuel will show what those differences look like visually on Slide 11.

---

### Slide 11: Qualitative Side-by-Side Comparison (~1:25) - MANUEL
> Metrics tell half the story, and Figure 4 tells the visual truth immediately across four diverse held-out scenes rendered at their uniform 8:3 aspect ratio.
>
> Focus on Test #0 in the top row, featuring heavy tree shadows and a parked electric scooter along the right curb. DBSCAN collapses the entire frame into one solid red block. K-Means fractures the shadowed sidewalk into five disconnected color zones. MobileNetV2 plus K-Means turns smooth pavement into speckled green and blue texture noise. Our tuned Random Forest recovers the true teal sidewalk corridor and upper obstacle boundaries in native four-class colors, though with fine per-pixel speckle across bright patches.
>
> Now look at SegFormer-B0 on the far right: it completely ignores the dappled tree shadows across the walkway while cleanly isolating the scooter and curb edge as obstacles wrapped in a narrow slate Unknown caution margin. That same pattern repeats across tactile warning tiles in Test #263 and mixed walkway junctions in Test #404. Anthony will now walk through our safety threshold sweep and failure diagnostics.

---

### Slide 12: Safety-Coverage Engineering: Confidence Sweep (~1:35) - ANTHONY
> Sweeping the softmax confidence threshold `tau` from 0.50 up to 0.90 across all 40 test frames turns abstention into a measurable engineering control dial, summarized here in Table 6 and the three top KPI cards.
>
> Comparing raw ungated SegFormer-B0 against our baseline safety gate at `tau = 0.60`, routing just 5.33% of lowest-confidence pixels into the conservative Unknown zone lifts **Obstacle Recall by +6.53 percentage points**, jumping from 80.49% raw to 87.02% gated. Crucially, that extra collision safety costs virtually nothing in traversable path coverage: Navigable IoU drops by only 0.006, from 0.950 to 0.944.
>
> Pushing the threshold higher traces a smooth, predictable curve: at `tau = 0.80`, Obstacle Recall reaches 91.84% with 11.94% Unknown pixels; at `tau = 0.90`, Obstacle Recall reaches **93.62%** with 16.93% Unknown pixels. Rather than locking a robot to one static threshold, operators can cruise efficiently at `tau = 0.60` on open daylight sidewalks and dynamically tighten `tau` to 0.80 or 0.90 in crowded crosswalks, sunburst glare, or rainy twilight while scaling down speed.

---

### Slide 13: Failure-Mode Diagnostics & Domain Limitations (~1:25) - ANTHONY
> Rigorous engineering requires inspecting both your strongest and weakest frames. Figure 6 contrasts SegFormer-B0's best obstacle-detection frame on the bottom against its lowest Obstacle F1 frame on the top.
>
> On the bottom row, Test #562 features a parked motorcycle and overgrown vegetated curb beside a concrete sidewalk. Zero-shot SegFormer-B0 achieves 0.98 Obstacle F1 and 0.98 Navigable IoU with crisp boundary confidence.
>
> On the top row, Test #158 shows an open red-painted bike lane with a single narrow black bollard near the top right. SegFormer scores 0.98 Navigable IoU on the open path, yet Obstacle F1 drops to 0.17 because obstacles occupy under 1% of the frame and two Cityscapes domain-shift gaps appear: first, car-height dashcam training differs from a 0.5-meter sidewalk camera angle, occasionally missing flat curb edges or tagging bollards as pedestrians; second, Cityscapes has no native `Cycle_Path` class, merging bike lanes into road. Look closely at the confidence heatmap on the top right, however: softmax confidence dips visibly right along the bollard and curb edge, confirming uncertainty estimation flags out-of-domain geometry even when top-1 labels wobble.

---

### Slide 14: Accomplishments & Three-Phase Next-Step Plan (~1:20) - ANTHONY
> Stepping back, Group 5 delivered three core accomplishments: a clean, leakage-free five-paradigm perception benchmark over 9,795 real mobile robot frames anchored at `SEED = 42`; a verified CPU speed-accuracy Pareto frontier comparing tuned and Top-5 pruned Random Forests against SegFormer-B0; and quantitative proof that confidence-gated abstention lifts zero-shot Obstacle Recall from 80.5% up to 87.0% to 93.6%.
>
> To move this validated capstone prototype into a production delivery robot stack, we recommend a focused three-phase engineering roadmap. In **Phase 1**, weeks one through three, swap SegFormer-B0's 19-class Cityscapes head for the four native ITU classes and fine-tune directly on all 8,539 official training masks using class-weighted Dice and cross-entropy loss, eliminating perspective shift and restoring native cycle-lane compliance. In **Phase 2**, weeks four through six, export fine-tuned weights to ONNX and FP16 or INT8 TensorRT on an edge GPU like NVIDIA Jetson Orin Nano to exceed 30 FPS with temporal smoothing. Finally, in **Phase 3**, weeks seven through ten, fuse RGB safety masks with 2D LiDAR or stereo depth for metric range and wire the Unknown uncertainty mask directly into an action-shielded RL or MPC speed controller. Manuel, over to you to close us out.

---

### Slide 15: Team Contributions, Repository & Closing (~1:00) - MANUEL (Project Lead)
> Thanks Anthony. Finally, Slide 15 documents our Group 5 contributions, public repository artifacts, core literature references, and transparent academic AI tool disclosure.
>
> I originated this project topic, set up and maintained our GitHub repository, and developed the initial dataset ingestion, classical clustering, MobileNetV2 hybrid, and SegFormer four-zone safety-mapping pipelines; Anthony partnered on reproducibility hardening, official area-based ground-truth validation, the validation-tuned Random Forest and feature-selection ablation, threshold sensitivity sweeps, and final report, slide, and script packaging.
>
> Every notebook cell, CSV benchmark, and 300-DPI figure is publicly available and reproducible from top to bottom in our GitHub repository. Thank you Dr. Van Benschoten and classmates for watching Group 5's final presentation!
