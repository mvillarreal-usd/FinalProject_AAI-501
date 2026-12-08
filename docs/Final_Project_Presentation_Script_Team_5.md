# AAI-501 Final Team Project Presentation Script (Group 5)
## AI-Based Semantic Segmentation for Autonomous Mobile Robot Navigation

**Target Duration:** ~21.5 minutes (cleanly inside Assignment 7.2's mandatory **20 to 30 minute** window with a ~1.5-minute safety buffer above 20:00)  
**Speaking Pace Calibration:** ~130 words per minute (natural executive + technical walk-through)  
**Presenters (Equal 1/3 Split, 5 Slides Each, Only 5 Handoffs):**
- **Manuel Amadeo Villarreal** (Project Lead): Slides 1-3 & 9-10 (5 slides, ~7:10)
- **Kara Coursey** (Literature & Narrative Lead): Slides 4-6 & 14-15 (5 slides, ~7:10)
- **Anthony S. Candelas** (Validation & Docs Lead): Slides 7-8 & 11-13 (5 slides, ~7:10)

**Deck Files:** `docs/Final-Project-Presentation-Team-5.pptx` & GitHub-readable `docs/Final-Project-Presentation-Team-5.pdf` (15 slides)

---

### Quick Recording Checklist (Group 5 Session)
1. **3-Speaker Audio & Screen Check:** Record via Zoom or OBS at 1920x1080; run a 10-second mic check so Manuel, Kara, and Anthony match volume levels cleanly.
2. **Pacing Markers:** Aim to finish **Slide 3 around 4:15** (Manuel -> Kara), **Slide 6 around 8:50** (Kara -> Anthony), **Slide 10 around 14:35** (Manuel -> Anthony), and **Slide 15 around 21:30** (never under 20:00).
3. **Post-Recording Upload:** Upload the MP4 to YouTube (Unlisted) or Vimeo, paste the live link into the gold box on **Slide 1** of `Final-Project-Presentation-Team-5.pptx`, re-export the companion PDF, and have one Group 5 member submit on Canvas before **Monday, December 7 at 11:59 PM PT**.

---

## Slide-by-Slide Speaking Script (15 Slides, Balanced 5 / 5 / 5 Split)

### Slide 1: Title Slide (~0:55) - MANUEL
> Good evening Dr. Van Benschoten and classmates. Welcome to Group 5's final project presentation for AAI-501: **AI-Based Semantic Segmentation for Autonomous Mobile Robot Navigation**. My name is Manuel Amadeo Villarreal, and I am presenting alongside my teammates Anthony Candelas and Kara Coursey.
>
> In this capstone, our team investigated how autonomous sidewalk delivery robots visually distinguish traversable walkways from static and dynamic obstacles using only a standard front-facing RGB camera. Over the next twenty-one minutes, we will share the presentation evenly across all three of us: walking through the operational problem, our dataset of nearly ten thousand real robot camera frames, a fair head-to-head benchmark spanning five unsupervised and supervised AI paradigms, our confidence-gated safety architecture, and a phased deployment roadmap. Every line of executed code, CSV benchmark table, and figure is publicly archived in the GitHub repository linked right here on Slide 1. Let's dive in.

---

### Slide 2: 1. Problem Definition & Five-Paradigm Architecture (~1:40) - MANUEL
> When most people picture autonomous robots, they imagine clean indoor warehouses with painted aisles and uniform overhead lighting. Last-mile sidewalk delivery robots, service bots, and campus couriers operate in a much harder environment. From a camera mounted just 0.4 to 0.6 meters above the pavement, they navigate dappled tree shadows, cracked bricks, tactile warning strips, parked scooters, narrow metal bollards, pedestrians, and red bike lanes.
>
> Traditional navigation stacks depend heavily on active ranging sensors like LiDAR and sonar. While dependable for rigid vertical structures, active ranging suites inflate per-unit fleet hardware cost and power draw, and they often struggle to differentiate flat ground surface textures or low-profile conditional hazards. Passive monocular RGB semantic segmentation offers a low-cost complement or alternative for rich scene understanding. Equally critical is the asymmetric cost of perception errors: conservatively flagging an empty sidewalk tile as caution slows delivery by a fraction of a second, whereas missing a curb edge or bollard risks a collision and public liability.
>
> To answer the four core engineering questions on the top right, we engineered the five-stage progression across the bottom: Stage 1 K-Means and Stage 2 DBSCAN for classical unsupervised clustering; Stage 3 frozen MobileNetV2 convolutional features with PCA and K-Means; Stage 4 an in-domain supervised Random Forest with leak-free hyperparameter tuning and feature selection; and Stage 5 pretrained SegFormer-B0 paired with a four-zone confidence safety mapper.

---

### Slide 3: 2. Dataset Characterization & Leakage-Free Splits (~1:30) - MANUEL
> To evaluate all five approaches on authentic operational footage rather than synthetic toys, we used the Mobile Robot Segmentation Dataset on Kaggle, recorded by an autonomous campus delivery robot at Istanbul Technical University.
>
> The dataset contains 9,795 real outdoor RGB frames. Originally captured at 1280 by 720, the top 240 rows of irrelevant sky are cropped away, leaving wide 1280 by 480 panoramic navigation views. Every image is paired one-to-one with a pixel-level ground-truth semantic mask across four official classes: Other for obstacles, pedestrians, bollards, buildings, and vegetation; Road; Sidewalk; and Cycle Path.
>
> Rather than shuffling sequential video frames randomly, which leaks near-identical walkways from training into testing, we strictly enforced the dataset's official geographically separated partitions: 8,539 training frames for development tuning and supervised model fitting, 687 area-based test frames captured in separate campus zones reserved purely for evaluation, and 569 supplementary waypoint frames. Looking at Figure 1 on the right, you can see how demanding real scenes are, from heavy tree shadows and parked scooters in Test #0 to tactile paving in Test #263 and red bike lanes in Test #404. I will now hand it over to Kara to walk through our exploratory data analysis and unsupervised modeling stages.

---

### Slide 4: 3. EDA: Class Imbalance, Stressors & Evaluation Protocol (~1:40) - KARA
> Thanks Manuel. Aggregating all 687 official held-out test masks, totaling over 422 million labeled pixels in Figure 2, surfaced two findings that shaped our entire evaluation design.
>
> First, look at Panel A: this is a heavily imbalanced segmentation problem. Navigable surfaces make up 84.5% of all pixels, led by Sidewalk at 56.9%, Road at 18.1%, and Cycle Path at 9.5%. Meanwhile, the Other class containing physical obstacles accounts for just 15.5% of pixels, yet obstacles appear in 99.7% of all test frames. That creates a classic accuracy trap: a naive model predicting every pixel as navigable scores 84.5% accuracy while colliding with every hazard. That is why Obstacle IoU, Obstacle Recall, and Obstacle F1 anchor our safety evaluation.
>
> Second, Panels B and C confirm harsh outdoor stressors in the official metadata tags: 442 Sunny frames with dappled shadows, 151 Cloudy, 50 Sunburst lens glare, 42 Rainy, 21 Crowd, and 13 Motion Blur, creating overlapping mid-tone RGB densities plus a specular glare spike right at 1.0.
>
> On reproducibility, we locked global randomness at `SEED = 42`, ran clean sequential execution in `float64` with `1e-12` guards, and scored every paradigm on the same 40 area-based test frames. Unsupervised clusterers receive a generous per-image oracle alignment upper bound, while Random Forest and SegFormer-B0 receive zero oracle access and are evaluated purely out-of-sample.

---

### Slide 5: 4. Classical Unsupervised Clustering: K-Means & DBSCAN (~1:45) - KARA
> Moving into Stages 1 and 2, we evaluated K-Means and DBSCAN on a tractable 128 by 96 grid across three pixel feature configurations: normalized raw RGB, RGB augmented with spatial XY coordinates weighted at `alpha = 0.5` to encourage local cohesion, and 3 by 3 max-pooled RGB to damp fine noise. We swept `k` across 3, 5, and 8 for K-Means and radius `eps` across 0.03, 0.06, and 0.10 for DBSCAN strictly on 8 official training dev frames, choosing the top Silhouette setting retaining at least 80% non-noise coverage before evaluating on the 40 held-out test frames.
>
> The KPI tiles and table expose a critical methodological lesson: internal cluster metrics alone can mask complete operational failure. On RGB and RGB+XY, DBSCAN produced positive Silhouette scores of 0.11 to 0.12 and Davies-Bouldin scores near 1.0. Yet inspecting Largest Cluster Share shows continuous pavement brightness gradients chaining 98.2% to 98.8% of all pixels into one monolithic cluster. Against ground truth, DBSCAN's Obstacle F1 drops to 0.098 to 0.137, missing nearly every real hazard.
>
> Adding spatial coordinates to K-Means (`rgb_xy`, `k = 8`) raised Silhouette to 0.371, balanced cluster sizes below 20%, and reached an oracle upper-bound Obstacle F1 of 0.656. Even so, coordinate vectors impose rigid geometric splits misaligned with physical obstacle edges, sunlit and shaded sidewalks still fracture, and arbitrary frame-to-frame cluster IDs prevent safe autonomous deployment without external labels.

---

### Slide 6: 5. Deep Feature Hybrid: MobileNetV2 + PCA + K-Means (~1:25) - KARA
> Stage 3 tested our second engineering question: if raw color pixels are fooled by outdoor shadows, can learned convolutional features from a lightweight embedded backbone give K-Means cleaner object boundaries?
>
> We resized frames to 512 by 192 preserving the native 8:3 panoramic ratio and extracted mid-level feature maps from frozen ImageNet MobileNetV2, which uses depthwise separable convolutions and inverted residuals for mobile efficiency. Truncating at `block_3_expand_relu` produced 144 channels across a 48 by 128 grid. We standardized and compressed those channels using 16-component PCA retaining 77.74% of variance, then clustered with K-Means (`k = 5`) both without spatial cues (`CNN`) and with spatial weighting 2.0 (`CNN_XY`).
>
> Ground-truth evaluation disproved that hypothesis. Oracle Obstacle F1 fell to 0.175 without spatial cues and 0.182 with spatial cues, while CPU latency became the slowest in our study at 498 milliseconds per frame, or 2.0 FPS. Mid-level filters fire on brick seams, leaf edges, and tactile bumps rather than whole objects. Without a trained semantic decoder head, clustering deep activations adds texture speckle instead of clarity, motivating supervised learning next. Anthony will now cover our Random Forest models.

---

### Slide 7: 6. In-Domain Supervised Random Forest: Tuning & Feature Ablation (~1:40) - ANTHONY
> Thanks Kara. Because our dataset supplies 8,539 labeled training masks, Stage 4 asked how well an interpretable, CPU-friendly supervised Random Forest performs when trained directly in-domain on the robot's own low camera perspective.
>
> We engineered 12 pixel features at 128 by 96 resolution: normalized RGB, HSV hue, saturation, and value to isolate colored bike lanes and foliage under shadows, normalized X and Y perspective coordinates encoding ground-plane horizon geometry, plus 5 by 5 luminance mean, local texture standard deviation, Sobel edge magnitude, and 3 by 3 local maximum.
>
> To tune hyperparameters rigorously with zero test leakage, we sampled 150,000 labeled pixels across 250 official training frames and swept six ensemble configurations across 25 disjoint validation frames from `train`. Validation Macro mIoU climbed monotonically from 0.617 at 50 trees and depth 10 up to 0.646 at 150 trees, unrestricted depth, and `min_samples_leaf = 4`, training in 3.59 seconds. On the 40 held-out test frames, this tuned Random Forest led every model in CPU speed at 17.9 FPS (55.8 ms), delivering 89.8% accuracy, 0.700 Macro mIoU, and 75.6% true out-of-sample Obstacle Recall.
>
> Pruning 58% of inputs down to the Top-5 features (Hue, Y_pos, B, Local_Std, Saturation) eliminated Sobel gradients and max filters and cut training time by 31% while retaining 98.7% of full Macro mIoU (0.690). Dropping further to Top-3 removes texture and saturation, causing a sharp -0.049 Macro mIoU cliff.

---

### Slide 8: 7. Random Forest Diagnostics: Feature Importance & 4-Class Generalization (~1:20) - ANTHONY
> Figure 5 lets us inspect what that tuned Random Forest actually learned. In Panel B in the middle, the Top-5 selected features appear in teal against the seven pruned channels in slate: Hue leads Gini importance at 0.141, followed by vertical perspective coordinate `Y_pos` at 0.119, Blue at 0.095, local texture standard deviation at 0.094, and Saturation at 0.093. That aligns with physical scene geometry: chromatic hue and saturation separate red cycle lanes and green foliage from grey concrete, while vertical frame height separates foreground walkways from upper-frame walls and distant hazards.
>
> Panel C on the right presents our normalized four-class confusion matrix on held-out test scenes. Random Forest performs strongly on native Sidewalk (F1 0.806, 81% recall) and Other obstacles (F1 0.682, 70% recall). Where pixel-independent ensembles hit a ceiling is Road (F1 0.454) and Cycle Path (F1 0.370), because classifying pixels individually lacks broad spatial context. That motivates why a hierarchical Vision Transformer is such an important architectural leap. Manuel, back to you for SegFormer-B0 and our visual comparison.

---

### Slide 9: 8. SegFormer-B0 & Confidence-Gated Navigation Safety Mapper (~1:40) - MANUEL
> Thanks Anthony. In Stage 5, we moved to modern deep semantic segmentation using pretrained `SegFormer-B0` fine-tuned on the 19-class Cityscapes urban driving benchmark. SegFormer fits embedded mobile robotics particularly well: its hierarchical Mix Transformer encoder uses self-attention to capture both fine local edges and long-range global walkway context without rigid positional encodings, while its lightweight All-MLP decoder keeps total model size to just 3.72 million parameters. Running at 512 by 192 with bilinear upsampling back to full 1280 by 480 navigation resolution on desktop CPU, it delivers 11.7 FPS raw and 10.3 FPS with safety mapping, averaging 94.03% softmax confidence across our 40 test frames.
>
> Rather than steering a sidewalk delivery robot directly off 19 automotive driving labels, our primary system-level engineering contribution is the four-category robotic safety mapper on the right. Cityscapes road and sidewalk map to **Potentially Navigable**; pedestrians, vehicles, poles, walls, buildings, and vegetation map to **Potential Obstacle**; unpaved terrain maps to **Conditional Navigation**; and sky maps to **Unknown**.
>
> Crucially, our softmax confidence safety gate routes any pixel with top probability below `tau = 0.60` directly into **Unknown**. Across held-out test frames, pixels partition cleanly into 83.7% Navigable, 8.7% Obstacle, 2.3% Conditional, and 5.3% Unknown, building fail-closed caution directly into perception.

---

### Slide 10: 9. Qualitative Side-by-Side Visual Comparison (~1:25) - MANUEL
> Slide 10 puts all five paradigms side by side visually in Figure 4 across four diverse held-out campus scenes rendered at their uniform 8:3 panoramic aspect ratio.
>
> Start with Test #0 in the top row, featuring heavy dappled tree shadows across concrete pavement and a parked electric scooter along the right curb. DBSCAN collapses almost the entire frame into one solid red block. K-Means fractures the shadowed walkway into five disconnected color zones. MobileNetV2 plus K-Means turns smooth pavement into speckled green and blue texture noise. Our tuned Random Forest recovers the teal sidewalk corridor and upper obstacle outline in native four-class colors, though fine pixel speckle remains across bright patches.
>
> Now compare SegFormer-B0 on the far right: its multi-scale self-attention completely ignores the tree shadows across the walkway while cleanly isolating the parked scooter and curb edge as obstacles wrapped in a crisp slate Unknown caution margin. That same structural clarity repeats across tactile warning tiles in Test #263 and mixed walkway junctions in Test #404. Anthony will now walk through our unified quantitative leaderboard, safety sweep, and failure diagnostics.

---

### Slide 11: 10. Unified Quantitative Benchmark Across All Five Paradigms (~1:35) - ANTHONY
> Thanks Manuel. Slide 11 brings all five paradigms together quantitatively on the same 40 geographically separated test frames. Across Panels A and B of Figure 3 and the leaderboard table below, zero-shot SegFormer-B0 decisively leads overall segmentation fidelity, achieving 95.8% pixel accuracy, 0.950 Navigable IoU, 0.727 Obstacle IoU, 0.839 Macro mIoU, and 0.826 Obstacle F1. Notice how wide the performance separation is against DBSCAN at 0.137 Obstacle F1 and frozen MobileNetV2 plus K-Means at 0.182.
>
> Panel C on the right plots the operational speed-accuracy Pareto frontier: CPU throughput in frames per second horizontally against Macro mIoU vertically. Both DBSCAN and MobileNetV2 plus K-Means sit in the dominated lower-left quadrant, both slow and inaccurate. Two distinct Pareto-optimal choices emerge depending on onboard fleet hardware: our tuned Random Forests on the far right at 17.7 to 17.9 FPS and 0.69 to 0.70 Macro mIoU for ultra-constrained CPU control loops, and SegFormer-B0 at the top delivering a decisive +0.14 Macro mIoU accuracy leap at 10.3 to 11.7 FPS on desktop CPU. That clear Pareto curve lets robotics teams select their model strictly by edge compute budget.

---

### Slide 12: 11. Safety-Coverage Engineering: Confidence Threshold Sweep (~1:35) - ANTHONY
> Sweeping the softmax confidence threshold `tau` from 0.50 up to 0.90 across all 40 test frames turns uncertainty abstention into a measurable safety control dial, summarized here in Table 6 and the top KPI tiles.
>
> Comparing raw ungated SegFormer-B0 against our baseline safety gate at `tau = 0.60`, routing just 5.33% of lowest-confidence pixels into the conservative Unknown zone lifts **Obstacle Recall by +6.53 percentage points**, jumping from 80.49% raw to 87.02% gated. Crucially, that extra collision safety costs virtually nothing in traversable path coverage: Navigable IoU changes by only 0.006, from 0.950 down to 0.944.
>
> Pushing the threshold higher traces a smooth, predictable safety curve: at `tau = 0.80`, Obstacle Recall reaches 91.84% with 11.94% Unknown pixels; at `tau = 0.90`, Obstacle Recall reaches **93.62%** with 16.93% Unknown pixels. Rather than locking a delivery robot to one rigid setting, fleet operators can cruise efficiently at `tau = 0.60` on open daylight sidewalks and dynamically tighten `tau` to 0.80 or 0.90 in crowded crosswalks, sunburst glare, or rainy twilight while scaling down travel speed.

---

### Slide 13: 12. Failure-Mode Diagnostics & Cross-Domain Limitations (~1:25) - ANTHONY
> Rigorous engineering requires auditing both your strongest and weakest frames. Figure 6 contrasts SegFormer-B0's strongest obstacle-detection frame on the bottom against its lowest Obstacle F1 frame on the top.
>
> On the bottom row, Test #562 features a parked motorcycle and overgrown vegetated curb beside a concrete sidewalk. Zero-shot SegFormer-B0 delivers 0.98 Obstacle F1 and 0.98 Navigable IoU with crisp boundary confidence.
>
> On the top row, Test #158 shows an open red-painted bike lane with one narrow black bollard near the top right. SegFormer still scores 0.98 Navigable IoU on the open corridor, yet Obstacle F1 drops to 0.17 because obstacles occupy under 1% of the frame and two Cityscapes domain-shift gaps appear: first, car-height dashcam training differs from a 0.5-meter sidewalk camera angle, occasionally missing flat curb edges or tagging bollards as pedestrians; second, Cityscapes lacks a native `Cycle_Path` class, merging bike lanes into road. Look closely at the confidence heatmap on the top right, however: softmax confidence dips visibly along the bollard and curb edge, confirming uncertainty gating flags out-of-domain geometry even when top-1 labels wobble. Kara will now close us out with our accomplishments, deployment roadmap, and team contributions.

---

### Slide 14: 13. Key Accomplishments & Three-Phase Next-Step Plan (~1:25) - KARA
> Thanks Anthony. Stepping back, Group 5 delivered three core accomplishments: a clean, leakage-free five-paradigm perception benchmark over 9,795 real mobile robot frames anchored at `SEED = 42`; a verified CPU speed-accuracy Pareto frontier comparing tuned and Top-5 pruned Random Forests against SegFormer-B0; and quantitative proof that confidence-gated abstention lifts zero-shot Obstacle Recall from 80.5% up to 87.0% to 93.6% while preserving traversable path coverage.
>
> To transition this validated capstone prototype into a field-ready autonomous delivery stack, we recommend a structured three-phase roadmap. In **Phase 1**, weeks one through three, swap SegFormer-B0's 19-class Cityscapes decoder for the four native ITU classes and fine-tune directly on all 8,539 official training masks using class-weighted Dice and cross-entropy loss, eliminating car-camera perspective shift and restoring native cycle-lane compliance. In **Phase 2**, weeks four through six, export fine-tuned weights to ONNX and FP16 or INT8 TensorRT on embedded hardware like NVIDIA Jetson Orin Nano to exceed 30 FPS with lightweight temporal smoothing. Finally, in **Phase 3**, weeks seven through ten, fuse visual safety masks with 2D LiDAR or stereo depth for metric obstacle range and wire the Unknown confidence channel directly into an action-shielded reinforcement learning or MPC velocity controller.

---

### Slide 15: 14. Team Collaboration, Contributions & Closing (~1:05) - KARA
> Finally, Slide 15 summarizes Group 5's collaboration, public repository artifacts, core literature references, and transparent academic AI tool disclosure.
>
> Manuel Amadeo Villarreal served as Project Lead, originating the topic and GitHub repository, implementing dataset ingestion, classical clustering, the MobileNetV2 hybrid, and the SegFormer four-zone safety mapper; Anthony S. Candelas led reproducibility hardening, area-based ground-truth validation, the tuned Random Forest and feature ablation, threshold sweeps, and final compilation; and I contributed the initial narrative draft contrasting active ranging sensors against passive RGB segmentation, literature synthesis across classical, convolutional, and transformer paradigms, and cross-paradigm review, with all three of us sharing this presentation evenly at five slides each.
>
> Every notebook cell, CSV table, 300-DPI figure, and the 10-page APA 7 report is publicly archived in our GitHub repository. Thank you Dr. Van Benschoten and classmates for watching!
