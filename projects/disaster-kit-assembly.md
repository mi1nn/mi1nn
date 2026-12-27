# Voice & Vision Disaster Relief Kit Assembly

**Team project (4 people) · Doosan Robotics ROKEY AI Bootcamp · Sep 2026**
📂 Code: [mi1nn/voice-controlled-kit-assembly](https://github.com/mi1nn/voice-controlled-kit-assembly) · 🇰🇷 [한국어](disaster-kit-assembly.ko.md) · ← [Profile](../README.en.md)

<p align="center">
  <img src="https://github.com/mi1nn/voice-controlled-kit-assembly/raw/main/image/cycle.gif" width="49%" alt="Kit assembly cycle">
  <img src="https://github.com/mi1nn/voice-controlled-kit-assembly/raw/main/image/cup.gif" width="49%" alt="Cup noodle grasp">
</p>

## 1. 30-Second Summary

| Item | Details |
|---|---|
| **Results** | **22 end-to-end (E2E) runs on a real robot** (longest run **1 h 13 min**): my `kit_voice` produced **22/22 (100%)** valid JSON commands, **20/22 (90.9%)** keyword hits, **84/116 (72.4%)** item actions, and **0/22** full E2E passes (kit completed and final inspection passed). With the team, the data pinpointed 2D grasping and inspection as the bottleneck; in v0.2.0 I **improved the OctoMap collision environment** *(MoveIt 2 motion and 6-DoF grasping were teammates' work; 2nd evaluation not run)*. |
| **My Role** | Shared ROS 2 interfaces (`kit_interfaces`), `kit_voice` (STT·LLM implementation), `kit_vision` & initial pose estimation, OctoMap improvement (collision environment), and system integration. |
| **Process** | Built a modular VLA pipeline (STT·LLM + YOLO + MoveIt 2; *not an end-to-end learned VLA policy*) with locked interface contracts + mock nodes for parallel work → resolved real-hardware issues (RealSense USB starvation, lost self-collision rules) → analyzed the 22 runs with the team and improved my part, the OctoMap. |

## 2. Key Problems Solved & Process

1. **Finding the bottleneck in real-robot runs and setting my part's direction (v0.1.0 → v0.2.0)**
   - **Process**: Because the gripper's built-in grasp flag was unreliable, the team labeled all 22 runs from video alongside MongoDB logs. My `kit_voice` had 0 parsing errors; the bottleneck was **2D grasping of cup noodles (53.3%) and masks (16.7%)** and fixed-path failures.
   - **Split of work**: in v0.2.0, motion (MoveIt 2 pose goals) and 6-DoF grasping were handled by teammates; I took on **improving the OctoMap collision environment** so planned paths avoid obstacles (item 2 below).
2. **OctoMap improvement: false obstacles failing plans, and silently lost self-collision rules**
   - **Process**: Live OctoMap kept flagging the arm, gripper, and tray noise as obstacles. After 16 rounds of voxel, filter, and masking tuning, narrowed it to a **3-second static map over the inspection area**. Allowing gripper/wrist contact with OctoMap initially overwrote the entire Allowed Collision Matrix (ACM) and silently dropped self-collision rules — fixed by **merging into the current ACM**.
3. **Real-hardware sensor & inference stability (`kit_voice` / `kit_vision`)**
   - **Process**: PyTorch grabbed 10–16 CPU threads and starved the RealSense USB driver — fixed by capping PyTorch thread count. Computed item depth from the **median of valid depths inside the segmentation polygon** to reject noise, and loaded `kit_voice`'s item list directly from `kit_vision`'s class file to prevent label drift.

<details>
<summary><strong>Full Details: Package Architecture, 22-Run & Per-Item Grasp Tables, YOLO Metrics, 4 Demo Videos</strong></summary>

### Package Implementation Details
- **Shared contracts (`kit_interfaces`)**: Locked topics, services, and messages early and added a mock detection publisher so the team could integrate coordinates before the model and robot were ready.
- **`kit_voice`**: openWakeWord ("hello rokey", 80 ms frames, releases mic before STT, auto-reopens USB mic) → 16 kHz 5 s Whisper STT → GPT-4o (LangChain) JSON parsing & strict schema validation → `/get_command` service (distinct errors for credit exhaustion vs rate limits).
- **`kit_vision`**: RealSense latest-frame queue with color–depth timestamp filtering, ~3 Hz threaded YOLO-seg inference (Docker GPU container), hand–eye base-frame transform, and timestamp staleness guard.
- **OctoMap filtering**: RealSense point cloud → drop invalid & < 0.28 m points → base frame → 1 cm voxels → keep voxels with ≥ 4 of 27 neighbors occupied.

### First End-to-End Evaluation (Sep 8, 2026 · v0.1.0)
22 runs on the real robot with 8–9 random items in the pick area and an obstacle box on the kit tray.

| Metric | Result |
|---|---:|
| **Command keyword recognition** (voice) | **20/22 (90.9%)** |
| **Valid JSON command** (LLM + validation) | **22/22 (100%)** |
| Item pick-and-place success | 84/116 (72.4%) |
| Kit composition (items actually in the kit) | 78/112 (69.6%) |
| Kits fully assembled | 3/22 (13.6%) |
| **End-to-end success** (assembled *and* final inspection PASS) | **0/22 (0%)** |
| Longest continuous run | 1 h 13 min |

- The 2 voice misses were speech-recognition errors on kit names ("응급기트", "시사 킬투"), not JSON parsing errors.
- **Limitation**: The planned second evaluation (20 tasks) was not run, so no improvement over v0.1.0 is claimed.

| Grasp success by item | Success | Item | Success |
|---|---:|---|---:|
| Ham | 13/15 (86.7%) | Yanggaeng | 14/20 (70.0%) |
| Shampoo refill | 6/7 (85.7%) | Travel tissue | 6/9 (66.7%) |
| Disposable spoon | 12/14 (85.7%) | Cup noodle | 8/15 (53.3%) |
| Scrubber | 13/16 (81.3%) | Mask | 1/6 (16.7%) |
| Formula milk | 11/14 (78.6%) | | |

### Detection Model (Trained by teammate · Run by my `kit_vision` node)

| Fine-tuned YOLO26s-seg (validation, 319 objects) | Box | Mask |
|---|---:|---:|
| Precision | 97.7% | 98.5% |
| Recall | 96.3% | 96.9% |
| mAP50 | 99.0% | 99.0% |
| mAP50-95 | 94.8% | 91.1% |

> These are detection scores, not grasp success rates.

### Demo Videos & Tech
- **Demo videos**: [Demo 1](https://youtu.be/gEU7pFmAMOg) · [Demo 2](https://youtu.be/UJp21P18yG4) · [Demo 3](https://youtu.be/BEMkkk1yyE4) · [Demo 4](https://youtu.be/7j6hGa2-f7E)
- **Tech**: ROS 2 Jazzy · Doosan M0609 · RealSense · YOLO26-seg · PyTorch · OpenCV · OctoMap · MoveIt 2 · Whisper · Docker

</details>
