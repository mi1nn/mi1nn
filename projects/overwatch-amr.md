# Overwatch AMR — Fixed-Webcam Cooperative RC Car Chaser

**Team project (3 people) · Doosan Robotics ROKEY AI Bootcamp · Oct 2026**
📂 Code: [mi1nn/overwatch-amr](https://github.com/mi1nn/overwatch-amr) · 🇰🇷 [한국어](overwatch-amr.ko.md) · ← [Profile](../README.en.md)

<p align="center">
  <img src="../assets/overwatch-amr-demo.gif" width="100%" alt="Overwatch AMR demo">
  <br><sub>Final demo, 4× speed · Fixed webcam (left) · Robot OAK-D camera (center) · RViz map (right)</sub>
</p>

## 1. 30-Second Summary

| Item | Details |
|---|---|
| **Results** | Final demo (266 readings): tracked a moving RC car at 1.0 m target with **0.93 m median distance and 79% within 0.7–1.3 m**. Benchmarked 6 YOLO models under identical conditions and selected **YOLO26n (mAP50-95 0.977, 3.17 ms)**. |
| **My Role** | AMR vision (OAK-D dataset & 6-model benchmark), fixed-webcam homography calibration, and depth + AMCL + Nav2 chase control. |
| **Process** | Built dataset from robot rosbags, compared 6 models, diagnosed early-stopping divergence → built floor-plane homography with validation metrics → throttled Nav2 goal updates and added close-range P yaw tracking. |

## 2. Key Problems Solved & Process

1. **YOLOv8s stopping early with zero `dummy` detections (mAP50-95 0.500)**
   - **Process**: Recorded OAK-D rosbags (1 frame / 20), labeled `car` vs look-alike `dummy`, and benchmarked 6 models (YOLOv8n/s, YOLO11n/s, YOLO26n/s). Traced YOLOv8s's epoch-21 stop to brief divergence at epochs 2–3 triggering `patience=20` before recovery; retraining with `patience=50` recovered to **0.953**. Selected **YOLO26n (2.50 M params, 3.17 ms)** for best accuracy and lowest latency.
2. **Webcam pixel → Nav2 map projection error**
   - **Process**: Computed floor homography **H** from floor pixel–`/amcl_pose` pairs. Mapped the **bounding-box bottom center** (ground contact point) instead of box center to avoid height-induced offset, and added per-point reprojection error, RANSAC inliers, and leave-one-out error checks before driving.
3. **Nav2 replanning churn and close-range oscillation while chasing**
   - **Process**: Combined OAK-D bearing (69° HFOV), median center depth (bearing-corrected), and AMCL pose (`map → base_link`) into target map coordinates. Throttled Nav2 goals to **≥ 0.5 s and ≥ 0.2 m target motion**, stopping at 1.0 m remaining path; inside 1.0 m, canceled Nav2 goals and used a **P-controller (gain 1.2, max 1.0 rad/s)** to rotate in place and keep the target centered.

<details>
<summary><strong>Full Details: Chase Distance Plot, SLAM Maps, 6-Model YOLO Benchmark, Tech</strong></summary>

### Chase Performance (Final Demo)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/overwatch-chase-distance-dark.png">
  <img src="../assets/overwatch-chase-distance-light.png" width="100%" alt="Distance to the RC car over time during the final demo, staying around the 1.0 m target">
</picture>

| Readings while chasing | Median distance | Middle 50% | Within 0.7–1.3 m |
|---:|---:|---:|---:|
| 266 | 0.93 m | 0.83 – 1.21 m | 79% |

- Spikes up to **2.8 m** occurred when the car was pulled away quickly; the robot closed the gap within seconds.
- Once the car stopped (around 172 s), the robot settled and held at **0.83 m** (stops at 1.0 m path remaining, never reverses).

> Distances were read every 0.5 s from the depth overlay in the demo recording and spot-checked against frames. This is a single manual-target demo run, not a controlled benchmark.

### Maps Built with SLAM

<p align="center">
  <img src="../assets/overwatch-slam-maps.png" width="55%" alt="Two occupancy maps of the enclosed test area">
  <br><sub>Occupancy maps of the enclosed test area (0.05 m/px), built by autonomous exploration and manual driving; reused by AMCL and Nav2 costmap during chasing.</sub>
</p>

### AMR Vision Model Comparison

Six models trained with identical settings (100 epochs, patience 20, 640 px, batch 16) and evaluated on the same test set.

| Model | Params (M) | Test mAP50-95 | Latency (ms/img) | |
|---|---:|---:|---:|---|
| **YOLO26n** | **2.50** | **0.977** | **3.17** | ✅ selected |
| YOLO11n | 2.59 | 0.964 | 3.18 | |
| YOLOv8n | 3.01 | 0.949 | 3.48 | |
| YOLO26s | 9.95 | 0.961 | 7.23 | |
| YOLOv8s (retrained, patience 50) | 11.14 | 0.953 | 6.84 | |
| YOLO11s | 9.43 | 0.928 | 6.16 | |
| YOLOv8s (first run) | 11.14 | 0.500 | 7.10 | ❌ diverged, missed every `dummy` |

<p align="center">
  <img src="https://github.com/mi1nn/overwatch-amr/raw/main/results/runs/compare/03_speed_size_vs_accuracy.png" width="90%" alt="AMR YOLO models: accuracy vs speed and size">
  <br><sub>Test mAP50-95 vs latency and parameter count. YOLOv8s (orange) is the first, diverged run.</sub>
</p>

- Every converged model got all 24 test boxes right (zero `car`/`dummy` confusion); small (s) models were ~2× slower with no accuracy benefit at this scale.
- Latency is batch-1 preprocess + inference + postprocess on an RTX 3060 Laptop GPU; the test set is small (12 images, 24 boxes), so 0.01–0.02 mAP50-95 gaps are not statistically meaningful.

📄 Full analysis (Korean): [training report](https://github.com/mi1nn/overwatch-amr/blob/main/docs/amr/YOLO_TRAINING_REPORT.md) · [model comparison](https://github.com/mi1nn/overwatch-amr/blob/main/docs/amr/AMR-VISION.md)

### Tech
ROS 2 Jazzy · TurtleBot 4 · 2D LiDAR · SLAM (mapping) · AMCL · Nav2 · OAK-D · YOLO26 · Ultralytics · Homography

</details>
