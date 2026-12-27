# Automated Satellite Mission Extension System

**Team project (3 people) · Doosan Robotics ROKEY AI Bootcamp · Sep 2026**
📂 Code: [mi1nn/satellite-mission-extension-system](https://github.com/mi1nn/satellite-mission-extension-system) · 🇰🇷 [한국어](satellite-mission-extension-system.ko.md) · ← [Profile](../README.en.md)

<p align="center">
  <img src="https://github.com/mi1nn/satellite-mission-extension-system/raw/main/docs/image/mep_%ED%9D%A1%EC%B0%A9.gif" width="49%" alt="Canadarm3 capturing the MEP">
  <img src="https://github.com/mi1nn/satellite-mission-extension-system/raw/main/docs/image/docking.gif" width="49%" alt="MEP docking to the satellite">
</p>

## 1. 30-Second Summary

| Item | Details |
|---|---|
| **Results** | Stationary satellite docking **20/20 passed** (axial −9.98 mm, radial 6.53 mm), drifting satellite (0.02 m/s) **3/5 succeeded**, full 6-DOF mission (capture → docking → separation) completed *(legacy controller)*. Designed `coupled_predictive` for a 3,000 kg oscillating payload, and tuned its speed limit, cutting alignment time in an offline lightweight numerical simulation from **41 s → 27 s** *(same-condition Isaac Sim comparison not completed)*. |
| **My Role** | Isaac Sim 5.0 simulation setup, end-to-end docking sequence (MRV approach → separation), and reference-based docking controller design & validation. |
| **Process** | Identified why sequential control hit the 40 mm docking margin (20 s swing mode of the 3,000 kg MEP) → ruled out 4 unsuitable control methods → built an SO(3) coupled predictive tracker and tuned its velocity cap analytically. |

## 2. Key Problems Solved & Process

1. **Drifting-target lateral error sitting at the 40 mm coupling limit (39.97–39.98 mm)**
   - **Cause**: Carrying the 3,000 kg MEP induces a lightly damped ~20 s swing mode, forcing the earlier `legacy` controller to move very slowly and align position then attitude sequentially.
   - **Trade-offs (ruled out 4 alternatives)**: Sliding-mode control (switching excites the 20 s mode), heavy-payload impedance control (gain 1.0 diverged in 0.1 s), reaction null-space & multi-mode input shaping (fixed base, single dominant mode), and flatness trajectory planning (unsuited to closed-loop drifting targets).
   - **Solution**: Implemented `coupled_predictive` with 0.3 s constant-twist prediction, simultaneous SO(3) attitude + position tracking, soft gates, and rollback hysteresis; verified with offline unit tests (`legacy` kept selectable).
2. **Alignment speed stalling (~7 mm/s, ~50 s remaining)**
   - **Root-cause analysis**: When error is large, P saturates at its cap while D subtracts the resulting motion, settling at `limit ÷ (1 + K_d)` = 15 ÷ 1.6 ≈ 9.4 mm/s — matching both the lightweight simulation (8.0 mm/s) and simulator (~7 mm/s).
   - **Solution**: Swept limits from 15–30 mm/s in an offline lightweight numerical simulation (arm-payload swing only) and raised the cap to `0.03 m/s`, cutting alignment time from **41 s → 27 s** with the smallest overshoot.

<details>
<summary><strong>Full Details: Mission Overview, Papers & Equations, Test Results, Limitations, Tech</strong></summary>

### Mission Overview & Environment
- **Setup**: Configured Isaac Sim 5.0 and a Space Robotics Bench fork (using Isaac Lab 2.2.1 as simulator runtime dependency; assets, scale, cameras). Canadarm3 tracks a drifting MEP via AprilTags, captures it, and docks it into a moving satellite's thruster nozzle while Astrobee monitors the corridor with RGB-D point clouds.
- **Docking sequence**: MRV approach → MEP capture → speed matching → probe alignment and insertion → gripper release and arm retreat → MRV separation.

### Papers Applied & Control Equations

| Reference | Idea taken | How it was applied |
|---|---|---|
| Zhou, Liu, Cai — *Motion-planning and pose-tracking based rendezvous and docking with a tumbling target* | Separate *where the dock will be* from *how to track it* | Predict the dock pose 0.3 s ahead from linear/angular velocity (constant-twist model) and track the predicted pose |
| Ye, Lu, Mu — *Compound control for autonomous docking to a three-axis tumbling target* | Track position, attitude, and relative velocity together | Feed-forward + P + D tracker aligning position and attitude simultaneously; attitude error as SO(3) rotation vector $e_R=\log(R_dR_c^T)$ |
| Chen & Sun (2020) — *Nonlinear control of underactuated systems subject to both actuated and unactuated state constraints* | Continuous constraints instead of on/off switching | Soft gate slowing approach in proportion to misalignment (10–80 mm, 1–7°) plus rollback hysteresis |
| Singer & Seering (1990) — input shaping | Step commands excite residual vibration | Smooth velocity ramps instead of step changes |

$$p_d(t+T)=c+v_cT+\exp([\omega]T)\,(p_d(t)-c)$$
$$v_{cmd}=v_D+\operatorname{clip}(K_p e_p)-K_d(v_{tip}-v_D)$$

- **Alignment check**: Insertion starts only when lateral error < 50 mm, attitude error < 4°, relative speed < 0.02 m/s, and relative rotation < 1°/s hold for 0.5 s straight; emergency stop triggers above 150 mm or 12°.

### Simulation Results & Validation Status

| Test (simulation, ground truth) | Result |
|---|---|
| Probe docking to a stationary satellite | 20/20 passed · axial error −9.98 mm, radial 6.53 mm |
| Docking to a drifting satellite (0.02 m/s) | 3/5 succeeded |
| Full 6-DOF mission (capture → docking → separation) | Completed end to end |

> Records above are from development runs with the earlier `legacy` controller. The 41 s → 27 s speedup is from the offline lightweight numerical simulation; **a same-condition comparison of `legacy` vs `coupled_predictive` in Isaac Sim was not completed**, so no improvement in docking success or error is claimed.

### Limitations
- Capture and docking use a `FixedJoint` approximation, not real latches or suction.
- The satellite's docking pose comes from simulator ground truth, not vision estimation.
- Lateral error on a moving satellite stayed close to the 40 mm coupling limit.

### Tech
Isaac Sim 5.0 · Isaac Lab 2.2.1 (SRB runtime dependency; no RL training) · Space Robotics Bench · USD / PhysX · ROS 2 Jazzy · AprilTag · DLS IK · RGB-D point cloud · FastAPI · Firestore

</details>
