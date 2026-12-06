# AAI-501 Final Team Project Presentation Script (Group 5)
## AI-Based Semantic Segmentation for Autonomous Mobile Robot Navigation

**Target Duration:** 24 to 26 minutes (strictly inside Assignment 7.2's **20 to 30 minute** requirement)  
**Speaking Pace Calibration:** ~130 words per minute (natural conversational executive + technical cadence)  
**Presenters:** Manuel Amadeo Villarreal (Project Lead, ~12.5 min across 9 slides) & Anthony S. Candelas (~12.5 min across 9 slides)  
**Deck File:** `docs/Final-Project-Presentation-Team-5.pptx` (18 slides)

---

### Pre-Recording Checklist (For Tonight's Session)
1. **Audio & Video Check:** Use Zoom (Local Record -> Speaker View or Side-by-Side Screen Share) or OBS at 1920x1080; do a 10-second mic balance check so Manuel and Anthony have matched volume levels.
2. **Timer Cue:** Keep a silent stopwatch visible; aim to cross **Slide 9 at ~12:30** so you finish cleanly between **24:00 and 27:00**.
3. **Post-Recording Upload:** Upload the MP4 to YouTube (Unlisted) or Vimeo, paste the live link into the gold box on **Slide 1** of `Final-Project-Presentation-Team-5.pptx`, verify the link opens in an incognito tab, and finalize **Slide 18** + **Report Appendix A** before one teammate submits on Canvas before **Monday, December 7 at 11:59 PM PT**.

---

## Slide-by-Slide Speaking Script

### Slide 1: Title Slide (~0:45) - MANUEL (Project Lead)
> Good evening Dr. Van Benschoten and classmates. Thank you for watching Group 5's final project presentation for AAI-501: **AI-Based Semantic Segmentation for Autonomous Mobile Robot Navigation**. My name is Manuel Amadeo Villarreal, and I am joined by my teammate Anthony Candelas.
>
> In this project, we investigated how autonomous sidewalk delivery robots can visually understand messy, real-world outdoor walkways using only a standard front-facing RGB camera. Over the next twenty-five minutes, we will walk you through the business problem, our dataset of nearly ten thousand real robot camera frames, a head-to-head comparison of five different AI and machine learning paradigms, our safety-focused uncertainty engineering, and a clear roadmap for moving this prototype into real-world deployment. All of our code, executed notebooks, and verified benchmark results are publicly available in the GitHub repository shown here on the title slide. Let's jump right into the problem.

---

### Slide 2: Problem Definition & Business Motivation (~1:30) - MANUEL
> When people think of autonomous robotics, they often picture controlled warehouse floors with painted gridlines and predictable overhead lighting. Last-mile sidewalk delivery robots face a completely different world. They operate on shared urban walkways filled with dappled tree shadows, cracked bricks, tactile paving strips, parked scooters, narrow metal bollards, pedestrians, and dedicated bike lanes.
>
> From a business and product engineering perspective, perception drives both unit economics and liability. Full 3D LiDAR suites provide great obstacle sensing, but they significantly inflate per-robot hardware cost and power draw on compact sidewalk platforms. That creates a major incentive to extract maximum reliability from low-cost monocular RGB cameras.
>
> Equally important is the asymmetric cost of perception errors. If a robot conservatively misclassifies a patch of empty sidewalk as an obstacle, it slows down or reroutes for a second, costing a tiny fraction of delivery efficiency. If it misses a low bollard, curb edge, or pedestrian's foot, that false negative risks a physical collision, property damage, and public trust loss. On the right side of the slide, you can see our six-part agenda for today: after I frame our five-model architecture and dataset, Anthony will cover our exploratory analysis and evaluation rigor, and we will trade off walking through each modeling family, our benchmark findings, failure modes, and next steps.

---

### Slide 3: Research Objectives & Five-Paradigm Architecture (~1:30) - MANUEL
> Rather than jumping straight to a single black-box neural network, we structured this capstone around four concrete engineering questions that directly connect the techniques we learned throughout AAI-501.
>
> First, can classical label-free clustering algorithms like K-Means and DBSCAN reliably separate navigable paths from obstacles without any manual annotation? Second, if we swap raw pixel colors for frozen pretrained convolutional features from MobileNetV2, do those richer deep features automatically yield cleaner unsupervised clusters? Third, how does a lightweight, fast in-domain supervised Random Forest trained on local robot masks compare against a zero-shot pretrained Vision Transformer like SegFormer-B0? And fourth, when we deploy a foundation model trained on car dashcams onto a low sidewalk robot, can a softmax confidence gate safely route uncertain pixels into an Unknown caution zone to boost obstacle recall?
>
> Across the bottom of the slide, you see our five-stage experimental progression: Stage 1 K-Means, Stage 2 DBSCAN, Stage 3 MobileNetV2 with PCA and K-Means, Stage 4 an in-domain supervised Random Forest, and Stage 5 pretrained SegFormer-B0 paired with our four-category robotic safety mapper.

---

### Slide 4: Dataset Characterization & Leakage-Free Splits (~1:30) - MANUEL
> To test these questions on authentic operational data rather than synthetic or toy images, we used the Mobile Robot Segmentation Dataset hosted on Kaggle, collected by an autonomous campus delivery robot at Istanbul Technical University.
>
> The dataset contains 9,795 real outdoor RGB frames. Originally captured at 1280 by 720, the dataset crops off the top 240 rows of irrelevant sky, leaving a wide 1280 by 480 ground-and-horizon navigation view. Crucially, every single one of those 9,795 images is paired one-to-one with a pixel-level ground-truth semantic mask across four official classes: Other, which captures obstacles, pedestrians, bollards, walls, and vegetation; Road; Sidewalk; and Cycle Path.
>
> One major methodological upgrade we implemented during validation was switching from a random frame split to the dataset's official geographically separated partitions: 8,539 training frames for development and supervised fitting, 687 area-based held-out test frames captured in separate physical locations so correlated sequential video frames never leak across splits, and 569 waypoint-sampled supplementary frames. Looking at Figure 1 on the right, you can immediately see the diversity of real sidewalk scenes, from heavy tree shadows and parked scooters to tactile paving, wet glare, and red bike lanes. I will now hand it over to Anthony to walk through our exploratory data analysis and evaluation design.

---

### Slide 5: EDA: Imbalance & Environmental Stressors (~1:30) - ANTHONY
> Thanks Manuel. When we aggregated pixel-level statistics across all 687 official held-out test masks, over 422 million pixels in total, two crucial dataset characteristics jumped out immediately in Figure 2.
>
> First, look at Panel A: this is a heavily imbalanced segmentation problem. Combined navigable surfaces make up 84.51% of all pixels, led by Sidewalk at 56.9%, Road at 18.1%, and Cycle Path at 9.5%. Meanwhile, the Other class containing actual physical obstacles and non-drivable background makes up just 15.49% of pixels, even though obstacles appear in 99.7% of frames. That creates a classic accuracy trap: a naive model that labels every pixel as navigable achieves 84.5% pixel accuracy while crashing into every obstacle on campus. That is why we anchor our evaluation on Obstacle IoU, Obstacle Recall, and Obstacle F1 rather than raw accuracy alone.
>
> Second, Panels B and C highlight real environmental stressors from the official metadata tags. Out of 687 test frames, 442 are tagged Sunny with harsh dappled shadows, 151 Cloudy, 50 Sunburst lens glare, 42 Rainy with wet reflections, 21 Crowd, and 13 Motion Blur. In Panel C, the RGB channel distributions overlap heavily across the mid-tones with a sharp specular glare spike right at 1.0, immediately signaling why raw color thresholds alone are fragile outdoors.

---

### Slide 6: Reproducibility Hardening & Evaluation Protocol (~1:30) - ANTHONY
> Before running our final comparisons, we performed a rigorous engineering audit of our code pipeline to ensure complete reproducibility and fair benchmarking across all five model families.
>
> On the left, we locked global randomness at `SEED = 42`, eliminated out-of-order execution and function shadowing, enforced IEEE 754 `float64` precision with epsilon guards against division by zero, and verified that every single cell executes cleanly top to bottom without stale tables. Most importantly, every one of our five model families is evaluated on the same deterministic sample of 40 geographically separated frames from the official area-based test split.
>
> On the right, we enforced a strict methodological distinction between unsupervised and supervised evaluation. Because unsupervised clusterers assign arbitrary numeric cluster IDs rather than semantic names, we evaluate K-Means, DBSCAN, and MobileNetV2-plus-K-Means using per-image majority-vote oracle alignment. That represents a generous upper bound on whether the clusters even separate paths from obstacles. By contrast, our in-domain Random Forest and zero-shot SegFormer-B0 receive zero oracle access and are scored purely out-of-sample across binary navigability IoU, collision-safety Obstacle Recall and F1, and per-frame CPU throughput in frames per second. Manuel, back to you for the classical clustering results.

---

### Slide 7: Classical Unsupervised Clustering: K-Means & DBSCAN (~1:30) - MANUEL
> Thanks Anthony. Starting with Stage 1 and Stage 2, we evaluated K-Means and DBSCAN across three engineered pixel feature sets on a tractable 128 by 96 grid: raw normalized RGB, RGB plus spatial XY coordinates weighted by alpha equal to 0.5 so nearby pixels stay grouped, and a 3 by 3 local max-pooled RGB representation to damp fine pixel noise.
>
> For K-Means, we swept k across 3, 5, and 8 clusters using 10 initializations per run. For DBSCAN, we swept neighborhood radius epsilon across 0.03, 0.06, and 0.10 with minimum samples fixed at 10. All hyperparameter selection was performed strictly on 8 official training development frames, picking the highest Silhouette setting that preserved at least 80% non-noise coverage before touching the 40 held-out test frames.
>
> The table at the bottom shows our full held-out test diagnostics. Notice how adding spatial coordinates to K-Means improves Silhouette from 0.309 on raw RGB up to 0.371 while lowering Davies-Bouldin from 1.311 down to 0.905. Meanwhile, look closely at the second-to-last column for DBSCAN: Largest Cluster Share sits between 98.2% and 98.8% across every single feature mode. Let's look at why that matters on the next slide.

---

### Slide 8: Unsupervised Findings: Why Silhouette Alone Misleads (~1:30) - MANUEL
> This slide highlights one of the most important analytical findings of our entire study: internal cluster metrics alone can be deeply misleading if you do not pair them with cluster-balance diagnostics and ground-truth checks.
>
> Look at DBSCAN first. On RGB and RGB+XY, DBSCAN produced positive Silhouette scores around 0.11 to 0.12 and a seemingly reasonable Davies-Bouldin score near 1.0. Yet because outdoor pavement transitions smoothly in brightness across neighboring pixels, density reachability chains almost the entire frame into one giant cluster covering over 98% of pixels, leaving less than 2% as tiny speckles. When scored against ground truth, DBSCAN's Obstacle F1 drops to just 0.098 to 0.137, missing almost every real hazard.
>
> K-Means with spatial coordinates (`k = 8`) behaved much more cleanly geometrically, keeping its largest cluster under 20% and reaching an oracle upper-bound Obstacle F1 of 0.656. Even so, visual inspection shows that K-Means splits bright sunlit pavement and dark tree-shaded pavement on the very same sidewalk into completely separate clusters. And because cluster IDs shift unpredictably from frame to frame, a robot cannot deploy unsupervised K-Means directly without an external classifier telling it which cluster represents an obstacle.

---

### Slide 9: Deep Feature Hybrid: MobileNetV2 + PCA + K-Means (~1:30) - MANUEL
> That naturally led us to Stage 3 and our second research question: if raw pixels get fooled by shadows, what happens when we pass full-aspect 512 by 192 images through a frozen ImageNet-pretrained convolutional network, MobileNetV2, extract its intermediate `block_3_expand_relu` feature maps with 144 channels across a 48 by 128 spatial grid, compress them with StandardScaler and 16-component PCA retaining 77.74% of variance, and run K-Means with k equal to 5?
>
> We tested both pure CNN features and CNN features combined with spatial coordinates weighted at 2.0. The empirical outcome was a great scientific surprise that directly disproved our initial hypothesis. Instead of cleaner semantic boundaries, MobileNetV2 plus K-Means achieved an oracle Obstacle F1 of only 0.175 without spatial cues and 0.182 with spatial cues, while running slowest on CPU at 429 milliseconds per frame, or roughly 2.3 FPS.
>
> Why did this happen? Because intermediate convolutional layers like block 3 act as high-frequency texture and edge detectors: they fire heavily on brick seams, scattered leaves, and tactile paving bumps. Without a trained semantic decoder head to pool those features into object categories, K-Means simply groups visually noisy textures. That confirmed we needed genuine supervised semantic supervision, which brings us to Anthony and our in-domain Random Forest baseline.

---

### Slide 10: In-Domain Supervised Baseline: Random Forest (~1:30) - ANTHONY
> Thanks Manuel. Since the official dataset provides 8,539 labeled training masks, our Stage 4 experiment asked: how well can a classic, lightweight, CPU-friendly supervised model perform when trained directly in-domain on the robot's own camera viewpoint?
>
> We engineered a compact 12-feature pixel descriptor combining normalized RGB, HSV hue, saturation, and value to better isolate colored cycle paths and foliage from shadows, normalized X and Y perspective coordinates so the model learns ground-plane horizon geometry, plus four local texture cues: 5 by 5 luminance mean, local texture standard deviation, Sobel edge magnitude, and 3 by 3 local maximum intensity. We sampled 150,000 labeled pixels across 250 official training frames and trained a 120-tree balanced Random Forest in just 2.51 seconds.
>
> Evaluated strictly out-of-sample on the 40 area-based test frames with zero oracle peeking, the Random Forest delivered two standout strengths. First, it was the fastest model in our entire study at 44.8 milliseconds per frame, or 22.3 frames per second on CPU. Second, it achieved 79.6% true out-of-sample Obstacle Recall and 88.6% binary accuracy, beating every single unsupervised baseline on real obstacle recall while natively predicting all four local ITU classes.

---

### Slide 11: Diagnostics: Feature Importance & 4-Class Generalization (~1:30) - ANTHONY
> Figure 5 lets us look directly under the hood of that Random Forest alongside our SegFormer threshold diagnostics. Focus first on Panel B in the middle, showing mean decrease in Gini impurity across our 12 engineered features.
>
> The top feature by a wide margin is Hue at 0.233, followed by vertical perspective coordinate Y_pos at 0.117, Saturation at 0.104, the Blue channel at 0.101, and Local Texture Standard Deviation at 0.077. That aligns closely with physical intuition: red-tinted cycle lanes and green vegetation separate cleanly in Hue and Saturation, while vertical image height strongly separates foreground sidewalk from upper-frame walls and distant obstacles.
>
> Now look at Panel C on the right, the normalized four-class confusion matrix on held-out test images. The Random Forest achieves 73% recall on Other obstacles and 72% recall on Sidewalks, with strong F1 scores of 0.773 for Sidewalk and 0.668 for Other. Where it struggles is separating Road from shadowed background and distinguishing Cycle Path from adjacent Sidewalk, where 34% of cycle-lane pixels spill into Sidewalk because individual pixel classifiers lack wide spatial context. That sets up why a hierarchical Vision Transformer is such a compelling next step. Back to Manuel for Stage 5.

---

### Slide 12: SegFormer-B0 & Confidence-Gated Safety Mapper (~1:45) - MANUEL
> Thank you Anthony. In Stage 5, we moved to modern deep semantic segmentation using pretrained `SegFormer-B0` fine-tuned on the 19-class Cityscapes urban driving benchmark. SegFormer is uniquely well suited for robotics: its hierarchical Mix Transformer encoder extracts multi-scale global context without rigid positional encodings, while its lightweight All-MLP decoder keeps the entire model to just 3.72 million parameters. On a standard desktop CPU at 512 by 192 resolution with bilinear upsampling back to 1280 by 480, SegFormer-B0 runs in 86 milliseconds per frame, or roughly 11.6 FPS, with a high mean softmax confidence of 94.03%.
>
> Beyond running off-the-shelf inference, our key domain adaptation contribution is the four-category robotic navigation safety mapper shown on the right. Instead of forcing a mobile robot to navigate directly off 19 urban driving classes, we map Cityscapes road and sidewalk into **Potentially Navigable**, pedestrians, vehicles, poles, walls, buildings, and vegetation into **Potential Obstacle**, unpaved terrain into **Conditional Navigation**, and sky into **Unknown**.
>
> Critically, we added a softmax confidence safety gate at threshold tau equal to 0.60: any pixel where the model's top class probability falls below 60% is automatically routed to **Unknown**. Across our 40 held-out test frames, pixels cleanly distribute into 83.7% Potentially Navigable, 8.7% Potential Obstacle, 2.3% Conditional Terrain, and 5.3% Unknown. That builds fail-closed engineering directly into perception. Now Anthony will walk through our full cross-model quantitative leaderboard.

---

### Slide 13: Unified Quantitative Benchmark Across All Five Paradigms (~1:30) - ANTHONY
> Bringing all five paradigms together on Slide 13 gives us the clearest executive view of the project. Both Figure 3 across the top and the consolidated metrics table below evaluate every model on the same 40 geographically separated test frames.
>
> Look first at Panel A and Panel B. Zero-shot SegFormer-B0 decisively leads overall segmentation fidelity, reaching 95.77% pixel accuracy, 0.950 Navigable IoU, 0.727 Obstacle IoU, 0.839 Macro mIoU, and 0.826 Obstacle F1. Notice how dramatically deep contextual representations outperform both DBSCAN (Obstacle F1 0.137) and frozen MobileNetV2 plus K-Means (Obstacle F1 0.182).
>
> Panel C plots the real-world engineering frontier: CPU throughput in FPS on the horizontal axis versus Macro mIoU on the vertical axis. You can see two Pareto-optimal choices depending on hardware constraints: our in-domain Random Forest sits far out on the right at 22.3 FPS with solid 79.6% Obstacle Recall for ultra-constrained CPU loops, while SegFormer-B0 sits decisively at the top of accuracy around 11.6 to 13.1 FPS, delivering a massive +0.14 to +0.15 Macro mIoU leap over every classical alternative. Manuel, let's show what those numbers actually look like visually on Slide 14.

---

### Slide 14: Qualitative Side-by-Side Comparison (~1:15) - MANUEL
> Numbers tell one half of the story, and Figure 4 tells the visual truth immediately. Here we display four diverse held-out test scenes side by side at their uniform panoramic aspect ratio: the original camera frame on the far left, the official ground-truth mask second, followed by K-Means, DBSCAN, MobileNetV2 plus K-Means, Random Forest, and SegFormer-B0's confidence-gated navigation mask on the far right.
>
> Look at Test #0 in the top row, which has heavy dappled tree shadows and a parked electric scooter on the right edge. DBSCAN collapses the entire scene into one solid block. K-Means chops the shadowed sidewalk into five disconnected colored blobs. MobileNetV2 plus K-Means turns the pavement into green and blue texture speckles. Random Forest correctly picks up the upper obstacles and sidewalk shape, though with noisy orange speckle across the bright sun patch. Now look at SegFormer-B0 on the far right: it completely ignores the harsh tree shadows across the pavement while cleanly isolating the scooter and curb edge as obstacles with a crisp Unknown boundary margin. The same pattern repeats across Test #263 with tactile paving and Test #404 with textured brick walkways. Anthony will now dive into our confidence safety-gate sweep and failure modes.

---

### Slide 15: Safety-Coverage Engineering: Confidence Threshold Sweep (~1:30) - ANTHONY
> One of our most actionable engineering insights came from sweeping the softmax confidence threshold tau from 0.50 up to 0.90 across all 40 test frames, summarized here in Table 4 and the three KPI cards at the top.
>
> Compare raw ungated SegFormer-B0 against our baseline safety gate at tau equal to 0.60. By simply routing the 5.33% lowest-confidence pixels into the conservative Unknown zone, **Obstacle Recall jumps by +6.53 percentage points**, rising from 80.49% raw to 87.02% gated. What does that extra safety margin cost us in navigable area? Virtually nothing: Navigable IoU drops by only 0.006, from 0.950 to 0.944.
>
> Pushing the threshold higher reveals a smooth, predictable control dial. At tau equal to 0.80, Obstacle Recall reaches 91.84% with 11.94% Unknown pixels; at tau equal to 0.90, Obstacle Recall reaches **93.62%** with 16.93% Unknown pixels. From an operations standpoint, a fleet does not need one static threshold: robots can cruise efficiently at tau equal to 0.60 on open daylight walkways and dynamically tighten tau to 0.80 or 0.90 in crowded crosswalks, sunburst glare, or rainy twilight while scaling down speed.

---

### Slide 16: Failure-Mode Diagnostics & Cross-Domain Limitations (~1:30) - ANTHONY
> Good engineering requires inspecting not only your best results, but also your worst failures. Figure 6 compares SegFormer-B0's strongest obstacle-detection frame at the bottom against its lowest Obstacle F1 frame at the top.
>
> Start at the bottom row, Test #562: a parked motorcycle and overgrown vegetated curb sit on the left edge of a concrete walkway. Zero-shot SegFormer-B0 nails both Obstacle F1 at 0.98 and Navigable IoU at 0.98, with crisp confidence boundaries around the motorcycle and grass.
>
> Now look at the top row, Test #158: a wide red-painted cycle path with a single narrow black bollard near the top-right edge. Here, SegFormer achieves a 0.98 Navigable IoU, accurately recognizing the open path, yet Obstacle F1 drops to 0.17 because obstacles occupy less than 1% of the entire image and Cityscapes has two domain-shift gaps: first, it has no native `Cycle_Path` class, so it merges the bike lane into generic road; second, car-height dashcam training differs from a 0.5-meter sidewalk camera angle, occasionally missing thin low curbs or mislabeling bollards as pedestrians. Notice, however, the softmax confidence heatmap on the top right: confidence visibly drops right along the bollard and curb edge, confirming that uncertainty estimation catches out-of-domain geometry even when the top-1 class wobbles.

---

### Slide 17: Key Accomplishments & Three-Phase Next-Step Plan (~1:15) - ANTHONY
> Stepping back, our team accomplished three concrete deliverables: a clean, leakage-free five-paradigm computer vision benchmark over 9,795 real mobile robot frames; a rigorous speed-accuracy-safety comparison across CPU hardware; and empirical proof that confidence-gated abstention meaningfully raises collision-safety recall.
>
> To transition this validated prototype into a production delivery robot stack, we recommend a focused three-phase engineering roadmap. In **Phase 1**, during weeks one through three, replace SegFormer-B0's 19-class Cityscapes head with the four native ITU robot classes and fine-tune directly on all 8,539 official training masks using class-weighted Dice and cross-entropy loss, eliminating car-dashcam perspective shift and unlocking native cycle-lane compliance. In **Phase 2**, weeks four through six, export the fine-tuned weights to ONNX and FP16 or INT8 TensorRT on an edge GPU like NVIDIA Jetson Orin Nano to push onboard throughput past 30 FPS with lightweight temporal smoothing. Finally, in **Phase 3**, weeks seven through ten, fuse RGB safety masks with low-cost 2D LiDAR or stereo depth for metric curb distance and connect the Unknown confidence channel directly into an action-shielded reinforcement learning or model-predictive controller.

---

### Slide 18: Team Collaboration, Contributions & Closing (~0:45) - ANTHONY (0:25) & MANUEL (0:20)
> **[ANTHONY]:** Finally, Slide 18 summarizes our Group 5 collaboration, repository artifacts, and key literature references. Manuel originated this project concept, built our GitHub repository, and developed the core clustering, MobileNetV2, and SegFormer safety-mapping pipelines; I partnered on reproducibility hardening, official ground-truth mask validation, the in-domain Random Forest baseline, threshold ablation, and final technical reporting and slide packaging. All artifacts, CSV benchmarks, and 300-DPI figures are live in our public repository, along with our transparent academic AI tool disclosure. Manuel, over to you to close us out.
>
> **[MANUEL]:** Thank you Anthony, and thank you Dr. Van Benschoten for a great term in AAI-501. This project showed us firsthand how combining core machine learning fundamentals with modern pretrained transformers and conservative safety engineering turns raw camera pixels into actionable robotics perception. Please check our GitHub repository and technical report for complete reproducible code and diagnostics. Thank you for watching!
